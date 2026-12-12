# ShadeX | Minimal event logging

Run `python -m unittest -v` in this folder with Python 3.10 or newer. No third-party dependencies are required.

The example builds a new record containing only an approved event name and outcome. It never copies the original payload. Unknown values are replaced with fixed labels. This narrow example does not handle log storage, access controls or retention.
