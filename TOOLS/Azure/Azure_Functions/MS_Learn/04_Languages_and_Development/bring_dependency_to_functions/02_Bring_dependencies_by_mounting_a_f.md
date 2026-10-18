---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/bring_dependency_to_functions/02_Bring_dependencies_by_mounting_a_f"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/bring-dependency-to-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Bring dependencies or third party library to Azure Functions - Bring dependencies by mounting a file share

[← Bring in dependencies from the project directory](<01_Bring_in_dependencies_from_the_pro.md>) · [overview ↑](<_index.md>) · section 2/2 of [Bring dependencies or third party library to Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Learn how to bring files or third party library
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/bring-dependency-to-functions](https://learn.microsoft.com/en-us/azure/azure-functions/bring-dependency-to-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When running your function app on Linux, there's another way to bring in third-party dependencies. Functions lets you mount a file share hosted in Azure Files. Consider this approach when you want to decouple dependencies or artifacts from your application code.

First, you need to create an Azure Storage Account. In the account, you also need to create file share in Azure files. To create these resources, follow this [guide](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/files/storage-how-to-use-files-portal)

After you created the storage account and file share, use the [az webapp config storage-account add](https://learn.microsoft.com/en-us/cli/azure/webapp/config/storage-account#az-webapp-config-storage-account-add) command to attach the file share to your functions app, as shown in the following example.

```azurecli
az webapp config storage-account add \
  --name < Function-App-Name > \
  --resource-group < Resource-Group > \
  --subscription < Subscription-Id > \
  --custom-id < Unique-Custom-Id > \
  --storage-type AzureFiles \
  --account-name < Storage-Account-Name > \
  --share-name < File-Share-Name >  \
  --access-key < Storage-Account-AccessKey > \
  --mount-path </path/to/mount>
```

|       Flag    |  Value     |
| ------------- | ---------------------------------- | 
| custom-id      |  Any unique string |
| storage-type      |  Only AzureFiles is supported currently |
| share-name      |  Pre-existing share |
| mount-path     |   Path at which the share will be accessible inside the container. Value has to be of the format `/dir-name` and it can't start with `/home` |

More commands to modify/delete the file share configuration can be found [here](https://learn.microsoft.com/en-us/cli/azure/webapp/config/storage-account#az-webapp-config-storage-account-update)

### Uploading the dependencies to Azure Files

One option to upload your dependency into Azure Files is through Azure portal. Refer to this [guide](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/files/storage-how-to-use-files-portal#upload-a-file) for instruction to upload dependencies using portal. Other options to upload your dependencies into Azure Files are through [Azure CLI](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/files/storage-how-to-use-files-portal#upload-a-file) and [PowerShell](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/files/storage-how-to-use-files-portal#upload-a-file).

### Accessing the dependencies in your code

After your dependencies are uploaded in the file share, you can access the dependencies from your code. The mounted share is available at the specified *mount-path*, such as ```/path/to/mount```. You can access the target directory by using file system APIs.

The following example shows HTTP trigger code that accesses the `ffmpeg` library, which is stored in a mounted file share.

```python
import logging

import azure.functions as func
import subprocess 

FILE_SHARE_MOUNT_PATH = os.environ['FILE_SHARE_MOUNT_PATH']
FFMPEG = "ffmpeg"

def main(req: func.HttpRequest) -> func.HttpResponse:
    logging.info('Python HTTP trigger function processed a request.')

    command = req.params.get('command')
    # If no command specified, set the command to help
    if not command:
        command = "-h"

    try:
        byte_output  = subprocess.check_output(["/".join(FILE_SHARE_MOUNT_PATH, FFMPEG), command])
        return func.HttpResponse(byte_output.decode('UTF-8').rstrip(),status_code=200)
    except Exception as e:
        return func.HttpResponse("Unexpected exception happened when executing ffmpeg. Error message:" + str(e),status_code=200)
```

When you deploy this code to a function app in Azure, you need to [create an app setting](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>) with a key name of `FILE_SHARE_MOUNT_PATH` and value of the mounted file share path, which for this example is `/azure-files-share`. To do local debugging, you need to populate the `FILE_SHARE_MOUNT_PATH` with the file path where your dependencies are stored in your local machine. Here's an example to set `FILE_SHARE_MOUNT_PATH` using `local.settings.json`:

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "",
    "FUNCTIONS_WORKER_RUNTIME": "python",
    "FILE_SHARE_MOUNT_PATH" : "PATH_TO_LOCAL_FFMPEG_DIR"
  }
}

```

## Next steps

+ [Azure Functions Python developer guide](<../functions_reference_python/_index.md>)
+ [Azure Functions Java developer guide](<../functions_reference_java/_index.md>)
+ [Azure Functions developer reference](<../functions_reference/_index.md>)
