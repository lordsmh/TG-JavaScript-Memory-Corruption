Telegram Desktop — JavaScript Memory Corruption PoC

Author: Lordsmh
Project type: Security Research / Proof of Concept
Language: JavaScript, HTML
Platform target: Windows
Target application: Telegram Desktop

⸻

Overview

An experimental JavaScript-based Proof of Concept exploring memory manipulation primitives and native execution behavior in a targeted Telegram Desktop environment.

The implementation investigates several low-level techniques, including:

* JavaScript object memory manipulation.
* TypedArray-based memory access.
* Address conversion and pointer arithmetic.
* Arbitrary memory read/write primitives.
* Native module identification.
* Windows PE image validation.
* Native API resolution and execution preparation.

The final stage attempts to invoke Windows WinExec with calc.exe as a demonstration payload.

Technical Components

Component	Purpose
Disposable	Disposable resource primitive
Trigger	Creates closure-backed variables
victim()	Establishes the experimental memory manipulation primitive
u64ToFloat()	Converts 64-bit values into floating-point representation
stringFromU64()	Converts integer values into byte strings
u64FromString()	Reconstructs 64-bit values
readU32() / readU64()	Experimental memory-reading operations
writeBytes() / writeU64()	Experimental memory-writing operations
PE inspection	Identifies and validates the target module

Execution Flow

1. Initialize JavaScript objects and memory buffers.
2. Establish candidate closure-backed primitives.
3. Investigate string and heap object representations.
4. Attempt to establish arbitrary memory access.
5. Identify the target module using PE signatures.
6. Validate hardcoded module characteristics.
7. Resolve the native execution function.
8. Prepare the demonstration payload.

Target-Specific Assumptions

The implementation contains hardcoded assumptions concerning:

* Windows PE module layout.
* Telegram Desktop image size.
* Native function offsets.
* Object memory layout.
* Pointer offsets.
* JavaScript engine internals.

These assumptions are implementation-specific and must not be considered universally compatible.

Repository Structure

.
├── poc.html
└── README.md

Security Considerations

Experimental code — not production-ready.

This PoC attempts low-level memory manipulation and native code execution.

* Do not execute against production systems.
* Do not use with accounts or applications belonging to others.
* Test only in an isolated research environment.
* Do not assume compatibility with current Telegram Desktop releases.
* Review all memory manipulation and native execution logic before testing.

Limitations

This repository currently represents an experimental implementation.

Successful exploitation, runtime compatibility, reliability, and reproducibility have not been independently established.

The implementation also depends on specific memory-layout and module-offset assumptions.

Disclaimer

This project is intended exclusively for educational purposes, authorized security research, and vulnerability analysis.

The author assumes no responsibility for misuse, unauthorized execution, data loss, or system damage.

⸻

Maintainer: @lordsmh
