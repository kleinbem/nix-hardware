# Architecture

High-level hardware module layout for `nix-hardware`.

## System Overview

```mermaid
flowchart LR
  Boards["Per-Board Modules (nixos-nvme.nix, intel-compute.nix, orin-nano.nix, lxc-guest.nix, rpi5.nix)"] --> Flake["flake.nix (nixosModules.<board>)"]
  Flake --> Hosts["nix-config/hosts/<host>/"]
```

## Layout & Key Entry Points

| Path | Role | Key Entry Points |
|---|---|---|
| `flake.nix` | Exports one `nixosModules.<name>` per supported board/platform. | `flake.nix` |
| `nixos-nvme.nix`, `intel-compute.nix`, `orin-nano.nix`, `lxc-guest.nix`, `rpi5.nix` | Self-contained hardware configuration modules (kernel, drivers, firmware, platform tuning). | `nixos-nvme.nix`, `orin-nano.nix`, `rpi5.nix` |

## Invariants

1. **One file per board:** Hardware-specific settings live in `nix-hardware` rather than being duplicated across host directories in `nix-config`.
2. **Consumer-aligned follows:** Consuming flakes pin `inputs.nixpkgs.follows` so board modules evaluate against the host's nixpkgs revision.
