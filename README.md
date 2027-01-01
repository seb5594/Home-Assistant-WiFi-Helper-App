<!-- header:begin (generated from project metadata) -->
<h1 align="center">
  <img src="https://raw.githubusercontent.com/seb5594/Home-Assistant-WiFi-Helper-App/dev/wifi_helper/logo.png" alt="WiFi App Helper" width="360" height="129">
</h1>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fseb5594%2FHome-Assistant-WiFi-Helper-App"><img src="https://img.shields.io/static/v1?label=Home%20Assistant&amp;message=Add%20app%20repository&amp;color=18BCF2&amp;logo=homeassistant&amp;logoColor=white&amp;style=for-the-badge" alt="Home Assistant" height="28"></a><br>
  <a href="https://github.com/seb5594/Home-Assistant-WiFi-Helper-App/releases/tag/2027.1.1"><img src="https://img.shields.io/static/v1?label=app%20version&amp;message=2027.1.1&amp;color=1877A5&amp;style=for-the-badge" alt="app version" height="28"></a>
  <img src="https://img.shields.io/static/v1?label=image%20pulls&amp;message=30&amp;color=1877A5&amp;style=for-the-badge" alt="image pulls" height="28"><br>
  <img src="https://img.shields.io/static/v1?label=stage&amp;message=stable&amp;color=2F855A&amp;style=flat" alt="stage" height="20">
  <img src="https://img.shields.io/static/v1?label=arch%20%26%20size&amp;message=amd64%2075.8%20%C2%B7%20aarch64%2074.7%20%C2%B7%20armv7%2073.6%20%C2%B7%20armhf%2076.2%20%C2%B7%20i386%2077.1%20MiB&amp;color=157F71&amp;style=flat" alt="arch &amp; size" height="20">
  <a href="https://github.com/seb5594/home-assistant-base-multi-arch"><img src="https://img.shields.io/static/v1?label=base%20image&amp;message=3.14-alpine3.25-2026.12.0&amp;color=1877A5&amp;style=flat" alt="base image" height="20"></a>
  <img src="https://img.shields.io/static/v1?label=mounts%20%28read-write%29&amp;message=share&amp;color=B45309&amp;style=flat" alt="mounts (read-write)" height="20">
  <img src="https://img.shields.io/static/v1?label=privileged&amp;message=NET_ADMIN&amp;color=B45309&amp;style=flat" alt="privileged" height="20"><br>
  <a href="https://github.com/seb5594/Home-Assistant-Apps/forks"><img src="https://img.shields.io/github/forks/seb5594/Home-Assistant-WiFi-Helper-App?label=forks&amp;style=flat" alt="forks" height="20"></a>
  <a href="https://github.com/seb5594/Home-Assistant-WiFi-Helper-App/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/seb5594/Home-Assistant-WiFi-Helper-App/ci.yml?branch=dev&amp;label=checks&amp;style=flat" alt="checks" height="20"></a>
  <img src="https://img.shields.io/static/v1?label=runtime%20tests&amp;message=2%20passed&amp;color=2F855A&amp;style=flat" alt="runtime tests" height="20">
  <a href="https://github.com/seb5594/Home-Assistant-Apps/issues"><img src="https://img.shields.io/github/issues/seb5594/Home-Assistant-WiFi-Helper-App?label=issues&amp;style=flat" alt="issues" height="20"></a><br>
  <a href="https://paypal.me/seb5594"><img src="https://img.shields.io/static/v1?label=Support&amp;message=PayPal&amp;color=0070BA&amp;logo=paypal&amp;logoColor=white&amp;style=for-the-badge" alt="PayPal" height="24"></a>
  <a href="https://buymeacoffee.com/seb5594"><img src="https://raw.githubusercontent.com/seb5594/Home-Assistant-Apps/473dc258f963096745aac327df54950eb9b59066/.github/assets/support-beer.svg" alt="Buy me a beer" height="24"></a><br>
  <a href="https://github.com/seb5594/Home-Assistant-Apps#license"><img src="https://img.shields.io/github/license/seb5594/Home-Assistant-WiFi-Helper-App?label=license&amp;style=flat" alt="license" height="20"></a>
</p>
<!-- header:end -->

**🇬🇧 English** · [🇩🇪 Deutsch](README.de.md)

WiFi App Helper lends one unused, AP-capable Wi-Fi radio to an isolated Home Assistant app, then restores its original host settings. It is independent of Tuya and suitable for other trusted tools that need a dedicated Wi-Fi adapter. Client apps find it by host name over a small HTTP API (`4c7fee11-wifi-helper` for the official repository) and receive the radio through a Unix socket and a Linux network namespace descriptor; no Docker API is involved.

Install from the [Home Assistant Apps catalog](https://github.com/seb5594/Home-Assistant-Apps). The host must run Home Assistant OS or another supported Supervisor installation with a working Wi-Fi driver and NetworkManager. Ethernet is recommended for Home Assistant's management connection. If no wireless interface exists at startup, the helper exits immediately with diagnostics.

## For users

1. Install **WiFi App Helper** and your compatible client app.
2. Start the helper, then open the client app and choose an eligible unused adapter. The client's *WiFi App Helper host* option already points to `4c7fee11-wifi-helper`; change it only if you installed the helper from another repository (for example `local-wifi-helper`). No pairing secret is needed. An existing management connection is never taken over.
3. Stop the client/session before stopping the helper. The client must release the adapter or exit so its isolated namespace is destroyed. Read both apps' Log tabs if recovery remains pending.

Keep Protection mode and AppArmor enabled. Only the helper has host network, host D-Bus and NET_ADMIN. Clients retain isolated networking. Control is granted to every app that can reach the helper's HTTP port on Home Assistant's internal network *and* has the `share` mount: install only client apps you trust. This is not a multi-tenant authorization service.

## For developers

- [Integration guide in English](docs/integration.en.md)
- [Integrationsanleitung auf Deutsch](docs/integration.de.md)
- [Wire API, authentication and recovery contract](docs/api.md)
- [Installable Python SDK](sdk/) and [complete example app](examples/minimal_app/)
- [Inventory-only example](examples/inventory.py) and [radio-job example](examples/radio_job.py)

SDK 2.0.0 implements **wire protocol 4**. The helper, SDK and client apps have independent release versions. Compatibility is checked by the protocol number, not equality of app version strings. Clients vendor a reviewed SDK revision and record its commit/checksums; building or installing them never requires the UnTuyaOS3 or Tuya Breaker repository.

## Migration from Anti Tuya WiFi Helper

The old companion's installed slug was `untuyaos3_wifi`. The new independent app uses `wifi_helper` and `/share/wifi-helper-private/wifi.sock`. This is an explicit migration, not a silent rename of an installed app.

1. Finish/cancel active sessions and stop the main apps. In the old helper log verify that the adapter returned and recovery completed. Never remove the old helper while recovery is pending.
2. Install WiFi App Helper from the catalog and start it. The old pairing secret is no longer used; remove it from the client apps.
3. Update/rebuild the client app to its standalone repository version. Its Web UI points to this new helper. Do not run both helpers at once.
4. Once the new helper and client work, remove the old Anti Tuya helper through Home Assistant. Existing recovery files belong to their originating helper; they are never silently copied or deleted.

All instructions for end users use Home Assistant's UI. No host shell, manual module loading, Docker commands or disabled protection are required. USB enumeration alone does not mean a usable Wi-Fi interface exists; drivers and firmware come from the HAOS kernel, not this container.

## Optional: look at the traffic with Wireshark

A leased radio lives inside the client app, so the client records its own traffic (SDK module `wifi_helper.capture`, no extra packages). The helper can serve these files and analyse them with `tshark`, so you can open them from Wireshark on a Windows PC, live or afterwards. Switch it on in the helper's Configuration (*Packet capture* plus a *Capture token*). Details and a ready-made PowerShell script are in the [Wireshark guide](docs/wireshark.en.md). The feature is off by default and costs nothing while disabled; `tshark` adds roughly 30 MiB to the image.

## Source and testing

The radio checks, namespace handover and recovery were extracted from the established UnTuyaOS3 companion. They retain the fail-closed checks for active addresses/routes, association, NetworkManager state, rfkill and a sole interface on the selected PHY. A real host handover is still the final driver capability check. See [architecture](docs/api.md#security-and-recovery) and [changelog](wifi_helper/CHANGELOG.md).

<!-- support:begin (generated, shared text) -->
## Say thanks ☕

I spend a lot of my free time building these projects because I genuinely enjoy turning new Home Assistant ideas into something useful and sharing them with the community. Many of the smart home gadgets I buy end up here sooner or later – preferably local and cloud-free! As much as I enjoy it, there is still a lot of time and work behind each project.

If you like one of my projects or it makes your everyday life a little easier, a GitHub star ⭐, feedback or a hot drink for my next sleepless night would mean a lot to me. Every bit of support keeps me motivated to bring more ideas to life!

[![PayPal](https://img.shields.io/static/v1?label=Support&message=PayPal&color=0070BA&logo=paypal&logoColor=white&style=for-the-badge)](https://paypal.me/seb5594) [![Buy me a beer](https://raw.githubusercontent.com/seb5594/Home-Assistant-Apps/473dc258f963096745aac327df54950eb9b59066/.github/assets/support-beer.svg)](https://buymeacoffee.com/seb5594)
<!-- support:end -->

<!-- license:begin (generated from the license file) -->
## License

[![license](https://img.shields.io/static/v1?label=license&message=MIT&color=5B6770&style=flat)](LICENSE)

Published under the [MIT License](LICENSE).
<!-- license:end -->
