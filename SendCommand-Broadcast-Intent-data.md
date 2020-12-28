# SendCommand Intent

* Action code: <code>com.openvehicles.OVMS.SendCommand</code>
* Note: the call changes the active vehicle as necessary. If you want to execute a command without changing the vehicle, save the previous vehicle (see update broadcast) and issue a second command to switch back.

| Type | Name | Example |
| ---- | ---- | ------- |
| String | sel_vehicleid | MYCAR42 |
| String | sel_server_password | the_secret |
| String | msg_command | 7,STAT? |

On `msg_command`: the SendCommand API was built around the V2 message protocol, so you need to send commands as MP commands. See https://docs.openvehicles.com/en/latest/protocol_v2/commands.html for a list. MP command code 7 passes standard text (former SMS) commands to the shell, that's what the above example shows (for V2 command `STAT?`).

To send a **V3 shell command**, simply prefix it with `7,`. Example: `7,charge stop`. By supplying the vehicle credentials (id & password) you're automatically in "enabled" mode, so all commands can be used.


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

