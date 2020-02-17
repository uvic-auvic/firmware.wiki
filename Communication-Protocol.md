# Communication Protocol
Each board has data messages it transmits that contain data consumed mainly by the linux computer(Jetson). The Jetson sends a request to the board to poll one of these data messages. The boards also have commands that do actions.

## Jetson Messages
| Message | Description | Receivers |
|:--------|:------------|:----------|


## Power Board Messages

| Message | Description |Type | Receivers |
|:--------|:------------|:-----|:----------|
|PB_REQUEST| Sent to the Power Board to request one of its data messages|Data Request| N/A | 
|RID      |String containing a short name for the board. Always set to "PWR_BRD"|Data | Jetson |
|EXT_PRESSURE|Measurement from the external pressure sensor|Data |Jetson |
|POWER_ENABLE| Controls power to the subsystems supplied by the Power board| Command | N/A |

