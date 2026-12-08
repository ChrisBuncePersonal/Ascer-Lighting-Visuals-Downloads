ASCER LIGHTING & VISUALS

Ascer runs automated DMX lighting and video for DJ sets, venues and mobile
rigs. Patch the fixtures once, save the room as a project, then let the show
follow compatible DJ decks, DJ software or live audio. Run lighting, video or
both on the venue computer.

DOWNLOAD 0.1.10

Open the public 0.1.10 release
  https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/releases/tag/v0.1.10

Find signed and notarised Mac packages and the Windows downloads.

Main app for the computer running the show

* Windows x64 installer (.msi)
  https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/releases/download/v0.1.10/Ascer-Setup-0.1.10-win-x64.msi
* Intel Mac installer (.dmg)
  https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/releases/download/v0.1.10/Ascer-0.1.10-mac-x64.dmg

Optional Deck Bridge for a separate DJ laptop

* Windows x64 Deck Bridge (.zip)
  https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/releases/download/v0.1.10/Ascer-Deck-Bridge-0.1.10-windows-x64.zip
* Intel Mac Deck Bridge (.zip)
  https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/releases/download/v0.1.10/Ascer-Deck-Bridge-0.1.10-mac-x64.zip
* Apple silicon Deck Bridge (.zip)
  https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/releases/download/v0.1.10/Ascer-Deck-Bridge-0.1.10-mac-arm64.zip

In Setup > Application updates you can switch automatic checks on or off,
check manually, and choose when to install an app update. Signed lighting
models update independently. They refresh generated chases and sequences
while preserving custom or edited looks.

PERFORM

See the playing decks, timing master, track position, tempo, waveform and song
sections in one screen. The energy curve and rhythm help the show choose when
to hold a look, switch colours, advance a chase or add an accent. Timing data
and waveform detail depend on the input. Choose an audio file to analyse and
rehearse from the app, or use a live mixer or interface feed for an
audio-reactive show when deck timing is unavailable.

Blackout is available from Perform or the Escape key. Hold White hit,
Chase, Strobe or Lasers for a temporary override, then release to
return to the running show. Colour hold can keep one or more chosen
colours active across tracks while movement and timing continue.

Screenshot - Perform with a demo track, four decks and the master waveform.
  https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/blob/main/screenshots/perform.png

LIGHTING

Search the fixture library by manufacturer, model or DMX mode. Patch addresses,
put related fixtures in groups and inspect the channel map. For hardware
outside the library, create a custom fixture or review an imported DMX table
from a PDF manual. Ascer supports QLC+ fixture imports and GDTF geometry where
the imported profile supplies it.

Screenshot - Fixture patch with an example rig.
  https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/blob/main/screenshots/fixture-patch.png

In Venue room, set the room dimensions, place fixtures, match their
mounting and aim, and position a DJ booth or stage. Supported multi-effect
bars show their individual components and let you adjust their placement
and aim. Venue presets generates lighting families and colour variants
by song phrase for the patched rig. Preview them, adjust a look or build
your own manual scenes. For example, you can rotate pairs through the room
during a quieter section and use a more energetic chase in the chorus.

Screenshot - A multi-effect bar in the 3D visualiser. The beams shown are a software preview.
  https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/blob/main/screenshots/fixture-preview.png

The 0.1.10 release supports one DMX universe (512 channels). Choose an
Art-Net node, a compatible USB DMX Pro or Open DMX interface, or the
DDJ-FLX10 rear DMX output on macOS. Match fixture modes and addresses, test
output on the actual rig, and confirm blackout before the event. Use laser
and strobe features within the venue's operating procedures.

VIDEO

Build a composition from three layers for Base, Text / logo and
Accent. Add video loops, images, text, logos and built-in visual generators,
including 3D logos. Edit clip transforms, effects, playback speed, looping and
beat synchronisation. Use the monitors to preview a single clip or the whole
composition before opening the fullscreen output on a projector, TV or LED
processor.

Use manual clip playback for a fixed venue loop, or let automatic mode choose
visuals in response to the show. Supported FFGL video sources and effects can
be added from the Plugins library.

Screenshot - Video workspace with a layered composition and clip controls.
  https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/blob/main/screenshots/video-workspace.png

INPUTS AND DECK BRIDGE

* Standalone players. Connect compatible CDJs or an XDJ-AZ over wired
  Pro DJ Link. Check position, master changes and waveform availability on
  the hardware you intend to use. Older decks can provide less timing data.
* rekordbox on the venue computer. Ascer can read the visible Performance
  decks through macOS Accessibility. Use the compatible third-party lighting
  feed where available, including the local Windows integration.
* rekordbox or Serato DJ Pro on a separate laptop. Run the optional Deck
  Bridge, connect both computers to the same private network, and pair using
  the venue address, port and code. The bridge forwards supported deck and
  timing state. DJ playback and the music library stay on the DJ laptop.
* Live audio. Choose an input and confirm signal in Perform. A mixer or
  USB audio interface feed works independently of deck data. System output
  capture is opt-in where available and may require OS permission.

Screenshot - Deck Bridge connection and master-track status.
  https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/blob/main/screenshots/deck-bridge.png

FIRST SHOW

1. Install the main app and open Setup. Select the lighting and video
   engines you want to use, and connect a timing or audio source.
2. In Lighting, match the physical fixture modes and addresses, then
   place and aim the lights in Venue room. Generate and preview venue looks.
3. Optionally load media in Video and check the selected output display.
4. Rehearse in Perform. With the patch checked, select the output in
   Setup > Lighting output, enable it and test one fixture before the
   full rig.
5. Save the venue as an .ascer project. Reopen it from the local project
   list, or import its lighting setup into a new project for a different
   event at the same venue.

SETUP GUIDES AND SUPPORT

* Windows setup
  https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/blob/main/WINDOWS-SETUP.txt
* Mac setup, including Deck Bridge
  https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/blob/main/MACOS-SETUP.txt
* Windows Deck Bridge setup
  https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/blob/main/DECK-BRIDGE-SETUP.txt
* Venue operator guide and troubleshooting
  https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/blob/main/OPERATOR-GUIDE.txt
* Report a problem
  https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/issues

For a problem report, include the app version, operating system, timing source,
output interface and the steps that reproduce the issue. Keep pairing codes and
private venue details out of public reports.

LICENCE

Ascer Lighting & Visuals and Deck Bridge are proprietary software. See the
software licence.
  https://github.com/ChrisBuncePersonal/Ascer-Lighting-Visuals-Downloads/blob/main/LICENSE.txt

Third-party notices are included in the downloads.
