---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_quickbooks/04_Dataset_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-quickbooks"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from QuickBooks Online by using Azure Data Factory or Azure Synapse Analytics - Dataset properties

[← Linked service properties](<03_Linked_service_properties.md>) · [Copy activity properties →](<05_Copy_activity_properties.md>) · section 4/6 of [Copy data from QuickBooks Online by using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to copy data from QuickBooks Online to supported sink data stores by using a copy activity in an Azure Data Factory or Azure Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-quickbooks](https://learn.microsoft.com/en-us/azure/data-factory/connector-quickbooks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For a full list of available sections and properties for defining datasets, see [Datasets in Azure Data Factory and Azure Synapse Analytics](<../../04_Core_Concepts/concepts_datasets_linked_services/_index.md>).

To copy data from QuickBooks Online, set the `type` property of the dataset to `QuickBooksObject`. The QuickBooks dataset supports the following properties:

| Property | Description | Required |
|:--- |:--- |:--- |
| `type` | The type of the dataset. It must be set to `QuickBooksObject`. | Yes |
| `tableName` | Name of the table.| No (if `query` in the activity source is specified) |

Here's an example:

```json
{
    "name": "QuickBooksDataset",
    "properties": {
        "type": "QuickBooksObject",
        "typeProperties": {},
        "schema": [],
        "linkedServiceName": {
            "referenceName": "<QuickBooks linked service name>",
            "type": "LinkedServiceReference"
        }
    }
}
```

The connector version 2.0 supports the following QuickBooks tables:

- Account
- Attachable
- Attachable_AttachableRef
- Attachable_AttachableRef_CustomField
- Bill
- BillPayment_Line
- BillPayment_Line_LinkedTxn
- Bill_Account_Based_Expense_Line
- Bill_Item_Based_Expense_Line
- Bill_LinkedTxn
- Bill_Payment
- Bill_TxnTaxDetail_TaxLine
- Budget
- Budget_Detail
- Class
- CompanyCurrency_CustomField
- CompanyInfo_NameValue
- Company_Currency
- Company_Info
- CreditCardPayment
- CreditMemo_CustomField
- CreditMemo_Description_Line
- CreditMemo_Discount_Line
- CreditMemo_Group_Individual_Item_Line
- CreditMemo_Group_Item_Line
- CreditMemo_Sales_Item_Line
- CreditMemo_Subtotal_Line
- CreditMemo_TxnTaxDetail_TaxLine
- Credit_Memo
- Customer
- CustomerType
- Department
- Deposit
- Deposit_CustomField
- Deposit_Line
- Deposit_Line_CustomField
- Deposit_Linked_Transaction_Detail
- Deposit_Linked_Transaction_Line
- Deposit_TxnTaxDetail_TaxLine
- Employee
- Estimate
- Estimate_CustomField
- Estimate_Description_Line
- Estimate_Discount_Line
- Estimate_Group_Individual_Item_Line
- Estimate_Group_Item_Line
- Estimate_LinkedTxn
- Estimate_Sales_Item_Line
- Estimate_Subtotal_Line
- Estimate_TxnTaxDetail_TaxLine
- Invoice
- Invoice_CustomField
- Invoice_Description_Line
- Invoice_Discount_Line
- Invoice_Group_Individual_Item_Line
- Invoice_Group_Item_Line
- Invoice_LinkedTxn
- Invoice_Sales_Item_Line
- Invoice_Subtotal_Line
- Invoice_TxnTaxDetail_TaxLine
- Item
- JournalCode_CustomField
- JournalEntry_Description_Line
- JournalEntry_Line
- JournalEntry_TxnTaxDetail_TaxLine
- Journal_Code
- Journal_Entry
- Payment
- Payment_Line
- Payment_Line_LinkedTxn
- Payment_Method
- Preferences
- Preferences_SalesFormsPrefs_CustomField
- Preferences_OtherPrefs_NameValue
- Preferences_VendorAndPurchasesPrefs_POCustomField
- Purchase
- Purchase_Account_Based_Expense_Line
- Purchase_Item_Based_Expense_Line
- Purchase_TxnTaxDetail_TaxLine
- Purchase_Order
- PurchaseOrder_CustomField
- PurchaseOrder_Account_Based_Expense_Line
- PurchaseOrder_Item_Based_Expense_Line
- PurchaseOrder_LinkedTxn
- PurchaseOrder_TxnTaxDetail_TaxLine
- RecurringTransaction
- RecurringTransactionLines
- RefundReceipt_CustomField
- RefundReceipt_Description_Line
- RefundReceipt_Discount_Line
- RefundReceipt_Group_Individual_Item_Line
- RefundReceipt_Group_Item_Line
- RefundReceipt_Sales_Item_Line
- RefundReceipt_Subtotal_Line
- RefundReceipt_TxnTaxDetail_TaxLine
- Refund_Receipt
- ReimburseCharge
- ReimburseCharge_Line
- SalesReceipt_CustomField
- SalesReceipt_Description_Line
- SalesReceipt_Discount_Line
- SalesReceipt_Group_Individual_Item_Line
- SalesReceipt_Group_Item_Line
- SalesReceipt_Sales_Item_Line
- SalesReceipt_Subtotal_Line
- SalesReceipt_TxnTaxDetail_TaxLine
- Sales_Receipt
- TaxClassification
- TaxCode_PurchaseTaxRateList_TaxRateDetail
- TaxCode_SalesTaxRateList_TaxRateDetail
- Tax_Agency
- Tax_Code
- Tax_Rate
- Term
- Time_Activity
- Transfer
- Vendor
- VendorCredit_Account_Based_Expense_Line
- VendorCredit_Item_Based_Expense_Line
- Vendor_Credit
