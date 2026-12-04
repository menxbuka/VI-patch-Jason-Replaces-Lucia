<h1 align="center">Jason Replaces Lucia (GTA VI PS5)</h1>

<p align="center">
  <strong>Custom character swap XML patch for Grand Theft Auto VI PS5.</strong><br>
</p>

<p align="center">
  <code>PPSA38500</code> &nbsp;&middot;&nbsp;
  <code>v01.002.001</code> &nbsp;&middot;&nbsp;
  <code>eboot.bin</code>
</p>

---

A custom XML patch for Grand Theft Auto VI that replaces Lucia's character model with Jason. Use it standalone with [PS Patch System](https://github.com/illusionyy/ps-patch-system), or merge it directly into [VI-Patch](https://github.com/ZiZc3/VI-Patch)'s `PPSA38500.xml` to use it alongside all other VI-Patch features.

---

## Previews

<table>
  <tr>
    <td align="center"><a href="Prologue.gif"><img src="Prologue.gif" width="400" alt="Prologue"></a><br>Prologue</td>
    <td align="center"><a href="Introduction.gif"><img src="Introduction.gif" width="400" alt="Introduction"></a><br>Introduction</td>
  </tr>
  <tr>
    <td align="center"><a href="Hands_up.gif"><img src="Hands_up.gif" width="400" alt="Hands up"></a><br>Hands up</td>
    <td align="center"><a href="Conversation.gif"><img src="Conversation.gif" width="400" alt="Conversation"></a><br>Conversation</td>
  </tr>
</table>

---

## Patch

- **Jason replaces Lucia**: Lucia becomes Jason. Built on the exact same assembly hook structure as the `Mandy` and `Vicky replaces Lucia` patches from [VI-Patch](https://github.com/ZiZc3/VI-Patch), updated with Jason's character hashes. Just a model swap, expect bugs. Works in a new game and on loaded saves.

---

## Run XML

You need a PS5 with **[PS Patch System](https://github.com/illusionyy/ps-patch-system)** running.

### Option 1: Use Together with VI-Patch (Recommended)

You can easily combine this patch with the official [VI-Patch](https://github.com/ZiZc3/VI-Patch) XML so you can keep using 60 FPS, Weather fix, Freecam, and other patches at the same time:

1. Open your existing `PPSA38500.xml` file from [ZiZc3/VI-Patch](https://github.com/ZiZc3/VI-Patch) in any text editor.
2. Copy the `<Metadata ...>...</Metadata>` block from this repository's XML file.
3. Paste it right before the closing `</Patch>` tag at the bottom of VI-Patch's `PPSA38500.xml` and save.
4. Copy the updated `PPSA38500.xml` to `/data/user/patches/xml_prospero/`.
5. Turn on **Jason replaces Lucia** (along with any other patches you want) in PS Patch System.
6. Start the game.

### Option 2: Standalone

1. Copy `PPSA38500.xml` from this repository to `/data/user/patches/xml_prospero/`.
2. Turn on **Jason replaces Lucia** in PS Patch System.
3. Start the game.

> [!IMPORTANT]
> - Built and tested on game version **01.002.001**. Other versions are untested, so feel free to try them (you may need to change the `AppVer` attribute in the XML to match your game version).
> - Enable **only one** character replace patch at a time (do not enable Mandy, Vicky, and Jason simultaneously).

> [!WARNING]
> Back up your save files (e.g. via PS5 Save Mounter) before testing experimental model swaps.

---

## Known Issues

- **Voice lines**: Combat, melee, effort, and reaction sounds still use Lucia's voice bank.
- **Experimental model swap**: Minor animation/rig quirks or mission issues may occur, especially in scenes where both Jason and Lucia appear together.

---

## Credits

- **[ZiZc3 / VI-Patch](https://github.com/ZiZc3/VI-Patch)**: original `Mandy / Vicky replaces Lucia` patch structure and base `PPSA38500.xml`
- **[PS Patch System](https://github.com/illusionyy/ps-patch-system)** by illusionyy: the patch loader
- **[SoftCastleCode](https://github.com/SoftCastleCode)**: loaded save support behind the character swap routine
