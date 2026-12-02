# Harman Kardon BDS 275 Remote Control — NEC IR Scancodes

Complete NEC (`necx`) infrared scancode reference and Linux `ir-keytable` keymap for the **Harman Kardon BDS 275 / BDS 575 / BDS 277 / BDS 577** Blu-ray / AV Receiver remote control.

* **IR Protocol:** NEC Extended (`necx` / 32-bit NEC)
* **Carrier Frequency:** 38 kHz
* **Device Address:** `0x8676`
* **Captured with:** Allwinner H3 `sunxi-ir` (`cir`) + `ir-keytable` on Linux `6.18`

## Button Layout & Scancode Map

<table>
<tr>
<td valign="top" width="260">
  <img src="images/hk-bds275-remote.jpg" alt="Harman Kardon BDS 275 Remote Control" width="240">
</td>
<td valign="top">

| Group | Official Button Name | NECX Scancode | Linux Keycode (`ir-keytable`) | Used by BDS on `HDMI 1/2`? |
| :--- | :--- | :--- | :--- | :--- |
| **Power & Eject** | `TV Power` | *(Programmable)* | — | No (TV learnable) |
| | `Power` | `0x8676b0` | `KEY_POWER` | Yes |
| | `Eject` | `0x8676df` | `KEY_EJECTCD` | Yes |
| **Source Buttons** | `Disc` | `0x8676b2` | `KEY_DVD` | Yes |
| | `HDMI 1` | `0x8676ab` | `KEY_F1` | Yes *(wakes from Standby)* |
| | `HDMI 2` | `0x8676ac` | `KEY_F2` | Yes *(wakes from Standby)* |
| | `HDMI 3` | `0x8676ad` | `KEY_F3` | Yes *(Apple TV IR mode)* |
| | `Radio` | `0x8676b3` | `KEY_RADIO` | Yes |
| | `Aux` | `0x8676b6` | `KEY_AUX` | Yes *(switches remote to Aux)* |
| | `USB` | `0x8676b5` | `KEY_MP3` | Yes |
| | `Comp` | `0x8676ae` | `KEY_VIDEO` | Yes |
| **Upper Wheel** | `Pop-Up` | `0x8676c2` | `KEY_CONTEXT_MENU` | No (Free) |
| | `Display` | `0x8676b8` | `KEY_INFO` | Yes |
| | `Volume +` | `0x8676d1` | `KEY_VOLUMEUP` | Yes |
| | `Channel -` | `0x8676d0` | `KEY_CHANNELDOWN` | Radio / Pandora only |
| | `Mute` | `0x8676d3` | `KEY_MUTE` | Yes |
| | `Channel +` | `0x8676cf` | `KEY_CHANNELUP` | Radio / Pandora only |
| | `Volume -` | `0x8676d2` | `KEY_VOLUMEDOWN` | Yes |
| | `Top Menu` | `0x8676c3` | `KEY_MEDIA_TOP_MENU` | No *(used on HDMI 3)* |
| | `Surround` | `0x8676af` | `KEY_SOUND` | Yes |
| **Transport** | `Previous` (`\|<<`) | `0x8676c8` | `KEY_PREVIOUSSONG` | No (Free) |
| | `Search Reverse` (`<<`) | `0x8676cd` | `KEY_REWIND` | No (Free) |
| | `Play` | `0x8676ca` | `KEY_PLAY` | No *(used on HDMI 3)* |
| | `Search Forward` (`>>`) | `0x8676ce` | `KEY_FASTFORWARD` | No (Free) |
| | `Next` (`>>\|`) | `0x8676c9` | `KEY_NEXTSONG` | No (Free) |
| | `Replay` (`10`) | `0x8676b7` | `KEY_AGAIN` | No (Free) |
| | `Pause` | `0x8676cb` | `KEY_PAUSE` | No *(used on HDMI 3)* |
| | `Stop` | `0x8676cc` | `KEY_STOP` | No (Free) |
| | `Repeat` | `0x8676b4` | `KEY_MEDIA_REPEAT` | No (Free) |
| **Navigation** | `Home` | `0x8676b9` | `KEY_HOME` | Yes (BDS Home Menu) |
| | `Back` | `0x8676c0` | `KEY_BACK` | No (Free) |
| | `Cursor Up` | `0x8676bc` | `KEY_UP` | No *(used on HDMI 3)* |
| | `Cursor Left` | `0x8676bd` | `KEY_LEFT` | No *(used on HDMI 3)* |
| | `OK` | `0x8676be` | `KEY_OK` | No *(used on HDMI 3)* |
| | `Cursor Right` | `0x8676bf` | `KEY_RIGHT` | No *(used on HDMI 3)* |
| | `Cursor Down` | `0x8676c1` | `KEY_DOWN` | No *(used on HDMI 3)* |
| | `Keypad` | `0x86763f` | `KEY_KEYBOARD` | No (Free) |
| | `Options` | `0x8676bb` | `KEY_OPTION` | No (Free) |
| **Color Keys** | `Program` (Red) | `0x8676c4` | `KEY_RED` | No (Free) |
| | `Bookmark` (Green) | `0x8676c5` | `KEY_GREEN` | No (Free) |
| | `Thumbnail` (Yellow) | `0x8676c6` | `KEY_YELLOW` | No (Free) |
| | `Zoom` (Blue) | `0x8676c7` | `KEY_BLUE` | No (Free) |

</td>
</tr>
</table>

## Linux `ir-keytable` Usage

Copy `linux-ir-keytable/hk_bds275.toml` to `/etc/rc_keymaps/hk_bds275.toml` and load it:

    sudo ir-keytable -c -w /etc/rc_keymaps/hk_bds275.toml

To persist across reboots, add the following line to `/etc/rc_maps.cfg`:

    * * /etc/rc_keymaps/hk_bds275.toml
