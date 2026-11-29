# Changelog

## Unreleased

### Changed

- Upgrade the SDK, the dependencies and the DNA

## 1.0.0 - 2026-11-14

### Changed

- Require Flutter 3.50 and Dart 3.14, build the DNA

## 0.2.0 - 2026-10-28

### Changed

- Require Dart 3.13 and upgrade the dependencies

- Require Dart 3.13

- Upgrade dna_audanika to ^0.1.0

- Upgrade helix to ^1.14.0

- Upgrade aud_midi_standard to ^0.2.0

- Add the quick check pipeline name to dna/_vars.json

- Reformat 2 files with the Dart 3.13 formatter

- Add the blog post of this change, in English and German

- Bring the README to the README template, in English and German

- Replace organisation identifiers in examples by placeholders

- Upgrade the dependencies published since the first pass

- Lift the lock file to the newest resolvable versions


## 0.1.3 - 2026-10-24

## 0.1.2 - 2026-10-24

### Added

- Add an example of the engine with the fake backend

### Changed

- Make all repos run on Windows

## 0.1.1 - 2026-10-12

### Added

- Add the native tap contract and its fake

- MidiNativeTap and MidiNativeTapBackend: a backend calls a native function for an input port on its receive thread (native-001)

- FakeMidiBackend records taps; the composite backend routes them to the port's backend

- Add the Bluetooth system picker interface and MidiTimeout

- MidiBluetoothSystemPicker, an optional interface for backends with a system device picker

- MidiTimeout for operations that do not complete in time

- Add review fixes of ticket 26


## 0.1.0 - 2026-10-07

### Added

- Add boilerplate
- Add package dependencies

### Changed

- Upgrade dependencies
- Move the plan to aud_midi_pm
- Rename the PM repo to aud_midi_pm and move the plan there
- Use git dependencies and set publish_to none
- Implement the MIDI engine and backend contracts
- Reference the aud_midi packages on pub.dev and the audmidi organization

## 0.0.0 - 2026-10-06

- Initial boilerplate
