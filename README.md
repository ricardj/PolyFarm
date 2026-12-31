# PolyFarm — Tossing the Barn

A university Virtual Reality project (*"VR project for IRV subject. Tossing the Barn"*, 2020) built with **Unreal Engine 4.23**. The project combines a C++ runtime module, Blueprint/content assets, animations, particle effects, and cinematic sequences.

## Key Components

- **Unreal Project Configuration** (`farm.uproject`, `Config/`): Targets Unreal Engine `4.23` (`WindowsNoEditor` and `PS4` target platforms) with the `farm` runtime module.
- **C++ Runtime Module** (`Source/farm/`):
  - Module setup: `farm.Build.cs`, `farm.cpp`, `farm.h`, `farm.Target.cs`, and `farmEditor.Target.cs`.
  - Character & game mode base: `TP_ThirdPersonCharacter.h/.cpp` and `TP_ThirdPersonGameMode.h/.cpp`.
- **Content Assets** (`Content/`): Scene assets, animations, particles, and cinematic sequences (such as `Cinematica1`).

## Project Structure

```text
PolyFarm/
├── farm.uproject         # Unreal Engine 4.23 project descriptor
├── Config/               # Engine, game, and input configuration files
├── Content/              # Maps, meshes, animations, particles, and cinematics
└── Source/
    ├── farm.Target.cs
    ├── farmEditor.Target.cs
    └── farm/             # C++ module and TP_ThirdPerson classes
```

## Requirements & Tech Stack

- **Engine**: Unreal Engine `4.23`
- **Language**: C++ (plus Unreal Editor assets/Blueprints)
- **Build Tools**: Visual Studio / compatible C++ compiler for Unreal Engine `4.23`

## Getting Started

1. Clone this repository.
2. (Optional) Right-click `farm.uproject` and select **Generate Visual Studio project files** if you want to build or edit the C++ source in Visual Studio.
3. Open `farm.uproject` using **Unreal Engine `4.23`** to compile the module and run the project in the editor.
