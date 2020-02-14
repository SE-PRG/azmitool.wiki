# Welcome to the azmitool wiki!

Azure Manage Identity tool, shortly `azmi` simplifies authentication inside Azure VMs. It is using User assigned Managed Identity inside VM to authenticate against Azure services like Storage Account, Key Vault etc.

## Usage

`azmi subcommand [arguments]` 

## List of subcommands
- `gettoken [--endpoint <string>]` - Obtain Azure authorization token.
- `getblob --blob <string> --file <string>` - Download storage account blob to local file.
- `setblob --file <string> --container <string>` - Write local file to storage account blob.
- `listblobs --container <string> [--prefix <string>]` - List all blobs in container.

### List of planned commands
- `getsecret`
- `setsecret`