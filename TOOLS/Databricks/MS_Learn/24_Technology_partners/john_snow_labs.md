---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/john_snow_labs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/ml/john-snow-labs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to John Snow Labs

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/ml/john-snow-labs)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up Azure Databricks to integrate with John Snow Labs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/ml/john-snow-labs](https://learn.microsoft.com/en-us/azure/databricks/partners/ml/john-snow-labs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

John Snow Labs provides production-grade, scalable, and trainable versions of the latest research in natural language processing (NLP) through the following products:

- Spark NLP: state-of-the-art NLP for Python, Java, or Scala.
- Spark NLP for Healthcare: state-of-the-art clinical and biomedical NLP.
- Spark OCR: a scalable, private, and highly accurate OCR and de-identification library.

You can integrate your Azure Databricks clusters with John Snow Labs.

Note

John Snow Labs does not integrate with Databricks SQL warehouses (formerly Databricks SQL endpoints).

## Connect to John Snow Labs using Partner Connect

The Partner Connect steps cover the most popular NLP and OCR tasks:

- Create a new cluster in your Azure Databricks workspace.
- Automatically install John Snow Labs NLP and OCR libraries on the new cluster.
- Create and deploy a 30-day trial license for John Snow Labs NLP and OCR libraries.
- Copy 20+ ready-to-use Python notebooks to the new cluster.

### Differences between standard connections and John Snow Labs

To connect to John Snow Labs using Partner Connect, you follow the steps in [Connect to ML partners using Partner Connect](<ml.md>). The John Snow Labs connection is different from standard machine learning connections in the following ways:

- To complete the Partner Connect steps, you need a valid credit card. Your credit card is subject to pay-as-you-go charges that begin after the trial ends.
- After you follow the on-screen instructions to start your John Snow Labs NLP trial, check your email inbox for a message from John Snow Labs that contains instructions about how to get started, then follow the instructions in the message. It could take up to a half hour for this message to arrive.

### Steps to connect

To connect your Azure Databricks workspace to John Snow Labs using Partner Connect, see [Connect to ML partners using Partner Connect](<ml.md>).

## Connect to John Snow Labs manually

Follow these instructions to automatically install the John Snow Labs NLP and OCR libraries and notebooks on your cluster, and to activate your trial of John Snow Labs if you do not already have a John Snow Labs account.

### Requirements

Before you integrate with John Snow Labs, you must have the following:

- An Azure Databricks [cluster](<../18_Compute/configure/_index.md>) in your Azure Databricks workspace.
- An Azure Databricks [personal access token](https://docs.databricks.com/api/workspace/tokenmanagement).

  Note

  As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

### Procedure

To integrate with John Snow Labs, complete these steps:

Note

To complete the John Snow Labs integration faster, see [Connect to John Snow Labs using Partner Connect](#partner-connect).

1. Make sure you meet the [requirements](#requirements) for John Snow Labs.
2. Go to the [John Snow Labs NLP on Databricks](https://www.johnsnowlabs.com/databricks/) webpage.
3. Click **Install in my Databricks account**.
4. In the **Please tell us about yourself** dialog, enter your first name, last name, and company email address.
5. For **Databricks instance url**, enter your Azure Databricks [workspace URL](<../05_Workspace_UI/workspace_details.md#workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net/?o=1234567890123456`.
6. For **Databricks access token**, enter your token value from the requirements in this article.
7. Click **Test connection**.
8. After the connection succeeds, for **Choose a cluster to install on**, select the cluster from the requirements in this article.
9. Click **Get Trial License**.
10. Check your email inbox for a message from John Snow Labs that contains a request to validate your email address.
11. In the message, click **Validate my email**.
12. After a few minutes, check your email inbox again for another message from John Snow Labs that contains instructions about how to get started. Note that in some cases it could take up to a half hour for this message to arrive.
13. Follow the instructions in the message.

    Note

    To manually install the John Snow Labs libraries and notebooks on your cluster, see the following on the John Snow Labs website:

    - [Install Spark NLP on Databricks](https://nlp.johnsnowlabs.com/docs/en/install#databricks-support)
    - [Install Spark NLP for Healthcare on Databricks](https://nlp.johnsnowlabs.com/docs/en/licensed_install#install-on-databricks)
    - [Install Spark OCR on Databricks](https://nlp.johnsnowlabs.com/docs/en/ocr_install#databricks)
14. To upgrade your trial of John Snow Labs, sign in to your John Snow Labs account, at <https://my.johnsnowlabs.com/login>.
15. See  [Additional resources](#additional-resources).

## Additional resources

Explore one or more of the following resources on the John Snow Labs website:

- [John Snow Labs website](https://www.johnsnowlabs.com)
- [Spark NLP](https://www.johnsnowlabs.com/spark-nlp/)
- [Spark OCR](https://www.johnsnowlabs.com/spark-ocr/)
- [John Snow Labs NLP Documentation](https://nlp.johnsnowlabs.com/docs)
- [John Snow Labs NLP on Databricks](https://www.johnsnowlabs.com/databricks/)
- [Additional learning resources](https://nlp.johnsnowlabs.com/learn)
- [Spark NLP documentation](https://nlp.johnsnowlabs.com/docs/en/quickstart)
- [Spark NLP for Healthcare documentation](https://nlp.johnsnowlabs.com/docs/en/license_getting_started)
- [Spark OCR documentation](https://nlp.johnsnowlabs.com/docs/en/ocr)
- [Support](mailto:support@johsnowlabs.com)
