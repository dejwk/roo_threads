# roo_threads 1.4.1

- Upgraded `roo_time` to 2.2.2 in Bazel and raised the PlatformIO minimum to 2.2.2.
- Updated Bazel to use `roo_testing` 3.0.0, which includes the bare-metal ISR emulation previously supplied by a Git override.
- Updated ESP32, ESP32-C3, and ESP32-S3 emulation profiles to use the `IDF_VER` supplied by the selected `roo_testing` platform.

---

# roo_threads 1.4.0

- Added `roo::isr_queue`, a fixed-capacity FIFO for interrupt records, and `roo::isr_event`, a single-consumer wake event with deadline-based waits. Both support ESP32 and Arduino-Pico FreeRTOS builds with static allocation, plus bare-metal RP2040 with Pico SDK 2.1 or later and the default alarm pool enabled.
- Exposed `roo::isr_critical_section` and the scoped `roo::isr_lock_guard` to protect custom storage shared by interrupt handlers and task or loop code.
- Added `ROO_THREADS_HAS_ISR_SUPPORT` to detect ISR support independently of the thread backend. Documented interrupt-priority and memory-placement requirements, added a GPIO handoff example, and added FreeRTOS and RP2040 emulator tests.
- Updated CI to `roo_testing` 2.7.0 and declared the same version in Bazel. Bazel retains a Git override for bare-metal ISR emulation.
- Upgraded `roo_time` to 2.2.1 in Bazel and raised the PlatformIO minimum to 2.2.1.

---

# roo_threads 1.3.1

- Upgraded `roo_testing` to 2.6.0 in Bazel and CI, and switched CI to the canonical `arduino_esp32` and `idf_esp32` profile names.
- Upgraded `roo_time` to 2.2.0 in Bazel and raised the PlatformIO minimum to 2.2.0.
- Updated the README with FreeRTOS SMP setup for Arduino-Pico in the Arduino IDE and PlatformIO, and clarified backend selection and Pico host emulation.

---

# roo_threads 1.3.0

- Fix physical Arduino-Pico backend selection: use FreeRTOS when `__FREERTOS` is defined and single-threaded support otherwise, preserving explicit overrides.
- Add Pico SDK and Arduino-Pico host emulation with runtime-aware backend selection, including single-core FreeRTOS support. Fix single-threaded semaphore aliases.
- Expand canonical Bazel tooling and CI to nine host profiles covering ESP32, ESP32-S3, ESP32-C3, and RP2040. Add backend-selection tests and Pico FreeRTOS synchronization tests with automatic/manual clocks; validate normal and AddressSanitizer builds.
- Restrict thread-creating examples to FreeRTOS profiles and handle ports without stack-watermark diagnostics.
- Eliminate unused-variable warnings in FreeRTOS condition-variable release builds.
- Upgrade `roo_testing` to 2.5.0 and `roo_time` to 2.1.0; raise the PlatformIO `roo_time` minimum to 2.1.0.

---

# roo_threads 1.2.9

- Upgrade `roo_time` to 2.0.1 in Bazel and require ≥2.0.1 in PlatformIO.
- Upgrade `roo_testing` from 2.1.2 to 2.3.0.
- Automatically select the ESP-IDF frontend when running ESP-IDF example targets through the Bazel wrapper.

---

# roo_threads 1.2.8

- Upgraded `roo_time` to 2.0.0 in Bazel and raised the PlatformIO minimum requirement to 2.0.0.
- Updated `roo_testing` and the shared CI workflow to 2.1.2.
- Updated Bazel dependencies: `rules_cc` to 0.2.25 and GoogleTest to 1.18.0.bcr.1.
- Added consolidated release notes for previous versions.

---

# [roo_threads 1.2.7](https://github.com/dejwk/roo_threads/releases/tag/1.2.7)

Published 2026-08-29.

### What’s new

- All bundled examples can now be built and run with the Roo emulator.
- Added Bazel build targets for the ProducerConsumer, Testing, ThreadAttributes, and Threads examples.

### Compatibility

- No API changes or breaking changes.
- This release improves example validation and host-side development workflows.

---

# [roo_threads 1.2.6](https://github.com/dejwk/roo_threads/releases/tag/1.2.6)

Published 2026-08-21.

# roo_threads 1.2.6

## Fixed

- Prevented overflow in long FreeRTOS timed waits by clamping delays to a safe, portable maximum.
- Made condition-variable timing tests deterministic, improving reliability across host profiles.

## Changed

- Updated host emulation to `roo_testing` 2.0, with support for both Arduino ESP32 and ESP-IDF profiles.
- Added a runnable Counter example:

  ```sh
  bazel run //examples/Counter:Counter
  ```

- Updated dependencies to `roo_testing` 2.0.1 and `roo_time` 1.4.6.
- Modernized Bazel and CI configuration, including centralized AddressSanitizer support.

**Full Changelog**: https://github.com/dejwk/roo_threads/compare/1.2.5...1.2.6

---

# [roo_threads 1.2.5](https://github.com/dejwk/roo_threads/releases/tag/1.2.5)

Published 2026-03-18.

Fix: linker errors on single-threaded environments.

---

# [roo_threads 1.2.4](https://github.com/dejwk/roo_threads/releases/tag/1.2.4)

Published 2026-03-18.

Fixing compilation issues on ESP8266.

**Full Changelog**: https://github.com/dejwk/roo_threads/compare/1.2.3...1.2.4

---

# [roo_threads 1.2.3](https://github.com/dejwk/roo_threads/releases/tag/1.2.3)

Published 2026-02-25.

* Added doxygen comments for the API documentation.
* Updated dependencies, which fixes a problem with crashes under libunwind.

**Full Changelog**: https://github.com/dejwk/roo_threads/compare/1.2.2...1.2.3

---

# [roo_threads 1.2.2](https://github.com/dejwk/roo_threads/releases/tag/1.2.2)

Published 2026-02-24.

Updated dependencies and fixed tests when running with libunwind.

**Full Changelog**: https://github.com/dejwk/roo_threads/compare/1.2.1...1.2.2

---

# [roo_threads 1.2.1](https://github.com/dejwk/roo_threads/releases/tag/1.2.1)

Published 2026-01-25.

* Added support for 32-bit stack sizes (i.e. > 64 KB),
* Minor memory optimization: don't wait for 'join' to release memory used by startup parameters.

**Full Changelog**: https://github.com/dejwk/roo_threads/compare/1.2.0...1.2.1

---

# [roo_threads 1.2.0](https://github.com/dejwk/roo_threads/releases/tag/1.2.0)

Published 2026-01-06.

* New features: latch, atomics,
* Added support for esp-idf,
* Added support for RP2040 SMP,
* Added a general implementation for FreeRTOS that is expected to work with other FreeRTOS-based platforms,
* Updated examples,
* A few bugfixes,
* Added semaphore tests,
* Minor usability tweaks.

**Full Changelog**: https://github.com/dejwk/roo_threads/compare/1.1.6...1.2.0

---

# [roo_threads 1.1.6](https://github.com/dejwk/roo_threads/releases/tag/1.1.6)

Published 2025-11-12.

Adding basic support for semaphores.

**Full Changelog**: https://github.com/dejwk/roo_threads/compare/1.1.5...1.1.6

---

# [roo_threads 1.1.5](https://github.com/dejwk/roo_threads/releases/tag/1.1.5)

Published 2025-10-30.

Picking up updated testing dependencies.

---

# [roo_threads 1.1.4](https://github.com/dejwk/roo_threads/releases/tag/1.1.4)

Published 2025-10-30.

Updated continuous integration, and .gitignore.

**Full Changelog**: https://github.com/dejwk/roo_threads/compare/1.1.3...1.1.4

---

# [roo_threads 1.1.3](https://github.com/dejwk/roo_threads/releases/tag/1.1.3)

Published 2025-10-05.

* Overflow protection in conditional variable wait with very long timeouts.
* Updated roo_testing and roo_time dependencies.

**Full Changelog**: https://github.com/dejwk/roo_threads/compare/1.1.2...1.1.3

---

# [roo_threads 1.1.2](https://github.com/dejwk/roo_threads/releases/tag/1.1.2)

Published 2025-09-26.

* Compilation fix: make it possible to pass thread attributes by value.
* Fix: make it possible to create threads from a static initializer on ESP32-C3.

---

# [roo_threads 1.1.1](https://github.com/dejwk/roo_threads/releases/tag/1.1.1)

Published 2025-09-23.

Adding overflow protection in condition_variable.wait_for().


---

# [roo_threads 1.1.0](https://github.com/dejwk/roo_threads/releases/tag/1.1.0)

Published 2025-09-12.

Some major improvements:
* adding the ability to set thread attributes on creation;
* better compatibility with the native tasks on ESP32;
* added unit tests and CI/CD.


---

# [roo_threads 1.0.1](https://github.com/dejwk/roo_threads/releases/tag/1.0.1)

Published 2025-07-31.

Adding main header file for compatibility with the Arduino IDE.

---

# [roo_threads 1.0.0](https://github.com/dejwk/roo_threads/releases/tag/1.0.0)

Published 2025-07-02.

Initial release.

---

