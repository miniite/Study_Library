# Pending merge 6: examtopics.com and certlibrary.com screenshots (corrected source labels)

Status: SUMMARY-LEVEL DRAFT. Full question text has not been transcribed for these items. Answers are site-revealed keys or community votes, not verified. Each row needs its full block written from the screenshot before merging into Section 7.

Source labels in this file were corrected. The examtopics page is numbered Q1 to Q30. The certlibrary page is numbered Q1 to Q15 and is a separate source. Numbers are not shared between the two sites.

## examtopics.com (site numbering)

| Q | Topic | Question (summary) | Key shown | Note |
|---|---|---|---|---|
| 1 | 1 | Contoso case: FeedbackJson similarity query (CONTAINS, EDIT_DISTANCE_SIMILARITY, ORDER BY SimilarityScore DESC) | Solution panel captured; placements: JSON_VALUE(f.FeedbackJson, '$.text') AS FeedbackText; EDIT_DISTANCE_SIMILARITY(...) AS SimilarityScore | Case study; full transcription needed |
| 2 | 1 | Stored procedure error handling (drag-drop) | SET @OrderId = SCOPE_IDENTITY(); IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION; THROW | Full block needed |
| 3 | 1 | Disable repository-level Copilot instructions for yourself | A: change Copilot Chat user settings in VS Code | 100% community vote |
| 4 | 1 | Graph query for people reachable by two Knows edges | D | 100% community vote |
| 5 | 1 | Normalise email by removing subaddressing | C: REGEXP_REPLACE(JSON_VALUE(Payload, '$.customer_email'), '\+.*@', '@') | 80% community vote |
| 6 | 1 | Days-range filter on CreateDate (SARGable) | SET @EndDate = DATEADD(day, 1, @StartDate); WHERE o.CreateDate >= @StartDate AND o.CreateDate < @EndDate | Drag-drop |
| 7 | 1 | UDF years since order | RETURN DATEDIFF(year, @OrderDate, GETDATE()) (D) | 100% community vote |
| 8 | 1 | DAB init with connection string from environment | B: --connection-string "@env('MSSQL_CONNECTION_STRING')" | Check against master Q8 |
| 9 | 1 | REGEXP_SUBSTR on nvarchar(max) | B: cast MessageText to nvarchar(4000) first | 100% community vote; check against master Q9 |
| 10 | 1 | Prevent ddl_Audit firing without dropping it | D: DISABLE TRIGGER | Check against master |
| 11 | 1 | Copilot in SSMS limited by developer permissions | B | Check against master |
| 12 | 1 | Trigger within 5 seconds, max 100 changes | CD: enable change tracking on the table and at database level | 100% community vote |
| 13 | 1 | RawNumber / DigitsOnly / PhoneStatus query (drag-drop) | REGEXP_SUBSTR; REGEXP_REPLACE(REGEXP_SUBSTR(...)); REGEXP_LIKE(...) = 1 | Different from master Starttest Q27 |
| 14 | 1 | Ensure Owner is never NULL for future rows | B: check constraint | 100% community vote |
| 15 | 1 | Logs severity index (drag-drop) | ADD severity AS JSON_VALUE([log], '$.severity') PERSISTED; INCLUDE (LogId, LogDateTime, [log]) | Full block needed |
| 16 | 1 | Fabrikam case: GetActiveProcedures | WHERE p.PatientId IN ...; WHERE p.PatientId = pr.PatientId | Case study; needs full transcription |
| 17 | 1 | Azure Functions trigger for ToDo changes | A: enable change tracking on ToDo and dbo.ToDo | 100% community vote |
| 18 | 1 | PhoneNUmerals CTE (drag-drop) | JSON_VALUE(c.ProfileJson, '$.contact.phone') AS PhoneRaw; REGEXP_REPLACE(p.PhoneRaw, '[^0-9]', '') AS PhoneNUmerals; WHERE p.PhoneRaw IS NOT NULL | Full block needed |
| 19 | 1 | Index types for SalesDB Orders (drag-drop) | NRT analytics: nonclustered columnstore on an existing rowstore table; read time: filtered nonclustered index with WHERE; active=1 only: filtered nonclustered index with WHERE | Check placements in full |
| 20 | 1 | Index types for Sales and Products | Sales: clustered columnstore index; Products: nonclustered rowstore index | Full block needed |
| 21 | 1 | Earliest ticket per customer per day (HOTSPOT) | JSON_VALUE for the partition key; ROW_NUMBER() OVER; rn = 1 | Community vote 100% A |
| 22 | 1 | GitHub MCP server over OAuth | B: MCP: add server, HTTP, https://api.githubcopilot.com/mcp/, save to workspace | 100% community vote |
| 23 | 1 | Partition function by year on datetime2 | AS RANGE RIGHT; FOR VALUES ('2020-01-01 00:00:00', '2021-01-01 00:00:00') | Key revealed |
| 24 | 1 | Visual Studio GitHub MCP configuration file | B: .mcp.json with the GitHub MCP URL | 100% community vote |
| 25 | 1 | Days since order UDF (drag-drop) | RETURNS INT; SELECT @Days = DATEDIFF(day, @OrderDate, GETDATE()) | Full block needed |
| 26 | 1 | Fabrikam case: transaction isolation for sp_UpdateProcedureForPatient | A: REPEATABLE READ | 62% A vs 38% C community vote |
| 27 | 2 | VehicleTelemetry statements (Yes/No) | Partitioning No; JSON properties Yes; heading index Yes | Master Q75 covers this; the screen shows heading = Yes (master says Verify this) |
| 28 | 2 | CustomerProfiles security statements (Yes/No) | Yes; No; Yes | Master Q76 covers this; statement 3 differs from master (master says No) |
| 29 | 2 | Maintenance trigger (drag-drop) | ON m.VehicleId = i.VehicleId; WHERE m.LastModifiedUtc <> i.LastModifiedUtc | Matches master row 77 |
| 30 | 2 | Slow dashboard query fix | B: nonclustered index on FleetId including LastUpdatedUtc, EngineStatus, BatteryHealth | 100% community vote; new |

## certlibrary.com (site numbering)

| Q | Question (summary) | Key shown | Note |
|---|---|---|---|
| 1 | Two-action ingestion fix for malformed JSON and duplicates | DE: unique index on payload hash; check constraint on JSON | Master row 79 (certlibrary Q1) |
| 2 | Azure OpenAI chat call credential | B: WITH IDENTITY = 'Managed Identity', SECRET = '{"resourceid":"<value>"}' | Full block needed |
| 3 | Repository embedding maintenance, minimise CPU | B: CDC on dbo.Articles with Azure Functions | Full block needed |
| 4 | Copilot with no PII or result sets shared | D: generate from schema details only | Full block needed |
| 5 | Question text not captured | Not captured | Needs screenshot |
| 6 | GitHub CLI feature-branch update and PR (drag-drop) | git fetch origin; git merge origin/main; gh pr create | Full block needed |
| 13 | GitHub Actions dacpac publish step | C: action publish, path bin/Debug/db1.dacpac, connection-string from ${{ secrets.SQL_CONNECTION_STRING }} | Full block needed |
| 14 | SalesApi permissions for SqlUsers (Yes/No) | All three statements No | Full block needed |
| 15 | Blocking cause (session 72 with open transaction) | C: explicit transaction started but not committed or rolled back | Full block needed |

## Open items
- examtopics Q1, Q16 and Q26 are case studies that are not fully readable; they need full transcription.
- certlibrary Q5 question text was not captured.
- Several rows (examtopics Q8 to Q11, Q14) may already be in the master; check by content before adding.
