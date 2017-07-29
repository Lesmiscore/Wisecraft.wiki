# Intent table
## Extra-based
- Action: `com.nao20010128nao.Wisecraft.ADD_MULTIPLE_SERVERS`
- Category
  - `android.intent.category.LAUNCHER` (`Intent.CATEGORY_LAUNCHER`)
- Extras

| Key                                        | Type       | Description for value  |
|:------------------------------------------:|:----------:|:----------------------:|
| `com.nao20010128nao.Wisecraft.SERVERS`     | `Bundle[]` | List of servers to add |

### Content of `com.nao20010128nao.Wisecraft.SERVERS`

| Key                                        | Type     | Description for value | Note |
|:------------------------------------------:|:--------:|:---------------------:|:----:|
| `com.nao20010128nao.Wisecraft.SERVER_IP`   | `String` | IP of the server      |      |
| `com.nao20010128nao.Wisecraft.SERVER_PORT` | `int`    | Port of the server    | Optional if you want to use default one |
| `com.nao20010128nao.Wisecraft.SERVER_MODE` | `int`    | [MODE](https://github.com/nao20010128nao/Wisecraft/wiki/MODE-numbers) | |

# Behaviours
- No returns to caller Activity.
- When the Activity received an Intent, parsing starts.
  - When failed: finishes itself. No returns to caller Activity.
  - When succeeded: Prompt the user to add or not.
- Servers existing in the Wisecraft Server List will be truncated.
- If there's no server to list up, Activity will not be displayed.
- Users can manage servers to add or not.

# Note
The Activity uses Dialog theme, so there's no underlying dialog.

# History
- Appeared version: `Not implemented` (Schedule: `5.0 Pre 1`)
- Deleted version: `Not implemented`
