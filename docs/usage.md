## Ports

| Port | Source |
|---|---|
| pair | pairing dialog on the phone |
| connect | `adb mdns services` after pairing |

## Failure modes

`failed to authenticate` — wrong code or the dialog closed; reopen it and rerun `new`. `connection refused` — phone changed network; rejoin the same Wi-Fi and rerun `new`.
