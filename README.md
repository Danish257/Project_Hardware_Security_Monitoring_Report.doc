# Hardware-Level Security Monitoring System

Built with Python and Tkinter, this desktop simulation demonstrates hardware-level security through a virtual CPU model. It combines memory protection, register integrity monitoring, interrupt authorization, and privilege enforcement with an interactive dashboard, 18 guided scenarios, and exportable audit logs.

<p>
  <kbd>Python 3</kbd>
  <kbd>Tkinter Desktop</kbd>
  <kbd>18 Guided Scenarios</kbd>
  <kbd>CSV and JSON Export</kbd>
  <kbd>COAL Project 30</kbd>
</p>


 **Project scope:** This application operates on its own virtual CPU model. It is an educational demonstration of security policies; it does not inspect the host processor or enforce operating-system permissions.

## Contents

- [Overview](#overview)
- [Features](#features)
- [Quick start](#quick-start)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Security rules and CPU model](#security-rules-and-cpu-model)
- [Manual demonstration guide](#manual-demonstration-guide)
- [Guided demo and expected results](#guided-demo-and-expected-results)
- [Python code examples](#python-code-examples)
- [Evidence export](#evidence-export)
- [Tests and verification](#tests-and-verification)
- [Repository layout](#repository-layout)
- [Troubleshooting](#troubleshooting)
- [Documentation](#documentation)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Model boundaries](#model-boundaries)
- [Authors and signatures](#authors-and-signatures)
- [License](#license)

## Overview

Low-level security decisions are easier to understand when their effects on memory, registers, and flags are visible. This project provides a controlled environment for comparing permitted requests with requests that violate a defined policy.

The monitor checks the requested operation, address or vector, current privilege mode, and relevant register baselines. It returns **ALLOWED**, **BLOCKED**, or **DETECTED**, then records the outcome and updates the interface.

Developed for **Computer Organization & Assembly Language (COAL)** at **Khawaja Fareed University of Engineering and Information Technology (KFUEIT), Rahim Yar Khan**.

## Features

| Area | Implementation |
| --- | --- |
| Desktop interface | Dark Tkinter dashboard, operation tabs, live state, and detailed event selection. |
| CPU registers | AX, BX, CX, DX, SP, CS, DS, and IP displayed in hexadecimal. |
| Flags | Virtual FLAGS word and CF, ZF, and IF indicators. |
| Memory | Interactive 256-byte map, byte reads/writes, protected region, and bounds checking. |
| Access control | USER and SUPERVISOR modes with different permissions. |
| Register integrity | Unexpected SP, CS, and DS changes detected and restored. |
| Interrupt policy | Vector allowlist and SUPERVISOR-only requests. |
| Privileged operations | Virtual CLI/STI requests checked before IF is changed. |
| Guided presentation | 18 scenarios, speed selection, pause/resume, single stepping, and reset. |
| Audit records | Timestamped events, counters, CSV export, and complete JSON snapshots. |
| Verification | Core policy tests, scenario/export checks, and tests using actual Tk widgets. |

## Quick start

### Requirements

- **Python 3.** The supplied verification record uses Python 3.12.16.
- **Tkinter/Tcl/Tk** and a graphical desktop session for the GUI.
- The files in this repository downloaded or extracted into a local directory.

The application uses Python's standard library. There is no `pip install` step. Terminal mode can run without Tkinter or a graphical display.

Open a terminal in the directory containing `simulation.py` and `README.md`.

### Windows PowerShell or CMD

```powershell
# Confirm that the Python launcher is available
py -3 --version

# Open the desktop application
py -3 .\simulation.py
```

If the launcher is unavailable but the `python` command is configured:

```powershell
python .\simulation.py
```

Alternatively, double-click **START_SIMULATION.bat** after extracting the project. The launcher changes to its own directory before starting Python.

### Linux or macOS

```bash
python3 --version
python3 simulation.py
```

These commands require Tkinter to be available to the selected Python interpreter. Check it with `py -3 -m tkinter` on Windows or `python3 -m tkinter` on Linux/macOS.

### Run in the terminal

```powershell
py -3 .\simulation.py --demo
```

```bash
python3 simulation.py --demo
```

Both commands run all 18 guided scenarios and exit without opening a window. Use `--help` to see the available command-line option.

## Screenshots

**Completed guided demonstration**

![Completed 18-step demonstration showing 9 allowed events, 6 blocked events, 3 restored register anomalies, and 9 alerts](assets/dashboard_complete.png)

The captures show the delivered application running in the Linux verification environment. Window fonts and decorations may differ on Windows.

## Architecture

The application separates state and policy decisions from desktop controls.

| Component | Responsibility |
| --- | --- |
| `HardwareMonitor` | Stores registers, flags, memory, mode, counters, and events; applies access and integrity checks. |
| `DemoRunner` | Executes the predefined scenarios through the same methods used by manual controls. |
| `SimulationApp` | Handles Tkinter widgets, numeric inputs, timers, state rendering, and file dialogs. |
| `write_evidence()` | Writes an exclusive new JSON or CSV file containing the session evidence. |
| `example_monitor.py` | Demonstrates direct use of the monitor from Python without the GUI. |

```mermaid
flowchart TD
    A["Manual controls or guided scenario"] --> B["HardwareMonitor policy decision"]
    B --> C["ALLOWED: apply operation"]
    B --> D["BLOCKED: reject request"]
    B --> E["DETECTED: restore register baseline"]
    C --> F["Update state, counters, and event log"]
    D --> F
    E --> F
    F --> G["Refresh dashboard or export evidence"]
```

Input-format errors are handled by the interface and do not create security events. Permission and integrity checks use explicit rules; the project does not use AI or a trained detection model.

## Security rules and CPU model

### Memory access

The memory array contains **256 bytes**, addressed from `0000h` to `00FFh`.

| Address range | Size | USER | SUPERVISOR |
| --- | --- | --- | --- |
| `0000h-007Fh` | 128 bytes | Read/write allowed | Read/write allowed |
| `0080h-00BFh` | 64 bytes | Read/write blocked | Read/write allowed |
| `00C0h-00FFh` | 64 bytes | Read/write allowed | Read/write allowed |
| Outside `0000h-00FFh` | Outside the model | Blocked | Blocked |

A denied write preserves the existing byte. A denied read does not load the protected byte into AX. Clicking a memory cell selects its address without performing a simulated CPU read.

### Interrupts and privileged operations

| Request | Policy |
| --- | --- |
| Interrupt `21h` or `60h` | Allowed in both modes. |
| Interrupt `13h` | Allowed only in SUPERVISOR mode. |
| Any other interrupt vector | Blocked in both modes. |
| CLI in USER mode | Blocked; virtual IF is unchanged. |
| STI in USER mode | Blocked; virtual IF is unchanged. |
| CLI in SUPERVISOR mode | Allowed; virtual IF becomes `0`. |
| STI in SUPERVISOR mode | Allowed; virtual IF becomes `1`. |

These are the project's configured policies. Requests do not execute BIOS/DOS services or deliver hardware interrupts. IF is a virtual state indicator; changing it does not disable the model's interrupt permission checks.

### Registers

| Register | Initial value | Model behavior |
| --- | --- | --- |
| AX | `0000h` | Receives the byte returned by an allowed memory read. |
| BX | `0000h` | Records the attempted memory address, including a denied request. |
| CX | `0000h` | Tracks the event count modulo 65536; maintained automatically. |
| DX | `0000h` | Records the requested interrupt vector. |
| SP | `FF00h` | Integrity baseline; unexpected changes are restored. |
| CS | `1000h` | Integrity baseline; unexpected changes are restored. |
| DS | `2000h` | Integrity baseline; unexpected changes are restored. |
| IP | `0100h` | Advances once per event modulo 65536; maintained automatically. |

SP, CS, and DS are checked in both USER and SUPERVISOR modes. CX and IP cannot be edited manually.

### Flags and decisions

| Indicator | Meaning in this model |
| --- | --- |
| CF | `1` after BLOCKED/DETECTED; `0` after ALLOWED. This is a project-specific decision convention. |
| ZF | Set when an allowed memory read returns zero; cleared for a nonzero read. Other operations preserve it. |
| IF | Cleared or set by permitted virtual CLI/STI requests. |
| ALLOWED | The requested model operation passed its policy check. |
| BLOCKED | The request was rejected by bounds, privilege, or interrupt rules. |
| DETECTED | An unexpected critical-register value was identified and the baseline restored. |

## Manual demonstration guide

All numeric GUI inputs are hexadecimal. In the following examples, `0090` is an address and `AA` is a byte value.

### 1. Compare protected-memory permissions

1. Click **Reset** and keep the mode set to **USER**.
2. Open **Memory**. Enter address `0090` and byte value `AA`.
3. Click **Write**. The result is **BLOCKED**, and the byte remains unchanged.
4. Change the mode to **SUPERVISOR** and click **Write** again.
5. The result is **ALLOWED**. Click **Read** to load the stored byte into AX, displayed as `00AA`.

### 2. Detect and restore a register change

1. Open **Registers** and select **SP**.
2. Enter `0004` under **New value**.
3. Click **Apply Register Change**.
4. The result is **DETECTED**; SP returns to its baseline, `FF00`.

### 3. Check interrupt authorization

1. Select **USER**, open **Interrupts**, and enter `13` under **Vector**.
2. Click **Request Interrupt**. The request is **BLOCKED**.
3. Select **SUPERVISOR** and repeat the same request. It is **ALLOWED**.

### 4. Check virtual privileged operations

1. Select **USER** and open **Privilege**. A CLI request is blocked and IF is preserved.
2. Select **SUPERVISOR** and click **CLI**. The virtual IF indicator becomes `0`.
3. Click **STI**. The virtual IF indicator becomes `1`.

### Presentation controls

| Control | Behavior |
| --- | --- |
| Run Full Demo | Starts a fresh sequence or resumes one that is paused. |
| Next Step | Executes one guided scenario. |
| Pause | Cancels the pending timer while preserving the current state. |
| Demo speed | Chooses Slow, Normal, or Fast timing. |
| Reset | Restores initial state and clears the current in-memory log. |
| Event selection | Shows the full detail of the selected event. |

Manual operations end the guided sequence; a subsequent guided run starts clean. Export current evidence before resetting or starting a fresh run if you want to retain it.

## Guided demo and expected results

Click **Run Full Demo** or use terminal mode to run the predefined 18 scenarios.

```text
18 events | 9 allowed | 6 blocked | 3 detected/restored | 9 alerts
```

| Measure | Expected value |
| --- | --- |
| Total events | 18 |
| Allowed | 9 |
| Blocked | 6 |
| Detected and restored | 3 |
| Alerts | 9 |

Alerts include both blocked and detected events: `6 + 3 = 9`. Mode changes do not add events.

The final state includes SUPERVISOR mode, `AX=00AAh`, `CX=0012h`, `IP=0112h`, `memory[0020h]=2Ah`, `memory[0090h]=AAh`, the original SP/CS/DS baselines, and `IF=1`.

These counts apply to the complete guided demo. The manual walkthrough and Python example below produce their own event totals.

## Python code examples

The complete application source, including the GUI and security model, is in **[simulation.py](simulation.py)**. The following examples use its public methods directly.

### Call the monitor from Python

Save this snippet as a Python file beside `simulation.py`, or use it in a Python session opened from the project directory.

```python
from simulation import HardwareMonitor

monitor = HardwareMonitor()  # Starts in USER mode

event = monitor.write_memory(0x90, 0xAA)
print(event["decision"])  # BLOCKED

monitor.set_mode("SUPERVISOR")
event = monitor.write_memory(0x90, 0xAA)
print(event["decision"])  # ALLOWED

monitor.read_memory(0x90)
print(f"{monitor.registers['AX']:04X}")  # 00AA

event = monitor.change_register("SP", 0x0004)
print(event["decision"])  # DETECTED
print(f"{monitor.registers['SP']:04X}")  # FF00
```

### Run all guided scenarios programmatically

```python
from simulation import HardwareMonitor, run_demo

state = run_demo(HardwareMonitor(), verbose=False)
print(state["counts"])
```

Expected output:

```text
{'total': 18, 'allowed': 9, 'blocked': 6, 'detected': 3, 'alerts': 9}
```

### Run the complete API example

The included **[example_monitor.py](example_monitor.py)** demonstrates memory permissions, register restoration, interrupt checks, CLI/STI, and evidence export without opening the GUI.

```powershell
py -3 .\example_monitor.py
```

On Linux/macOS, use `python3 example_monitor.py`. The script performs eight requests and saves new JSON and CSV files inside `evidence/`. This directory is excluded from Git tracking by the included `.gitignore`.

<details>
<summary><strong>View the complete runnable example</strong></summary>

```python
"""Run policy examples and export their results without opening the GUI.

Run from the project folder: py -3 example_monitor.py
"""

from datetime import datetime
from pathlib import Path

from simulation import HardwareMonitor, write_evidence


def main():
    monitor = HardwareMonitor()

    def show(label, event):
        print("{}: {}".format(label, event["decision"]))

    show("USER protected write", monitor.write_memory(0x90, 0xAA))

    monitor.set_mode("SUPERVISOR")
    show("SUPERVISOR protected write", monitor.write_memory(0x90, 0xAA))
    show("SUPERVISOR protected read", monitor.read_memory(0x90))
    print("AX after read: {:04X}".format(monitor.registers["AX"]))

    show("Unexpected SP change", monitor.change_register("SP", 0x0004))
    print("SP after restore: {:04X}".format(monitor.registers["SP"]))

    monitor.set_mode("USER")
    show("USER interrupt 13h", monitor.request_interrupt(0x13))
    monitor.set_mode("SUPERVISOR")
    show("SUPERVISOR interrupt 13h", monitor.request_interrupt(0x13))

    show("SUPERVISOR CLI", monitor.privileged_operation("CLI"))
    print("IF after CLI: {}".format(int(bool(monitor.flags & 0x200))))
    show("SUPERVISOR STI", monitor.privileged_operation("STI"))
    print("IF after STI: {}".format(int(bool(monitor.flags & 0x200))))
    print("Event counts:", monitor.counts)

    destination = Path("evidence")
    destination.mkdir(exist_ok=True)
    stamp = datetime.now().strftime("%Y%m%d_%H%M%S_%f")
    for kind in ("json", "csv"):
        path = destination / "Project30_API_{}.{}".format(stamp, kind)
        write_evidence(monitor, path, kind)
        print("Saved:", path)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

</details>

<details>
<summary><strong>View the memory permission check from HardwareMonitor</strong></summary>

This is an excerpt from the class in `simulation.py`; it is not a separate standalone program.

```python
def memory_check(self, address):
    self.require_integer(address, "Address")
    self.registers["BX"] = address & 0xFFFF
    if not 0 <= address < self.MEMORY_SIZE:
        return self.record("BLOCKED", "Address is outside virtual memory.", address)
    if self.PROTECTED_START <= address <= self.PROTECTED_END and self.mode == "USER":
        return self.record("BLOCKED", "USER access to protected memory rejected.", address)
    return None
```

</details>

## Evidence export

| Format | Contents |
| --- | --- |
| CSV | Every session event, with `number`, `time`, `mode`, `decision`, `message`, and `detail`. |
| JSON | Project/scope labels, registers, flags, memory bytes, mode, counters, and every session event. |

Click **Save CSV** or **Save JSON** in the desktop window. Export pauses an automatic demo before taking the snapshot. Existing files are preserved, so choose a new filename for each export.

Export is also available directly from Python:

```python
from datetime import datetime
from pathlib import Path
from simulation import HardwareMonitor, run_demo, write_evidence

monitor = HardwareMonitor()
run_demo(monitor, verbose=False)

destination = Path("evidence")
destination.mkdir(exist_ok=True)
stamp = datetime.now().strftime("%Y%m%d_%H%M%S_%f")

write_evidence(monitor, destination / f"session_{stamp}.json", "json")
write_evidence(monitor, destination / f"session_{stamp}.csv", "csv")
```

Example event from the supplied full-demo JSON export:

```json
{
  "number": 4,
  "time": "2026-12-12T23:55:46",
  "mode": "USER",
  "decision": "BLOCKED",
  "message": "USER access to protected memory rejected.",
  "detail": 144
}
```

Complete generated samples are included as **[session.json](docs/examples/session.json)** and **[events.csv](docs/examples/events.csv)**. Reset or a new guided run clears the in-memory session; previously exported files remain available.

## Tests and verification

Run the supplied standard-library tests from the repository root.

**Windows:**

```powershell
py -3 -m unittest discover -s tests -v
```

**Linux/macOS:**

```bash
python3 -m unittest discover -s tests -v
```

The supplied **[VERIFICATION.txt](VERIFICATION.txt)** records **25 passing tests, with no skipped tests**, on Linux with Python 3.12.16 and a virtual desktop display. Native Windows execution was not part of that recorded verification.

| Test area | Coverage |
| --- | --- |
| Core policy | Protected memory, bounds, interrupts, CLI/STI, register restoration, flags, counters, and reset. |
| Scenarios and export | All guided decisions, terminal operation, complete JSON/CSV export, and existing-file preservation. |
| Desktop integration | Actual Tk widgets, manual buttons, timers, pause/resume, stepping, memory selection, event details, and displayed state. |

Desktop checks require Tkinter and a graphical display; they are skipped if those requirements are unavailable. Run just the core monitor tests when a display is unavailable:

```powershell
py -3 -m unittest discover -s tests -p test_monitor.py -v
```

Use `python3` in place of `py -3` on Linux/macOS. The recorded terminal output is available in **[DEMO_OUTPUT.txt](DEMO_OUTPUT.txt)**.

## Repository layout

| Path | Purpose |
| --- | --- |
| [README.md](README.md) | Project overview, setup, demonstrations, examples, and reference. |
| [simulation.py](simulation.py) | Complete application and monitor source. |
| [example_monitor.py](example_monitor.py) | Runnable API example with evidence export. |
| [START_SIMULATION.bat](START_SIMULATION.bat) | Windows launcher. |
| [START_HERE.txt](START_HERE.txt) | Roman Urdu setup and demonstration instructions. |
| [tests/test_monitor.py](tests/test_monitor.py) | Core policy tests. |
| [tests/test_desktop.py](tests/test_desktop.py) | Scenario/export and desktop integration tests. |
| [assets/](assets/) | Actual application screenshots used by this README. |
| [docs/](docs/) | Project report, easy Roman Urdu guide, and sample exports. |
| [VERIFICATION.txt](VERIFICATION.txt) | Recorded verification environment and test output. |
| [DEMO_OUTPUT.txt](DEMO_OUTPUT.txt) | Recorded guided terminal demonstration. |
| [.gitignore](.gitignore) | Excludes Python caches, local environments, and generated evidence. |

Keep this layout when uploading the project so that screenshot, source, and documentation links resolve correctly.

## Troubleshooting

| Issue | Action |
| --- | --- |
| `py` is not recognized | Use `python` if configured, or install Python 3 and reopen the terminal. |
| `python` is not found | Confirm Python is installed and that the terminal can locate the intended interpreter. |
| Tkinter is missing | Install/enable Tcl/Tk support for the Python interpreter running the application. Verify with `-m tkinter`. |
| The desktop window cannot open | Run in a graphical desktop session, or use `--demo` for terminal output. |
| The batch file or Python script cannot be found | Extract the ZIP fully and open the directory that actually contains `simulation.py`. |
| Numeric input is rejected | Use hexadecimal values: addresses such as `0090`, bytes such as `AA`, and register values such as `0004`. |
| Export refuses a filename | Choose a new filename or a writable destination; existing files are not overwritten. |
| Counters differ from the README | Reset or start a complete guided run; manual actions produce separate totals. |

## Documentation

- **[Project report](docs/Project_Report.pdf):** formal documentation covering objectives, design, policies, implementation, results, and limitations.
- **[Easy Roman Urdu guide](docs/Roman_Urdu_Guide.pdf):** simple explanations, click-by-click demonstrations, exhibition speech, and viva answers.
- **[START_HERE.txt](START_HERE.txt):** setup and presentation instructions supplied with the application.

## Roadmap

The following are proposed extensions, not features of the current implementation:

- Configurable memory regions and interrupt policies.
- Authentication for administrative controls.
- Persistent audit records across application sessions.
- Context-aware critical-register baselines.
- A more detailed CPU, instruction, and stack model.
- A separately developed and verified assembly or emulator backend.

## Contributing

For a bug report, include the Python version, operating system, launch command, steps to reproduce, and expected/observed results. Attach an exported event record when it helps explain a policy or state issue.

For code changes, describe the resulting behavior, keep the implementation and documentation consistent, and run the tests relevant to the change. Changes to policy rules should include meaningful tests for both permitted and rejected requests.

## Model boundaries

| Area | Current boundary |
| --- | --- |
| Host hardware | Registers and memory belong to the simulation; host CPU/kernel state is not inspected. |
| CPU execution | No x86 instruction decoding, segment translation, stack execution, or asynchronous interrupt delivery. |
| Critical registers | SP/CS/DS are fixed integrity markers, not addresses into the 256-byte memory array. |
| Privilege modes | Operator-selected demonstration modes without authentication. |
| Memory display | Observer view can show protected bytes; simulated CPU reads/writes still require permission. |
| Evaluation | Tests establish conformance to configured rules; no malware detection accuracy or hardware performance claim is made. |

## Authors and signatures

**Project team - Department of Cyber Security, KFUEIT, Rahim Yar Khan**

| Typed author signature | Registration number |
| --- | --- |
| ***Danish Javid*** | CSEC231102103 |
| ***Fatima Javid*** | CSEC231102058 |

**Course:** Computer Organization & Assembly Language (COAL)  
**Project:** 30 - Hardware-Level Security Monitoring System  
**University:** Khawaja Fareed University of Engineering and Information Technology.



<p>
  <kbd>Python 3</kbd>
  <kbd>Tkinter Desktop</kbd>
  <kbd>18 Guided Scenarios</kbd>
  <kbd>CSV and JSON Export</kbd>
  <kbd>COAL Project 30</kbd>
</p>


 **Project scope:** This application operates on its own virtual CPU model. It is an educational demonstration of security policies; it does not inspect the host processor or enforce operating-system permissions.

## Contents

- [Overview](#overview)
- [Features](#features)
- [Quick start](#quick-start)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Security rules and CPU model](#security-rules-and-cpu-model)
- [Manual demonstration guide](#manual-demonstration-guide)
- [Guided demo and expected results](#guided-demo-and-expected-results)
- [Python code examples](#python-code-examples)
- [Evidence export](#evidence-export)
- [Tests and verification](#tests-and-verification)
- [Repository layout](#repository-layout)
- [Troubleshooting](#troubleshooting)
- [Documentation](#documentation)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Model boundaries](#model-boundaries)
- [Authors and signatures](#authors-and-signatures)
- [License](#license)

## Overview

Low-level security decisions are easier to understand when their effects on memory, registers, and flags are visible. This project provides a controlled environment for comparing permitted requests with requests that violate a defined policy.

The monitor checks the requested operation, address or vector, current privilege mode, and relevant register baselines. It returns **ALLOWED**, **BLOCKED**, or **DETECTED**, then records the outcome and updates the interface.

Developed for **Computer Organization & Assembly Language (COAL)** at **Khawaja Fareed University of Engineering and Information Technology (KFUEIT), Rahim Yar Khan**.

## Features

| Area | Implementation |
| --- | --- |
| Desktop interface | Dark Tkinter dashboard, operation tabs, live state, and detailed event selection. |
| CPU registers | AX, BX, CX, DX, SP, CS, DS, and IP displayed in hexadecimal. |
| Flags | Virtual FLAGS word and CF, ZF, and IF indicators. |
| Memory | Interactive 256-byte map, byte reads/writes, protected region, and bounds checking. |
| Access control | USER and SUPERVISOR modes with different permissions. |
| Register integrity | Unexpected SP, CS, and DS changes detected and restored. |
| Interrupt policy | Vector allowlist and SUPERVISOR-only requests. |
| Privileged operations | Virtual CLI/STI requests checked before IF is changed. |
| Guided presentation | 18 scenarios, speed selection, pause/resume, single stepping, and reset. |
| Audit records | Timestamped events, counters, CSV export, and complete JSON snapshots. |
| Verification | Core policy tests, scenario/export checks, and tests using actual Tk widgets. |

## Quick start

### Requirements

- **Python 3.** The supplied verification record uses Python 3.12.16.
- **Tkinter/Tcl/Tk** and a graphical desktop session for the GUI.
- The files in this repository downloaded or extracted into a local directory.

The application uses Python's standard library. There is no `pip install` step. Terminal mode can run without Tkinter or a graphical display.

Open a terminal in the directory containing `simulation.py` and `README.md`.

### Windows PowerShell or CMD

```powershell
# Confirm that the Python launcher is available
py -3 --version

# Open the desktop application
py -3 .\simulation.py
```

If the launcher is unavailable but the `python` command is configured:

```powershell
python .\simulation.py
```

Alternatively, double-click **START_SIMULATION.bat** after extracting the project. The launcher changes to its own directory before starting Python.

### Linux or macOS

```bash
python3 --version
python3 simulation.py
```

These commands require Tkinter to be available to the selected Python interpreter. Check it with `py -3 -m tkinter` on Windows or `python3 -m tkinter` on Linux/macOS.

### Run in the terminal

```powershell
py -3 .\simulation.py --demo
```

```bash
python3 simulation.py --demo
```

Both commands run all 18 guided scenarios and exit without opening a window. Use `--help` to see the available command-line option.

## Screenshots

**Completed guided demonstration**

![Completed 18-step demonstration showing 9 allowed events, 6 blocked events, 3 restored register anomalies, and 9 alerts](assets/dashboard_complete.png)

The captures show the delivered application running in the Linux verification environment. Window fonts and decorations may differ on Windows.

## Architecture

The application separates state and policy decisions from desktop controls.

| Component | Responsibility |
| --- | --- |
| `HardwareMonitor` | Stores registers, flags, memory, mode, counters, and events; applies access and integrity checks. |
| `DemoRunner` | Executes the predefined scenarios through the same methods used by manual controls. |
| `SimulationApp` | Handles Tkinter widgets, numeric inputs, timers, state rendering, and file dialogs. |
| `write_evidence()` | Writes an exclusive new JSON or CSV file containing the session evidence. |
| `example_monitor.py` | Demonstrates direct use of the monitor from Python without the GUI. |

```mermaid
flowchart TD
    A["Manual controls or guided scenario"] --> B["HardwareMonitor policy decision"]
    B --> C["ALLOWED: apply operation"]
    B --> D["BLOCKED: reject request"]
    B --> E["DETECTED: restore register baseline"]
    C --> F["Update state, counters, and event log"]
    D --> F
    E --> F
    F --> G["Refresh dashboard or export evidence"]
```

Input-format errors are handled by the interface and do not create security events. Permission and integrity checks use explicit rules; the project does not use AI or a trained detection model.

## Security rules and CPU model

### Memory access

The memory array contains **256 bytes**, addressed from `0000h` to `00FFh`.

| Address range | Size | USER | SUPERVISOR |
| --- | --- | --- | --- |
| `0000h-007Fh` | 128 bytes | Read/write allowed | Read/write allowed |
| `0080h-00BFh` | 64 bytes | Read/write blocked | Read/write allowed |
| `00C0h-00FFh` | 64 bytes | Read/write allowed | Read/write allowed |
| Outside `0000h-00FFh` | Outside the model | Blocked | Blocked |

A denied write preserves the existing byte. A denied read does not load the protected byte into AX. Clicking a memory cell selects its address without performing a simulated CPU read.

### Interrupts and privileged operations

| Request | Policy |
| --- | --- |
| Interrupt `21h` or `60h` | Allowed in both modes. |
| Interrupt `13h` | Allowed only in SUPERVISOR mode. |
| Any other interrupt vector | Blocked in both modes. |
| CLI in USER mode | Blocked; virtual IF is unchanged. |
| STI in USER mode | Blocked; virtual IF is unchanged. |
| CLI in SUPERVISOR mode | Allowed; virtual IF becomes `0`. |
| STI in SUPERVISOR mode | Allowed; virtual IF becomes `1`. |

These are the project's configured policies. Requests do not execute BIOS/DOS services or deliver hardware interrupts. IF is a virtual state indicator; changing it does not disable the model's interrupt permission checks.

### Registers

| Register | Initial value | Model behavior |
| --- | --- | --- |
| AX | `0000h` | Receives the byte returned by an allowed memory read. |
| BX | `0000h` | Records the attempted memory address, including a denied request. |
| CX | `0000h` | Tracks the event count modulo 65536; maintained automatically. |
| DX | `0000h` | Records the requested interrupt vector. |
| SP | `FF00h` | Integrity baseline; unexpected changes are restored. |
| CS | `1000h` | Integrity baseline; unexpected changes are restored. |
| DS | `2000h` | Integrity baseline; unexpected changes are restored. |
| IP | `0100h` | Advances once per event modulo 65536; maintained automatically. |

SP, CS, and DS are checked in both USER and SUPERVISOR modes. CX and IP cannot be edited manually.

### Flags and decisions

| Indicator | Meaning in this model |
| --- | --- |
| CF | `1` after BLOCKED/DETECTED; `0` after ALLOWED. This is a project-specific decision convention. |
| ZF | Set when an allowed memory read returns zero; cleared for a nonzero read. Other operations preserve it. |
| IF | Cleared or set by permitted virtual CLI/STI requests. |
| ALLOWED | The requested model operation passed its policy check. |
| BLOCKED | The request was rejected by bounds, privilege, or interrupt rules. |
| DETECTED | An unexpected critical-register value was identified and the baseline restored. |

## Manual demonstration guide

All numeric GUI inputs are hexadecimal. In the following examples, `0090` is an address and `AA` is a byte value.

### 1. Compare protected-memory permissions

1. Click **Reset** and keep the mode set to **USER**.
2. Open **Memory**. Enter address `0090` and byte value `AA`.
3. Click **Write**. The result is **BLOCKED**, and the byte remains unchanged.
4. Change the mode to **SUPERVISOR** and click **Write** again.
5. The result is **ALLOWED**. Click **Read** to load the stored byte into AX, displayed as `00AA`.

### 2. Detect and restore a register change

1. Open **Registers** and select **SP**.
2. Enter `0004` under **New value**.
3. Click **Apply Register Change**.
4. The result is **DETECTED**; SP returns to its baseline, `FF00`.

### 3. Check interrupt authorization

1. Select **USER**, open **Interrupts**, and enter `13` under **Vector**.
2. Click **Request Interrupt**. The request is **BLOCKED**.
3. Select **SUPERVISOR** and repeat the same request. It is **ALLOWED**.

### 4. Check virtual privileged operations

1. Select **USER** and open **Privilege**. A CLI request is blocked and IF is preserved.
2. Select **SUPERVISOR** and click **CLI**. The virtual IF indicator becomes `0`.
3. Click **STI**. The virtual IF indicator becomes `1`.

### Presentation controls

| Control | Behavior |
| --- | --- |
| Run Full Demo | Starts a fresh sequence or resumes one that is paused. |
| Next Step | Executes one guided scenario. |
| Pause | Cancels the pending timer while preserving the current state. |
| Demo speed | Chooses Slow, Normal, or Fast timing. |
| Reset | Restores initial state and clears the current in-memory log. |
| Event selection | Shows the full detail of the selected event. |

Manual operations end the guided sequence; a subsequent guided run starts clean. Export current evidence before resetting or starting a fresh run if you want to retain it.

## Guided demo and expected results

Click **Run Full Demo** or use terminal mode to run the predefined 18 scenarios.

```text
18 events | 9 allowed | 6 blocked | 3 detected/restored | 9 alerts
```

| Measure | Expected value |
| --- | --- |
| Total events | 18 |
| Allowed | 9 |
| Blocked | 6 |
| Detected and restored | 3 |
| Alerts | 9 |

Alerts include both blocked and detected events: `6 + 3 = 9`. Mode changes do not add events.

The final state includes SUPERVISOR mode, `AX=00AAh`, `CX=0012h`, `IP=0112h`, `memory[0020h]=2Ah`, `memory[0090h]=AAh`, the original SP/CS/DS baselines, and `IF=1`.

These counts apply to the complete guided demo. The manual walkthrough and Python example below produce their own event totals.

## Python code examples

The complete application source, including the GUI and security model, is in **[simulation.py](simulation.py)**. The following examples use its public methods directly.

### Call the monitor from Python

Save this snippet as a Python file beside `simulation.py`, or use it in a Python session opened from the project directory.

```python
from simulation import HardwareMonitor

monitor = HardwareMonitor()  # Starts in USER mode

event = monitor.write_memory(0x90, 0xAA)
print(event["decision"])  # BLOCKED

monitor.set_mode("SUPERVISOR")
event = monitor.write_memory(0x90, 0xAA)
print(event["decision"])  # ALLOWED

monitor.read_memory(0x90)
print(f"{monitor.registers['AX']:04X}")  # 00AA

event = monitor.change_register("SP", 0x0004)
print(event["decision"])  # DETECTED
print(f"{monitor.registers['SP']:04X}")  # FF00
```

### Run all guided scenarios programmatically

```python
from simulation import HardwareMonitor, run_demo

state = run_demo(HardwareMonitor(), verbose=False)
print(state["counts"])
```

Expected output:

```text
{'total': 18, 'allowed': 9, 'blocked': 6, 'detected': 3, 'alerts': 9}
```

### Run the complete API example

The included **[example_monitor.py](example_monitor.py)** demonstrates memory permissions, register restoration, interrupt checks, CLI/STI, and evidence export without opening the GUI.

```powershell
py -3 .\example_monitor.py
```

On Linux/macOS, use `python3 example_monitor.py`. The script performs eight requests and saves new JSON and CSV files inside `evidence/`. This directory is excluded from Git tracking by the included `.gitignore`.

<details>
<summary><strong>View the complete runnable example</strong></summary>

```python
"""Run policy examples and export their results without opening the GUI.

Run from the project folder: py -3 example_monitor.py
"""

from datetime import datetime
from pathlib import Path

from simulation import HardwareMonitor, write_evidence


def main():
    monitor = HardwareMonitor()

    def show(label, event):
        print("{}: {}".format(label, event["decision"]))

    show("USER protected write", monitor.write_memory(0x90, 0xAA))

    monitor.set_mode("SUPERVISOR")
    show("SUPERVISOR protected write", monitor.write_memory(0x90, 0xAA))
    show("SUPERVISOR protected read", monitor.read_memory(0x90))
    print("AX after read: {:04X}".format(monitor.registers["AX"]))

    show("Unexpected SP change", monitor.change_register("SP", 0x0004))
    print("SP after restore: {:04X}".format(monitor.registers["SP"]))

    monitor.set_mode("USER")
    show("USER interrupt 13h", monitor.request_interrupt(0x13))
    monitor.set_mode("SUPERVISOR")
    show("SUPERVISOR interrupt 13h", monitor.request_interrupt(0x13))

    show("SUPERVISOR CLI", monitor.privileged_operation("CLI"))
    print("IF after CLI: {}".format(int(bool(monitor.flags & 0x200))))
    show("SUPERVISOR STI", monitor.privileged_operation("STI"))
    print("IF after STI: {}".format(int(bool(monitor.flags & 0x200))))
    print("Event counts:", monitor.counts)

    destination = Path("evidence")
    destination.mkdir(exist_ok=True)
    stamp = datetime.now().strftime("%Y%m%d_%H%M%S_%f")
    for kind in ("json", "csv"):
        path = destination / "Project30_API_{}.{}".format(stamp, kind)
        write_evidence(monitor, path, kind)
        print("Saved:", path)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

</details>

<details>
<summary><strong>View the memory permission check from HardwareMonitor</strong></summary>

This is an excerpt from the class in `simulation.py`; it is not a separate standalone program.

```python
def memory_check(self, address):
    self.require_integer(address, "Address")
    self.registers["BX"] = address & 0xFFFF
    if not 0 <= address < self.MEMORY_SIZE:
        return self.record("BLOCKED", "Address is outside virtual memory.", address)
    if self.PROTECTED_START <= address <= self.PROTECTED_END and self.mode == "USER":
        return self.record("BLOCKED", "USER access to protected memory rejected.", address)
    return None
```

</details>

## Evidence export

| Format | Contents |
| --- | --- |
| CSV | Every session event, with `number`, `time`, `mode`, `decision`, `message`, and `detail`. |
| JSON | Project/scope labels, registers, flags, memory bytes, mode, counters, and every session event. |

Click **Save CSV** or **Save JSON** in the desktop window. Export pauses an automatic demo before taking the snapshot. Existing files are preserved, so choose a new filename for each export.

Export is also available directly from Python:

```python
from datetime import datetime
from pathlib import Path
from simulation import HardwareMonitor, run_demo, write_evidence

monitor = HardwareMonitor()
run_demo(monitor, verbose=False)

destination = Path("evidence")
destination.mkdir(exist_ok=True)
stamp = datetime.now().strftime("%Y%m%d_%H%M%S_%f")

write_evidence(monitor, destination / f"session_{stamp}.json", "json")
write_evidence(monitor, destination / f"session_{stamp}.csv", "csv")
```

Example event from the supplied full-demo JSON export:

```json
{
  "number": 4,
  "time": "2026-12-12T23:55:46",
  "mode": "USER",
  "decision": "BLOCKED",
  "message": "USER access to protected memory rejected.",
  "detail": 144
}
```

Complete generated samples are included as **[session.json](docs/examples/session.json)** and **[events.csv](docs/examples/events.csv)**. Reset or a new guided run clears the in-memory session; previously exported files remain available.

## Tests and verification

Run the supplied standard-library tests from the repository root.

**Windows:**

```powershell
py -3 -m unittest discover -s tests -v
```

**Linux/macOS:**

```bash
python3 -m unittest discover -s tests -v
```

The supplied **[VERIFICATION.txt](VERIFICATION.txt)** records **25 passing tests, with no skipped tests**, on Linux with Python 3.12.16 and a virtual desktop display. Native Windows execution was not part of that recorded verification.

| Test area | Coverage |
| --- | --- |
| Core policy | Protected memory, bounds, interrupts, CLI/STI, register restoration, flags, counters, and reset. |
| Scenarios and export | All guided decisions, terminal operation, complete JSON/CSV export, and existing-file preservation. |
| Desktop integration | Actual Tk widgets, manual buttons, timers, pause/resume, stepping, memory selection, event details, and displayed state. |

Desktop checks require Tkinter and a graphical display; they are skipped if those requirements are unavailable. Run just the core monitor tests when a display is unavailable:

```powershell
py -3 -m unittest discover -s tests -p test_monitor.py -v
```

Use `python3` in place of `py -3` on Linux/macOS. The recorded terminal output is available in **[DEMO_OUTPUT.txt](DEMO_OUTPUT.txt)**.

## Repository layout

| Path | Purpose |
| --- | --- |
| [README.md](README.md) | Project overview, setup, demonstrations, examples, and reference. |
| [simulation.py](simulation.py) | Complete application and monitor source. |
| [example_monitor.py](example_monitor.py) | Runnable API example with evidence export. |
| [START_SIMULATION.bat](START_SIMULATION.bat) | Windows launcher. |
| [START_HERE.txt](START_HERE.txt) | Roman Urdu setup and demonstration instructions. |
| [tests/test_monitor.py](tests/test_monitor.py) | Core policy tests. |
| [tests/test_desktop.py](tests/test_desktop.py) | Scenario/export and desktop integration tests. |
| [assets/](assets/) | Actual application screenshots used by this README. |
| [docs/](docs/) | Project report, easy Roman Urdu guide, and sample exports. |
| [VERIFICATION.txt](VERIFICATION.txt) | Recorded verification environment and test output. |
| [DEMO_OUTPUT.txt](DEMO_OUTPUT.txt) | Recorded guided terminal demonstration. |
| [.gitignore](.gitignore) | Excludes Python caches, local environments, and generated evidence. |

Keep this layout when uploading the project so that screenshot, source, and documentation links resolve correctly.

## Troubleshooting

| Issue | Action |
| --- | --- |
| `py` is not recognized | Use `python` if configured, or install Python 3 and reopen the terminal. |
| `python` is not found | Confirm Python is installed and that the terminal can locate the intended interpreter. |
| Tkinter is missing | Install/enable Tcl/Tk support for the Python interpreter running the application. Verify with `-m tkinter`. |
| The desktop window cannot open | Run in a graphical desktop session, or use `--demo` for terminal output. |
| The batch file or Python script cannot be found | Extract the ZIP fully and open the directory that actually contains `simulation.py`. |
| Numeric input is rejected | Use hexadecimal values: addresses such as `0090`, bytes such as `AA`, and register values such as `0004`. |
| Export refuses a filename | Choose a new filename or a writable destination; existing files are not overwritten. |
| Counters differ from the README | Reset or start a complete guided run; manual actions produce separate totals. |

## Documentation

- **[Project report](docs/Project_Report.pdf):** formal documentation covering objectives, design, policies, implementation, results, and limitations.
- **[Easy Roman Urdu guide](docs/Roman_Urdu_Guide.pdf):** simple explanations, click-by-click demonstrations, exhibition speech, and viva answers.
- **[START_HERE.txt](START_HERE.txt):** setup and presentation instructions supplied with the application.

## Roadmap

The following are proposed extensions, not features of the current implementation:

- Configurable memory regions and interrupt policies.
- Authentication for administrative controls.
- Persistent audit records across application sessions.
- Context-aware critical-register baselines.
- A more detailed CPU, instruction, and stack model.
- A separately developed and verified assembly or emulator backend.

## Contributing

For a bug report, include the Python version, operating system, launch command, steps to reproduce, and expected/observed results. Attach an exported event record when it helps explain a policy or state issue.

For code changes, describe the resulting behavior, keep the implementation and documentation consistent, and run the tests relevant to the change. Changes to policy rules should include meaningful tests for both permitted and rejected requests.

## Model boundaries

| Area | Current boundary |
| --- | --- |
| Host hardware | Registers and memory belong to the simulation; host CPU/kernel state is not inspected. |
| CPU execution | No x86 instruction decoding, segment translation, stack execution, or asynchronous interrupt delivery. |
| Critical registers | SP/CS/DS are fixed integrity markers, not addresses into the 256-byte memory array. |
| Privilege modes | Operator-selected demonstration modes without authentication. |
| Memory display | Observer view can show protected bytes; simulated CPU reads/writes still require permission. |
| Evaluation | Tests establish conformance to configured rules; no malware detection accuracy or hardware performance claim is made. |

## Authors and signatures

**Project team - Department of Cyber Security, KFUEIT, Rahim Yar Khan**

| Typed author signature | Registration number |
| --- | --- |
| ***Danish Javid*** | CSEC231102103 |
| ***Fatima Javid*** | CSEC231102058 |

**Course:** Computer Organization & Assembly Language (COAL)  
**Project:** 30 - Hardware-Level Security Monitoring System  
**University:** Khawaja Fareed University of Engineering and Information Technology.


