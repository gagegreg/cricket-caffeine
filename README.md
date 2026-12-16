# Caffeine and neural activity in crickets

Does caffeine change how often cricket neurons fire? This student project builds on the neuropharmacology experiment in Unit 1.4 of the Backyard Brains curriculum.

[Download all 15 recordings and tables (ZIP)](https://github.com/gagegreg/cricket-caffeine/archive/refs/heads/main.zip) · [Recording index](recordings.csv) · [Event markers](events.csv) · [SHA-256 checksums](SHA256SUMS)

## Recording groups

The rows follow the lab whiteboard. Arrows show injection order. Each numbered link opens one Neurodata Without Borders (NWB) file. Numbers come from the original filenames and repeat across groups.

| Row | Date in 2026 | Injection sequence | Files | Recordings |
| ---: | --- | --- | ---: | --- |
| 1 | Dec 9 | Saline → saline | 2 | [1](data/2026-12-09_saline-saline_01.nwb) · [2](data/2026-12-09_saline-saline_02.nwb) |
| 2 | Dec 9 | Saline → caffeine | 4 | [1](data/2026-12-09_saline-caffeine_01.nwb) · [2](data/2026-12-09_saline-caffeine_02.nwb) · [3](data/2026-12-09_saline-caffeine_03.nwb) · [4](data/2026-12-09_saline-caffeine_04.nwb) |
| 3 | Dec 9 | Caffeine only | 3 | [1](data/2026-12-09_caffeine-only_01.nwb) · [2](data/2026-12-09_caffeine-only_02.nwb) · [3](data/2026-12-09_caffeine-only_03.nwb) |
| 4 | Nov 23 | Saline → saline | 6 | [1](data/2026-11-23_saline-saline_01.nwb) · [2](data/2026-11-23_saline-saline_02.nwb) · [3](data/2026-11-23_saline-saline_03.nwb) · [5](data/2026-11-23_saline-saline_05.nwb) · [7](data/2026-11-23_saline-saline_07.nwb) · [9](data/2026-11-23_saline-saline_09.nwb) |

The whiteboard lists 2 mg/mL caffeine and an injection volume of 0.01 mL. The November volume is uncertain because the handwritten correction says “pretty sure.” All caffeine recordings in this collection are from December 9.

## Comparing the first injections

An initial saline injection could change the response to a subsequent caffeine injection. To address that possibility, the team recorded three crickets that received only caffeine.

- **Same-day comparison.** Compare the change from baseline after caffeine in row 3 with the change after the first saline injection in rows 1 and 2. This gives three caffeine-first and six saline-first recordings on December 9.
- **Earlier controls.** Row 4 adds six saline-first recordings from November 23. Keep the date visible and check whether including these controls changes the result. An earlier review found few clear spikes in November recordings 2, 5 and 9. Inspect those traces for movement artifacts.
- **Second injections.** Compare the second response with the first in rows 1 and 2 to see how firing changes after repeat saline versus caffeine following saline.

The team's preliminary observation was **no clear caffeine effect**, even with caffeine first. The recordings leave open whether the effect is small or absent at this dose and whether a higher dose would change the response.

## Working with the recordings

The NWB files retain their original bytes. The [index](recordings.csv) maps each filename to the uploaded name, session time, condition, duration and checksum. Use `recording_id` to link the tables. The files share a placeholder NWB identifier.

Each file contains one voltage channel sampled at 20 kHz in `/acquisition/ElectricalSeries1/data`. The channel scale is 1 µV per count. Spike Recorder metadata indicate a 70 Hz high-pass filter and a 60 Hz notch filter applied on save. The saved spike-time arrays are empty. Assess firing from the voltage trace.

[events.csv](events.csv) preserves all 85 markers in stored order within each recording. Times are seconds from recording start. The zero-based marker index gives the original row. Use `event_label` decoded from each file's meanings table because numeric event values vary across files.

Three files need particular care when selecting time windows. Raw markers are unchanged.

| Recording | Marker issue |
| --- | --- |
| Dec 9, saline → saline, 1 | Event 3 appears twice. One timestamp is out of order. |
| Dec 9, saline → caffeine, 2 | Event 6 appears twice and Event 5 is absent. |
| Nov 23, saline → saline, 2 | Event 2 is absent and Event 9 appears. |

To verify the recordings after download, run `sha256sum -c SHA256SUMS` on Linux or `shasum -a 256 -c SHA256SUMS` on macOS from the extracted repository folder.
