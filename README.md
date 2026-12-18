# Obtaining-Nothing-Watch-Auth-Key
A method to optain the auth key for Gadgetbridge for Nothing CMF Watches without using the Nothing X app.

Please Note this is a summary of how i got my AuthKey using **chatgpt**. this is a summary so you can also reproduce if necessary.

## Requirements

- A computer (I used Ubuntu and this is how this guide excpects it.)
- CMF Watch (I used the CMF Watch 3 Pro)
- Watch Mac adress (Can be found on Set up screen below QR code)
- Bluetooth enabled
- Python 3.12
- `uv`
- https://github.com/ArunaK-netizen/cmf_watch_client.git

## 1. Clone the repository

```bash
cd ~/Downloads
git clone https://github.com/ArunaK-netizen/cmf_watch_client.git
cd cmf_watch_client
```

## 2. Install dependencies

```bash
uv sync
uv pip install --python .venv/bin/python bleak cryptography pydantic
```

Note: If `uv sync` fails while building the project, the direct dependency installation above can still prepare the virtual environment.

## 3. Fix a missing enum in the repository

The CLI imports `GroundTruthMethod`, which is missing from `experiment/models.py`. Add this enum immediately before `ActivityType`:

```python
class GroundTruthMethod(str, Enum):
    TRACK = "track"
    STRAVA = "strava"
    SURVEY_WHEEL = "survey_wheel"
```

## 4. Refresh Ubuntu's Bluetooth device cache

This was the important fix.

The first pairing attempt failed because Ubuntu did not expose the expected GATT characteristics, even though Gadgetbridge could see them.

Replace the MAC address below with your watch's Bluetooth address:

```bash
bluetoothctl disconnect WATCH_MAC
bluetoothctl remove WATCH_MAC
sudo systemctl restart bluetooth
sleep 3
```

Wake the watch and let Ubuntu rediscover it.

## 5. Pair the watch

```bash
cd ~/Downloads/cmf_watch_client

PYTHONPATH="$PWD" .venv/bin/python \
  -c 'from cmf_watch_client.cli.main import main; main()' \
  pair --mac "WATCH_MAC"
```

The client connects to the watch, performs the pairing exchange and derives the authentication key.

## 6. Retrieve the authentication key

After successful pairing:

```bash
.venv/bin/python -c \
'import json; print(json.load(open("cmf_config.json"))["authkey"])'
```

The result should be a 32-character hexadecimal key (16 bytes).

## 7. Enter the key in Gadgetbridge

Open the CMF Watch device settings in Gadgetbridge and enter the generated authentication key in the appropriate authentication key field.

Keep the key private. Do not publish it in GitHub issues, screenshots or public configuration files.

## Troubleshooting

If pairing reports that characteristic `FFF1` cannot be found:

1. Disconnect the watch.
2. Remove its Bluetooth device entry using `bluetoothctl remove WATCH_MAC`.
3. Restart Bluetooth with `sudo systemctl restart bluetooth`.
4. Scan again and retry pairing.

The CMF Watch 3 Pro exposes these relevant GATT characteristics:

| Purpose | UUID |
|---|---|
| Command notifications | `0000fff1-0000-1000-8000-00805f9b34fb` |
| Command writes | `0000fff2-0000-1000-8000-00805f9b34fb` |
| Shell writes | `77d4ff01-2fe2-2334-0d35-9ccd078f529c` |
| Shell notifications | `77d4ff02-2fe2-2334-0d35-9ccd078f529c` |

**Result:** Successfully retrieved the CMF Watch 3 Pro authentication key on Ubuntu and used it for Gadgetbridge setup.


## Credits

Big thank you to [Arunak-netizen](https://arunak-netizen.github.io/portfolio/) for making this possible.
