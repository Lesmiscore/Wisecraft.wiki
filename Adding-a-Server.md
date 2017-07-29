# Intent table (Use one of them)
## Extra-based
- Action: `com.nao20010128nao.Wisecraft.ADD_SERVER`
- Category
  - `android.intent.category.LAUNCHER` (`Intent.CATEGORY_LAUNCHER`)
- Extras

| Key                                        | Type     | Description for value | Note |
|:------------------------------------------:|:--------:|:---------------------:|:----:|
| `com.nao20010128nao.Wisecraft.SERVER_IP`   | `String` | IP of the server      |      |
| `com.nao20010128nao.Wisecraft.SERVER_PORT` | `int`    | Port of the server    | Optional if you want to use default one |
| `com.nao20010128nao.Wisecraft.SERVER_MODE` | `int`    | [MODE](https://github.com/nao20010128nao/Wisecraft/wiki/MODE-numbers) | |

## Quick Play from Minecraft Changer
- Categories
  - `android.intent.category.DEFAULT`
  - `android.intent.category.BROWSABLE`
- Actions (Use one of them)
  - `android.intent.action.SEND`
  - `android.intent.action.VIEW`
- No extras
- Data:
  - Scheme: Exactly `mccqp`
  - Host: IP of the server
  - Port: Port of the server
- PC mode as always

## Wisecraft Open Link
- Categories
  - `android.intent.category.DEFAULT`
  - `android.intent.category.BROWSABLE`
- Actions (Use one of them)
  - `android.intent.action.SEND`
  - `android.intent.action.VIEW`
- No extras
- Data:
  - Scheme: Exactly `wisecraft`
  - Host: Exactly `addserver`
  - Segments:
    1. IP of the server
    2. Port of the server
    3. Appropriate values listed below:
       - PE: `pe`,`phone`,`android`,`ios`,`pocket`
       - PC: `pc`,`desktop`,`windows`,`mac`,`linux`,`java`

# Behaviours
- When the Activity received an Intent, parsing starts.
  - When failed: finishes itself. No returns to caller Activity.
  - When succeeded: Prompt the user to add or not. No returns to caller Activity.

# Note
The Activity uses Dialog theme, so there's no underlying dialog.

# History
- Appeared version: `3.2`
- Deleted version: `Existing`