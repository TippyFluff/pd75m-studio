# PD75M Studio changelog

Every version, newest first. The installers for the newest three are in `installer/`; older installers are removed.

This page was started anew on 2026-12-16 with 1.4.3, the first version signed with the new key. The installers for 1.4.0, 1.4.1 and 1.4.2 (old key) were removed, history included. Every earlier version is still listed below.

## 1.4.7 (2026-12-17)
- **No more "The receiver didn't answer" error for live changes over 2.4G.** After a while without typing, the keyboard can stop answering over 2.4G even with its lights on. A sleep, key response or lighting change you make then is now kept, with a note under it, and goes to the keyboard as soon as you press a key.

## 1.4.6 (2026-12-17)
- **Sleep timer** goes to the keyboard as soon as you pick it, like key response, with no Send. Other settings you haven't sent still wait for Send.
- **Warning beside the battery options** in Settings: each check talks to the keyboard over the same 2.4 GHz link as your typing, so it can cause a brief lag or a key typing twice; pick 30 min and turn off Check when the keyboard wakes up if you notice that.
- **Screen page:** a note under the clock switch that setting the clock also switches the little screen to its clock page, so leave the switch off if you keep the picture page on.

## 1.4.5 (2026-12-16)
- **Key response** goes to the keyboard as you move the slider, like lighting, with no Send. Only the response level changes on the keyboard; other settings you haven't sent stay waiting for Send.
- **Wireless Connection Setups** now has its own box on the Keys page, under the key details, instead of a link inside the Fn list. It's still in How connecting works too.

## 1.4.4 (2026-12-16)
- New **Wireless Connection Setups** in How connecting works: pairing steps for Bluetooth (Fn + Q/W/E), the 2.4G receiver (Fn + R) and the USB cable, from the PD75M manual. The Keys page links to it under Connection.
- The side wheel note now mentions the picture page in the keyboard's screen menu.

## 1.4.3 (2026-12-16)
- New **Battery cycles** card in Settings: charge cycles (100% of charge added = 1 cycle), times charged, full charges and battery used, with the date counting started and a Reset button. It's an estimate the app counts from the levels it reads over 2.4G (the keyboard doesn't report cycles or charging).
- Signed with a new key, "PD75M Studio (TippyFluff)" (thumbprint 2488E88D82621D53D6AEF1C75678CDDBE34838F2). 1.4.2 and earlier only accept updates signed with the old key, so they can't update to 1.4.3 by themselves: install 1.4.3 once by hand. It installs over 1.4.2 in the same folder and Installed apps entry, and keeps your settings. Updates from the app work again after that.
- The installer no longer adds a certificate to Windows' trusted publishers.

## 1.4.2 (2026-12-07)
- New toggle in Settings: **Check when the keyboard wakes up** (on by default). The battery status updates as soon as you type again after a break, or after the PC wakes from sleep.

## 1.4.1 (2026-12-06)
- New setting: **Battery status refresh** every 30 sec, 1 min (default), 5 min, 15 min or 30 min. Applies right away.

## 1.4.0 (2026-12-06)
- Battery checks only run while you're typing. After 1 minute without a key press they stop, even if you use the mouse.

## 1.3.9 (2026-12-06)
- Battery checks pause after 1 minute with no keyboard or mouse use, so a sleeping keyboard is left alone.
- If the keyboard doesn't answer, the app waits 5 minutes before asking again.

## 1.3.8 (2026-12-05)
- New ring-style battery tray icon: the ring fills with the battery level.

## 1.3.7 (2026-12-05)
- Battery tray icon colours: green 70-100%, orange 21-69%, red 0-20%.

## 1.3.6 (2026-12-05)
- Bigger, green battery tray icon that fills the whole tray slot.

## 1.3.5 (2026-12-05)
- Windows notification when the keyboard battery falls to 20%, and again at 10%. They reset after charging.

## 1.3.4 (2026-12-05)
- Battery % as its own tray icon (only over 2.4G).

## 1.3.3 (2026-12-05)
- Tray icon tooltip and right-click menu show the battery %.
- Removed the intro line on Home.

## 1.3.2 (2026-12-05)
- Clearer battery label on the top bar ("Battery NN%"), and simpler battery text under the connection status.
- First version installed through the app's own one-click update.

## 1.3.1 (2026-12-05)
- Updates come from this GitHub page (latest.json and the installer in parts).

## 1.3.0 (2026-12-05)
- Battery % on the top bar over 2.4G, refreshed every minute, red at 20% or below.
- Check for updates in Settings, and an Update button in the sidebar.

## 1.2.5 (2026-11-29)
- Removed the "Works" tags on the Home cards.

## 1.2.4 (2026-11-29)
- Trusting the publisher is built into the installer (no separate download).

## 1.2.3 (2026-11-29)
- The app and installer are signed as "PD75M Studio".

## 1.2.2 (2026-11-29)
- The Screen page remembers the last picture you sent (the keyboard can't send it back).
- "Undo all" became **Discard**, which only drops changes you haven't sent.

## 1.2.1 (2026-11-29)
- Version number in the download name, window title, top left of the app and Settings > About.

## 1.2.0 (2026-11-29)
- Keys (including the Fn layer and the built-in Fn chart), macros, and the Screen clock (set by itself when the keyboard connects).
- Lighting goes to the keyboard live, without a Send step.

## 1.1.0 (2026-11-29)
- Installer version, and lighting.

## 1.0.0 (2026-11-29)
- First Windows app: tray icon, start with Windows, screen pictures and settings.
