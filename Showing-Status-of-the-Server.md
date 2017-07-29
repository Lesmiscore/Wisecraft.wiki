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
## Wisecraft Open Link
- Categories
  - `android.intent.category.DEFAULT`
  - `android.intent.category.BROWSABLE`
- Actions (Use one of them)
  - `android.intent.action.SEND`
  - `android.intent.action.VIEW`
- No Extras
- Data:
  - Scheme: Exactly `wisecraft`
  - Host: Exactly `serverinfo` or `info`
  - Segments:
    1. IP of the server
    2. Port of the server
    3. Appropriate values listed below:
       - PE: `pe`,`phone`,`android`,`ios`,`pocket`
       - PC: `pc`,`desktop`,`windows`,`mac`,`linux`,`java`

# Behaviours
- When the Activity received an Intent, parsing starts.
  - When failed: finishes itself. No returns to caller Activity.
  - When succeeded: Shows details of the Server. No returns to caller Activity.

# History
- Appeared version: `3.2`
- Deleted version: `Existing`