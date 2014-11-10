# Useful Macros

Here you can put SciTECO macros that are neither suitable for the macro library that ships with SciTECO, nor for inclusion into the SciTECO language itself. These are typically macros you would add to your SciTECO profile (`~/.teco_ini`).
Nevertheless you will find yourself writing many small macros for everyday use.
If you catch yourself copying these macros over and over again, why not share it here?

Some of the macros here might one day grow into a part of the standard library.

When adding a macro to this page, please
- add a subheading per macro, explaining its parameters and semantics
- insert the macro as a code block
- avoid using unprintable characters, i.e. write `^A` instead of ASCII code 1, avoid using the default escape string termination, etc.
- make sure the macro is valid SciTECO code, so it can be pasted into a SciTECO script file directly
- try to avoid platform-dependencies and undesired side-effects, e.g. the search/replace registers should be backed up if you modify them, etc.

## Skip Function

Jumps to the end of the next "function" - actually just to the end of the next pair of balanced curly braces. This is more or less sufficient in many languages that use curly braces for code blocks.

    ^U#sf/(
      <@S"^E[{,}]" -A-^^{"=1|-'%.n"=1;'>
    )/
