# COMP 3005 · μMIPS-16/8

**Track A — ISA extension**  
**Extension 7 — Population count / leading zeros**

| Team | Status |
|---|---|
| Member 1 | Günseli Çallı |
| Member 2 | Sinem Oflaz |
| Board | Tang Nano 9K · awaiting stock as of 11 December 2026 |
| Board ID | Pending checkout |

## Phase 1

Design sign-off takes place in the 14–18 December lab. Submit the proposal PDF and the `phase1` tag by 21 December 2026 at 23:59 Türkiye time.

- [Phase 1 checklist](docs/PHASE1-CHECKLIST.md)
- [Design sign-off agenda](docs/DESIGN-SIGNOFF.md)
- [AI usage log](docs/AI-USAGE.md)
- [Workbench layout mockup](workbench/ui/layout-preview.html)

## Repository layout

| Directory | Planned contents |
|---|---|
| `isa/` | Versioned `isa.json`, shared by the assembler, disassembler, Workbench and documentation |
| `sw/umasm/` | Assembler and disassembler |
| `workbench/` | CPU model, UI and `tests.yaml` |
| `logisim/` | Core circuit, test vectors and screenshots |
| `rtl/` | Core, extension and board peripherals |
| `tb/` | Self-checking testbenches and trace dumper |
| `constr/` | Board pin assignments and timing constraints |
| `results/` | Reproducible measurements and tables |

The Workbench layout is an early mockup. The CPU design, encoding assignments, hardware status and test results will be recorded as the team completes each milestone.
