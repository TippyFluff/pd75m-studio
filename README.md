# PD75M Studio

App for the Armoury PD75M keyboard: screen picture and clock, lighting, keys, macros, settings and battery.

The app updates itself from this page: Settings, Updates, or the Update button in its sidebar.
The installer is stored in `installer/<version>/` in parts, because GitHub refuses files over 100 MB. `latest.json` names the newest version.
From 1.4.3 on, every installer is signed with the "PD75M Studio (TippyFluff)" key (thumbprint 2488E88D82621D53D6AEF1C75678CDDBE34838F2); the app only installs updates signed with it. Coming from 1.4.2 or earlier (old key), run the newest installer from `installer/` once by hand.
Only the newest version and the two before it are kept here; older ones are removed, history included. Every version is listed in `CHANGELOG.md`.
