---
id: "07_Distributed_Systems_and_Design/System_Design/High_Level_Design/Delete_Propagation_Across_Caches"
level: 5
type: "concept"
topic: "07_Distributed_Systems_and_Design/System_Design/High_Level_Design"
tools: ["Redis"]
---

# Delete Propagation: "Deleted Post, Still Visible" (DB, CDN, Cache and Preloaded Devices)

**L5 Expert** · [↑ High Level Design](<_index.md>) · Related: [Cache Invalidation](<../Caching/Cache_Invalidation/_index.md>) · [Cache Failover and Resilience](<../Caching/Cache_Invalidation/Cache_Failover_and_Resilience.md>) · [Fan-out Trade-offs](<Fan-out_Trade-offs.md>)

<!-- explainer:start -->
## 📘 Lesson

> **In one line:** A delete is a write that must reach every *copy* of the data. The database is only one copy. CDN edges, server caches and phones that preloaded the feed are also copies, and each one you do not control or cannot reach will keep showing the post until it expires or is told to stop.

*Source: a short engineering video by arjay_the_dev and the discussion in its comments. This note rewrites the ideas, adds the missing parts, and separates good advice from weak advice.*

### 1. The problem

Users delete a post. The database no longer has it. Other users still see it.

The cause is not a bug in the delete. The delete worked. The post is shown from copies:

```
  WRITE PATH                         READ PATH (what users see)

  Author ──► API ──► Database   ──►  (source of truth: row is deleted here)
                       │
                       ├──► CDN origin ──► CDN edge servers ──► user's browser/app
                       │         (copy 1)        (copy 2)             (copy 3)
                       │
                       ├──► Server cache (Redis etc.)                 (copy 4)
                       │
                       └──► Feed builder ──► preloaded items on the  (copy 5)
                                             device for infinite scroll
```

Each copy was made for a good reason: reads are far more frequent than writes, and sending every read to the database does not scale. The delete exposes the price of that choice: **speed was bought with freshness**.

### 2. How to think about it

Do not ask "how do I delete the post everywhere?" That promise cannot be kept, because some copies sit on offline phones. Ask these questions in order:

1. **How many copies exist, and who controls each one?** (You control the database, origin and server cache. You partly control the CDN. You barely control the device.)
2. **How long can each copy be wrong before it hurts?** This is a business and risk answer, not a technical one. A deleted holiday photo and a deleted post that showed someone's home address are different.
3. **What is the cheapest signal that says "this item is dead"?** A tiny "tombstone" is far cheaper to move than the whole post.
4. **What is the cheapest place to check that signal?** Usually the moment of *display*, not the moment of *storage*.
5. **What happens if the signal is lost?** Every design needs a backstop that works even when the push fails. That backstop is a time limit (TTL).

The key idea: **make the content expensive to change but the "is it still alive?" check cheap to change.** Cache the heavy bytes (text, images, video) for a long time. Keep the alive/dead status small, separate and fresh.

### 3. The options, side by side

| Option | What it does | Freshness after delete | Cost | Main weakness |
|---|---|---|---|---|
| **A. Short TTL** (e.g. 5 min) | Every copy expires on its own | Up to the TTL | Lowest | Post visible for the whole TTL; shorter TTL means more origin load |
| **B. CDN purge on delete** | API call to CDN to drop the object (by URL or by tag/key) | Seconds, once the purge propagates | Low to medium (API calls, purge limits) | Does nothing for items already on devices or in app memory |
| **C. Server cache invalidation** | Delete the cache key when the row is deleted | Immediate for that cache | Low | Race: a slow reader can write the old value back after the delete |
| **D. Tombstone / soft-delete flag** | Mark `deleted=true` (or write a tombstone) and filter it out on every read | Immediate wherever the flag is read | Low storage, but every read path must filter | Easy to forget one path (search, notifications, reposts); hard delete is still needed later |
| **E. Delete event stream** | Publish `PostDeleted(id)` to a queue; caches and services consume it and invalidate | Seconds | Medium (needs a broker, retries, ordering) | Dual-write problem: DB commit and event publish can disagree |
| **F. Client check before display** | The app asks "what was deleted since cursor X?" (or checks a tombstone list) and drops matches from the preloaded queue | Next check (e.g. each scroll, each foreground) | Low if the list is small and batched | App must be online and updated; cannot stop a determined user from keeping a copy |
| **G. Push to all devices** | Server pushes the delete to every device that has the item | Seconds for online devices | **Highest** (fan-out to millions) | Slow, expensive, and offline devices still miss it |
| **H. Short-lived signed media URLs** | Media link stops working after a few minutes | Link expiry | Medium (signing, re-fetch) | Only blocks *new* downloads; text already loaded is not removed |

No single option solves it. They are layers.

### 4. A layered design that works

```
  User taps Delete
        │
        ▼
  1. Database (transaction)  ── set deleted_at / write tombstone + outbox row     [truth]
        │ (same transaction, so no dual-write gap)
        ▼
  2. Outbox relay / CDC ──► event "PostDeleted(post_id, version)"
        │
        ├──► 3. Cache workers: write a short-lived TOMBSTONE in Redis (not just delete the key)
        ├──► 4. CDN purge by tag "post:<id>"  (+ stop serving stale on error for this tag)
        ├──► 5. Search index / feeds / notifications: remove the id
        └──► 6. Append to the "deletions feed" that clients can read cheaply
                       │
                       ▼
  7. Client, on each scroll / app open:
        - fetch deletions since last cursor (tiny, batched)
        - drop matching ids from the preloaded queue BEFORE rendering
        - (optional) silent push for high-severity deletes
        │
  8. Backstop: every cached copy still has a TTL (minutes for text, hours for immutable media),
     so a lost event only causes bounded staleness.
        │
  9. Later: a cleanup job hard-deletes the row and the media files after the grace period.
```

Why each step exists:

- **Step 1** keeps the database and the event consistent. A "transactional outbox" (or change data capture) means you cannot commit the delete and forget to announce it.
- **Step 3** uses a tombstone, not a plain delete. If you only delete the key, a request that read the old row a moment earlier can put the old value back into the cache. A tombstone with a short TTL blocks that.
- **Step 4** purges by tag or surrogate key, so one call removes the post's page, JSON and thumbnails. Check how your CDN treats "serve stale while revalidating" and "serve stale on error"; these settings can keep serving a deleted object after a purge unless you handle them.
- **Step 7** is the cheap answer to the preload problem. The device does not need the post body; it needs a short list of dead ids.
- **Step 8** is the safety net. Without a TTL, one lost message means the post is visible forever.

### 5. Severity tiers (decide once, apply by rule)

| Tier | Example | What you do | Target |
|---|---|---|---|
| **0 – Safety / legal / privacy** | Illegal content, doxxing, private data, court order | All layers at once: purge, tombstone, silent push, short-lived media URLs, audit log | Seconds, with alerts if a step fails |
| **1 – Normal user delete** | "I regret this post" | Steps 1–7 | Under about 1 minute for online users |
| **2 – Low-risk edits** | Typos, like counts | TTL only | Minutes |

Tiering is the answer to the "5-minute TTL vs force-remove everything" debate. Use cheap tools for most items and the expensive tools only where staleness is dangerous.

### 6. Reviewing the comments

| Comment idea | Verdict | Why |
|---|---|---|
| "An extra cache on top of a CDN is rarely needed. Ask what it adds. Can the backend survive without it?" | **Strong, ask this first** | Every cache is another copy to invalidate and another failure mode. If the origin cannot handle a cold cache, a restart can cause a stampede. See [Cache Failover and Resilience](<../Caching/Cache_Invalidation/Cache_Failover_and_Resilience.md>) and [Cache Stampede Prevention](<../Caching/Cache_Stampede_Prevention.md>). |
| "Keep a stream of critical updates (deletes, edits, alerts). After each scroll, check it and drop matches from the preloaded queue. CDN slow deletion covers the rest." | **Strong, this is option F + B** | Same idea as the deletions feed above. One part is doubtful: the claim that deletes and updates will "always" outnumber post creations. Creations usually dominate; the real point is that tombstones are tiny compared with post bodies. |
| "Event-driven design: publish every create/delete event so CDN and cache servers invalidate from the event log." | **Strong, needs care** | Correct pattern. The hidden risk is publishing the event separately from the database commit. Use an outbox or CDC, and make consumers idempotent. |
| "Use a soft-delete flag; hide it on read, delete for real later." | **Good, partial** | Fast and safe for display. But every read path must respect the flag, and for privacy or legal deletes you still need a real hard delete on a deadline. |
| "Keep a state flag, mark it as deleted, hide instantly, and delete from the cache while in a 'deleting' state." | **Good idea, vague wording** | It describes a two-step delete: tombstone first, physical delete later. Make the states explicit (`active → deleting → deleted → purged`). |
| "Store the original CDN link next to the video; before play, check that the link still works. If not, stop playback." | **Works for media, with limits** | A per-item check costs a request each time and defeats part of preloading. It only works if the CDN really returns 404 after the purge. Playing while checking is a reasonable trade-off. The comment is right that client-side rules can be bypassed. |
| "Client side can be exploited." | **True, but misplaced** | Client checks are for user experience, not for security. Real enforcement (auth, private posts, takedowns) must live on the server and edge. |
| "X (Twitter) has this problem too." | **Useful evidence** | Large products accept bounded staleness. It tells you the problem is hard, not that it is fine for your product. |
| "Let them complain; it means more ad impressions." | **Ignore** | Cynical, and wrong where privacy or legal duties exist. It also trains users not to trust the delete button. |
| "Just had a reel load from cache." | **Anecdote** | Confirms the client-preload case. No design content. |

### 7. Doubts and questions that will come up

**Q1. If the post is gone from the database, why is the system "wrong"?**
The database is correct. The *read path* is stale. Consistency has to be defined end to end, not per component.

**Q2. Can we guarantee the post disappears everywhere?**
No. An offline phone cannot be reached. You can guarantee *bounded staleness* for online users and a *maximum lifetime* for any cached copy. Say this in the product promise.

**Q3. What TTL should we choose? Is 5 minutes right?**
There is no universal number. Pick it from the severity tier, the origin load you can take, and how often items change. A common split: seconds to minutes for text and status, hours or days for immutable media (media never changes, only its alive/dead status does).

**Q4. Why not remove the preload to avoid all this?**
You can, but infinite scroll then waits on the network. Preload is a deliberate speed choice. The fix is to keep preloading and add a cheap deletion check.

**Q5. Why not push every delete to every device?**
It is a fan-out problem: one delete becomes millions of messages, most to devices that never saw the post. Pull (a small deletions feed fetched on scroll or app open) is much cheaper. Keep push for Tier 0 only.

**Q6. Does a CDN purge solve it?**
Only for the CDN copy. Phones, app memory, browser caches and shared/quoted copies are not touched. Also check stale-serving settings and purge propagation time.

**Q7. Why a tombstone in the cache instead of deleting the key?**
Race condition: reader A loads the row, then the delete happens, then A writes the old row to the cache. The old value is back. A tombstone with a short TTL (or a version check) blocks that write.

**Q8. Is soft delete enough?**
For display, often yes. For privacy law, no: you must physically remove the data (database, replicas, backups on a schedule, media files, search index, logs where possible).

**Q9. What about other places the post appears?**
Reposts and quotes, notifications, search results, recommendation candidates, analytics events, email digests, and push notifications already sent. List them; each one is another copy.

**Q10. What if the delete event is lost?**
That is why the TTL exists. Also add a periodic reconciliation job that compares live ids with the deletions log and re-publishes any missing events.

**Q11. How do we test this?**
Create a post, load it on a device, delete it, and measure time until it is gone from: API, CDN edge, server cache, preloaded queue. Track that time as a service-level objective, and alert when the 99th percentile exceeds the tier target.

**Q12. Is a *private* post different from a deleted one?**
Yes, and worse. Changing visibility from public to private must be enforced by auth at the edge or origin (signed, short-lived URLs), not only by hiding it in the app.

### 8. Trade-offs in one view

| You want | You pay |
|---|---|
| Instant disappearance everywhere | High cost (push, purge, strict checks) and still not guaranteed for offline devices |
| Cheap operations | Visible stale window equal to the TTL |
| Fast feeds (preload, CDN) | A deletion-check path on the client and a purge path on the server |
| Strong privacy guarantees | Hard deletes on a deadline, audit logs, short-lived media links |

### 9. Common mistakes

- Treating the database delete as "done" → the copies still serve it → plan every copy.
- Deleting the cache key without a tombstone → stale value can return → write a tombstone or compare versions.
- Publishing the delete event outside the database transaction → lost or phantom events → use an outbox or CDC.
- Purging the CDN but leaving "serve stale" on → deleted object still served → tag-purge and review stale settings.
- Adding a cache on top of a CDN without a clear reason → extra copy, extra failure mode → justify it.
- Using client-side hiding as security → bypassable → enforce on the server.
- No TTL backstop → one lost event means permanent visibility → always set a time limit.
- One policy for every delete → overspend on low-risk items or underprotect high-risk ones → use tiers.

### 10. 🎯 Interview kit

**30-second answer:** The delete succeeded in the database, but the post is served from copies: CDN edges, server caches and preloaded device queues. Fix it in layers: commit the delete with an outbox event, tombstone the cache, purge the CDN by tag, publish a small deletions feed that clients check before showing preloaded items, and keep TTLs as a backstop. Use severity tiers so only dangerous deletes get expensive push and purge.

**How to structure a longer answer:** clarify the requirement (how fast, which content, legal duty) → list the copies → show the cheap-signal idea (tombstone feed) → handle races (tombstone vs delete key, outbox) → give tiers and a TTL backstop → say what you cannot guarantee (offline devices) → name the metrics.

**Likely follow-ups:**
- *Why not a very short TTL on everything?* → Origin load rises and you still have a stale window.
- *What if the CDN purge is slow or rate limited?* → Queue and retry; use tags; keep a tombstone check at the origin; keep media URLs short-lived.
- *How do you avoid the cache stampede after a purge?* → Request coalescing, stale-while-revalidate for *live* items only, jittered TTLs.
- *How would you handle GDPR erasure?* → Hard delete with a deadline across stores, plus audit evidence.

**Signals interviewers look for:** you name every copy, separate truth from cache, avoid the dual-write trap, use tiers instead of one rule, and admit what cannot be guaranteed.

### 11. Check yourself
- [ ] Draw the five copies of a post between the database and a user's screen.
- [ ] Explain why a tombstone is safer than deleting a cache key.
- [ ] Say why a deletions feed is cheaper than pushing to every device.
- [ ] Describe the dual-write problem and one fix.
- [ ] Give two examples of Tier 0 and Tier 2 deletes and how their handling differs.
- [ ] State what you can and cannot promise to users about deletion.
<!-- explainer:end -->

## Go deeper

- [Cache Invalidation](<../Caching/Cache_Invalidation/_index.md>)
- [Cache Failover and Resilience](<../Caching/Cache_Invalidation/Cache_Failover_and_Resilience.md>)
- [Caching and Service Independence](<../Caching/Cache_Invalidation/Caching_and_Service_Independence.md>)
- [Stale While Revalidate](<../Caching/Stale_While_Revalidate.md>)
- [Eviction Policies and TTL](<../Caching/Eviction_Policies_and_TTL.md>)
- [Web and Browser Caching](<../Caching/Web_and_Browser_Caching.md>)
- [Cache Stampede Prevention](<../Caching/Cache_Stampede_Prevention.md>)
- [Distributed Cache Design](<Distributed_Cache_Design.md>)
- [Fan-out Trade-offs](<Fan-out_Trade-offs.md>)
