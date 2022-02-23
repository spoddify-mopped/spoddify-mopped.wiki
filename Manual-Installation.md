This guide provides step-by-step instructions for a manual installation on Debian, Ubuntu or Raspberry Pi OS as a service.

* [Prerequisites](#prerequisites)
* [Install Spoddify Mopped](#install-spoddify-popped)
  * [Step 1: Install Node.js](#step-1-install-nodejs)
  * [Step 2: Install Spotifyd fork](#step-2-install-spotifyd-fork)
  * [Step 3: Install Spoddify Mopped](#step-2-install-spoddify-mopped)
  * [Step 4: SystemD Service](#step-3-systemd-service)
  * [Step 5: Configuration](#step-4-configuration)
* [How To Uninstall Spoddify Mopped](#how-to-uninstall-spoddify-mopped)

# Prerequisites

Before you start, make sure you have the following ready:

* A Debian, Ubuntu or Raspberry Pi OS installation.
  * This guide is intended for a fresh installation of your OS. Make sure that you not already have Spoddify Mopped or Node.js installed.
* Access to a terminal. Either via desktop or remotely via SSH.

# Install Spoddify Mopped

## Step 1: Install Node.js

Install the LTS version of Node.js:

```bash
curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -
sudo apt-get install -y nodejs
```

To test the installation:

```bash
node -v
```

## Step 2: Install Spotifyd fork

Spoddify mopped requires a fork of Spotifyd to run. 
Currently, the easiest way to get it, is building it by yourself.

For this you need the rust compiler as well as cargo.
The installation is described [here](https://www.rust-lang.org/tools/install).

Clone the git repo to a temporary directory:

```bash
git clone https://github.com/spoddify-mopped/spotifyd
```

Build Spotifyd:

```bash
cargo build --release
```

You might want to use some feature flags for specific audio backends, described [here](https://github.com/spoddify-mopped/spotifyd/blob/master/docs/src/installation/Feature-flags.md).

Install Spotifyd:

```bash
cargo install --path . --locked
```

## Step 3: Install Spoddify Mopped

You can install it using:

```bash
npm install -g spoddify-mopped
```

## Step 4: SystemD Service

Create the user service file using any text editor:

```bash
vim /etc/systemd/user/spoddify-mopped.service
```

and insert the following content:

```bash
[Unit]
Description=A spotify player for office use, with a voting system to select music and automatic song sorting.
Documentation=https://github.com/spoddify-mopped/spoddify-mopped/wiki
Wants=sound.target
After=sound.target
Wants=network-online.target
After=network-online.target

[Service]
ExecStart=spoddify-mopped --config-path ~/.config/spoddify-mopped/config.json
Restart=always
RestartSec=12

[Install]
WantedBy=default.target
```

If you want to enable autostart for this service:

```bash
systemctl --user enable spoddify-mopped
```

## Step 5: Configuration

Create the following directory for the `config.json`.

```bash
mkdir -p ~/.config/spoddify-mopped
```

Create the `config.json` using any text editor:

```bash
vim ~/.config/spoddify-mopped/config.json
```

and put the following content into it:

```json
{
  "app": {
    "name": "SpoddifyMopped"
  },
  "server": {
    "port": 8080,
    "dataPath": "./"
  },
  "spotify": {
    "clientId": "<YOUR_SPOTIFY_CLIENT_ID>",
    "clientSecret": "<YOUR_SPOTIFY_CLIENT_SECRET>",
    "redirectBaseUri": "http://localhost:8080"
  },
  "spotifyd": {
    "backend": "alsa",
    "enabled": true,
    "path": "spotifyd"
  }
}
```

Follow [this guide](https://github.com/spoddify-mopped/spoddify-mopped/wiki/Create-a-Spotify-Developer-App) to create a Spotify developer app and replace `<YOUR_SPOTIFY_CLIENT_ID>` and `<YOUR_SPOTIFY_CLIENT_SECRET>`.
It may also be necessary to adapt the `redirectBaseUri`. This might be the local ip of your host.

More information about _Config via File_ can be found [here](https://github.com/spoddify-mopped/spoddify-mopped/wiki/Config-File).

Now you can start the service:

```bash
systemctl --user start spoddify-mopped
```

# How To Uninstall Spoddify Mopped

Stop spoddify-mopped:

```bash
systemctl --user stop spoddify-mopped
```

To remove the service, run:

```bash
sudo rm /etc/systemd/user/spoddify-mopped.service
systemctl --user daemon-reload
```

To remove Spoddify Mopped, run

```bash
npm uninstall -g spoddify-mopped
```