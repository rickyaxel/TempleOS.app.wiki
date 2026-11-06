**HolyC** is the programming language Terry A. Davis created for TempleOS. It looks related to C: braces group instructions, semicolons end statements, and variables have types. Unlike an ordinary C command-line project, you can type statements directly into this app's Terminal.

A [statement](Glossary#statement) is an instruction such as “print this” or “repeat this block.” An [expression](Glossary#expression) computes a value, such as `2+3`.

## Print something

Open **Terminal**, enter this, and press Enter:

```c
"Hello from HolyC!\n";
```

A string written as a statement prints itself. `\n` means a new line. A [string](Glossary#string) is text between double quotes.

Terminal may also print an answer/timing line after a command. That is the command-line wrapper, not extra text hidden in your program.

## Remember a value

```c
I64 score=7;
"%d\n",score*3;
```

This prints `21`. `score` is a [variable](Glossary#variable), a named place for a value. `I64` means a signed 64-bit integer: a whole number that can be negative. `%d` is a placeholder for a decimal integer.

| Type | Plain meaning |
|---|---|
| `I64` | Signed 64-bit whole number. |
| `U8` | Unsigned byte, often used for characters or image data. |
| `F64` | Floating-point number, useful for fractions and geometry. |
| `Bool` | Boolean value, normally `TRUE` or `FALSE`. |
| `U0` | No return value, used for procedures that just do something. |

## Repeat an action

```c
I64 i;
for (i=0;i<4;i++)
  "%d ",i;
```

Output: `0 1 2 3`. The loop starts at zero, continues while `i<4`, and adds one with `i++` after each pass.

## Make your own function

For a multi-line experiment, open **Editor**, save as `C:/Home/WikiHello.HC`, and use **RUN**:

```c
I64 Add(I64 a,I64 b)
{
  return a+b;
}
"%d\n",Add(2,3);
```

A [function](Glossary#function) is a named group of instructions. `a` and `b` are its parameters; `2` and `3` are the arguments supplied by the caller. `return` hands the result back. This prints `5`.

Follow this exact function through [How the Compiler Works](How-the-Compiler-Works).

## Two HolyC surprises

Comparisons can form a chain:

```c
"%d\n",0<5<=10;
```

This prints `1`, meaning true. Both comparisons must hold; the middle expression is evaluated once.

The backtick is a power operator:

```c
"%.1f\n",2`3;
```

This prints `8.0`. The result is floating point, so use a floating-point format such as `%.1f`.

HolyC's [operator precedence](Glossary#operator-precedence)—which operations happen first—differs from C and JavaScript. Shifts and bitwise operators can bind more tightly than you expect. Use parentheses when learning. There is no `condition ? yes : no` operator; use `if`/`else`.

## Draw and make a short tone

```c
CDC *dc=DCAlias;
dc->color=YELLOW;
GrRect(dc,40,40,160,80);
```

`CDC` is a drawing context, a structure holding drawing state. `*dc` declares a [pointer](Glossary#pointer), and `dc->color` selects one field of the structure it points to. `DCAlias` gets a drawing context for the screen; a HolyC function can be called without parentheses when using its default arguments. `GrRect` draws the rectangle.

```c
Snd(60);
Sleep(150);
Snd;
```

`Snd` takes a note number, not a frequency in hertz. `Sleep` waits in milliseconds. The final call uses the default value to turn the speaker off. Sound also depends on the app's sound setting and window focus.

## Where to explore next

The nine bundled examples under `C:/Home/Examples` cover text, arithmetic, functions, loops, graphics, animation, a catch game, palette colours, and sound. Save experiments under your own filename. Editing an original creates a writable copy; [The C: Drive](The-C-Drive) explains restoration.

The short examples above were run against the committed Kotlin runtime while preparing this wiki. That checks their language behaviour; it is not a claim that every keyboard or audio device was tested.

**Read the code:** [examples](https://github.com/rickyaxel/TempleOS.app/tree/main/shared/bundled-fs/Home/Examples), [language specification](https://github.com/rickyaxel/TempleOS.app/blob/main/shared/specifications/holyc-runtime-spec.md), [Parser](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Parser.kt), [formatting implementation](https://github.com/rickyaxel/TempleOS.app/blob/main/temple_os_kotlin/core/src/main/kotlin/io/github/templeosmobile/core/holyc/Format.kt).
