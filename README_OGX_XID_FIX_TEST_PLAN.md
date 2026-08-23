# OGX-Mini XID runtime fixes test candidate

This overlay is intended to be applied on top of the existing `ogx-mini-rgb-gp21-picow-pico2w` branch / RGB hardware-pass release source.

It intentionally includes only the XID runtime fix files so it does not roll back the existing GP21 WS2812 RGB enablement.

## Fixes

- Correct Duke/gamepad `GET_CAPABILITIES_OUT` response to use `XboxOG::GP::XID_CAPABILITIES_OUT`, not the Steel Battalion descriptor.
- Preserve consumed gamepad input as pending until `tud_xid::send_report()` accepts the IN transfer.
- Track completed OUT endpoint packets in `xid_xfer_cb()` and make `receive_report()` return true only for newly completed OUT reports.
- Add explicit `<algorithm>` include for `std::min` usage in `tud_xid.cpp`.

## Primary hardware test

Boot to PrometheOS with a Bluetooth controller, confirm input works, launch the dashboard, then confirm input still works in the dashboard and after controller reconnect/re-pair if needed.
