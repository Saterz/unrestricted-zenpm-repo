# mDNS Plugin for KOReader (WIP)

## Overview
This plugin enables mDNS functionality for your Kindle (Through Koreader), allowing users to access their Kindle device on the local network using `kindle.local` instead of kindle device local IP on each network.

## Features
- **mDNS Support**: Access your Kindle device using `kindle.local`.
- **Service Integration**: Use mDNS for:
  - SSH connections
  - HTTP interceptors
  - Other services like Syncthing

## Installation
1. Clone this repository into the KOReader plugins directory.
2. Ensure mDNS is enabled on your local network.
3. Restart KOReader to activate the plugin.

## Usage
Once installed, you can access your Kindle device on your local network using the hostname `kindle.local`.
e.g.
```bash
# use
ssh <user>@kindle.local -P 2222
# instead of
ssh <user>@<kindle-ip-that-depends-on-which-wifi-used> -P 2222
```

## Requirements
- KOReader installed on your Kindle device.
- mDNS support enabled on your local network.

## Contributing
Contributions are welcome! Open issues or submit pull requests to improve this plugin.