# Fault-Tolerant Cortex-M Firmware Runtime

## Project scope

This project will be a greenfield bare-metal Cortex-M4 firmware runtime validated on QEMU only.

It replaces the generic firmware recovery simulator with a purposeful implementation that demonstrates startup code, memory organization, exceptions, watchdogs, linker scripts, image validation, recovery behavior, and retained fault diagnostics.

The project must always be described as:

> Validated on an emulated Arm Cortex-M4 target using QEMU.
> The boot and application regions are logical partitions in QEMU-backed memory, not physical STM32 flash.

## 1. Recommended platform

Use QEMU's `mps2-an386` machine.

It provides:

- An emulated Arm Cortex-M4 processor.
- Armv7-M exception and vector-table behavior.
- Memory beginning at address `0x00000000`.
- CMSDK UART peripherals for observable test output.
- A CMSDK watchdog at `0x40008000`.
- A watchdog interrupt connected to NMI.
- Watchdog-triggered QEMU reset support.

QEMU officially identifies `mps2-an386` as its Cortex-M4 MPS2 model.
See the [QEMU MPS2 documentation](https://www.qemu.org/docs/master/system/arm/mps2.html).

The QEMU implementation maps SSRAM at `0x00000000`, working SRAM at `0x20000000`, UART0 at `0x40004000`, and the watchdog at `0x40008000`.
See the [QEMU MPS2 source](https://github.com/qemu/qemu/blob/master/hw/arm/mps2.c).

The watchdog raises an interrupt on its first expiration and requests a reset on its second expiration when reset is enabled.
See the [QEMU CMSDK watchdog source](https://github.com/qemu/qemu/blob/master/hw/watchdog/cmsdk-apb-watchdog.c).

### Current workstation status

The workspace currently has:

- QEMU 11.0.1.
- CMake 4.3.3.
- Ninja 1.13.2.
- An empty Git repository on an unborn `main` branch.

The Arm GNU cross-compiler is not currently installed.

## 2. Proposed firmware architecture

```text
Reset
  |
  v
Boot vector table and startup
  |
  +--> Validate retained fault record
  |
  +--> Validate application header and bounds
  |
  +--> Calculate application CRC
          |
          +--> Invalid --> Recovery command loop
          |
          +--> Valid --> Configure watchdog
                          |
                          +--> Relocate VTOR
                          +--> Load application MSP
                          +--> Branch to application reset handler
```

The repository will produce three principal artifacts:

- `boot.elf` and `boot.bin`.
- `application.elf` and `application.bin`.
- `firmware.bin`, containing the bootloader, application header, and application payload.

A host-side packaging utility will generate the application header, calculate the CRC, and assemble the final image.

## 3. Proposed memory map

QEMU exposes RAM in these locations, but the linker scripts and build system will treat the low-address region as logical nonvolatile image storage.

| Region | Start | End | Size | Purpose |
|---|---:|---:|---:|---|
| Boot image | `0x00000000` | `0x0000FFFF` | 64 KiB | Boot vectors, startup, validation, recovery |
| Application header | `0x00010000` | `0x000100FF` | 256 B | Metadata and CRC |
| Application image | `0x00010100` | `0x000FFFFF` | About 960 KiB | Application vectors, text, and constants |
| Runtime RAM | `0x20000000` | `0x2003EFFF` | 252 KiB | Stack, data, BSS, heap if enabled |
| Retained RAM | `0x2003F000` | `0x2003FFFF` | 4 KiB | Previous fault and reset information |

Both linker scripts will contain assertions preventing sections from crossing their assigned boundaries.

The retained region will be placed in a `.noinit` section and excluded from normal startup clearing.

Retention applies across emulated system resets while the QEMU process remains alive.

It is not persistent across terminating and restarting QEMU.

## 4. Application image format

The fixed-size application header should include:

- Image magic.
- Header format version.
- Firmware semantic version or build identifier.
- Header length.
- Payload length.
- Vector-table address.
- Entry-point address.
- CRC algorithm identifier.
- Payload CRC.
- Header CRC or equivalent metadata-integrity check.
- Reserved fields for format evolution.

Use a precisely documented CRC-32 variant, preferably CRC-32/ISO-HDLC.

The packager and firmware must share known-vector tests so parameters such as initial value, reflection, and final XOR cannot diverge.

CRC validation should cover the exact application payload beginning with its vector table.

CRC detects accidental corruption.

It does not authenticate an image, so signed firmware and secure boot should be documented as future work rather than implied by this project.

Before accepting the application, the bootloader must validate:

- Header magic and version.
- Header integrity.
- Nonzero and bounded payload length.
- Integer-overflow-safe address calculations.
- Payload entirely contained in the application region.
- Initial stack pointer located inside permitted RAM.
- Stack alignment.
- Reset handler Thumb bit.
- Reset handler address located inside the validated application payload.
- Payload CRC.

## 5. Repository organization

The final repository should approximately follow this structure:

```text
.
|-- CMakeLists.txt
|-- CMakePresets.json
|-- cmake/
|   `-- arm-none-eabi-toolchain.cmake
|-- firmware/
|   |-- boot/
|   |   |-- startup/
|   |   |-- recovery/
|   |   |-- validation/
|   |   `-- fault/
|   |-- application/
|   |-- common/
|   `-- platform/
|       `-- qemu_mps2_an386/
|-- linker/
|   |-- boot.ld
|   `-- application.ld
|-- tools/
|   |-- package_image.py
|   `-- run_qemu.py
|-- tests/
|   |-- unit/
|   |-- integration/
|   |-- e2e/
|   `-- fixtures/
|-- docs/
|   |-- architecture.md
|   |-- memory-map.md
|   |-- image-format.md
|   |-- fault-handling.md
|   `-- validation-report.md
`-- .github/
    `-- workflows/
```

## 6. Staged implementation plan

### Stage 0: Repository and engineering controls

Estimated time: 0.5 day.

1. Initialize the remote repository with a minimal provider-generated first commit.
2. Protect `main` before development begins.
3. Require pull requests, successful CI, and at least one review before merging.
4. Disable direct pushes and force-pushes to `main`.
5. Create issue templates and a concise definition of done.
6. Establish formatting, warnings, test, and documentation expectations.
7. Add an E2E test specification before implementing firmware behavior.
8. Document that generated changelogs must never be edited manually.

Suggested branch:

```text
chore/project-bootstrap
```

Suggested first PR:

```text
chore: establish firmware repository and quality gates
```

Acceptance criteria:

- Repository protections are active.
- CI can execute an empty or placeholder pipeline.
- No development work is committed directly to `main`.
- Build dependencies and supported versions are documented.

### Stage 1: Host toolchain and QEMU smoke path

Estimated time: 0.5 to 1 day.

1. Install a pinned Arm GNU Toolchain containing `arm-none-eabi-gcc`, `arm-none-eabi-objcopy`, `arm-none-eabi-objdump`, `arm-none-eabi-readelf`, `arm-none-eabi-size`, and `arm-none-eabi-gdb`.
2. Confirm the `mps2-an386` machine exists in QEMU.
3. Add CMake and Ninja build presets.
4. Add the cross-compilation toolchain definition.
5. Create a QEMU runner with headless UART output, explicit machine selection, explicit watchdog reset behavior, an execution timeout, and captured logs.
6. Establish the first E2E smoke test around reset and UART output.
7. Pin tool versions in CI or use a digest-pinned build container.

Suggested branch:

```text
build/qemu-toolchain
```

Acceptance criteria:

- A minimal firmware artifact can be built reproducibly.
- QEMU launches it through the same script locally and in CI.
- UART output is machine-readable.
- Hanging QEMU processes are reliably terminated by the test harness.

### Stage 2: Custom startup and memory organization

Estimated time: 1 day.

1. Create separate boot and application linker scripts.
2. Define the logical boot, application, RAM, and retained-memory regions.
3. Implement the boot vector table and reset handler.
4. Initialize `.data` and clear `.bss`.
5. Deliberately leave `.noinit` untouched.
6. Set stack and section alignment explicitly.
7. Add linker assertions for region overflow and vector alignment.
8. Generate map files and inspect them in CI.
9. Add automated ELF checks using `readelf`, `objdump`, and `size`.

Suggested branch:

```text
feat/startup-and-memory-map
```

Acceptance criteria:

- Reset begins at the boot vector table at `0x00000000`.
- Boot and application sections cannot overlap.
- Retained RAM is absent from startup clearing.
- Builds fail if an image exceeds its allocated region.
- CI archives map files for inspection.

### Stage 3: Image packaging, CRC validation, and recovery

Estimated time: 1 day.

1. Freeze and document the application-header format.
2. Implement the host-side image packager.
3. Calculate and insert the application CRC.
4. Implement defensive bootloader header validation.
5. Implement application CRC verification.
6. Define typed validation results such as bad magic, unsupported header version, invalid length, invalid stack pointer, invalid reset handler, and CRC mismatch.
7. Implement a recovery-mode UART banner.
8. Add small recovery commands for `help`, `status`, `recheck`, and `reboot`.
9. Keep firmware writing out of scope because the emulated image is not physical STM32 flash.

Suggested branch:

```text
feat/image-validation-recovery
```

Acceptance criteria:

- A blank application enters recovery mode.
- A bit-flipped application enters recovery with a CRC error.
- Malformed lengths and vectors are rejected before dereferencing.
- A correctly packaged image passes validation.
- The recovery loop remains responsive and services the watchdog when enabled.

### Stage 4: Safe application handoff and example application

Estimated time: 0.5 to 0.75 day.

1. Give the application its own startup code and vector table.
2. Use software floating-point initially to avoid extended exception-frame ambiguity.
3. Before handoff, disable interrupts, quiesce bootloader-owned peripherals, clear pending interrupt state, set `SCB->VTOR`, load the application MSP, execute data and instruction barriers, and branch to the validated reset handler.
4. Implement a small application that prints a versioned startup message, periodically emits a heartbeat, and feeds the watchdog only after completing its main-loop health checks.
5. Avoid feeding the watchdog from a blind periodic interrupt.

Suggested branch:

```text
feat/application-handoff
```

Acceptance criteria:

- A valid application reaches its own reset handler.
- Application exceptions use the application vector table.
- The application heartbeat remains stable during a timed E2E run.
- Bootloader interrupts do not leak into the application.

### Stage 5: Watchdog, HardFault capture, and retained diagnostics

Estimated time: 1 to 1.5 days.

1. Implement the CMSDK watchdog driver.
2. Use a generous default timeout and a shorter test-only configuration.
3. Enable both watchdog interrupt and reset behavior.
4. Implement a first-stage watchdog NMI handler that records a watchdog timeout.
5. Allow the second expiration to perform the system reset.
6. Implement a minimal assembly HardFault wrapper.
7. Detect whether MSP or PSP supplied the exception frame.
8. Capture R0-R3, R12, LR, PC, xPSR, the exception return value, MSP, PSP, CFSR, HFSR, DFSR, AFSR, MMFAR, and BFAR.
9. Store diagnostics in the retained `.noinit` region.
10. Protect the record with a magic value, structure version, length, sequence counter, fault category, and record CRC.
11. Request a reset after the HardFault record has been committed.
12. Have the next boot validate and print the previous fault record.
13. Keep the record until explicitly cleared or replaced.

Suggested branch:

```text
feat/fault-watchdog-retention
```

Acceptance criteria:

- A deliberate invalid access reaches HardFault.
- The next boot prints the captured PC and fault-status registers.
- A stalled application causes watchdog NMI followed by system reset.
- The next boot identifies the previous cause as watchdog timeout.
- A damaged retained record is rejected safely.
- Normal application execution does not trigger the watchdog.

### Stage 6: E2E fault matrix and engineering hardening

Estimated time: 1 day.

Run every scenario through the final packaged image and QEMU runner.

Required E2E cases:

1. Missing application enters recovery.
2. Invalid header enters recovery.
3. Corrupted payload produces CRC failure.
4. Oversized payload is rejected.
5. Invalid initial stack pointer is rejected.
6. Invalid or non-Thumb reset handler is rejected.
7. Valid application boots successfully.
8. Application interrupts use the relocated vector table.
9. Deliberate HardFault survives reset as a retained report.
10. Deliberate watchdog starvation survives reset as a retained reason.
11. Regular watchdog feeding prevents reset.
12. Corrupted retained data is ignored.
13. Recovery commands respond correctly.
14. Multiple consecutive runs are deterministic.

Quality gates:

- `-Wall`.
- `-Wextra`.
- `-Werror`.
- `-Wconversion`.
- `-Wshadow`.
- `-Wundef`.
- Formatting checks.
- Host-side unit tests with sanitizers.
- Firmware build.
- Linker-layout verification.
- E2E QEMU suite.
- Repeated test run to detect flakiness.
- Binary-size budget.
- No unexpected undefined symbols.
- No executable stack.
- No unreviewed generated artifacts.

Suggested branch:

```text
test/e2e-fault-matrix
```

### Stage 7: Documentation and final release candidate

Estimated time: 0.5 day.

1. Write the project README.
2. Add architecture and boot-flow diagrams.
3. Document the exact memory map.
4. Document the image-header and CRC formats.
5. Document every fault-record field.
6. Provide build, package, run, debug, and fault-injection commands.
7. Record the QEMU and toolchain versions used for validation.
8. Produce a validation report with expected UART transcripts.
9. Clearly document the QEMU-only validation, lack of physical STM32 testing, logical image regions backed by emulated RAM, retention lifetime, CRC security limitation, and lack of physical flash programming.
10. Tag a release candidate only after all checks pass.

Suggested branch:

```text
docs/validation-and-release
```

## 7. Pull request strategy

Each stage should be delivered through a focused PR.

The expected flow is:

```text
Create issue
  -> Create branch from updated main
  -> Add or update tests
  -> Implement one stage
  -> Run local quality gates
  -> Push feature branch
  -> Open PR
  -> CI and review
  -> Squash merge
  -> Delete branch
```

Rules:

- Never develop or push directly to `main`.
- Never bypass failing CI.
- Never merge with unresolved review comments.
- Keep PRs small enough to review carefully.
- Every behavioral change must include an E2E or unit-test update.
- Bug fixes must begin with an E2E reproduction matching the user-visible failure.
- Do not weaken warnings or tests to obtain a green build.
- Do not manually edit generated changelogs.
- Do not add automated agent co-author lines to commits.
- Prefer explicit, descriptive commit messages.
- Keep architectural decisions in short decision records under `docs/decisions/`.

## 8. Estimated schedule

| Day | Primary work |
|---|---|
| Day 1 | Repository controls, toolchain, QEMU runner, smoke E2E |
| Day 2 | Startup code, linker scripts, memory layout |
| Day 3 | Image format, packager, CRC validation, recovery |
| Day 4 | Application handoff and example application |
| Day 5 | Watchdog, NMI, HardFault capture, retained record |
| Day 6 | Complete E2E fault matrix and hardening |
| Day 7 | Buffer for defects, UART output polish, documentation, release validation |

A six-day completion is realistic if QEMU's reset and retained-memory behavior works as expected.

The seventh day should remain available for emulator-specific behavior, CI stability, and final quality work.

## 9. Definition of done

The project is complete when:

- Boot and application images have separate enforced linker regions.
- The bootloader rejects malformed or corrupted applications.
- Invalid applications enter an observable recovery mode.
- A valid application boots through a safe vector-table handoff.
- The watchdog resets a stalled application.
- HardFault registers and the stacked frame are captured.
- The previous HardFault or watchdog reason is reported after reset.
- All required E2E scenarios pass repeatedly in QEMU.
- `main` contains only reviewed, CI-validated PR merges.
- Documentation consistently says the runtime was validated on an emulated Cortex-M target and not on physical STM32 flash.
