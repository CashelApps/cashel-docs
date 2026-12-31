---
title: "AssemblyScript"
description: "A script or module can be written in AssemblyScript, a language much like TypeScript, instead of Luau."
part: "game-files"
slug: "game-files/assemblyscript"
order: 384
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AssemblyScript

A script or module can be written in AssemblyScript, a language much like TypeScript, instead of Luau. It is compiled to WebAssembly and kept as its own file beside the game's other scripts. This page covers how to write, store and import AssemblyScript files.

- A script or module may be written in AssemblyScript, a TypeScript-like language compiled to WebAssembly, instead of Luau: `replace_script` and `replace_module` take `"language": "assemblyscript"` (Luau, the default, is left out). Each is the file `scripts/<script>.ts` or `modules/<module>.ts`. A game moves to format 11 when it first saves one, in the same change; removing or undoing every one keeps format 11.
- An AssemblyScript script imports a module as `import { City } from "../modules/City"`, and a module imports another the same way or as `"./City"`. Only AssemblyScript modules can be imported, and only by AssemblyScript sources; a Luau script `require`s only Luau modules. Scripts and modules reach the game through the door the Studio puts beside them when it compiles, `import { game } from "../game"`.
- The engine runs an AssemblyScript script's compiled code, which the game keeps beside its source (`set_compiled_code`: the WebAssembly as base64, the compiler and its options, and a `sha256:` hash of the compiler, the script's source and every AssemblyScript module's id and source, in id order). The Studio compiles each script that needs it whenever a `.ts` file is saved, in the same change. A script without compiled code, or with code compiled from what it no longer holds, is a problem until it is compiled again, as is compiled code without its script (`remove_compiled_code` takes it away), one script's code over 1,024 KB or all of it over 4,096 KB. Removing a script, or writing it in Luau, removes its compiled code too.
- In the text form, a script or module in AssemblyScript says so after its id (`script <id> assemblyscript`), and `compiled <id> "<compiler>" sha256:<hex>` blocks follow the modules, holding the WebAssembly as base64, 76 letters a line behind `| `. The files hold no compiled code: the Studio writes it.
