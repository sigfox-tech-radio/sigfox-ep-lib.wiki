## With regulatory flag

Below is the library state machine when the `REGULATORY` flag is enabled. In this mode, the **TX control** block is used to control the uplink transmission regarding regulatory constraints (LBT, FH timer, etc...).

<p align="center">
<img src="images/sigfox_ep_lib_state_machine_with_regulatory.drawio.png" width="100%"/>
</p>

> [!NOTE]  
> Sigfox Message Counter(MC) is incremented after the effective transmission of the Application & Control message. in case of non deterministic methods like LBT for instance, Message counter will not be incremented if the channel is busy and LBT prevent form transmit any frame of the applicative message.
> This way of doing is different from the way that has been implemented in the old legacy Sigfox library (before v3.0). On this old legacy library the counter was incremented before sending the message.


## Without regulatory flag

Below is the library state machine when the `REGULATORY` flag is disabled. In this mode, the **TX control** block is not used, uplink transmissions are always performed without any check. This mode is very useful to save code memory when the application behaviour is compliant with the local regulation by design.

<p align="center">
<img src="images/sigfox_ep_lib_state_machine_without_regulatory.drawio.png" width="100%"/>
</p>

> [!NOTE]  
> Sigfox Message Counter(MC) is incremented after the effective transmission of the Application & Control message.
> This way of doing is different from the way that has been implemented in the old legacy Sigfox library (before v3.0). On this old legacy library the counter was incremented before sending the message.