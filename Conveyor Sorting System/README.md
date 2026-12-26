# CV-101 · Conveyor sorting and box counting

One inspection point, a pneumatic diverter and two exit photoeyes. The PLC latches the selected route at entry. Only the matching exit edge counts the part. The tenth accepted part holds the feed until the operator confirms a new box.

![Offline view of a part travelling to the good exit](docs/pass.png)

[Watch the 31-second offline run](docs/CV101_Demo.mp4) · [Download the interactive preview](docs/CV101_Demo.html) · [Reject stroke](docs/reject.png) · [Jam display](docs/jam.png)

## Try a cycle

Open the downloaded HTML file in a desktop browser. **Pusher home** starts on. Leave the other switches off and press **Start / Resume**. “Pulse” means switch on, wait for the state to change, then switch off.

- **Good part** — Pulse **Entry**, then **At sort** within five seconds. Wait for step 40. Pulse **Good exit**. The box and good total each increase by one.
- **Reject** — Set **Reject part** before entry. Pulse **Entry** and **At sort**. At 50 turn **Pusher home** off, then **Extended** on. At 60 turn **Extended** off, then **Pusher home** on. At 70 pulse **Reject exit**. Clear **Reject part** for the next good part.
- **Jam** — Leave **Entry** on and skip **At sort**. After five seconds the line stops at 90. F101 records step 20 and elapsed time. Clear all eyes, return the pusher home and press **Reset fault**. Press **Start / Resume** separately.
- **Pause** holds the cycle. **Box changed** clears only the current box when full and the zone is clear.

## Run in the lab

1. Open [the full controller L5X](PLC/CV101_Sort.L5X) in Studio 5000 Logix Designer v35. Verify the controller before loading a dedicated, compatible 1756-L81E simulation instance. If the same CV-101 program is already running, keep it.
2. Match the [30 root tags](docs/IO.csv) under the provider `[Conveyor_Sort]` to that simulated controller. For a fresh setup only, adjust the sample device name `SortLab_PLC` and OPC paths in [the optional tag import](Ignition/Tags_for_new_setup.json) against the OPC Browser.
3. Import [the intact Perspective ZIP](Ignition/CV101_Motion.zip) into a test Gateway as a new project. Open the root page in a Perspective session. Use one operator session at a time.

## Design and verification

The single Perspective view uses native toggle switches, one-shot buttons with Material icons, a progress bar and Perspective drawings. A short property-change script on `view.custom.clock` advances the local drawing while a motion step is active. It never writes to tags. The hand-drawn conveyor uses station-to-station animation, not measured position. Opening a new session during a cycle may replay part of that step. A stationary parcel waits for the operator's simulated eye. No sensor changes automatically.

[Sequence and tests](docs/Sequence.md) · [Ladder drawing](docs/CV101_Ladder.pdf) · [Offline scan traces](docs/Checks.csv)

The offline preview runs a model of the exported ladder with a 20 ms scan. The images and video show that model. Studio 5000 verification, Gateway import, OPC writes and native animation timing still require a lab check. This exercise has no physical I/O or safety logic. Use an isolated simulator only.
