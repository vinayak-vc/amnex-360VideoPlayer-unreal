# Interactive Map & Media/3D Sequencer Framework — Lead Plan

Roles: Claude = Lead / Planner / Critic / Reviewer (no implementation). AG (Antigravity) = implementor.
Module: `StereoscopicProject` (API macro `STEREOSCOPICPROJECT_API`). UE 5.5.4.
Out of scope: all point-cloud code/content (ignore, do not touch).

## Decisions (from user)
- Map framework is an independent set of classes in the existing module; no edits to existing stereo / nDisplay / FlyPawn code.
- Videos are 360 and will eventually be played by the existing 360 module. NOW: plain 2D fullscreen playback exactly as spec'd. LATER: 360 stereo.
  - Hook now: `FS_MapPoint` gets `bool bIs360Video` (default false, unused in v1) and playback goes through one controller function `PlayVideoPoint()` so the 360 path can be swapped in without touching the data layer.
- AG builds UMG/BP assets in the editor via Unreal MCP and also writes `BLUEPRINT_SETUP_GUIDE.md`.

## Critic notes (spec risks the implementor must handle)
1. **`Content/Movies` is not automatically a loose-file folder.** Add `+DirectoriesToAlwaysStageAsNonUFS=(Path="Movies")` under `[/Script/UnrealEd.ProjectPackagingSettings]` in `Config/DefaultGame.ini`, and verify the packaged build has raw `.mp4` files outside the `.pak`.
2. **Unreal MCP exposes only 3 tools** (reported by `unreal_status`); BP graph authoring through it may be limited. Mitigation: put all logic in C++ `UUserWidget` base classes using `BindWidget`, plus a C++ playback controller. The WBP/BP assets then only need layout and a re-parent. This is the main architectural choice of the plan.
3. **Editor-only write-back.** `UpdatePointCoordinatesInEditor` must be a no-op in packaged builds (`#if WITH_EDITOR`); the edit-mode UI is hidden in Shipping (`UE_BUILD_SHIPPING` / `IsPackagedForDistribution`) and toggled with F1. In PIE the DataAsset is the same object as the editor asset, so the dirty flag works; verify.
4. **`Saved/` may be read-only** if the build is installed under Program Files. Log the failure and surface it in the Settings panel instead of failing silently.
5. **JSON/path safety.** Treat `assetdetails.json` and typed paths as untrusted: ignore unknown or malformed entries, ignore Scene3D overrides, require the file to exist and have `.mp4` extension before the Test/Apply action, never crash on parse failure (fall back to defaults and log).
6. Absolute-path-only vs relative: `ResolveVideoPath` per spec (absolute if it exists, else `Content/Movies/<name>` through `ConvertRelativePathToFull`). Reject names containing `..` to avoid escaping `Movies/`.
7. Soft `LevelSequence` must be loaded async (`FStreamableManager`), with a failure path that returns to the map.
8. Cleanup must be idempotent: Back, Skip and `OnEndReached`/`OnFinished` can fire together.

## Work breakdown (kanban cards)
| ID | Card | Depends on | Acceptance |
|----|------|-----------|-----------|
| M-01 | Inspect module, extend `StereoscopicProject.Build.cs` with required modules; no regressions to existing deps | – | Module compiles, Build.cs diff reviewed |
| M-02 | `MapPointTypes.h`: `EMapPointType`, `FS_MapPoint` (+ `bIs360Video`) | M-01 | Compiles; struct visible in BP |
| M-03 | `DA_MapConfig.h/.cpp`: `UDA_MapConfig` + `UpdatePointCoordinatesInEditor` (clamped, WITH_EDITOR dirty) | M-02 | Compiles; coords clamp to 0–1 |
| M-04 | `MapExperienceSubsystem.h/.cpp`: `ResolveVideoPath`, `InitializeRuntimePoints`, `SaveVideoOverride`, `SaveAllOverridesToJson`, `GetRuntimePoints` | M-02, M-03 | Matches JSON schema; survives malformed/missing JSON |
| M-05 | Packaging config for loose `Content/Movies` | M-01 | `DefaultGame.ini` entry reviewed |
| M-06 | C++ widget bases: `MapMainWidget`, `MapPinWidget`, `SettingsPanelWidget`, `SettingsRowWidget`, `VideoOverlayWidget` (`BindWidget`, edit-mode click-to-place, pin anchoring, Save & Apply) | M-04 | Compiles; no BP logic needed beyond layout |
| M-07 | `ExperienceController` (C++): Video (MediaPlayer `OpenFile`, `OnEndReached`, Back) and Scene3D (spawn actor, async load sequence, `OnFinished`, Back, idempotent cleanup) | M-04, M-06 | Both flows return to map |
| M-08 | Create assets in editor via MCP: `DA_MapConfig`, `MediaPlayer`, `MediaTexture`, `MT_VideoMaterial`, `WBP_*`, `BP_ExperienceController`, map level, `Content/Movies/` | M-06, M-07 | Assets load with no errors |
| M-09 | `BLUEPRINT_SETUP_GUIDE.md` (widget trees, bindings, asset steps, verification checklist) | M-08 | Guide matches what was really built |
| M-10 | Verification: PIE pin placement, `Ctrl+S` persistence, `assetdetails.json` override round-trip, Scene3D flow, packaged-build loose video | M-08 | Checklist signed off by Lead |

Review gates: Lead reviews M-01..M-05 as a batch (data layer), M-06..M-07 as a batch (runtime), M-08..M-10 individually. Nothing moves to Done without Lead review.

## When to wake AG
After the MailSocket project exists and the board is populated. First AG batch: M-01 to M-05.
