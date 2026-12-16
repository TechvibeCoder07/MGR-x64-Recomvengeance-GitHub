# GitHub bug reports

Run `Bug-Reports/MGR_x64_Bug_Report.exe` from the extracted toolkit after reproducing the problem. Select the folder with your generated game executable. The collector saves a new report in `<game-output>/Bug-Reports/MGR-{report-id}/`.

| File or directory | Contents |
| --- | --- |
| `Issue.md` | English GitHub issue draft with edition, build hashes, reproduction prompts and attachment names. |
| `report.txt` | Build fingerprints, selected graphics and input settings, and the telemetry inventory. |
| `Telemetry/sessions/*.jsonl` | All completed event records available in the saved runtime sessions. |
| `Telemetry/latest_events.jsonl` | Current runtime event stream, including lifecycle, display, input, graphics, performance and crash events where recorded. |
| `Telemetry/dx12_perf_telemetry.jsonl` | DX12 frame-time summaries and hitches. |
| `Telemetry/dx12_frame_dump.txt` | Captured DX12 frame diagnostics, when available. |
| `Telemetry/failed_pso_dump.txt` | Pipeline state creation diagnostics, when available. |
| `Telemetry/dx12_unhandled_opcodes.txt` | Shader opcode diagnostics, when available. |
| `Telemetry/precompile_stamp_v1.json` | DX12 precompiler status and cache metadata, when available. |
| `Telemetry/recompiler-log.txt` | Launcher log, when available on disk or passed by the launcher. |
| `github-attachment-N.zip` | Ready-to-attach archives of the report and text telemetry. |

Review the exported text and keep the original game, generated executables, saves, caches, and raw crash memory dumps private. The raw dump folder remains `runtime-data/crash-reports`. Completed JSONL records are kept so a partially written final record from a running game does not corrupt the exported log. The collector masks recognized local paths. The inventory identifies unavailable streams.

Copy the completed draft into the appropriate GitHub issue and drag in the ZIPs. If a log is larger than one archive can hold, its numbered parts preserve the contents. [GitHub attachment instructions](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/attaching-files)

For unattended local export, run `Bug-Reports/MGR_x64_Bug_Report.exe --output "<game-output>"`. The collector creates the files locally, ready for your review.
