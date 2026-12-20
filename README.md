<p align="center"><img src="threadflow/logo.png" width="96" alt="ThreadFlow"></p>

# ThreadFlow for Home Assistant

This repository adds [ThreadFlow](https://github.com/Schnuecks/threadflow) to Home Assistant as an
app (formerly called add-on). ThreadFlow shows your Thread network as a live 3D graph, tells you
in plain language what is wrong with it, and manages your Matter devices.

As an app, ThreadFlow opens in the Home Assistant sidebar, finds the Matter Server and OpenThread
Border Router apps by itself, and takes device names and rooms from Home Assistant without a
token.

Apps need Home Assistant OS or a Supervised installation. With Home Assistant Container or Core,
run the [Docker image](https://github.com/Schnuecks/threadflow#quick-start) instead.

## Installation

[![Add repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSchnuecks%2Fha-threadflow)

Or by hand:

1. In Home Assistant, go to **Settings → Apps → App store**.
2. Open the menu (⋮) in the top right, choose **Repositories** and add
   `https://github.com/Schnuecks/ha-threadflow`.
3. Install **ThreadFlow**, start it, turn on **Show in sidebar**, and open it from the sidebar.

The configuration options are described in [DOCS.md](threadflow/DOCS.md).

## How it's built

ThreadFlow is developed with the help of an AI coding assistant. I define the features and
behaviour, review the changes and test them on my own Thread network and in a test installation
of Home Assistant. Nothing is released without passing the automated checks: type checks, the
test suite, the app linter and a container security scan.

## Support

Problems and ideas go to the [ThreadFlow issues](https://github.com/Schnuecks/threadflow/issues).

If ThreadFlow helps you, you can buy me a coffee on Ko-fi.

<a href="https://ko-fi.com/schnuecks"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support me on Ko-fi"></a>

## License

[AGPL-3.0](LICENSE)
