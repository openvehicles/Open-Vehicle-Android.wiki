# Car Update Broadcast Intent

* Intent Action: <code>com.openvehicles.OVMS.Update</code>
* Intent Action: <code>com.openvehicles.OVMS.CommandResult</code>

## Message

| Type | Name | Example |
| ---- | ---- | ------- |
| String | msg_code | L |
| String | msg_data | 56.765432,7.898765,102,406,1,97,0,0 |
| String | msg_notify_class | A |
| String | msg_notify_text | Charging Stopped… |

## Connection

| Type | Name | Example |
| ---- | ---- | ------- |
| String | sel_server | ovms.dexters-web.de |
| String | sel_vehicleid | MYCAR42 |
| String | sel_vehicle_label | Twizy  |

## Car status

| Type | Name | Example |
| ---- | ---- | ------- |
| Integer | car_gsm_bars | 3 |
| String | car_gsm_lock | TMO D |
| Long | car_parked_seconds | 19348 |
| Boolean | car_charging | false |
| String | car_lastupdated_time | 2016-12-08 23:15:09 |
| Integer | car_temp_motor | 17 |
| Boolean | car_frontleftdoor_open | false |
| Integer | car_gps_stale | 61 |
| Integer | car_charge_mode | 1 |
| Long | car_lastupdated_seconds | 0 |
| Integer | car_odometer | 416494 |
| Boolean | car_charging_12v | false |
| Integer | car_altitude | 346 |
| Boolean | car_frontrightdoor_open | false |
| String | car_charge_state_label | stopped |
| Integer | car_charge_state | 21 |
| Boolean | car_charge_timer | false |
| Integer | car_charge_currentlimit | 15 |
| Integer | car_gsm_dbm | -93 |
| Boolean | car_handbrake_on | false |
| Integer | car_charge_duration | 1475 |
| Integer | server_carsconnected | 1 |
| Integer | car_chargelimit_minsremaining_soc | 0 |
| Integer | car_chargelimit_minsremaining | 0 |
| Integer | car_temp_ambient | -127 |
| Integer | car_charge_plugtype | 0 |
| Boolean | car_valetmode | false |
| Double | car_latitude | 56.765432 |
| Double | car_battery_cac | 96.87 |
| Integer | car_direction | 92 |
| Integer | car_temp_pem | 9 |
| Boolean | car_awake | false |
| Integer | car_speed | 0 |
| Integer | car_gps_lock | 1 |
| Integer | car_chargefull_minsremaining | 33 |
| Integer | car_temp_battery | 11 |
| Integer | car_tripmeter | 0 |
| String | car_capabilities | C6,C20-24,C200-210,C1-6,C40-41,C49 |
| Double | car_tpms_fl_p | 0.0 |
| Double | car_tpms_fl_t | 0.0 |
| Double | car_tpms_fr_p | 0.0 |
| Double | car_tpms_fr_t | 0.0 |
| Double | car_tpms_rl_p | 0.0 |
| Double | car_tpms_rl_t | 0.0 |
| Double | car_tpms_rr_p | 0.0 |
| Double | car_tpms_rr_t | 0.0 |
| Boolean | car_trunk_open | false |
| String | car_firmware | 2.9.1/RT3.8.2/V2/RTP8 |
| Integer | car_range_estimated | 43 |
| String | car_parked_time | 2016-12-08 17:52:41 |
| Integer | car_soc | 95 |
| String | car_vin | 123456789 |
| Double | car_longitude | 7.898765 |
| Integer | car_range_ideal_max | 64 |
| Integer | car_chargeestimate | -1 |
| Integer | car_canwrite | 1 |
| Integer | car_temp_charger | 24 |
| Integer | car_charge_linevoltage | 0 |
| Double | car_12vline_ref | 13.5 |
| Boolean | car_alarm_sounding | false |
| Float | car_charge_kwhconsumed | 0.6 |
| Boolean | car_started | false |
| Boolean | car_locked | false |
| String | car_charge_mode_label | storage |
| Integer | car_range_ideal | 61 |
| Integer | car_chargelimit_rangelimit | 35 |
| Integer | car_chargelimit_minsremaining_range | 0 |
| String | car_distance_units | K |
| Boolean | car_bonnet_open | false |
| Integer | car_chargelimit_soclimit | 95 |
| Double | car_12vline_voltage | 13.4 |
| Boolean | car_pilot_present | false |
| Boolean | car_headlights_on | false |
| Integer | car_charge_current | 0 |
| Double | car_charge_power_kw | 0.0 |
| Double | car_battery_voltage | 57.7 |
| Boolean | car_chargeport_open | true |


