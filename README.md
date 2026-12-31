# StellaCat HF Station

**Run your Icom IC-7300MK2 from any phone or computer in the house.** StellaCat turns a small Linux PC into an HF station that stays on around the clock, with one clean web page for FT8, JS8Call messages, voice nets, Winlink mail, pictures, shortwave and your logbook.

![Voice mode: the whole 20 meter band on the waterfall, with an amber line where the radio is tuned and tuning buttons along the top](docs/screenshots/voice-wide.png)

> **There is no download yet.** The station runs every day at its author's home, but the installer has never been tried on a blank PC. When it has, the package will be on the Releases page.

*The call signs, contacts, messages and signals in these pictures are made up. The page is the real one.*

## Who it is for

- You own an **IC-7300MK2**. No other radio is supported yet, not even the original IC-7300.
- You hold a **U.S. amateur license**. The station knows what Technician, General, Advanced and Extra may do on each band.
- You have a spare PC you can give to the radio, and you are fine typing a few commands to install it. After that, you use the page.

## What it does

| Mode | What you can do |
|---|---|
| **FT8, FT4, FT2** | See who is calling and what each one adds to your log. Press Answer or Call CQ and the station works the contact, saves it and locks. A contact run works one station after another while you are there. |
| **FST4** | Slow contacts for weak signals on 160 meters |
| **LQ8, LQ4, LQ2** | New, experimental relatives of FT8 |
| **JS8Call** | Text messages by radio, laid out like the messages app on your phone |
| **PSK31, Olivia, RTTY, JTTY** | Typed conversations |
| **CW** | Reads Morse and sends what you type |
| **Voice (SSB)** | Tune, listen, jump to the next signal, find nets and note who checked in. You talk with the microphone at the radio. |
| **FreeDV** | Digital voice, RADE V2 only. Listening only. |
| **SSTV** | Receives pictures on 80 to 10 meters, sends them on 20, 15 and 10 |
| **WSPR** | Hears beacons, and sends yours at 5 W when you press the button |
| **Winlink** | Email by radio, through the ARDOP, XARA and Mercury modems |
| **Shortwave** | Broadcast schedules, and one press to listen |

All of them share one logbook, one map, a page of goals (states, countries, continents and grid squares), a list of the best bands right now and optional phone alerts. You can import and export your log as ADIF.

<table>
<tr>
<td width="50%"><img src="docs/screenshots/ft8.png" alt="FT8: call signs over the waterfall, and a list of stations calling, marked with new countries and states"><br><b>FT8.</b> New countries and states come first.</td>
<td width="50%"><img src="docs/screenshots/messages.png" alt="JS8Call messages: a list of chats and one open conversation"><br><b>Messages.</b> JS8Call, laid out like a chat.</td>
</tr>
<tr>
<td><img src="docs/screenshots/map.png" alt="A world map with stations worked and heard, and the part of the world where it is night"><br><b>Map.</b> Who you worked, who called you, and where it is dark.</td>
<td><img src="docs/screenshots/home.png" alt="The home page: messages waiting for an answer and stations worth working now"><br><b>Home.</b> What needs you, and who is worth calling.</td>
</tr>
</table>

<img src="docs/screenshots/phone-ft8.png" alt="FT8 on a phone" width="300">

*The same page on a phone.*

## What you need

- An Icom IC-7300MK2, connected to the PC by USB
- An antenna that suits the bands you want to use
- A 64-bit Intel or AMD PC with **Linux Mint 22 or Ubuntu 24.04**, 4 GB of memory and 9 GB of free disk. Use one with nothing important on it. A Raspberry Pi will not work.
- Internet for the installation. After that, the radio side works without it.

## Install

These steps are for the first release, which is not out yet.

1. Download the package from the Releases page and unpack it.
2. Open a terminal in its folder and check the PC. This changes nothing:

   ```bash
   sudo bash install.sh --check
   ```

3. Install. It asks before it changes anything, then takes 30 to 60 minutes on most PCs. If it stops, type the same line again and it picks up where it left off.

   ```bash
   sudo bash install.sh
   ```

4. Open the address it shows, on a phone or computer in your home.
5. Type the code that `sudo hf-code` shows on the station PC, and pick a password.
6. Enter your call sign, grid square and license class.
7. Run the radio check. **Transmit stays locked until it passes.**

To update, unpack a newer version and run its `install.sh`. Your settings, contacts and mail are kept. `sudo hf-uninstall` removes the programs and leaves your contacts, mail and settings until you delete them yourself.

## Safety: you are the control operator

You are responsible for everything your station sends. StellaCat helps, but it does not replace you. **Stay with the station while it sends.**

- **Transmit is locked** when the station starts and again after each one-press send. If you allow transmit by hand, it locks when the time runs out. The Lock button is on every page.
- **No call sign, no transmit.** The same goes for a radio that has not passed its check.
- **A contact run needs you there.** Every 10 minutes it asks if you are still here, and it stops if you do not answer or if you close the page.
- **Power is held down:** 30 W for digital modes, 10 W for tuning and 5 W for WSPR.
- **Band limits are a guide.** The page warns you when you are outside your license class. The rules are still yours to know.
- **There is no microphone or push-to-talk on the page.** That is by design.
- **Keep it off the internet.** Only your home network and Tailscale can open the page. Do not forward a port to it.

## What is not proven

- The installer has never been run on a blank PC.
- The station has run with one radio, at one home.
- FT2, FST4, LQ8, LQ4, LQ2, JTTY, Olivia and FT8's Hound setting passed tests on the bench. The build notes record no finished on-air contact with them yet.
- SuperFox, the newer DXpedition signal, has not been tested at all.
- Reading call signs in FreeDV was tried with a test signal and added noise.
- The radio check and the Change radio page have been tried with stand-ins, never with a second radio.

If you try one of these, please open an issue and say how it went.

## Built on the work of others

StellaCat puts a page and a transmit lock around programs that other people wrote. The installer gets each one from its own makers and checks its fingerprint. Thank you to all of them.

| Part | What for | License |
|---|---|---|
| [WSJT-X](https://github.com/WSJTX/wsjtx) | FT8, FT4, FST4, WSPR | GPL-3.0 |
| [WS (WSJT-X Improved)](https://sourceforge.net/projects/wsjt-x-improved/) | FT2, JTTY | GPL-3.0 |
| [JS8Call Improved](https://github.com/JS8Call-improved/JS8Call-improved) | JS8 messages | GPL-3.0 |
| fldigi | PSK31, RTTY, Olivia, CW | GPL-3.0 |
| QSSTV | Pictures | GPL-3.0 |
| [QLog](https://github.com/foldynl/QLog) | Logbook | GPL-3.0 |
| [Pat](https://github.com/la5nta/pat) | Winlink mail | MIT |
| [ardopcf](https://github.com/pflarue/ardop) | ARDOP modem | MIT |
| [Mercury](https://github.com/Rhizomatica/mercury) | HF modem | GPL-3.0 |
| [XARA](https://github.com/anelson/xara) | HF modem | MIT |
| [Hamlib](https://github.com/Hamlib/Hamlib) | Radio control | LGPL-2.1, programs GPL-2.0 |
| [voacapl](https://github.com/jawatson/voacapl) | Propagation forecast | U.S. government work, with two GPL-3.0 tools |
| [rade_c](https://github.com/freedv/rade_c) and rade_text | FreeDV | BSD-2-Clause |
| Opus | The voice inside FreeDV | BSD-3-Clause |
| [noVNC](https://github.com/novnc/noVNC) | Program windows in the page | MPL-2.0 |
| [lq_lib](https://github.com/lquesada/lq_lib) by HB9IPH | LQ8, LQ4, LQ2 | MIT |
| GridTracker 2 shapes | Map outlines | BSD-3-Clause |
| EiBi | Shortwave schedule | Free to use and share |

Icom, Winlink, VARA and the other names belong to their owners. This project is not connected with any of them.

## License

The station's own code and this page are under the [GNU General Public License, version 3](LICENSE) (GPL-3.0). You may use, change and share them. If you share a changed version, you must share its source code under the same license. There is no warranty.

The programs listed above keep their own licenses. The antenna guide in `antenna/` is not covered by this license: please ask before you copy it.

## Also here: the StellaCat Doublet

This repository began as the home of the **KF5UUP StellaCat Doublet**, a 25 foot portable antenna for 40 to 10 meters. The full guide is in [antenna/](antenna/README.md). It is for about 25 W, so keep the power down if you use it with this station.
