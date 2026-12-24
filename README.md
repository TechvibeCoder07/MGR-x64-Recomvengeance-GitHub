<p align="center">
  <img src="assets/recomvengeance-title.svg" width="800" alt="Metal Gear Rising — Recomvengeance x64 Recompiler | DX9 Vanilla | DX12 Beta | Native 64-bit" /><br />
  <img src="assets/raiden-banner-hq.webp" width="800" alt="Raiden — Metal Gear Rising: Revengeance animated wallpaper" />
</p>

# Metal Gear Rising x64 Recompiler

A Windows x64 recompilation toolkit for *Metal Gear Rising: Revengeance*. Supply your own supported PC installation and generate the x64 executable locally. The binary releases contain the toolkit, runtime and configuration profiles.

## Requirements

- A 64-bit Windows PC and your own installed PC copy of the game. The launcher checks the input executable against Profile 819 and looks for the required GameData files.
- A working DirectX 9 driver for DX9 Vanilla. For DX12 0.5 Beta, use a DirectX 12-capable GPU with a current driver. The DX12 reference test system uses an NVIDIA GeForce RTX 3080.
- A writable folder for the recompilation output. Keep a separate output folder for each edition when comparing behavior. The toolkit bundles the tools it needs, so the release does not require Visual Studio.

## Choose an edition

| | DX9 Vanilla 1.0 | DX12 0.5 Beta |
| --- | --- | --- |
| GitHub Release | [DX9 1.0](https://github.com/TechvibeCoder07/MGR-x64-Recomvengeance-GitHub/releases/tag/dx9-v1.0) | [DX12 0.5 Beta](https://github.com/TechvibeCoder07/MGR-x64-Recomvengeance-GitHub/releases/tag/dx12-v0.5-beta) |
| Renderer | Native DX9 baseline | Native DX12 with an optional DX9 fallback |
| Included features | Custom resolutions, borderless window, raw mouse input and free camera in normal gameplay | Shader and PSO startup precompilation, motion-vector diagnostics, and in-game NVIDIA Reflex 1 on supported hardware |
| Best suited for | Compatibility checks and a baseline for visual comparisons | Testing lighting, shaders, motion vectors, performance and Reflex |

In each release, expand **Assets** and download the ZIP for your edition. `MGR_x64_Recompiler.exe` is in the root of the extracted toolkit.

See [the release files and SHA-256 checksums](releases/README.md), [the roadmap](ROADMAP.md), and [distribution terms](LEGAL_NOTICE.md).

## Recompile and run

1. Extract the entire ZIP using **Extract All**. Keep the bundled directories alongside `MGR_x64_Recompiler.exe`.
2. Start `MGR_x64_Recompiler.exe`. Use **Auto-Detect Steam** or browse to your game installation. The input must be the folder containing the original executable and `GameData`.
3. Choose a writable output folder, for example `C:\MGR-x64\DX12`. Confirm ownership in the launcher, then click **Recompile to x64** and wait for the completion message.
4. Click **Play MGR x64**. The generated `mgr_x64.exe` and its local settings run from the selected output directory. Keep the source installation and its mods separate from the generated build.
5. With DX12, allow the first startup to finish compiling shaders and PSOs. **Home** or **Insert** opens the diagnostics panel. **F9** cycles motion-vector views. In the game's **Options → Graphics** menu, **F6**, **R**, **Tab**, or a click on the Reflex control cycles the available modes on supported hardware.
6. To compare the same DX12 package with its DX9 fallback, close the game, set `renderer = dx9` in the output folder's `mgr_x64_paths.ini`, and start it again. Specify **DX9 Vanilla** or **DX12 package with DX9 fallback** in your report.

## Report a bug on GitHub

1. Reproduce the problem in the generated build. Record the mission, checkpoint, graphics settings and whether it happens on the other renderer.
2. Open `Bug-Reports/MGR_x64_Bug_Report.exe` in the extracted toolkit. Select the output folder containing the generated `mgr_x64.exe`, rather than the original installation.
3. Open the generated report under the game's `Bug-Reports` folder. Fill in `Issue.md` and review the report.
4. Open a new issue using the **DX12 bug** or **Recompiler or DX9 bug** form. Copy in the relevant details and attach each `github-attachment-N.zip`. GitHub supports ZIP attachments in issue comments. [GitHub attachment instructions](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/attaching-files)

The bundle includes build hashes, selected settings, recorded session events and the available performance, frame, PSO, shader and precompiler diagnostics. [See the reporting guide for the file list.](Bug-Reports/README.md)

## Screenshots
DX12 newest update 0.6 beta screenshots date from 2026-12-24.
![framegen](captures/framegen.png)

![Depth Buffer](captures/depth_buffer.png)

![DX12 Motion Vectors](captures/dx12-motion-vectors.jpg)

![Gameplay](captures/gameplay.jpg)

![Gameplay R-01](captures/gameplay_R-01.png)

![Multiple View](captures/multiple_view.png)

![Motion Vector Arrows](captures/mv_arrows.png)

![Optical Flow](captures/optical_flow.png)

![Reactive Mask](captures/reactive_mask.png)


Gameplay and diagnostics from a local recording dated 2026-12-14.

![DX12 diagnostics visualization](captures/dx12-motion-vectors.jpg)


## Release status

DX9 1.0 is the stable release channel and comparison baseline. DX12 0.5 is a beta. DX12 includes the verified R-02 lighting and Raiden face fixes. The Metal Gear RAY TGT-ring fix still needs an in-game check. The full campaign and DLCs remain under validation. See the [roadmap](ROADMAP.md) for the status of future graphics work.

<p align="center">
  <img src="assets/long-live-raiden.svg" width="650" alt="LONG LIVE RAIDEN" />
</p>

<p align="center">
  <img src="assets/raiden-footer.gif" width="640" alt="Raiden tribute — animated closing scene" />
</p>
