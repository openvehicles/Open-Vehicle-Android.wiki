# Car Update Broadcast Intent

* Intent Action: <code>com.openvehicles.OVMS.Update</code>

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
| String | sel_vehicleid | MYCAR42 |
| String | sel_vehicle_label | Twizy  |
| String | sel_server | ovms.dexters-web.de |

## Car status

| Type | Name | Example |
| ---- | ---- | ------- |
| Double | car_12vline_ref | 13.5 |
| Double | car_12vline_voltage | 13.4 |
| Boolean | car_alarm_sounding | false |
| Integer | car_altitude | 346 |
| Boolean | car_awake | false |
| Double | car_battery_cac | 96.87 |
| Double | car_battery_voltage | 57.7 |
| Boolean | car_bonnet_open | false |
| Integer | car_canwrite | 1 |
| String | car_capabilities | C6,C20-24,C200-210,C1-6,C40-41,C49 |
| Integer | car_charge_current | 0 |
| Integer | car_charge_currentlimit | 15 |
| Integer | car_charge_duration | 1475 |
| Integer | car_chargeestimate | -1 |
| Integer | car_chargefull_minsremaining | 33 |
| Float | car_charge_kwhconsumed | 0.6 |
| Integer | car_chargelimit_minsremaining | 0 |
| Integer | car_chargelimit_minsremaining_range | 0 |
| Integer | car_chargelimit_minsremaining_soc | 0 |
| Integer | car_chargelimit_rangelimit | 35 |
| Integer | car_chargelimit_soclimit | 95 |
| Integer | car_charge_linevoltage | 0 |
| Integer | car_charge_mode | 1 |
| String | car_charge_mode_label | storage |
| Integer | car_charge_plugtype | 0 |
| Boolean | car_chargeport_open | true |
| Double | car_charge_power_kw | 0.0 |
| Integer | car_charge_state | 21 |
| String | car_charge_state_label | stopped |
| Boolean | car_charge_timer | false |
| Boolean | car_charging_12v | false |
| Boolean | car_charging | false |
| Integer | car_direction | 92 |
| String | car_distance_units | K |
| String | car_firmware | 2.9.1/RT3.8.2/V2/RTP8 |
| Boolean | car_frontleftdoor_open | false |
| Boolean | car_frontrightdoor_open | false |
| Integer | car_gps_lock | 1 |
| Integer | car_gps_stale | 61 |
| Integer | car_gsm_bars | 3 |
| Integer | car_gsm_dbm | -93 |
| String | car_gsm_lock | TMO D |
| Boolean | car_handbrake_on | false |
| Boolean | car_headlights_on | false |
| Long | car_lastupdated_seconds | 0 |
| String | car_lastupdated_time | 2016-12-08 23:15:09 |
| Double | car_latitude | 56.765432 |
| Boolean | car_locked | false |
| Double | car_longitude | 7.898765 |
| Integer | car_odometer | 416494 |
| Long | car_parked_seconds | 19348 |
| String | car_parked_time | 2016-12-08 17:52:41 |
| Boolean | car_pilot_present | false |
| Integer | car_range_estimated | 43 |
| Integer | car_range_ideal | 61 |
| Integer | car_range_ideal_max | 64 |
| Integer | car_soc | 95 |
| Integer | car_speed | 0 |
| Boolean | car_started | false |
| Integer | car_temp_ambient | -127 |
| Integer | car_temp_battery | 11 |
| Integer | car_temp_charger | 24 |
| Integer | car_temp_motor | 17 |
| Integer | car_temp_pem | 9 |
| Double | car_tpms_fl_p | 0.0 |
| Double | car_tpms_fl_t | 0.0 |
| Double | car_tpms_fr_p | 0.0 |
| Double | car_tpms_fr_t | 0.0 |
| Double | car_tpms_rl_p | 0.0 |
| Double | car_tpms_rl_t | 0.0 |
| Double | car_tpms_rr_p | 0.0 |
| Double | car_tpms_rr_t | 0.0 |
| Integer | car_tripmeter | 0 |
| Boolean | car_trunk_open | false |
| Boolean | car_valetmode | false |
| String | car_vin | 123456789 |
| Integer | server_carsconnected | 1 |


