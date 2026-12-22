# Wuvi

![The Wuvi window](screenshot.png)

Wuvi records video and sound in **shots**. A shot is one picture with its own size (landscape, vertical or any
other): your screen, one app or one window, your cameras and titles on it, and the sounds that go with it
(microphones and audio interfaces, the Mac's sound, one app's sound). Every active shot records its own file at the
same time, with one Record button: a landscape and a vertical version of the same take, say. Auto Arrange lays the
pictures out; each sound can be its own track in the file; the audio inputs are lined up with each other; a Look
fixes and matches the cameras' colour.

**[Download the latest version](https://github.com/nyfiction/wuvi-releases/releases/latest)** and pick the zip under "Assets". It holds
the installer, a READ ME FIRST and an illustrated Getting Started guide (PDF).

Wuvi is open source (MIT licence): its code is in https://github.com/nyfiction/NY, with the libraries it shares
with the other NY apps.

## macOS

**Requirements**: macOS 13 or later, on a Mac with Apple Silicon (M1 or later). Download
`Wuvi-<version>-macOS-AppleSilicon.zip`.

**Installing the first time ("Open Anyway")**: the installer isn't signed with a paid Apple developer certificate,
so macOS stops it the first time:

1. Double-click the installer (.pkg). macOS says it "can't be opened" or that Apple "could not verify" it.
   Click **Done** (not "Move to Trash").
2. Open **System Settings > Privacy & Security** and scroll down to the **Security** section. Next to a
   note about the installer, click **Open Anyway**.
3. Confirm with your password or Touch ID, then click **Open Anyway** again.
4. Follow the installer. It asks for your Mac's password because it installs into the Applications folder.

Wuvi is then in your Applications folder. The first time it records, macOS asks whether it may record the screen
and the Mac's sound, use the camera and use the microphone: allow them (System Settings > Privacy & Security changes
them later; after turning on Screen & System Audio Recording, quit and reopen Wuvi).

## Licence and trademarks

Wuvi is free and open source, under the MIT licence: see [LICENSE](LICENSE). The libraries inside keep their own
licences: see [THIRD-PARTY-LICENCES.txt](THIRD-PARTY-LICENCES.txt).

All product and company names (macOS, Windows, Logic Pro, VST and others) are trademarks of their owners. They are named
only to say what the software works with; NY isn't affiliated with those companies or endorsed by them.
