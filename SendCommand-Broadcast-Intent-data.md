# SendCommand Intent

* Action code: <code>com.openvehicles.OVMS.SendCommand</code>

| Type | Name | Example |
| ---- | ---- | ------- |
| String | sel_vehicleid | MYCAR42 |
| String | sel_server_password | the_secret |
| String | msg_command | 7,STAT? |


# CommandResult Intent

* Action code: <code>com.openvehicles.OVMS.CommandResult</code>

| Type | Name | Example |
| ---- | ---- | ------- |
| String | sel_server | ovms.dexters-web.de |
| String | sel_vehicleid | MYCAR42 |
| String | sel_vehicle_label | Twizy  |
| String | cmd_code | 7 |
| String | cmd_error | 0 |
| String | cmd_data | Charge Stopped CHG: 624 (~716) Wh Full: 33 min. … |
| String[] | cmd_result | [ "7", "0", "Charge Stopped CHG: 624 (~716) Wh Full: 33 min. …" ] |

