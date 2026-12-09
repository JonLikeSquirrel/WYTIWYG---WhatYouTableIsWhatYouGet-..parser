<h1>WYTIWYG</h1> <sup>What.You.Table.Is.What.You.Get</sup>
<hr>
<br>
*Impractically spec-tactical.*
---
- **Table-driven:** Parsing behavior is defined through tables rather than hardcoded per-format parsing logic.
- **Prototype-based:** Tables share predefined structural interfaces.
- **Reusable:** Multiple tables can implement the same prototype.
- **Explicit:** Individual files can override inherited parsing configuration.
- **Hierarchical:** Folder configuration can be inherited through bubbling.
- **Extension-aware:** File extensions can determine table selection through named lists.
- **Data-oriented:** Parsing configuration is represented through structured identities and table definitions.







.......................................... vvv blegh vvv ......................................



## Overview

WYTIWYG is a table-driven parsing architecture built around predefined prototypes, explicitly defined tables, and hierarchical table selection.

Rather than relying on separate parsers for individual languages or file formats, WYTIWYG uses shared parsing infrastructure with selectable tables.

The objective is to define parsing behavior through data, where the structure of the tables determines how source content is interpreted.

## Architecture

The architecture is divided into four primary components:

1. **Prototypes** — Define and reserve the structural slots available to tables.
2. **Tables** — Define actual parsing data using the slots reserved by prototypes.
3. **Lists** — Associate file extensions with prototype identifiers and their corresponding parsing tables.
4. **Bubbling** — Resolve which parsing table applies to a file by examining its own configuration and inherited folder configuration.

---

## 1. Prototypes

Prototypes define the structural interface that tables must implement.

A prototype reserves a collection of named or indexed slots. These slots establish the expected structure of a table before the table itself is defined.

Think of prototypes as declarations of available table structure, similar in concept to function prototypes in C.

A prototype does not contain the actual parsing table. It defines the interface that a table must satisfy.

### Prototype responsibilities

- Reserve table slots.
- Establish slot identities.
- Define the expected structural arrangement.
- Provide prototype identifiers (enums).
- Allow multiple tables to implement the same prototype.

### Conceptual example

```c
enum PROTOTYPE {
    PROTOTYPE_HTML,
    PROTOTYPE_C,
    PROTOTYPE_JS,
    PROTOTYPE_PYTHON
};
```

These identifiers represent prototype definitions, not individual parsing tables.

---

## 2. Table Definitions

Tables provide the actual data associated with a prototype.

Each table references a prototype and supplies its reserved slots with concrete parsing definitions.

Multiple tables can implement the same prototype, allowing different parsing configurations to share a common structural interface.

### Table characteristics

- Implements a previously declared prototype.
- Defines the contents of reserved slots.
- Supplies parsing identities and operations.
- Can be selected independently of its prototype declaration.
- Can be reused by multiple files and folders.

The prototype establishes what slots exist. The table establishes what those slots contain.

---

## 3. Named Table Lists

Named lists provide a selection layer between file identification and table execution.

A list contains associations between file extensions and prototype identifiers.

The prototype identifier determines which compatible table is selected for parsing.

### Conceptual example

```text
WEB_LIST
    .html  → PROTOTYPE_HTML
    .css   → PROTOTYPE_CSS
    .js    → PROTOTYPE_JS
    .php   → PROTOTYPE_PHP

SOURCE_LIST
    .c     → PROTOTYPE_C
    .h     → PROTOTYPE_C
    .js    → PROTOTYPE_JS
```

The list does not need to duplicate the parsing table itself.

It identifies the prototype used to resolve the appropriate table.

### Why use lists?

- One list can describe an entire collection of file extensions.
- Multiple lists can reference the same prototypes.
- Different folders can use different lists.
- File extensions determine table selection without requiring individual file assignments.

---

## 4. File-Specific Table Assignment

A file can optionally receive an explicit parsing-table assignment through its file configuration or path definition.

When an explicit table is supplied, it takes precedence over extension-based selection.

This allows individual files to override the default parsing behavior inherited from their containing folders.

### Selection precedence

1. Explicit table assigned to the file.
2. Matching extension in the applicable folder's named list.
3. Single table assigned to the applicable folder.
4. Continue bubbling toward parent folders.

An explicitly assigned table removes the need to determine the parsing table from the file extension.

---

## 5. Hierarchical Bubbling

WYTIWYG uses folder hierarchy to resolve parsing configuration.

A folder can provide either:

- A named table list.
- A single parsing table.
- No parsing configuration, allowing inheritance from its parent.

When a folder is processed, its files evaluate their applicable parsing configuration.

If no file-specific assignment exists, the containing folder is examined.

If the containing folder does not provide an applicable configuration, resolution continues toward its parent.

### Example folder structure

```text
WEB/
│
├── [WEB_LIST]
│
├── index.html
├── style.css
├── script.js
│
├── COMPONENTS/
│   ├── [COMPONENT_LIST]
│   ├── header.html
│   └── footer.html
│
└── SPECIAL/
    ├── [SINGLE_TABLE]
    ├── custom.data
    └── custom.script
```

### Resolution behavior

**WEB/**

Provides `WEB_LIST`.

Files use extension-based table selection.

**COMPONENTS/**

Provides its own `COMPONENT_LIST`.

Files use the local list rather than automatically inheriting `WEB_LIST`.

**SPECIAL/**

Provides one explicit table.

Files use that table unless an individual file supplies its own override.

This creates a hierarchical configuration system where folders can establish, replace, or inherit parsing behavior.

---

## 6. Parsing Workflow

The general resolution process:

```text
FILE
  │
  ▼
CHECK EXPLICIT TABLE
  │
  ├── FOUND → USE TABLE
  │
  ▼
CHECK CONTAINING FOLDER
  │
  ├── NAMED LIST → MATCH EXTENSION
  │                    │
  │                    ▼
  │               SELECT TABLE
  │
  ├── SINGLE TABLE → USE TABLE
  │
  └── NO CONFIGURATION
           │
           ▼
      BUBBLE TO PARENT
           │
           ▼
      REPEAT RESOLUTION
```

Once a compatible table has been resolved, the parsing process uses that table's definitions.

---

## 7. 


- **Table-driven:** Parsing behavior is defined through tables rather than hardcoded per-format parsing logic.
- **Prototype-based:** Tables share predefined structural interfaces.
- **Reusable:** Multiple tables can implement the same prototype.
- **Explicit:** Individual files can override inherited parsing configuration.
- **Hierarchical:** Folder configuration can be inherited through bubbling.
- **Extension-aware:** File extensions can determine table selection through named lists.
- **Data-oriented:** Parsing configuration is represented through structured identities and table definitions.

## Project Status

**Prototype / Architecture Development**

The architecture and table-selection model are being developed toward a unified, data-driven parsing system.

Implementation details, table layouts, prototype identities, and resolution rules will be documented as the system develops.

---

*WYTIWYG — What.You.Table.Is.What.You.Get.*

*Impractically spec-tactical.*



................................. vvv from youtube desc vvv ....................................................................



+ So a WYTIWYG - WhatYouTableIsWhatYouGet parser, be like:
- Give me all C regions.
- Give me all preprocessor regions.
- Give me all strings.
- Give me all blocks.
- Give me everything inside this scope.
! Fill out the table, or include a table thats already filled out (for when or if there is overlap between languages and a table can be used to evaluate both or wherever its included at), set up the language or make up a language to use for the keys pick the operations with the path for the next key-bank in the table and presto! :) The FSM will run the scoping depth table key operation identified routine making a single flat marked out location of "all of the things"! Without having to repeatedly rescan the original text, or navigate a bloated slow language restrictive dependent restrictive proprietary mess of a AST 💩glob. :(
    ^ I'm a simple man, literally when parsing thats EXACTLY all I want without the extras.. if thats what you want then this parser might just be your specific cup of tee. ☕🫖 (who says you cant get what you want? Fools do🎭 Don't pity the fool. I don't need semantic understanding. I don't need type checking. I don't need expression trees. I don't need a restrictive/pre-conceptualized/defined complete language model (and neither should you.). I need locations and scopes. Make my own shi. Beoch.)

.. finishing up for Node.Js make it in c++later,  a user table text key match operation driven scope depth resolving lexical analyzing pattern transducer that deliberately generates a flat output representation in the form of "[  { key_id: number, src_idx: number }, { key_id: number, src_idx: number }, ..etc. ]" ..(and the bottom 8 bits or so of the key_id will be used to hold if its the FlexEncapsulator layering/stack, or the RizzEncapsulatee classical-stack, and when it is the last thing or a repeat of things within a FlexEncapsulator layering/stack scoping) to mark out/tag by key represented with an enum along with the src index it was at in the file, the start and end of scope, string, blocks, markup, anything with an opening and closing. Generates a flat output tape rather than a hierarchical AST blob.

I'm really making this for C language, to handle marking out the pre-processor and the c language in a single pass.. it does not evaluate anything, only mark up what is c or pre-processor in a single output that can be used to then pick out only the c or pre-processor specific parts from the single non-hierarchical AST blob. But also for Html, and CSS, and JavaScript, to identify:

"strings"

{blocks}

#if
#elif
#else
#endif

&lt;div&gt;&lt;/div&gt;

[square]

(paranth)

#region
    [or(this{anything})]
#endregion

.. python, I'll add support for pattern matching tabulation spacing for scope and such later. Post it on Github, need to finish up starting a game engine and making my JonsScript Assembler will be the 1st 100% ECMA-262 complaint JavaScript implementation, and I'm starting to migrate over to my own ES is not an OS the OperatingSystem is a failed concept. (if the operating system was not a failed concept, then I would be able to type "Angled brackets" in this text field.. but I cant type "Angled brackets" in this text field, because this garbage called an OS is a literal joke. 🤷‍♂️)



[JonsScript] Then ES "JonsCode" an Environment System. Release JonsScript on the ES. JonsScript will be first JS to 100% ECMA-262(then making a better standard with useful bells and whistles) compliant cross platform Desktop/Mobile engine that will actually utilize 8/16/32/64bit CPU's for high performance data processing/gaming on the ES(not an OS) because I'm making a new language that is not "c language" I'm betting that "c language" will be be able to run within my cross hardware language it will be transpiling abstraction cost free magic*.

*magic: Magic isn't real, but pretty much like magic compared to the "modern OS". Haha, I'm making some really big bets, I already have my own JS engine and stretching it into a whole environment to run systems.. need to pull this all off flawlessly.. well getting their wont be flawless, but the product it could be close enough that it might as well be.

+ NOTE:
_ A. Operating Environment
_ B. Environment System ← an "ES" is not a thing yet, making this, not an "OS", its an "ES".
_ C. Operating System
Hardware → OE → ES → Kernel or OS or may not want a Kernel or OS, the ES has the OE validated/secure/functional for use thats covered unless you want another layer.

.. when the "Polyglot Markup/Scope Depth Parser" is done I'll put it on Github, or here in the desc if I can make it fit in the text field. I have a fancy logout for it, the parser runs off a couple steps/stages as a simple concept, attempt to make it easy to modify and add to it.

That's it.  Full Playlist| 🔴 https://www.youtube.com/live/aZY7xtBh2f0?si=wCxUNN-jLko9v0iz
