Use this as a reference when a term interrupts the explanation. You do not need to memorize it before reading the guide.

## AAB

Android App Bundle: a store-upload package from which Android installation packages can be produced. It is different from an APK you install directly.

## Abstract syntax tree

An AST is a tree describing the structure of a program: which operation contains which expressions or statements. See [the compiler walkthrough](How-the-Compiler-Works).

## Accessibility

Features that make software usable through assistive technology, such as a screen reader or alternative input controls.

## Adapter

Code translating between two interfaces. A platform adapter turns Android or iOS events and services into the forms the shared core expects.

## Algorithm

A sequence of rules for solving a problem, such as drawing a line or choosing a vocabulary entry.

## API

Application programming interface: the functions, types, and rules through which one piece of code uses another.

## APK

Android Package: an installable Android application archive.

## Archive

A package containing files and metadata. An Xcode archive prepares an app for distribution; a TempleOS archive wraps file data. The context tells you which is meant.

## Arena

A program’s private logical memory area. HolyC pointers refer to positions inside it, not arbitrary phone addresses.

## Argument

A value supplied to a function call. In Add(2,3), the arguments are 2 and 3.

## Arithmetic overflow

A mathematical result that does not fit the chosen number representation. Wrapping arithmetic keeps the representable low bits; other operations may report an error.

## Artifact

A produced file or bundle, such as an APK, generated source file, test result, or compiled application.

## Asset

Supporting content such as a picture, font, sound fixture, or data table.

## Atomic operation

An operation that appears indivisible to competing threads. The native runtime uses atomic coordination to manage task handoffs.

## Atomic write

A file replacement arranged so readers see a complete old or complete new version, rather than partially written content.

## Benchmark

A controlled performance experiment with a defined workload and recorded conditions.

## Bidirectional text

Text containing directions that must be arranged together, such as an Arabic sentence with left-to-right numbers or code.

## Binary

Data expressed as bytes rather than necessarily readable text. “A binary” can also mean a compiled program file.

## Bit

A single binary digit, 0 or 1. Eight bits make a byte.

## Bitwise operation

An operation on individual bits, such as AND, OR, XOR, or a shift.

## Bounds check

A test that an index or memory range stays inside an allowed area.

## Branch

A change in execution flow, such as choosing an if branch or jumping back around a loop.

## Branch budget

A counter limiting work between scheduling opportunities, charged at selected branches and calls.

## Build

The process of turning source and resources into executable outputs. It can include code generation, compilation, packaging, and signing.

## Build configuration

A selection of settings such as Debug or Release. Optimization and diagnostic features can differ between configurations.

## Bundle identifier

The public string identifying an iOS application. Android’s corresponding store-facing identity is its application ID.

## Byte

Eight bits, capable of representing 256 different values.

## Bytecode

Instructions for an interpreter or virtual machine, rather than direct instructions for the phone’s processor.

## Cache

Stored results kept to avoid doing the same work repeatedly. A cache must be invalidated when its assumptions change.

## Call frame

Storage and bookkeeping for one function invocation, including parameters, local variables, and a return location.

## Callback

A function supplied for another component to call later, such as a drawing function invoked on a frame.

## Canonical

Chosen as the standard representation or reference identity. A canonical vocabulary provides stable entry indices.

## Capability

An operation a program can request, such as sound or file writing. In this project, catalog metadata describes capabilities but does not enforce separate grants per program.

## Catalog

A structured list of programs or translations. The program catalog contains paths, controls, status, and launch metadata.

## Certificate

A signed record connecting an identity to a public key. Distribution tooling uses certificates as part of code signing.

## Character encoding

A rule mapping characters to numbers or bytes. CP437 and UTF-8 are different encodings.

## Checksum

A value calculated from data to help detect changes or corruption. Cryptographic hashes provide a stronger kind of fingerprint.

## Class

In HolyC, a declared data structure with named members. This runtime also supports unions and related layout rules.

## Clipping

Restricting drawing to a region so pixels or text do not spill outside it.

## Closure

In the phrase source closure, all source dependencies used by a translation. In other programming contexts it can mean a function that captures values; those are different uses.

## Code generation

Producing executable instructions or another programming language from a structured representation.

## Code signing

Applying a cryptographic signature to software so a distribution system can verify the expected authorization and detect modification.

## Collation

Language-aware comparison and ordering of text, including rules for accents and scripts.

## Commit

A recorded version-control snapshot with authorship and a relationship to earlier snapshots.

## Compiler

A program translating source into another form. Pure Terry’s compiler produces bytecode; the development translator emits Kotlin or Swift.

## Compiler back end

The part that turns an already-understood program representation into target instructions or output code.

## Compiler front end

The stages that read source, recognize syntax, and determine structure and types.

## Constant

A fixed value in an expression or program definition, such as an integer literal or a defined numeric name.

## Cooperative scheduling

Scheduling in which tasks hand control back at defined operations. This runtime also uses budget checks to regain control during loops.

## Copy-on-write

Keeping original data shared or read-only until a write requires a separate writable version.

## CP437

IBM code page 437, a 256-character mapping associated with PC text. TempleOS uses its byte values for characters and symbols.

## CPU

Central processing unit: the processor carrying out machine instructions.

## Debug build

A development configuration intended to make investigation easier. It is not representative of every release-performance characteristic.

## Declaration

Source that introduces a name and its type, such as a variable or function declaration.

## Default argument

A value or expression used when a caller omits an argument that the function permits omitting.

## Dependency

Something a component needs, such as another source file, module, library, or build tool.

## Deployment target

The oldest platform version an app is configured to support at runtime. It is different from the SDK version used to compile it.

## Derived data

Xcode’s generated build products, intermediate files, and caches.

## Deterministic

Producing the same result from the same controlled starting state and inputs.

## Differential testing

Running comparable implementations with the same inputs and checking whether their results agree.

## Digest

A compact fingerprint of bytes, usually produced by a hash function. Vocabulary tables use one to identify the exact source list.

## Dispatch

Selecting which operation or function to execute. An interpreter dispatches each bytecode instruction.

## DolDoc

TempleOS’s document format, containing text, formatting commands, links, and potentially binary attachments.

## Dynamic library

Executable code loaded as a library. HolyC is not given a general host dynamic-library-loading service.

## Emulator

Software imitating a machine or device so software written for it can run. The shipped app does not emulate an entire x86 PC.

## Encoding

See character encoding for text; more generally, any defined way to represent information as data.

## Environment variable

A named setting passed to a process from its environment, often used for local tool configuration.

## Exception

A reported execution failure or special control event that can transfer control to a handler. Some termination paths deliberately cannot be caught.

## Execution engine

The mechanism carrying out program operations: bytecode interpretation or prepared compiled translations in this project.

## Expression

A piece of source that computes a value, such as a+b or a function call.

## Fast path

An optimized implementation of a common operation, intended to preserve the ordinary implementation’s observable behaviour.

## fdlibm

Freely Distributable LIBM, a mathematical function library. The Swift port supplies results intended to match Kotlin’s StrictMath path.

## File extension

A filename ending such as .HC, .DD, or .GR that indicates a conventional file format.

## Filesystem

The rules and operations for naming, storing, listing, reading, and writing files.

## Fixture

A controlled example or dataset used as a reference in a test.

## Floating point

A number representation supporting fractions and a large range, with finite precision. F64 uses a 64-bit double representation.

## Focus

The active window or control that receives keyboard input and related actions.

## Font

A collection of character shapes and metrics used to draw text.

## Frame

One displayed image at a point in time. In function execution, “call frame” instead means a function’s storage and bookkeeping.

## Frame rate

The number of pictures produced or displayed per second, commonly abbreviated FPS.

## Framebuffer

Memory holding an image’s pixel values.

## Function

A named callable block of program logic, often accepting inputs and returning a result.

## Function pointer

A value identifying a callable function. Here it is a tagged logical value, not an arbitrary host machine-code address.

## Fuzzing

Testing with many generated or mutated inputs to discover crashes, limit failures, and unexpected behaviour.

## Generated code

Code produced by a tool from another source. Change its generator or input rather than maintaining the output by hand.

## Git

The version-control system tracking repository snapshots and branches.

## Glyph

The visible shape used when drawing a character.

## GR

A TempleOS graphics-file format used for device-context image data.

## Gradle

The build system coordinating the Android/Kotlin modules, tasks, dependencies, and packaging.

## Guard page

A deliberately inaccessible memory region used to catch invalid accesses. This runtime’s low arena region is not one, despite an older description.

## Hash

A fingerprint calculated from data. Source hashes help detect whether a prepared translation still matches its dependencies.

## Heap

Memory used for allocations whose lifetime is managed through operations such as MAlloc and Free.

## Host

The surrounding environment running another system. Kotlin/Swift are the host implementation for HolyC; a development Mac can host tests or a simulator.

## Identifier

A name in code, such as a variable, function, or type name. Store and bundle identifiers are a separate identity concept.

## IME

Input method editor: platform software for entering text. The current app uses its own software keyboard instead of a platform text-input client.

## Index

A numbered position in a collection. A pixel palette index selects a colour; a vocabulary index selects an entry.

## Indexed colour

An image representation where each pixel stores a palette entry number rather than full colour components.

## Instruction

One operation for an execution engine, such as load, add, jump, or return.

## Integration test

A test of multiple components interacting, rather than just one isolated function.

## Intermediate representation

An IR is a structured form between source and final output, used to make translation decisions explicit.

## Interpreter

Code that reads and executes another program’s representation step by step.

## ISO image

A file representing an optical-disc image. The original TempleOS distribution supplies source material for extraction tools.

## JDK

Java Development Kit: Java tools needed by the Kotlin/Gradle build.

## JIT

Just-in-time compilation. Some TempleOS descriptions use it for interactive source execution; Pure Terry emits bytecode, not native machine instructions.

## JVM

Java Virtual Machine: the host environment used for the project’s Kotlin core tests. Android runs its own platform runtime.

## Kernel

The coordinator of a program’s tasks and services in this app. It is distinct from the actual mobile operating-system kernel.

## Latency

Delay between a cause and its observable result, such as touching a key and hearing a note.

## Layer

A component with a defined responsibility and boundary. In rendering or storage, layers also describe ordered content combined into one view.

## Lexer

The component recognizing tokens such as names, numbers, and punctuation in source.

## Library

Reusable code or services used by programs instead of rewritten in each program.

## License

Terms granting permission to use material. Separate components can have separate notices even inside one repository.

## Literal

A value written directly in source, such as 42 or a quoted string.

## Little endian

A byte order placing the least significant byte first in a multi-byte number.

## Locale

A language, region, and sometimes script selection used for text and presentation.

## Localization

Adapting app-owned text and presentation for languages or regions; commonly abbreviated l10n.

## Lock

A coordination mechanism restricting simultaneous access to shared state from multiple threads.

## Logical pixel

A layout or drawing unit before scaling onto the physical display.

## Lowering

Translating a high-level construct into more explicit operations in an intermediate representation.

## Machine code

Instructions executed directly by a processor. HolyC in Pure Terry is interpreted rather than generated into this form on the device.

## Macro

A preprocessor definition expanded while reading source. HolyC’s supported defines and directives follow its own rules, not every C macro feature.

## Manifest

A structured description of included content or configuration. Examples are the Android manifest, locale manifest, and translation manifest.

## Metadata

Information describing other data: a program’s title, author, controls, or source hash.

## MiB

Mebibyte: 1,048,576 bytes. Memory and virtual-drive limits here use binary-sized units.

## Module

A build or code unit with a defined role, such as core, app, translator, or PureSwift.

## NaN

Not a Number: a floating-point value representing certain invalid or undefined numeric results. Its internal payload bits need not match across all implementations.

## Native app

An app implemented using its platform’s compiled code and APIs. That does not imply unrestricted access for HolyC programs inside it.

## Native function

A host-implemented service callable from HolyC through the registered prelude boundary.

## Nearest-neighbour scaling

Resizing an image by selecting existing pixels rather than blending them, useful for crisp pixel art.

## Normalization

Converting equivalent forms to a consistent representation, such as path separators or Unicode combining sequences.

## NUL

A byte with value zero. It marks the end of the text portion in the source format described here.

## Opcode

The numeric code selecting an instruction’s operation. Operand words following it provide additional information.

## Operand

An input to an operation. A bytecode operand can also be an encoded immediate value, offset, or target.

## Operating system

Software managing the machine’s resources and applications. Android or iOS remains the phone’s OS while TempleOS.app runs.

## Operator precedence

Rules deciding which operators bind first when parentheses do not specify the grouping.

## Overlay

Content placed above other content. The filesystem overlay holds writable replacements; a graphics overlay displays a program frame above the desktop surface.

## Packed layout

A structure layout without automatic padding between members. HolyC uses packed class layouts in this runtime.

## Palette

A table mapping colour indices to displayed colours.

## Parameter

A named input declared by a function. Arguments are the actual values passed when calling it.

## Parity

Agreement between implementations for the behaviour and inputs being compared.

## Parser

The component recognizing grammatical structure and constructing typed program representations from tokens.

## Path normalization

Resolving separators, dot segments, and naming rules into an allowed logical filesystem path.

## PCM

Pulse-code modulation: representing sound as successive numeric samples of a waveform.

## Persistence

Keeping information across application sessions, usually by writing it to storage.

## Pixel

One picture element in an image or display.

## Platform

The operating-system environment and APIs, such as Android or iOS.

## Pointer

A value identifying a memory location. HolyC pointers in this app refer to its program’s logical arena.

## Port

An implementation adapted to another language or platform while preserving the intended behaviour.

## Prelude

Library declarations and initialization supplied before the user’s program.

## Preprocessor

Source-processing logic for directives such as includes and defines before or during tokenization.

## Process

An operating-system execution container with its own resources. Separate program kernels inside this app are not separate OS processes.

## Program counter

The position of the next bytecode instruction to execute.

## Provenance

The recorded origin of content, including attribution and disclosed adaptations.

## Provisioning profile

An Apple distribution/development record used as part of authorizing signed app execution. The owner’s actual profiles remain private.

## Public domain

Material described as not subject to the ordinary copyright restrictions of protected works. Follow the project’s provenance records and preserve separate third-party notices.

## Queue

A collection holding pending items, such as input messages or timed speaker changes.

## Quickening

Replacing common bytecode sequences with fused instruction forms that do the same work with less dispatch overhead.

## Quota

A limit on a resource, such as writable file bytes.

## RAM

Random-access memory: the working memory used while software runs, separate from persistent file storage.

## Raster

A grid of pixels, or the process of turning drawing operations into pixels.

## Regression

A previously working behaviour broken by a later change. A regression test captures the case to detect future recurrence.

## Release build

A build configuration intended for distribution and realistic optimization, though signing and upload authorization remain separate.

## Render

Produce visual pixels or audio samples from program state or data.

## Repository

A version-controlled collection of source, resources, configuration, and history.

## RNG

Random-number generator. Controlled seeds make test sequences repeatable.

## Runtime

The machinery and services used while a program executes.

## Sandbox

An environment restricting what executed code can access, enforced by particular checks and service boundaries.

## Scheduler

The component deciding which ready task runs and when waiting tasks can resume.

## SDK

Software Development Kit: platform interfaces and build tools used to compile an app.

## Seed

The starting state supplied to a deterministic random-number generator.

## Semantics

The meaning and observable rules of a language or operation, beyond its written syntax.

## Shell

The user-facing environment for working with programs and files. Here it is the desktop and its window manager.

## Sign extension

Widening a signed integer while preserving its negative or positive value. Zero extension instead fills the added high bits with zero.

## Simulator

A development environment for running and testing a mobile app on a computer. Its performance and hardware behaviour are not identical to a phone’s.

## Slice

A bounded stretch of execution before returning control to a scheduler.

## Source closure

The set of source files a program translation depends on, including relevant includes.

## Source code

Human-readable program instructions before compilation or interpretation.

## Sprite

A stored graphic or drawing description used by a program; TempleOS sprites can contain more than a simple flat bitmap.

## Stack

Storage where the most recently added value is removed first. The operand stack holds expression temporaries.

## Stale translation

Prepared generated code whose source dependencies no longer match the files it was built from.

## Statement

A program instruction such as a declaration, loop, return, or expression statement.

## String

A sequence of characters or character bytes used as text.

## Superinstruction

A fused operation replacing a common sequence of simpler bytecode instructions.

## Sweep

A bounded automated run across a collection of programs, usually with synthetic input.

## Symbol table

A compiler/runtime mapping from names to variables, functions, types, or related definitions.

## Syntax

The grammar describing how source is written. Semantics describes what it means.

## Task

A schedulable unit of execution inside a program’s kernel.

## Test vector

A specific input paired with an expected output or error.

## Text shaping

Converting characters into correctly positioned and joined glyphs for a script.

## Thread

A sequence of host execution scheduled within a process. Program runners and native task handoffs use threads.

## Threat model

The explicit assumptions about inputs, attackers, resources, and failures a security design addresses.

## Throughput

The amount of comparable work completed per unit of time.

## Token

A recognized piece of source, such as an identifier, number, string, or punctuation mark.

## Toolchain

The related compiler, SDK, linker, and build tools used to produce software.

## Translator

A development tool converting HolyC representations into generated Kotlin and Swift source.

## Type

A description of how a value is represented and which operations apply to it, such as I64, F64, or a pointer type.

## UI

User interface: the visible controls and interaction through which a person uses the app.

## Union

A structure whose members share storage, allowing the same bytes to be viewed in different ways.

## Unit test

A repeatable check focused on a small component or behaviour.

## Unlicense

The public-domain dedication and accompanying terms used for the repository’s own code; see its LICENSE file.

## Variable

A named place for a value that a program can read or change. Local variables belong to a function call; globals belong to the program environment.

## Virtual filesystem

An application-defined file interface using logical paths rather than exposing arbitrary host storage.

## Virtual machine

The software engine executing this project’s bytecode and tracking program state. It is not a full PC emulator.

## Virtual time

A controlled test clock advanced by defined execution work and waits rather than relying only on real elapsed time.

## Waveform

The changing signal represented by audio samples, such as a square wave.

## WebView

A platform component for displaying web content inside an app. The TempleOS.app desktop is not implemented this way.

## Whiteout

A deletion marker hiding a bundled original in a layered filesystem.

## Word

A fixed-width machine or VM value. HolyC execution here uses 64-bit words for values.

## x86 and x87

x86 is the processor family used by original TempleOS; x87 names its floating-point instruction system. The mobile runtime implements language semantics rather than executing arbitrary original processor instructions.

## Xcode

Apple’s development environment, including the Swift/compiler toolchain, SDKs, project tools, and simulators.
