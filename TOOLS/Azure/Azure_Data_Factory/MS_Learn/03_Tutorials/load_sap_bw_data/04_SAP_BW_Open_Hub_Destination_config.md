---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/load_sap_bw_data/04_SAP_BW_Open_Hub_Destination_config"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/load-sap-bw-data"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from SAP Business Warehouse with Azure Data Factory or Synapse Analytics - SAP BW Open Hub Destination configurations

[← Incremental copy from SAP BW Open Hub](<03_Incremental_copy_from_SAP_BW_Open.md>) · [overview ↑](<_index.md>) · section 4/4 of [Copy data from SAP Business Warehouse with Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Copy data from SAP Business Warehouse (BW) with Azure Data Factory or Synapse Analytics
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/load-sap-bw-data](https://learn.microsoft.com/en-us/azure/data-factory/load-sap-bw-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section introduces configuration of the SAP BW side to use the SAP BW Open Hub connector to copy data.

### Configure delta extraction in SAP BW

If you need both historical copy and incremental copy or only incremental copy, configure delta extraction in SAP BW.

1. Create the Open Hub Destination. You can create the OHD in SAP Transaction RSA1, which automatically creates the required transformation and data-transfer process. Use the following settings:

   - **ObjectType**: You can use any object type. Here, we use **InfoCube** as an example.
   - **Destination Type**: Select **Database Table**.
   - **Key of the Table**: Select **Technical Key**.
   - **Extraction**: Select **Keep Data and Insert Records into Table**.

   ![Create SAP BW OHD delta extraction dialog box](<../../_media/create_sap_bw_ohd_delta_c19a6f.png>)

   ![Create SAP BW OHD delta2 extraction dialog box](<../../_media/create_sap_bw_ohd_delta2_f80e75.png>)

   You might increase the number of parallel running SAP work processes for the DTP:

   ![Screenshot shows Settings for Parallel Processing where you can select the number of parallel processes for the D T P.](<../../_media/create_sap_bw_ohd_delta3_d2cb2c.png>)

2. Schedule the DTP in process chains.

   A delta DTP for a cube only works if the necessary rows haven't been compressed. Make sure that BW cube compression isn't running before the DTP to the Open Hub table. The easiest way to do this is to integrate the DTP into your existing process chains. In the following example, the DTP (to the OHD) is inserted into the process chain between the *Adjust* (aggregate rollup) and *Collapse* (cube compression) steps.

   ![Create SAP BW process chain flow chart](<../../_media/create_sap_bw_process_chain_b1c321.png>)

### Configure full extraction in SAP BW

In addition to delta extraction, you might want a full extraction of the same SAP BW InfoProvider. This usually applies if you want to do full copy but not incremental, or you want to [resync delta extraction](#resync-delta-extraction).

You can't have more than one DTP for the same OHD. So, you must create an additional OHD before delta extraction.

![Create SAP BW OHD full](<../../_media/create_sap_bw_ohd_full_fd85d2.png>)

For a full load OHD, choose different options than for delta extraction:

- In OHD: Set the **Extraction** option to **Delete Data and Insert Records**. Otherwise, data will be extracted many times when you repeat the DTP in a BW process chain.

- In the DTP: Set **Extraction Mode** to **Full**. You must change the automatically created DTP from **Delta** to **Full** immediately after the OHD is created, as this image shows:

   ![Create SAP BW OHD dialog box configured for &quot;Full&quot; extraction](<../../_media/create_sap_bw_ohd_full2_6b1db5.png>)

- In the BW Open Hub connector: Turn off **Exclude last request**. Otherwise, nothing will be extracted.

You typically run the full DTP manually. Or, you can create a process chain for the full DTP. It's typically a separate chain that's independent of your existing process chains. In either case, *make sure that the DTP is finished before you start the extraction by using copy*. Otherwise, only partial data will be copied.

### Run delta extraction the first time

The first delta extraction is technically a *full extraction*. By default, the SAP BW Open Hub connector excludes the last request when it copies data. For the first delta extraction, no data is extracted by the copy activity until a subsequent DTP generates delta data in the table with a separate request ID. There are two ways to avoid this scenario:

- Turn off the **Exclude last request** option for the first delta extraction. Make sure that the first delta DTP is finished before you start the delta extraction the first time.
-  Use the procedure for resyncing the delta extraction, as described in the next section.

### Resync delta extraction

The following scenarios change the data in SAP BW cubes but are not considered by the delta DTP:

- SAP BW selective deletion (of rows by using any filter condition)
- SAP BW request deletion (of faulty requests)

An SAP Open Hub Destination isn't a data-mart-controlled data target (in all SAP BW support packages since 2015). So, you can delete data from a cube without changing the data in the OHD. You must then resync the data of the cube with the service:

1. Run a full extraction in the service (by using a full DTP in SAP).
2. Delete all rows in the Open Hub table for the delta DTP.
3. Set the status of the delta DTP to **Fetched**.

After this, all subsequent delta DTPs and delta extractions work as expected.

To set the status of the delta DTP to **Fetched**, you can use the following option to run the delta DTP manually:

*No Data Transfer; Delta Status in Source: Fetched*

## Related content

Learn about SAP BW Open Hub connector support:

> [!div class="nextstepaction"]
>[SAP Business Warehouse Open Hub connector](<../../05_Connectors_and_Data_Movement/connector_sap_business_warehouse_open_hub/_index.md>)
