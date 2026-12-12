# ultrasf2

ultrasf2 converts the music of Nintendo 64 games to MIDI, SoundFont 2 and SFZ. Each sequence gets a MIDI file and a
SoundFont containing its instruments. SFZ output is written beside them.

Drop images or Aleck64 ROM sets onto `ultrasf2.exe` on Windows or `Ultrasf2.app` on macOS. Output goes in a folder
beside each one. From a terminal:

```
ultrasf2 [options] <image or set> [...]

  --output DIR   write to DIR (one image or set only)
  --only REGEX   convert matching sequence names (for example --only 0x19)
  --loops N      repeat the main loop N times (default 1)
                 MIDI loop markers are included for players that support them
  --seed N       initial game random state (default 0; Paper Mario only)
  --no-resampler-filter
                 write the waves as the game decodes them, without the
                 low-pass that matches the console's resampler
  --fix-driver-bugs
                 fix the known bugs of the game's sound driver (default:
                 convert them as the game plays them)
  --list         list sequences without converting
  --quiet        print errors only
  --version      show the version
```

An image can be in any of the usual byte orders (`.z64`, `.n64` or `.v64`). It may be in a ZIP archive, as the only
file of the archive with one of those extensions. The default output folder is `<image name>_ultrasf2`, beside the
image.

A game of Seta's Aleck64, an arcade board built from the Nintendo 64's chips, comes as the ROM set of its board, not as
a cartridge image. Give ultrasf2 the set as a ZIP archive or as a folder of its chips. ultrasf2 finds each chip of the
game by its SHA-1 and size, whatever the file is called, and puts the image together from them. The output folder is
named after the set.

Each sequence gets these files:

- `<name>.mid`: the sequence as a standard MIDI file.
- `<name>.sf2`: a SoundFont that contains the sequence's instruments.
- `sfz/<name>/`: an SFZ file for each MIDI track.
- `sfz/samples/`: the WAV samples that all of the image's SFZ files share.

ultrasf2 recognises a game by the SHA-1 of its image. For an image that isn't in the table below, it looks for the SDK's
sequence files and takes the largest bank. Such a conversion leaves out what the game code does to its songs. It
writes the reverb sends (CC91) that the sequences set. It also assumes an output rate of 22050 Hz. A game may use
another rate.

## Supported games

| Game | Version | Sound engine |
|---|---|---|
| Chameleon Twist | USA, Rev 1 | The SDK's sequence players |
| Chameleon Twist 2 | USA | The SDK's sequence players |
| Cruis'n World | USA | The SDK's sequence players |
| Donald Duck: Goin' Quackers | USA | Ubi Soft's SND library on the SDK's sequence player |
| Gex 64: Enter the Gecko | USA | The N64 Music Tools: songs in their early form, on the later player |
| GoldenEye 007 | USA | The SDK's sequence players |
| Hey You, Pikachu! | USA | A player of standard MIDI files, on the SDK's synthesizer |
| Mario Kart 64 | USA | EAD's engine, middle form |
| Mario Tennis | USA | The N64 Music Tools |
| Paper Mario | USA | Intelligent Systems' engine |
| Pokémon Puzzle League | USA | The N64 Music Tools |
| Pokémon Snap | USA | HAL's form of the SDK's compressed sequence player |
| Pokémon Stadium | USA, Rev 2 | The N64 Music Tools, in their early form |
| Pokémon Stadium 2 | USA | EAD's engine, later form |
| South Park | USA | The SDK's compressed sequence player, under Iguana's sound code |
| Super Mario 64 | USA | EAD's engine, early form |
| Super Robot Spirits | Japan | The SDK's compressed sequence player |
| The Legend of Zelda: Majora's Mask | USA | EAD's engine, later form |
| The Legend of Zelda: Ocarina of Time | USA, Rev 2 | EAD's engine, later form |
| Toy Story 2: Buzz Lightyear to the Rescue! | USA, Rev 1 | The N64 Music Tools |
| Wave Race 64 | USA, Rev 1 | EAD's engine, middle form |

Donald Duck: Goin' Quackers plays each song as a list of standard MIDI files. Each list becomes one sequence, named
after its ID, such as `List 0x400019`. The game's sound library sends volumes, pans, reverb sends, programs and tempos
early: at the start of the audio frame of the note, pitch bend or pedal before them. ultrasf2 converts them as the game
plays them. With `--fix-driver-bugs`, each one comes at the time that the file gives it.

South Park scales its music by a music setting that the game keeps. ultrasf2 converts at the setting's value at boot,
half of full.

Super Robot Spirits scales its music by the music volume in its options. ultrasf2 converts at the setting's value at
boot, which plays the songs at 4/5 of their full volume.

These games of the Aleck64 are supported too:

| Game | Sound engine |
|---|---|
| Eleven Beat | The SDK's compressed sequence player, under Hudson's sound code |
| Hi Pai Paradise | The N64 Music Tools |
| Mayjinsen 3 | The SDK's compressed sequence player |
| Star Soldier: Vanishing Earth | The SDK's compressed sequence player, under Hudson's sound code |
| Super Real Mahjong VS | The SDK's compressed sequence player |
| Tower & Shaft | The N64 Music Tools |
| Vivid Dolls | The SDK's compressed sequence player |

Super Real Mahjong VS plays its music in mono or in stereo. A setting in the game's service menu picks which, and the
game plays mono until someone changes it. ultrasf2 converts both versions. The mono songs come first, and each stereo
song has "(set 2)" after its sequence number.

Four more Aleck64 games play each song as one long recording, streamed from the cartridge: Hanabi de Doon! - Don-chan
Puzzle, Hi Pai Paradise 2, Kurukuru Fever and Magical Tetris Challenge. They have no sequences to convert, so ultrasf2
says so and writes nothing.

## Downloads

The Releases page has ultrasf2 for 64-bit Windows. On macOS on Apple Silicon, build it from source (see
[Building](#building)).

## Drag and drop

- **Windows:** drop one or more images onto `ultrasf2.exe`. The console shows the results and waits for Enter before
  closing.
- **macOS:** drop images onto `Ultrasf2.app`, or open it to choose files. The app shows the results and can open the
  output folders. The app wraps the command-line program because Finder cannot drop files onto a bare executable. The
  [build](#building) includes the app.

## The conversion

A sequence on the Nintendo 64 is a program as much as a list of notes. ultrasf2 runs each sequence through a performer
that follows the game's sound engine. The performer records the resulting notes and controllers. Each performer follows
the engine's clock, voice rules and volume arithmetic.

The game's code often changes what a sequence plays. It sets a level for each song, a tempo, a mask of channels or a
choice between arrangements. ultrasf2 contains a profile of each game with what its code does there. Where a game plays
a song in more than one way, each way gets a track of its own. The track's name gives the settings that set it apart,
such as `Sequence 0x02 (port 2 = 1)`. Examples:

- Majora's Mask plays some songs differently by the day (`port 4 = 0`, `1` or `2`). Fourteen of its song fanfares have
  another arrangement for each of Link's masked forms (`port 7 = 92`, `93` or `94`).
- Both Zelda games' file selects start their music without the harp's introduction (`port 7 = 1`).
- Ocarina of Time plays Ganon's Tower at the level that each room sets, from the entrance to Ganondorf's lair
  (`volume 60` to `volume 127`).
- Pokémon Stadium 2 plays four songs faster (`tempo +17`, for example) and two with other channels (`without channels
  12 and 13`, for example).
- Paper Mario's songs contain up to four compositions (`variation 1` to `variation 3`). Toad Town's mix depends on where
  the player stands (`mix 1` to `mix 9`), and the areas of Bowser's Castle play different tracks of its song (`track
  levels at 0x541F8`, for example).
- Mario Tennis plays one of its trophy songs faster for one character (`tempo 142/128`).

A wave's level, tuning, loop and envelope go in the SoundFont. Velocity, CC7 and CC11 act squared in SoundFont and SFZ.
The performers write values that give the engine's level through that law. CC91 sets a channel's reverb send. Where a
game's mixer takes a send's share from the dry level, CC11 contains that share too.

The game plays every wave through the console's resampler, whose filters cut the highest frequencies: by about 2.3 dB
at a quarter of a wave's sample rate and 7.4 dB at half of it, averaged over its 64 filters. ultrasf2 writes each wave
through a filter with that average response, so the files start out as bright as the game. With
`--no-resampler-filter`, the samples contain the waves as the game decodes them, and a player's interpolation alone cuts
the highest frequencies.

### Reverb time

Synths play CC91 as reverb. In the game, a channel's send goes to the effect that the game sets up: a reverb, an echo
or a chorus. For a reverb or an echo, the MIDI file gets the effect's time in a Reverb Time message (General MIDI 2) at
its start. That's the time in which the effect's response to one sample falls by 60 dB. ultrasf2 measures it on its
model of the game's effect, at the game's output rate. Runs of each game's code, with one sample written into the
effect, gave times within two steps of the model's on the message's scale. GoldenEye 007's run gave 3.26 s, and its
files keep the model's 2.97 s. Where the game picks another effect as a piece plays, as Paper Mario does, the file gets
each time at its tick. General MIDI 2 stores times from 0.37 to 8.8 s, so a shorter effect gets 0.37 s. BASSMIDI 2.4.16
follows the message, and FluidSynth 2.6.3 ignores it.

A send to a chorus or a flanger goes in CC93, the synth's chorus, with no time, and the channel's CC91 stays at 0. Some
of Paper Mario's pieces send to one.

Two games get no time, and ultrasf2 reports it as unknown. In South Park, the tail of the effect's response gives no
time yet. In Donald Duck: Goin' Quackers, the model's time doesn't match the game's yet. A piece that sends nothing
gets no message.

### SoundFont

SoundFont players apply 0.4 of a zone's initialAttenuation. The files take that into account: the generator contains 2.5
times the attenuation that the specification calls for. A player that follows the specification plays such zones too
quiet.

The game's pans are written for the sin/cos law of MIDI RP-036. The specification gives the default CC10 modulator an
amount of 1000. Every player found plays 500. Each global zone therefore contains a CC10 modulator of amount 500 in
place of the default one.

A player's interpolation cuts the highest frequencies again. FluidSynth's 4-point interpolation, its default, plays the
brightest waves about 2.5 dB quieter than the game does. Its 7th-order interpolation, which the shell command `interp 7`
sets, comes within 0.1 dB.

Gex 64, Mario Tennis, Pokémon Puzzle League, Toy Story 2, Hi Pai Paradise and Tower & Shaft keep one voice for each
channel of a song, and Paper Mario keeps one for some of its tracks. A new note cuts the last one. Their zones share an
exclusive class for that. The specification limits an exclusive class to the notes of one preset, and these songs change
preset whenever a channel changes its wave, tuning or envelope. A player that follows the specification lets the last
note's release ring on under the new note there. FluidSynth cuts the notes of a MIDI channel whatever their preset, as
the games do.

## SFZ files

SFZ players ignore MIDI channels, and each file contains one instrument. Load the MIDI file in a DAW and assign an SFZ
player to each track with its matching file. The player tested is sfizz 1.2.3.

sfizz plays mono samples about 3 dB louder than the opcode documentation says. Every sample that ultrasf2 writes is
mono. The files don't correct for one player. A song therefore plays about 3 dB louder in sfizz than its SoundFont
does in FluidSynth. sfizz has other departures from the documentation. Its decays and releases end sooner than the
documented curve, and its filters are set up for 48 kHz until the sample rate changes after loading.

## Differences from the game

- A SoundFont envelope decays in a straight line of decibels. Most engines' envelopes decay in straight lines of
  amplitude. No straight line of decibels meets such a ramp at both ends. For most games, ultrasf2 fits each such
  release to the energy of the game's release. Chameleon Twist 2, GoldenEye 007 and Hey You, Pikachu! play on
  libraries whose ramps are straight lines of amplitude. For them, the fit follows the top 20 dB of the game's ramp and
  leaves a tail. The SDK's synthesizer ramps in decibels, as SoundFont does. For the other games that play on it, the
  fit covers a typical note's fall to the synthesizer's floor.
- The game's resampler picks one of its 64 filters by where it stands between two samples. ultrasf2 writes the average
  of their responses. A note at a wave's recorded pitch stays on one filter, and the brightest waves play up to 2.3 dB
  louder there in the game.
- The player's reverb stands in for the game's effect. CC91 sets the send, and the Reverb Time message sets the time.
  The tone and the pattern of the repeats are the player's, and the effect may sound stronger or weaker there.
- A MIDI file has 16 channels. A song with more, such as most of Hi Pai Paradise's, puts two of its channels on one
  track. Where their notes meet, they share the track's controllers, so one of them can play at the other's level.
- Sound effects that a song starts stay out of the song.
- Fades that the game's code starts during play stay out.
- A song whose tracks loop at different lengths runs to their least common multiple, up to a cut at 15 minutes.
- Wave Race 64's sequence 0x0E has an envelope that loops on held notes, which a SoundFont can't do. Its long notes
  hold one level where the game swells them.
- Some engines' finer effects are left out. ultrasf2 prints each one that a sequence uses.

## Building

Requires C++20 and CMake 3.20 or later. ultrasf2 supports macOS on Apple Silicon and Windows x64 with clang-cl.

- **Windows:** install Visual Studio 2022 with "Desktop development with C++", including CMake. Add the "C++ Clang tools
  for Windows" component. Use Developer PowerShell or Developer Command Prompt.
- **macOS:** install Xcode command line tools (`xcode-select --install`) and CMake (`brew install cmake` or the
  installer from cmake.org).

ultrasf2 builds on four libraries: seqlib, xsflib, ntdlib and ultralib. The repository contains them as Git submodules
in `externals/`. Clone it with its submodules:

```sh
git clone --recursive <repository URL>
```

In a clone made without `--recursive`, run `git submodule update --init` first.

From the repository root:

```sh
cmake -S . -B build
cmake --build build --config Release
ctest --test-dir build -C Release
```

On Windows, the first command is `cmake -S . -B build -A x64 -T ClangCL`. It selects clang-cl and 64-bit output.

The executable is `build/ultrasf2`, or `build/Release/ultrasf2.exe` with Visual Studio. macOS builds also produce
`build/Ultrasf2.app`. The app contains a copy of the program. You can move the app elsewhere.

C++ formatting uses clang-format with the repository's `.clang-format`.

## Tests and tools

`ctest` checks that the program reports its version. The conversion is in ultralib. ultralib's tests cover it with small
sequences and banks built by hand, and they require no game data.

## Credits

The credits for the code that ultrasf2 builds on are in the READMEs of its libraries.

## Licence

ultrasf2 is under the [MIT](LICENSE) licence. The code of the libraries it builds on, seqlib, xsflib, ntdlib and
ultralib, is under the MIT licence too, where it goes into ultrasf2. ntdlib includes an altered copy of Mark Adler's
puff. Builds without an installed zlib compile zlib in. Both are under the zlib licence. `THIRD-PARTY-NOTICES.md` gives
their licence texts. Game data is not covered by this licence.
