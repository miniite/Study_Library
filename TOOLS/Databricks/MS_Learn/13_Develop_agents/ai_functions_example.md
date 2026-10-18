---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ai_functions_example"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions-example"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Analyze customer reviews using AI Functions

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions-example)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the built-in Databricks SQL function to examine customer reviews and determine if a response needs to be generated.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions-example](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions-example); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This article illustrates how to use AI Functions to examine customer reviews and determine if a response needs to be generated. The AI Functions used in this example are built-in Databricks SQL functions, powered by AI models made available by Databricks Foundation Model APIs. See [Transform unstructured data using AI Functions](<ai_functions/_index.md>).

This example performs the following on a test dataset called `reviews` using AI Functions:

- Determines the sentiment of a review.
- For negative reviews, extracts information from the review to classify the cause.
- Identifies whether a response is required back to the customer.
- Generates a response mentioning alternative products that may satisfy the customer.

## Requirements

- A workspace in a Foundation Model APIs [pay-per-token supported region](<../12_Unity_Gateway/foundation_model_apis.md#required>).
- These functions are not available on Azure Databricks SQL Classic.
- Databricks Runtime 15.4 LTS or above is required. Databricks Runtime 18.2 or above is recommended for the best performance and access to the latest features.
- During the preview, these functions have restrictions on their performance. Reach out to your Databricks account team if you require a higher quota for your use cases.

## Analyze sentiment of reviews

You can use the [ai\_analyze\_sentiment()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_analyze_sentiment) to help you understand how customers feel from their reviews. In the following example, the sentiment can be positive, negative, neutral, or mixed.

```sql
SELECT
  review,
  ai_analyze_sentiment(review) AS sentiment
FROM
  product_reviews;
```

From the following results, you see that the function returns the sentiment for each review without any prompt engineering or parsing results.

![Results for ai_sentiment function](<../_media/ai_sentiment_results_e3fdd5_ba7eb4.png>)

## Classify reviews

In this example, after identifying negative reviews you can use [ai\_classify()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_classify) to gain more insights into customer reviews, like whether the negative review is due to poor logistics, product quality, or other factors.

```sql
SELECT
  review,
  ai_classify(
    review,
    '["Arrives too late", "Wrong size", "Wrong color", "Dislike the style"]'
  ) AS reason
FROM
  product_reviews
WHERE
  ai_analyze_sentiment(review) = "negative"
```

In this case, `ai_classify()` is able to correctly categorize the negative reviews based on custom labels to allow for further analysis.

![Results for ai_classify function](<../_media/ai_classify_results_f8dd42_97e227.png>)

## Extract information from reviews

You might want to improve your product description based on the reasons customers had for their negative reviews. You can find key information from a blob of text using [ai\_extract()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_extract). The following example extracts information and classifies if the negative review was based on sizing issues with the product:

```sql
SELECT
  review,
  ai_extract(review, '["usual_size"]') AS usual_size,
  ai_classify(review, '["Size is wrong", "Size is right"]') AS fit
FROM
  product_reviews
```

The following are a sample of results:

![Results for ai_extract function](<../_media/ai_extract_results_df3cc4_8538cd.png>)

## Generate responses with recommendations

After reviewing the customer responses, you can use the [ai\_gen()](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_gen) function to generate a response to a customer based on their complaint and strengthen customer relationships with prompt replies to their feedback.

```sql
SELECT
  review,
  ai_gen(
    "Generate a reply in 60 words to address the customer's review.
    Mention their opinions are valued and a 30% discount coupon code has been sent to their email.
    Customer's review: " || review
  ) AS reply
FROM
  product_reviews
WHERE
  ai_analyze_sentiment(review) = "negative"
```

The following are a sample of results:

![Results for ai_gen_results function](<../_media/ai_gen_results_0dbff6_542f75.png>)

## Additional resources

- [Transform unstructured data using AI Functions](<ai_functions/_index.md>)
- [Databricks Foundation Model APIs](<../12_Unity_Gateway/foundation_model_apis.md>)
