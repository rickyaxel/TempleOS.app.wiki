## Is this an operating system for my phone?

It is a normal app recreating a TempleOS programming environment. Android or iOS continues running the device. See [What It Is and Isn't](What-It-Is-and-Isnt).

## Do I need to know C before using it?

No. Start with printing, variables, and loops in [HolyC in Five Minutes](HolyC-in-Five-Minutes). Pointers and compiler internals can wait until they become interesting.

## Can I write and save my own programs?

Yes, with Terminal and Editor. Local HolyC runs through Pure Terry and saves on the virtual drive. [The C: Drive](The-C-Drive) explains where those files live and what is preserved.

## Why are there two apps and two engine choices?

The apps integrate with different mobile platforms. The engines offer interactive HolyC execution or prepared compiled translations. These are two separate design choices: [Two Apps, One Brain](Two-Apps-One-Brain) and [Execution Engines](Execution-Engines).

## Does Pure Terry mean every operation is original HolyC?

No. It names the HolyC interpreter route. Host services and optimized native drawing routines still form part of that environment. [The Project's Approach](The-Projects-Approach) explains the preservation trade-off.

## Why does a source file exist if it cannot run?

Some files are libraries, pieces of the original OS, or programs requiring services the app does not supply. They are still useful to study. [Games and Demos](Games-and-Demos) explains status labels.

## Can native mode run my edited version faster?

Only a matching prepared translation can run in native mode. Editing its source breaks that match; use Pure Terry for your version. See [Execution Engines](Execution-Engines).

## Are all games verified complete?

No. Catalog status, translation availability, short automated runs, and full gameplay are different evidence. Read the recorded limitations on [Games and Demos](Games-and-Demos).

## Does it need an internet connection, account, or purchase?

The Classic app has no network feature, accounts, advertising, or purchases. Development tooling and this wiki are separate. See [Offline by Design](Offline-by-Design).

## Can I import a downloaded HolyC project or sync my drive?

There is no import or cloud-sync workflow in Classic. Clipboard paste is a text-editing operation. Future-mode documents describe ideas, not available features.

## Does changing language translate the original documents?

No. App-owned UI and God Words display translations are separate from original source, documents, output, and Bible passages. See [Languages](Languages).

## Why not use the phone's ordinary keyboard?

The current input architecture owns its keyboard and key-event model so it can provide TempleOS-style controls and consistent character handling. Hardware keys and paste use that same model. See [The Desktop](The-Desktop).

## Is Paint the original sprite editor?

No. It is a mobile-authored drawing app using TempleOS image formats. Reading and writing a compatible file format does not make the surrounding UI the original program.

## Can I build it without the owner's credentials?

Yes: local Android builds and iOS simulator builds are public workflows. Store signing and uploading remain with the owner. Start with [Build Android](Build-Android) or [Build iOS](Build-iOS).

## Where should I read next?

To follow one program end to end, use [Compiler](How-the-Compiler-Works) → [VM](How-the-Virtual-Machine-Works) → [Kernel](The-Kernel) → [Graphics and Sound](Graphics-and-Sound). Expand the deeper sections only when you want the implementation details. The [Glossary](Glossary) is available whenever a term gets in the way.
