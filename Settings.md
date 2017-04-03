| Setting | Required/Optional | Description |
|---|---|---|
| **Host** | required | This is the hostname for the server that your images will be uploaded to. *Must support SSH and SCP.* |
| **Port** | optional | Defaults to `22`. Only set this if you SSH into a non-standard port. |
| **Username** | required | The username you use to SSH into your server. |
| **Password** | optional | The password you use to SSH into your server. *This is not necessary if you are using private keys.* |
| **Path** | required | The directory on the server where you want your uploads to be stored. *The user must have write access to this directory.* |
| **URL** | required | This is the URL that will be used when sticking links into your clipboard. For example, if I set my `URL` to `https://trezy.sh/screenshots/`, screenshot links in my clipboard may look like `https://trezy.sh/screenshots/1NvLGL.png`. |
| **Hash filenames before upload?** | | **Checked:** Hash filename before a file is uploaded from the clipboard. If *unchecked*, single files in the clipboard will be uploaded with their original filenames.<br>**Unchecked:** Filenames will not be changed when uploading a file from the clipboard. |
| **Delete screenshots after upload?** | | **Checked:** Screenshot will be deleted after upload to avoid cluttering your screenshot folder. |
| **Launch at Login?** | | **Checked:** Runs Eidetica when the computer boots up. |