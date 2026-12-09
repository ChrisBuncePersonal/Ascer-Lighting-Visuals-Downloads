Ascer Lighting & Visuals
========================

Ascer runs automated DMX lighting and video for DJ sets, venues and mobile rigs. Save the fixture patch and room as a show project, then follow compatible DJ decks, DJ software or live audio.

`Read the GitHub Wiki <https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/wiki>`__ for the same guide in the Wiki tab.

`Open the illustrated user guide <https://ascerstudio.com/ascer-lighting-user-guide>`__ for numbered controls, fixture aiming and a side-by-side Deck Bridge setup.

.. contents:: On this page
   :local:
   :depth: 1

Download and install
--------------------

Open the `latest Ascer release <https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/releases/latest>`__ and expand **Assets**. Use the installer on the computer that runs the show. Download Deck Bridge separately if a DJ laptop needs to send timing to that computer.

- **Windows x64** — run the Ascer setup ``.msi``, follow the installer prompts and launch **Ascer** from the Start menu.
- **Intel Mac** — open the Ascer Mac x64 ``.dmg``, drag **Ascer.app** into **Applications**, eject the disk image, then open the installed app from Applications. The Mac update ZIP is for in-app updates.
- **Apple silicon** — the 0.1.10 release provides a native Apple silicon **Deck Bridge** ZIP. The main app installer in that release is the Intel Mac disk image.
- **Deck Bridge** — on the DJ laptop, extract the whole ZIP for its OS and processor. Run **Launch Ascer Deck Bridge.cmd** on Windows or **Ascer Deck Bridge.app** on Mac. Keep the data folder alongside the app for portable venue settings.

First launch and rehearsal
--------------------------

1. Open **Setup → Run on this computer** and enable **Lighting engine**, **Video engine** or both. Start with hardware lighting output disabled.
2. Select a saved show under **Local Projects** or click **New project**. In **Setup → Analysis & project**, give it a name. Click **Save** to create an ``.ascer`` file.
3. For a rehearsal, open **Perform**, click **Choose audio**, select a local track and wait for analysis. Click **Play demo** and watch the master track and lighting preview.
4. For a live show, connect one of the sources below. Verify that **Perform** shows the playing track and position, or that the audio input meter responds. Patch and preview the rig before enabling output.
5. Click **Save** after setting up the rig. Use **Open project file** for a saved project outside the local list, or **Import venue lighting** in a new project to reuse a venue’s lighting setup for another event.

Choose your show input
----------------------

- **Standalone CDJs or XDJ over Pro DJ Link.** Put the show computer and compatible players on the same wired network. In **Setup → Standalone players**, select the wired network adapter and click **Connect Pro DJ Link**. Play a track and check the deck cards and show master. Older decks may supply limited position, waveform or track data.
- **Rekordbox on this Mac.** Open Rekordbox in Performance mode and keep the deck layout visible. In macOS **System Settings → Privacy & Security → Accessibility**, enable the installed Ascer app. In **Setup → Rekordbox Performance**, click **Connect Rekordbox** and check the deck cards.
- **Rekordbox on this Windows PC.** Where available in Rekordbox, go to **Preferences → Lighting → Third-party Application Linkage** and enable **SoundSwitch**. In Ascer, open **Setup → Rekordbox Performance** and click **Connect Rekordbox**. Play an analysed track and check the position in Perform.
- **DJ software on another computer.** Pair the optional Deck Bridge as described below.
- **Live audio.** Connect a mixer or USB audio interface. In **Setup → Audio alignment**, choose its input and enable **Listen**. Check for a clean signal in Perform. Ascer can react to audio when deck timing is unavailable. **System output** is optional where offered and may prompt for recording access.

On Mac, allow **Local Network** access when using networked players, Art-Net or Deck Bridge, and microphone access for a physical audio input. macOS may show **Screen & System Audio Recording** when you choose system output capture.

Perform
-------

- **Players** shows connected decks and the show master. **Master track** shows the position, tempo, waveform, song sections and energy where the source supplies enough data. Use **Master intensity** to set the overall level for the show.
- **Choose audio**, **Play demo** and **Restart** let you audition a local song. **Mute** and the volume control apply to the rehearsal audio. Use **Adjust energy** to shape the track’s energy curve and **Reset energy** to return to its analysed values.
- **Blackout** or **Esc** darkens the lighting output. Hold **White hit** or **Chase** for a momentary override. Release the button to return to the running show. **Strobe** and **Lasers** are also momentary controls, subject to venue and fixture settings.
- **Colour hold** keeps one or more selected colours active across track and phrase changes. Choose **Release to automatic colours** to restore the show palette.

.. figure:: ../screenshots/perform.png
   :alt: Perform showing example deck cards, the master waveform and lighting controls.

   Perform showing example deck cards, the master waveform and lighting controls.

Lighting
--------

Patch and group fixtures
~~~~~~~~~~~~~~~~~~~~~~~~

1. In **Lighting → Fixtures + groups**, search by manufacturer or model, then select the exact **Fixture and mode**. Set the same DMX mode on the device.
2. Enter **Start address** and **Quantity**. Use **Gap · unused channels** if the devices are spaced apart in the DMX patch. Click **Add to patch** and match the addresses shown to the fixture displays.
3. Use **Inspect / edit selected** to review the fixture and its channels. Create groups for fixtures that should work together, such as pairs of moving heads or a row of washes.
4. For a missing profile, try **Browse downloadable fixtures**, **Import GDTF**, **Import QLC+ fixture**, **Import DMX PDF** or **Create fixture**. Verify imported modes and channels against the fixture manual before testing.

.. figure:: ../screenshots/fixture-patch.png
   :alt: Fixture search, mode, addresses and groups in the patch workspace.

   Fixture search, mode, addresses and groups in the patch workspace.

Lay out and aim the venue
~~~~~~~~~~~~~~~~~~~~~~~~~

In **Lighting → Venue room**, set the room dimensions, position the fixtures and match their height, mounting and aim to the rig. Add a DJ booth or stage where it helps define the show’s focus. For supported multi-effect bars, open **Inspect / edit selected** and use the component layout to place and aim the individual lights. Check the result from more than one view.

.. figure:: ../screenshots/fixture-preview.png
   :alt: Software preview of a multi-effect bar with individually positioned emitters.

   Software preview of a multi-effect bar with individually positioned emitters.

Generate and edit looks
~~~~~~~~~~~~~~~~~~~~~~~

1. In **Lighting → Venue presets**, choose **Build presets** after patching the venue. Select a song phrase, then a family and a variant. Click **Play** in the preview to watch the look.
2. Use **Edit family** to change the style or movement. Use the variant editor to adjust the palette. **+ Family** and **+ Variant** add your own options. **Manual scenes** is where you create, edit, duplicate or preview an operator-selected scene.
3. Save the project when the looks are ready. If you manually choose **Rebuild presets**, read the confirmation before proceeding. That action can replace preset edits.

Connect and test DMX
~~~~~~~~~~~~~~~~~~~~

1. In **Setup → Lighting output**, choose **Art-Net** for a network node, **USB DMX Pro** or **Open DMX** for a compatible USB adapter, or **DDJ-FLX10** rear DMX on macOS. The app drives one DMX universe of 512 channels.
2. For Art-Net, match the node address and universe. For USB, connect the adapter, click **Refresh USB devices** if needed and select the device.
3. Check the patch and preview, then click **Enable selected lighting output**. Test one fixture at low intensity, check movement and colour, and verify blackout before running the whole rig. Use **Disable output** before changing wiring or pack-down. Use fixture effects within the venue’s operating procedures.

Video
-----

1. Enable **Video engine** in **Setup → Run on this computer**. Open **Video** and select a cell on one of the three layers for base visuals, text or logos, and accents.
2. Add a video file, image or logo, text, or a built-in generator. Work in **Clip** to change the selected item, **Layer** to change how items on that layer are chosen, and **Composition** to set up the combined output.
3. Check the **Preview monitor** for the selected clip or layer and the **Output monitor** for the combined result. Use clip controls for looping, playback rate and beat alignment. Turn on **Automatic** for layers the show should control. For manual operation, launch clips yourself and use **Quantise launches** when you want launches aligned to the clock.
4. Connect the projector, TV or LED processor as a display. Use **Output screen** to select it and confirm the picture on that display before the set. **Plugins** can scan for compatible FFGL sources and effects.

.. figure:: ../screenshots/video-workspace.png
   :alt: Video workspace with a layered composition, preview monitors and clip controls.

   Video workspace with a layered composition, preview monitors and clip controls.

Pair Deck Bridge
----------------

1. Put the venue computer and DJ laptop on the same private network. A wired connection is preferable. On the show computer, open **Setup → Guest DJ Deck Bridge** and click **Start receiver**.
2. Give the visiting DJ the venue’s LAN address, TCP port (default **45100**) and six-digit pairing code. **Generate DJ instructions** in Ascer prepares those details to share privately.
3. On the DJ laptop, open Deck Bridge and the supported DJ software. If using Serato DJ Pro, check **Setup → Expansion Packs → External Control** for the SoundSwitch device. For Rekordbox, configure the third-party lighting feed where needed.
4. In Deck Bridge, enter the venue address, port and code, then click **Connect to venue**. Allow private-network access if prompted. Play a track and verify that the bridge shows the master track and the venue’s **Perform** screen follows it. Keep Deck Bridge running during the set.

.. figure:: ../screenshots/deck-bridge.png
   :alt: Deck Bridge showing software detection, master track and venue connection fields.

   Deck Bridge showing software detection, master track and venue connection fields.

Updates
-------

Open **Setup → Application updates** to see the installed app and active lighting model versions. Click **Check now** for a manual check, or use the automatic checks switch to control whether checks run when Ascer opens. When an app update is downloaded, choose **Close and install now** or **Install when I close Ascer** where offered. Use the latest release page for a manual install.

Signed lighting model packs update independently of the app. An applied model update refreshes generated looks while keeping custom or edited looks. Deck Bridge has its own update controls in its **Updates** section.

Troubleshooting
---------------

- **The preview moves and the rig stays dark.** In **Lighting output**, check the enabled device or node and universe. Match the fixture’s channel mode and address to the patch. Verify blackout and master intensity, then test one fixture.
- **A USB adapter says busy or does not appear.** Connect it directly, refresh the USB list and choose the correct protocol. If Ascer identifies another owner, release the interface in that application before retrying. Only one application can use an exclusive USB DMX interface at a time.
- **Rekordbox is open and the decks are missing.** Confirm Performance mode and that a playing deck is visible. On Mac, check that Accessibility is granted to the Ascer copy in Applications. On Windows, confirm that the third-party linkage is available and enabled. Reconnect in Setup and check the deck cards.
- **Audio is silent in Perform.** Select the correct physical input and turn on **Listen**. Verify the mixer feed in the OS input meter and check microphone or system audio permission for the chosen input.
- **Deck Bridge will not pair.** Confirm the receiver is running, the venue address and port match, and the code is current. Check the private-network firewall and use the wired connection if guest Wi-Fi isolates clients.
- **A fixture moves or colours incorrectly.** Check the exact profile and physical mode, channel map, mounting and orientation. If available for that fixture, use **Fixture test lab** to verify individual channels before using a generated show.
- **Video opens on the wrong display.** Check the OS display connection and arrangement, then select the intended **Output screen** again.

When reporting a problem, include the app version, operating system, input and output devices, and steps to reproduce it. Keep pairing codes and venue network details private. `Report a problem <https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/issues>`__

More setup notes
----------------

- `Windows setup <https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/blob/main/WINDOWS-SETUP.txt>`__
- `Mac setup <https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/blob/main/MACOS-SETUP.txt>`__
- `Deck Bridge setup <https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/blob/main/DECK-BRIDGE-SETUP.txt>`__
- `Venue operator checklist <https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/blob/main/OPERATOR-GUIDE.txt>`__

Ascer Lighting & Visuals and Deck Bridge are proprietary software. Third-party notices are included in the downloads. `Software licence <https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/blob/main/LICENSE.txt>`__
