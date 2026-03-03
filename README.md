# Game Opt UE5

Utilities, samples, and workflows for optimizing **Unreal Engine 5** projects for performance and stability.

## Overview

**Game Opt UE5** is focused on improving game runtime efficiency across CPU, GPU, memory, and loading systems in UE5.  
This repository can be used as a reference for:

- Performance profiling setup
- Rendering optimization practices
- Memory and asset management
- Build and packaging optimization
- Platform-specific tuning

## Goals

- Maintain stable frame times
- Reduce CPU/GPU bottlenecks
- Minimize memory spikes and leaks
- Improve loading times
- Keep visual quality within performance budgets

## Project Structure

```text
.
├─ Config/                 # Engine and project configuration presets
├─ Content/                # Test assets, optimization maps, benchmark scenes
├─ Source/                 # C++ gameplay and optimization utilities
├─ Scripts/                # Build/profiling automation scripts
├─ Docs/                   # Guides, checklists, profiling notes
└─ README.md
```

## Requirements

- Unreal Engine 5.2+ (recommended: latest UE5 release)
- Visual Studio 2022 (for C++ projects)
- Windows 10/11 (or target platform toolchain)
- Optional profiling tools:
    - Unreal Insights
    - RenderDoc
    - PIX / Nsight (platform-dependent)

## Getting Started

1. Clone the repository.
2. Open the `.uproject` file in UE5.
3. Generate project files (if using C++).
4. Build and run in **Development** configuration.
5. Open benchmark/test maps and start profiling.

## Optimization Workflow

1. **Measure first** (baseline FPS/frame time).
2. **Profile bottlenecks** (CPU, GPU, memory, IO).
3. **Apply targeted fixes** (not broad changes).
4. **Validate visual impact**.
5. **Re-measure and compare** against baseline.

## Recommended Checks

- `stat unit`, `stat game`, `stat gpu`
- Unreal Insights traces
- Shader complexity and overdraw views
- LODs, HLODs, Nanite settings review
- Texture streaming pool and virtual texture usage
- Tick frequency and actor/component update cost
- Async loading and asset dependency audits

## Build & Run

```bash
# Example (adapt paths/version for your setup)
"<UE5>/Engine/Build/BatchFiles/Build.bat" GameOptUE5Editor Win64 Development "<Project>/GameOptUE5.uproject" -WaitMutex -FromMsBuild
```

## Contributing

Contributions are welcome.

1. Create a feature branch.
2. Keep changes scoped and documented.
3. Include before/after profiling data.
4. Open a pull request with summary and test notes.

## Roadmap

- [ ] Automated performance regression checks
- [ ] Platform-specific optimization presets
- [ ] Expanded benchmark scenes
- [ ] CI integration for build + profiling artifacts

## License

Add your project license here (for example: MIT, Apache-2.0, or proprietary).

## Contact

Use Issues/Discussions for bug reports, optimization findings, and suggestions.