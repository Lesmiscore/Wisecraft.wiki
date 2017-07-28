# Intent table
## Extra-based
- Action: `com.nao20010128nao.Wisecraft.SERVER_INFO`
- Category
  - No categories
- Extras

| Key                                        | Type     | Description for value | Note |
|:------------------------------------------:|:--------:|:---------------------:|:----:|
| `com.nao20010128nao.Wisecraft.SERVER_IP`   | `String` | IP of the server      |      |
| `com.nao20010128nao.Wisecraft.SERVER_PORT` | `int`    | Port of the server    | Optional if you want to use default one |
| `com.nao20010128nao.Wisecraft.SERVER_MODE` | `int`    | [MODE](https://github.com/nao20010128nao/Wisecraft/wiki/MODE-numbers) | |
| `com.nao20010128nao.Wisecraft.SERVER_INFO_HIDE_DETAILS` | `boolean` | Hides Details Tab | Optional if you want to show the Tab |
| `com.nao20010128nao.Wisecraft.SERVER_INFO_HIDE_PLAYERS` | `boolean` | Hides Players Tab | Optional if you want to show the Tab |
| `com.nao20010128nao.Wisecraft.SERVER_INFO_HIDE_PLUGINS` | `boolean` | Hides Plugins Tab | Optional if you want to show the Tab |
| `com.nao20010128nao.Wisecraft.SERVER_INFO_DISABLE_UPDATE` | `boolean` | Disables Update Button | Optional if you want to allow updating |
| `com.nao20010128nao.Wisecraft.SERVER_INFO_DISABLE_EXPORT` | `boolean` | Disables Export Button | Optional if you want to allow exporting |

# Behaviours
- When the Activity received an Intent, parsing starts.
  - When failed: finishes itself. No returns to caller Activity.
  - When succeeded: Shows details of the Server. No returns to caller Activity.

# History
- Appeared version: `3.2`
- Deleted version: `Existing`