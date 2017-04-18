## General

| Setting | Description |
|---|---|
| **Shortcut** | This is the global hotkey that you can press at any time to upload whatever is in your clipboard. |
| **Filenames** | **Original Filename:** Filenames will not be changed when uploading a file from the clipboard.<br>**Random Hash:** Files will be renamed with a random hash before being uploaded from the clipboard.<br>**Original Filename + Random Hash:** Just what it sounds like. |
| **Launch at login** | **Checked:** Runs Eidetica when the computer boots up. |
| **Automatically check for updates** | **Checked:** Eidetica will automatically check for updates when first starting, and every hour thereafter. |
| **Delete after upload** | **Checked:** Screenshots will be deleted after upload to avoid cluttering your screenshot folder. |

## Uploads

| Setting | Required/Optional | Description |
|---|---|---|
| **Host** | required | This is the hostname for the server that your images will be uploaded to. *Must support SSH and SCP.* |
| **Port** | optional | Defaults to `22`. Only set this if you SSH into a non-standard port. |
| **Username** | required | The username you use to SSH into your server. |
| **Password** | optional | The password you use to SSH into your server. *This is not necessary if you are using private keys.* |
| **Path** | required | The directory on the server where you want your uploads to be stored. *The user must have write access to this directory.* |
| **URL** | required | This is the URL that will be used when sticking links into your clipboard. For example, if I set my `URL` to `https://trezy.sh/screenshots/`, screenshot links in my clipboard may look like `https://trezy.sh/screenshots/1NvLGL.png`. |