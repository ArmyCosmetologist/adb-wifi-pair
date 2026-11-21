# adb-wifi-pair

Android 11+ wireless debugging needs a pairing code that changes every time the dialog opens. This script keeps the endpoint and port per device and shells out the two commands in the right order.

## Usage

```
adb-wifi-pair new pixel7            # opens the pairing dialog on the phone
adb-wifi-pair connect pixel7        # adb connect to the saved endpoint
adb-wifi-pair list
```

Flow:

1. `new` prints the steps and waits for the pairing code on stdin (6 digits).
2. It calls `adb pair <ip>:<pairport> <code>`, reads back the connect port from `adb mdns services`.
3. The endpoint is saved per alias; `connect` reuses it until the phone reboots.

## Notes

- Needs `adb` on PATH; tested with platform-tools 34 and 35.
- After a reboot the wireless port changes; run `new` again.
- USB debugging must stay enabled for the initial pairing.

## License

MIT
