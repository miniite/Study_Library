---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/connector_troubleshoot_guide/02_General_copy_activity_errors"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-guide"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot Azure Data Factory and Azure Synapse Analytics connectors - General copy activity errors

[← Connector specific problems](<01_Connector_specific_problems.md>) · [General connector errors →](<03_General_connector_errors.md>) · section 2/3 of [Troubleshoot Azure Data Factory and Azure Synapse Analytics connectors](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to troubleshoot connector issues in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-guide](https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following errors are general to the copy activity and could occur with any connector.

#### <a id="error-code-usererrorodbcoperationfailed"></a> Error code: 2200 - UserErrorOdbcOperationFailed

- **Message**: `The underlying connection was closed: An unexpected error occurred on a send.`

- **Cause**: This typically indicates an authentication failure during data transfer operations. This can occur when the remote party closes the transport stream.

- **Recommendation**:
  - Verify the source connection and test it to ensure it's functioning correctly.
  - Check the authentication method used for the connection.
  - Review firewall configuration settings for Azure Cosmos DB to ensure they allow the necessary traffic.

#### <a id="error-code-jrenotfound"></a> Error code: 20000 - JreNotFound

- **Message**: `Java Runtime Environment cannot be found on the Self-hosted Integration Runtime machine. It is required for parsing or writing to Parquet/ORC files. Make sure Java Runtime Environment has been installed on the Self-hosted Integration Runtime machine.`

- **Cause**: The self-hosted IR can't find Java Runtime. Java Runtime is required for reading particular sources.

- **Recommendation**:  Check your integration runtime environment, see [Use Self-hosted Integration Runtime](<../../05_Connectors_and_Data_Movement/format_parquet/01_Using_Self_hosted_Integration_Runt.md#using-self-hosted-integration-runtime>).

#### <a id="error-code-jniexception"></a> Error code: 20002 - JniException

- **Message**: `An error occurred when invoking Java Native Interface.`

- **Cause**: If the error message contains "Can't create JVM: JNI return code [-6][JNI call failed: Invalid arguments.]," the possible cause is that JVM can't be created because some illegal (global) arguments are set.

- **Recommendation**: Sign in to the machine that hosts *each node* of your self-hosted integration runtime. Check to ensure that the system variable is set correctly, as follows: `_JAVA_OPTIONS "-Xms256m -Xmx16g" with memory bigger than 8G`. Restart all the integration runtime nodes, and then rerun the pipeline.

#### <a id="error-code-wildcardpathsinknotsupported"></a> Error code: 20020 - WildcardPathSinkNotSupported

- **Message**: `Wildcard in path is not supported in sink dataset. Fix the path: '%setting;'.`

- **Cause**: The sink dataset doesn't support wildcard values.

- **Recommendation**:  Check the sink dataset, and rewrite the path without using a wildcard value.

### FIPS issue

- **Symptoms**: Copy activity fails on a FIPS-enabled self-hosted IR machine with the following error message: `This implementation is not part of the Windows Platform FIPS validated cryptographic algorithms.`

- **Cause**: FIPS mode blocks certain cryptographic classes that copy activity depends on. For a full explanation of the cause and background, see [FIPS issue in Troubleshoot connector issues with Data Factory in Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/connector-troubleshoot-overview#fips-issue).

- **Resolution**: Learn [why we’re not recommending "FIPS Mode" anymore](https://techcommunity.microsoft.com/t5/microsoft-security-baselines/why-we-8217-re-not-recommending-8220-fips-mode-8221-anymore/ba-p/701037), and evaluate whether you can disable FIPS on your self-hosted IR machine.

    To bypass FIPS and make the activity runs succeed on a self-hosted integration runtime, take the following steps:

    1. Open the folder where Self-hosted IR is installed. The path is usually *C:\Program Files\Microsoft Integration Runtime \<IR version>\Shared*.

    1. Open the *diawp.exe.config* file and then, at the end of the `<runtime>` section, add `<enforceFIPSPolicy enabled="false"/>`, as shown here:

        ![Screenshot of a section of the diawp.exe.config file showing FIPS disabled.](<../../_media/disable_fips_policy_5818fc.png>)

    1. Save the file, and then restart the Self-hosted IR machine.

    If you use an on-premises data gateway instead of a self-hosted IR, see [FIPS issue](https://learn.microsoft.com/en-us/fabric/data-factory/connector-troubleshoot-overview#fips-issue) for gateway-specific steps.

#### <a id="error-code-getoauth2accesstokenerrorresponse"></a> Error code: 20150 - GetOAuth2AccessTokenErrorResponse

- **Message**: `Failed to get access token from your token endpoint. Error returned from your authorization server: %errorResponse;.`

- **Cause**: Your client ID or client secret is invalid, and the authentication failed in your authorization server.

- **Recommendation**: Correct all OAuth2 client credential flow settings of your authorization server.

#### <a id="error-code-failedtogetoauth2accesstoken"></a> Error code: 20151 - FailedToGetOAuth2AccessToken

- **Message**: `Failed to get access token from your token endpoint. Error message: %errorMessage;.`

- **Cause**: OAuth2 client credential flow settings are invalid.

- **Recommendation**: Correct all OAuth2 client credential flow settings of your authorization server.

#### <a id="error-code-oauth2accesstokentypenotsupported"></a> Error code: 20152 - OAuth2AccessTokenTypeNotSupported

- **Message**: `The token type '%tokenType;' from your authorization server is not supported, supported types: '%tokenTypes;'.`

- **Cause**: Your authorization server isn't supported.

- **Recommendation**: Use an authorization server that can return tokens with supported token types.

#### <a id="error-code-oauth2clientidcolonnotallowed"></a> Error code: 20153 - OAuth2ClientIdColonNotAllowed

- **Message**: `The character colon(:) is not allowed in clientId for OAuth2ClientCredential authentication.`

- **Cause**: Your client ID includes the invalid character colon (`:`).

- **Recommendation**: Use a valid client ID.

#### <a id="error-code-managedidentitycredentialobjectnotsupported"></a> Error code: 20523 - ManagedIdentityCredentialObjectNotSupported

- **Message**: `Managed identity credential is not supported in this version ('%version;') of Self Hosted Integration Runtime.`

- **Recommendation**: Check the supported version and upgrade the integration runtime to a higher version.

#### <a id="error-code-querymissingformatsettingsindataset"></a> Error code: 20551 - QueryMissingFormatSettingsInDataset

- **Message**: `The format settings are missing in dataset %dataSetName;.`

- **Cause**: The dataset type is Binary, which isn't supported.

- **Recommendation**: Use the DelimitedText, JSON, Avro, Orc, or Parquet dataset instead.

- **Cause**: For the file storage, the format settings are missing in the dataset.

- **Recommendation**: Deselect the "Binary copy" in the dataset, and set correct format settings.

#### <a id="error-code-queryunsupportedcommandbehavior"></a> Error code: 20552 - QueryUnsupportedCommandBehavior

- **Message**: `The command behavior "%behavior;" is not supported.`

- **Recommendation**: Don't add the command behavior as a parameter for preview or GetSchema API request URL.

#### <a id="error-code-dataconsistencyfailedtogetsourcefilemetadata"></a> Error code: 20701 - DataConsistencyFailedToGetSourceFileMetadata

- **Message**: `Failed to retrieve source file ('%name;') metadata to validate data consistency.`

- **Cause**: There's a transient issue on the sink data store, or retrieving metadata from the sink data store isn't allowed.

#### <a id="error-code-dataconsistencyfailedtogetsinkfilemetadata"></a> Error code: 20703 - DataConsistencyFailedToGetSinkFileMetadata

- **Message**: `Failed to retrieve sink file ('%name;') metadata to validate data consistency.`

- **Cause**: There's a transient issue on the sink data store, or retrieving metadata from the sink data store isn't allowed.

#### <a id="error-code-dataconsistencyvalidationnotsupportedfornondirectbinarycopy"></a> Error code: 20704 - DataConsistencyValidationNotSupportedForNonDirectBinaryCopy

- **Message**: `Data consistency validation is not supported in current copy activity settings.`

- **Cause**: The data consistency validation is only supported in the direct binary copy scenario.

- **Recommendation**: Remove the 'validateDataConsistency' property in the copy activity payload.

#### <a id="error-code-dataconsistencyvalidationnotsupportedforlowversionselfhostedintegrationruntime"></a> Error code: 20705 - DataConsistencyValidationNotSupportedForLowVersionSelfHostedIntegrationRuntime

- **Message**: `'validateDataConsistency' is not supported in this version ('%version;') of Self Hosted Integration Runtime.`

- **Recommendation**: Check the supported integration runtime version and upgrade it to a higher version, or remove the 'validateDataConsistency' property from copy activities.

#### <a id="error-code-skipmissingfilenotsupportedfornondirectbinarycopy"></a> Error code: 20741 - SkipMissingFileNotSupportedForNonDirectBinaryCopy

- **Message**: `Skip missing file is not supported in current copy activity settings, it's only supported with direct binary copy with folder.`

- **Recommendation**: Remove 'fileMissing' of the skipErrorFile setting in the copy activity payload.

#### <a id="error-code-skipinconsistencydatanotsupportedfornondirectbinarycopy"></a> Error code: 20742 - SkipInconsistencyDataNotSupportedForNonDirectBinaryCopy

- **Message**: `Skip inconsistency is not supported in current copy activity settings, it's only supported with direct binary copy when validateDataConsistency is true.`

- **Recommendation**: Remove 'dataInconsistency' of the skipErrorFile setting in the copy activity payload.

#### <a id="error-code-skipforbiddenfilenotsupportedfornondirectbinarycopy"></a> Error code: 20743 - SkipForbiddenFileNotSupportedForNonDirectBinaryCopy

- **Message**: `Skip forbidden file is not supported in current copy activity settings, it's only supported with direct binary copy with folder.`

- **Recommendation**: Remove 'fileForbidden' of the skipErrorFile setting in the copy activity payload.

#### <a id="error-code-skipforbiddenfilenotsupportedforthisconnector"></a> Error code: 20744 - SkipForbiddenFileNotSupportedForThisConnector

- **Message**: `Skip forbidden file is not supported for this connector: ('%connectorName;').`

- **Recommendation**: Remove 'fileForbidden' of the skipErrorFile setting in the copy activity payload.

#### <a id="error-code-skipinvalidfilenamenotsupportedfornondirectbinarycopy"></a> Error code: 20745 - SkipInvalidFileNameNotSupportedForNonDirectBinaryCopy

- **Message**: `Skip invalid file name is not supported in current copy activity settings, it's only supported with direct binary copy with folder.`

- **Recommendation**: Remove 'invalidFileName' of the skipErrorFile setting in the copy activity payload.

#### <a id="error-code-skipinvalidfilenamenotsupportedforsource"></a> Error code: 20746 - SkipInvalidFileNameNotSupportedForSource

- **Message**: `Skip invalid file name is not supported for '%connectorName;' source.`

- **Recommendation**: Remove 'invalidFileName' of the skipErrorFile setting in the copy activity payload.

#### <a id="error-code-skipinvalidfilenamenotsupportedforsink"></a> Error code: 20747 - SkipInvalidFileNameNotSupportedForSink

- **Message**: `Skip invalid file name is not supported for '%connectorName;' sink.`

- **Recommendation**: Remove 'invalidFileName' of the skipErrorFile setting in the copy activity payload.

#### <a id="error-code-skipallerrorfilenotsupportedfornonbinarycopy"></a> Error code: 20748 - SkipAllErrorFileNotSupportedForNonBinaryCopy

- **Message**: `Skip all error file is not supported in current copy activity settings, it's only supported with binary copy with folder.`

- **Recommendation**: Remove 'allErrorFile' in the skipErrorFile setting in the copy activity payload.

#### <a id="error-code-deletefilesaftercompletionnotsupportedfornondirectbinarycopy"></a> Error code: 20771 - DeleteFilesAfterCompletionNotSupportedForNonDirectBinaryCopy

- **Message**: `'deleteFilesAfterCompletion' is not support in current copy activity settings, it's only supported with direct binary copy.`

- **Recommendation**: Remove the 'deleteFilesAfterCompletion' setting or use direct binary copy.

#### <a id="error-code-deletefilesaftercompletionnotsupportedforthisconnector"></a> Error code: 20772 - DeleteFilesAfterCompletionNotSupportedForThisConnector

- **Message**: `'deleteFilesAfterCompletion' is not supported for this connector: ('%connectorName;').`

- **Recommendation**: Remove the 'deleteFilesAfterCompletion' setting in the copy activity payload.

#### <a id="error-code-failedtodownloadcustomplugins"></a> Error code: 27002 - FailedToDownloadCustomPlugins

- **Message**: `Failed to download custom plugins.`

- **Cause**: Invalid download links or transient connectivity issues.

- **Recommendation**: Retry if the message shows that it's a transient issue. If the problem persists, contact the support team.
