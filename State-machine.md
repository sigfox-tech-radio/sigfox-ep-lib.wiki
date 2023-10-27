## With regulatory flag

Below is the library state machine when the `REGULATORY` flag is enabled. In this mode, the **TX control** block is used to control the uplink transmission regarding regulatory constraints (LBT, FH timer, etc...).

<p align="center">
<img src="images/sigfox_ep_lib_state_machine_with_regulatory.drawio.png" width="100%"/>
</p>

## Without regulatory flag

Below is the library state machine when the `REGULATORY` flag is disabled. In this mode, the **TX control** block is not used, uplink transmissions are always performed without any check. This mode is very useful to save code memory when the application behaviour is compliant with the local regulation by design.

<p align="center">
<img src="images/sigfox_ep_lib_state_machine_without_regulatory.drawio.png" width="100%"/>
</p>