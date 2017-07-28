# Intent table (Use one of them)
## Wisecraft Extra-based mode
- Action: `com.nao20010128nao.Wisecraft.ADD_SERVER`
- Category
  - No categories

| Key                                        | Type     | Description for value |
|:------------------------------------------:|:--------:|:---------------------:|
| `com.nao20010128nao.Wisecraft.SERVER_IP`   | `String` | Exactly `test`        |
| `com.nao20010128nao.Wisecraft.SERVER_PORT` | `int`    | Your lucky number     |
| `com.nao20010128nao.Wisecraft.SERVER_MODE` | `int`    | [MODE](https://github.com/nao20010128nao/Wisecraft/wiki/MODE-numbers) |

## Quick Play from Minecraft Changer
- No categories, extras, or action
- Data:
  - Scheme: Exactly `mccqp`
  - Host: IP of the server
  - Port: Port of the server
- PC mode as always

## Wisecraft Open Link
- No categories, extras, or action
- Data:
  - Scheme: Exactly `wisecraft`
  - Segments:
    1. IP of the server
    2. Port of the server
    3. Appropriate values listed below:
       - PE: `pe`,`phone`,`android`,`ios`,`pocket`
       - PC: `pc`,`desktop`,`windows`,`mac`,`linux`,`java`

# History
- Appeared version: `3.1`
- Deleted version: `Existing`