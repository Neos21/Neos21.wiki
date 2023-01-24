- **[Repositories](https://github.com/Neos21?tab=repositories) : [List Repos](https://neos21.github.io/list-repos/?user=Neos21)**
- <https://github.com/search?type=Repositories&l=LANGUAGE-NAME&q=KEYWORD>
- [linguist/languages.yml](https://github.com/github/linguist/blob/master/lib/linguist/languages.yml) … **662 (2022-10-03)**
  ```bash
  $ wget https://raw.githubusercontent.com/github/linguist/master/lib/linguist/languages.yml
  $ yq -j eval ./languages.yml > ./languages.json
  $ jq -r 'keys[]' ./languages.json > ./linguist.txt
  ```
- Add Counters And ToC Links [Bookmarklet](https://neos21.github.io/bookmarkletify/)
  ```javascript
  javascript:((total, querySelector, All, h1s = [...document[querySelector + All]('#wiki-body h1')], lis, count, links, code) => {
    links = h1s.map(h1 => {
      lis = [...h1.nextElementSibling['querySelector' + 'All']('li')];
      // Count
      count = lis.length;
      total += count;
      h1.innerHTML += ` ... ${count}`;
      // Colour Icon
      lis.forEach(li => {
        code = li['querySelector']('code');
        if(code) code.outerHTML = `<span class="ci" style="background:${code.textContent}"></span>`;
      });
      // Link List
      return `<li><a href="${h1['querySelector']('a').href}">${h1.textContent}</a></li>`;
    });
    // Insert Link List And Colour Icon CSS
    h1s[0].insertAdjacentHTML('beforebegin', `<ul><li><strong>Total : ${total}</strong></li>${links.join('')}</ul><style>.ci{display:inline-block;width:10px;height:10px;border-radius:50%}strong{color:#f00}</style>`);
  })(0, 'querySelector', 'All');
  ```

# [ ] To Learn (Colours)

1. `#814ccc` 1C Enterprise
1. `#38761d` 2-Dimensional Array
1. `#004289` 4D
1. `#e8274b` ABAP
1. `#555e25` ABAP CDS
1. `#b9d9ff` AGS Script
1. `#34eb6b` AIDL
1. `#3aa2b5` AL
1. `#e6efbb` AMPL
1. `#9dc3ff` ANTLR
1. `#2acca8` API Blueprint
1. `#5a8164` APL
1. `#9400ff` **ASP.NET**
1. `#1ac620` ATS
1. `#882b0f` **ActionScript**
1. `#02f88c` Ada
1. `#800000` Adblock Filter List
1. `#fa0f00` Adobe Font Metrics
1. `#315665` Agda
    1. `#315665` Literate Agda
1. `#64c800` Alloy
1. `#a89663` Altium Designer
1. `#c7d7dc` AngelScript
1. `#ff269e` Antlers
1. `#1797c0` Apex
1. `#aa2afe` Arc
1. `#73a0c5` **AsciiDoc**
1. `#a957b0` AspectJ
1. `#6e4c13` **Assembly**
    1. `#0b3d91` Apollo Guidance Computer
    1. `#005daa` Motorola 68K Assembly
    1. Unix Assembly
1. `#ff0000` Asymptote
1. `#9cc134` Augeas
1. `#1c3552` AutoIt
1. `#0040ff` Avro IDL
1. `#ff0000` **BASIC**
1. `#ff5000` Ballerina
1. `#a52f4e` Beef
1. `#15a13c` Berry
1. `#519aba` Bicep
1. `#5562ac` Bikeshed
1. `#00bce4` BitBake
1. `#f7523f` Blade
1. `#00ffae` BlitzBasic
1. `#cd6400` BlitzMax
1. `#12223c` Bluespec
1. `#d4bec1` Boo
1. `#c80fa0` Boogie
1. `#2f2530` **Brainfuck**
1. `#66aabb` BrighterScript
1. `#662d91` Brightscript
1. `#0092d1` CAP CDS
1. `#00a300` CLIPS
1. `#f1a42b` COLLADA
1. `#244776` CSON
1. `#5886e1` CUE
1. `#00007a` CWeb
1. `#483465` Cabal Config
1. `#00ef8b` Cadence
1. `#ff4a48` Cairo
1. `#c42727` Cap'n Proto
1. `#dfa535` Ceylon
1. `#8dc63f` Chapel
1. `#3f8000` ChucK
1. `#ccccff` Cirru
1. `#db901e` Clarion
1. `#5546ff` Clarity
1. `#6a40fd` Classic ASP
1. `#3f85af` Clean
1. `#e4e6f3` Click
1. `#0d948f` Closure Templates
1. `#ffa000` Cloud Firestore Security Rules
1. `#140f46` CodeQL
1. `#ed2cd6` ColdFusion
    1. `#ed2cd6` ColdFusion CFC
1. `#b5314c` Common Workflow Language
1. `#b0ce4e` Component Pascal
1. `#d0b68c` Coq
1. `#000100` Crystal
1. `#1a1a1a` Csound
1. `#1a1a1a` Csound Document
1. `#1a1a1a` Csound Score
1. `#3a4e3a` Cuda
1. `#531242` Curry
1. `#fedf5b` Cython
1. `#ba595e` D
1. `#447265` DM
1. `#ffec25` Dafny
1. `#8eff23` Darcs Patch
1. `#00b4ab` **Dart**
1. `#003a52` DataWeave
1. `#d70751` Debian Package Control File
1. `#fbee96` DenizenScript
1. `#dfafff` Dhall
1. `#aace60` DirectX 3D File
1. `#cca760` Dogescript
1. `#6c616e` Dylan
1. `#ccce35` E
1. `#8a1267` ECL
1. `#a78649` EQ
1. `#2af0ff` Earthly
1. `#4d6977` Eiffel
1. `#6e4a7e` **Elixir**
1. `#60b5cc` **Elm**
1. `#55bb55` Elvish
1. `#c065db` **Emacs Lisp**
1. `#fff4f3` **EmberScript**
1. `#b83998` **Erlang**
1. `#ff790b` Euphoria
1. `#b845fc` **F#**
1. `#572e30` F*
1. `#ffddbb` FIGlet Font
1. `#88ccff` FLUX
1. `#636746` Factor
1. `#7b9db4` Fancy
1. `#14253c` Fantom
1. `#c37240` Faust
1. `#fff3d7` Fennel
1. `#f6b900` Filebench WML
1. `#ffcc33` Fluent
1. `#341708` Forth
    1. MUF
1. `#4d41b1` **Fortran**
    1. `#4d41b1` Fortran Free Form
1. `#867db1` FreeBasic
1. `#0050b2` **FreeMarker**
1. `#00cafe` Frege
1. `#5f021f` Futhark
1. `#d08cf2` G-code
1. `#ffc766` GAML
1. `#f49a22` GAMS
1. `#0000cc` GAP
1. `#ffcfab` GCC Machine Description
1. `#355570` GDScript
1. `#003058` GEDCOM
1. `#5686a5` GLSL
1. `#ff6800` GSC
1. `#71b417` Game Maker Language
1. `#701516` **Gemfile.lock**
1. `#ff6900` Gemini
1. `#63408e` Genero
1. `#d8df39` Genero Forms
1. `#fb855d` Genie
1. `#951531` Genshi
1. `#d20b00` Gerber Image
1. `#5b2063` Gherkin
1. `#f44d27` Git Revision List
1. `#ffaff3` Gleam
1. `#c1ac7f` Glyph
1. `#f0a9f0` Gnuplot
1. `#00add8` **Go Checksums**
1. `#00add8` **Go Module**
1. `#88562a` Golo
1. `#82937f` Gosu
1. `#615f8b` Grace
1. `#ff0000` Grammatical Framework
1. `#e10098` GraphQL
1. `#2596be` **Graphviz (DOT)**
1. `#106da9` HAProxy
1. `#aace60` HLSL
1. `#9ff8ee` HOCON
1. `#005c9c` HTTP
1. `#f68712` HXML
1. `#0e60e3` Harbour
1. `#5e5086` **Haskell**
    1. `#5e5086` Literate Haskell
    1. C2hs Haskell
1. `#df7900` **Haxe**
1. `#dce200` HiveQL
1. `#ffefaf` HolyC
1. `#7790b2` Hy
1. `#a3522f` IDL
1. `#0000cc` IGOR Pro
1. `#b30000` Idris
1. `#99aaff` ImageJ Macro
1. `#264b99` Inno Setup
1. `#a9188d` Io
1. `#078193` Ioke
1. `#fefe00` Isabelle
    1. `#fefe00` Isabelle ROOT
1. `#9eedff` J
1. `#b07219` JAR Manifest
1. `#267cb9` JSON5
1. `#0c479c` JSONLD
1. `#40d47e` JSONiq
1. `#0886a5` Janet
1. `#d03600` Jasmin
1. `#2a6277` Java Properties
1. `#15c213` Jest Snapshot
1. `#21d789` JetBrains MPS
1. `#a52a22` Jinja
1. `#843179` Jolie
1. `#0064bd` **Jsonnet**
1. `#a270ba` **Julia**
1. `#da5b0b` **Jupyter Notebook**
1. `#28430a` KRL
1. `#773b37` Kaitai Struct
1. `#6f8042` KakouneScript
1. `#2f4aab` KiCad Layout
1. `#2f4aab` KiCad Legacy Layout
1. `#2f4aab` KiCad Schematic
1. `#4c3023` LFE
1. `#185619` **LLVM**
1. `#cc9900` LOLCODE
1. `#3d9970` LSL
1. `#fede06` LabVIEW
1. `#2980b9` Lark
1. `#999999` Lasso
1. `#f2a542` Latte
1. `#dbca00` Lex
    1. `#dbca00` JFlex
    1. `#56b3cb` Jison Lex
1. `#0e74ff` LigoLANG
    1. `#3be133` CameLIGO
    1. `#ff5847` ReasonLIGO
1. `#9ccc7c` LilyPond
1. `#67b8de` Liquid
1. `#499886` LiveScript
1. `#295b9a` Logtalk
1. `#652b81` LookML
1. `#e16737` MATLAB
1. `#00a6a6` MAXScript
1. `#5ec8db` MLIR
1. `#62a8d6` MQL4
1. `#4a76b8` MQL5
1. `#b7e1f4` MTML
1. `#d8ffff` Macaulay2
1. `#7e858d` Mako
1. `#42bff2` Marko
1. `#f97732` Mask
1. `#dd1100` Mathematica
1. `#c4a79c` Max
1. `#ff2b2b` Mercury
1. `#007800` Meson
1. `#8f14e9` Metal
1. `#ff1111` MiniYAML
1. `#02b046` Mint
1. `#c7a938` Mirah
1. `#de1d31` Modelica
1. `#10253f` Modula-2
1. `#223388` Modula-3
1. `#8d6747` Monkey C
1. `#ff4585` MoonScript
1. `#fbb03b` Motoko
1. `#4a137a` Move
1. `#724b3b` Mustache
1. `#28431f` NCL
1. `#111522` NWScript
1. `#1d2c4e` Nasal
1. `#990000` Nearley
1. `#3d3c6e` Nemerle
1. `#0aa0ff` NetLinx
1. `#747faa` NetLinx+ERB
1. `#ff6375` NetLogo
1. `#87aed7` **NewLisp**
1. `#3ac486` Nextflow
1. `#ffc200` Nim
1. `#009917` Nit
1. `#7e7eff` Nix
1. `#c9df40` Nu
1. `#3d8137` **Nunjucks**
1. `#3be133` **OCaml**
1. `#424893` ObjectScript
1. `#438eff` **Objective-C**
1. `#6866fb` **Objective-C++**
1. `#ff0c5a` Objective-J
1. `#60affe` Odin
1. `#cabbff` Omgrofl
1. `#f7ede0` Opal
1. `#7d9199` Open Policy Agent
1. `#5ce600` OpenEdge ABL
1. `#aa70ff` OpenQASM
1. `#e5cd45` OpenSCAD
1. `#77aa99` Org
1. `#cdd0e3` Oxygene
1. `#fab738` Oz
1. `#7055b5` P4
1. `#234d6b` PEG.js
1. `#6bac65` POV-Ray SDL
1. `#cc0000` Pan
1. `#6600cc` Papyrus
1. `#f3ca0a` Parrot
    1. Parrot Assembly
    1. Parrot Internal Representation
1. `#e3f171` **Pascal**
1. `#dbb284` Pawn
1. `#c76f5b` **Pep8**
1. `#6067af` PicoLisp
1. `#fcd7de` PigLatin
1. `#005390` Pike
1. `#d80074` PogoScript
1. `#f8bd00` Portugol
1. `#da291c` **PostScript**
1. `#8f0f8d` PowerBuilder
1. `#0c344b` **Prisma**
1. `#0096d8` Processing
1. `#3b2f63` Procfile
1. `#74283c` Prolog
    1. `#001d9d` ECLiPSe
1. `#de0000` Promela
1. `#7fa2a7` Propeller Spin
1. `#302b6d` Puppet
1. `#5a6986` PureBasic
1. `#1d222d` PureScript
1. `#fed659` Q#
1. `#44a51c` QML
1. `#00b841` Qt Script
1. `#882233` Quake
1. `#198ce7` R
1. `#77d9fb` RAML
1. `#701516` RDoc
1. `#d90e09` REXX
1. `#198ce7` RMarkdown
1. `#2bde21` RPGLE
1. `#665a4e` RUNOFF
1. `#3c5caa` Racket
1. `#9d5200` Ragel
1. `#0000fb` **Raku**
1. `#fffaa0` Rascal
1. `#ed5051` ReScript
1. `#ff5847` Reason
1. `#358a5b` Rebol
1. `#0673ba` Record Jar
1. `#f50000` Red
1. `#009a00` Regular Expression
1. `#ff7f7f` Ren'Py
1. `#2d54cb` Ring
1. `#00c0b5` RobotFramework
1. `#ecdebe` Roff
    1. `#ecdebe` Roff Manpage
    1. Pic
1. `#cc0088` Rouge
1. `#de3941` RouterOS Script
1. `#b34936` SAS
1. `#0c4597` SPARQL
1. `#3f3f3f` SQF
1. `#e38c00` **SQL**
1. `#e38c00` SQLPL
1. `#348a34` SRecode Template
1. `#373b5e` STL
1. `#ff9900` SVG
1. `#646464` SaltStack
1. `#bd181a` **Scaml**
1. `#1e4aec` **Scheme**
1. `#ca0f21` Scilab
1. `#0579aa` Self
1. `#222c37` ShaderLab
1. `#cecfcb` ShellCheck Config
1. `#120f14` Shen
1. `#64e6ad` Singularity
1. `#007eff` Slash
1. `#003fa2` Slice
1. `#2b2b2b` Slim
1. `#c94949` SmPL
1. `#596706` **Smalltalk**
    1. STON
1. `#f0c040` **Smarty**
1. `#aa6746` Solidity
1. `#f69e1d` SourcePawn
1. `#800000` Squirrel
1. `#b2011d` Stan
1. `#dc566d` Standard ML
1. `#76d275` **Starlark**
1. `#1a5f91` Stata
1. `#3fb34f` StringTemplate
1. `#9e0101` SubRip Text
1. `#2fcc9f` SugarSS
1. `#46390b` SuperCollider
1. `#dae1c2` SystemVerilog
1. `#a0aa87` TI Program
1. `#4b0079` TLA
1. `#9c4221` **TOML**
1. `#e38c00` TSQL
1. `#237346` **TSV**
1. `#0178b8` TXL
1. `#333333` Talon
1. `#e4cc98` **Tcl**
1. `#00004c` Terra
1. `#df66e4` TextMate Properties
1. `#ffe7ac` Textile
1. `#d12127` Thrift
1. `#cf142b` Turing
1. `#222c37` Unity3D Asset
1. `#9933cc` Uno
1. `#a54c4d` UnrealScript
1. `#ccccee` UrWeb
1. `#4f87c4` V
1. `#148aa8` VCL
1. `#adb2cb` VHDL
1. `#a56de2` Vala
1. `#f26025` Valve Data Format
1. `#b2b7f8` Verilog
1. `#199f4b` Vim Help File
1. `#199f4b` Vim Snippet
1. `#1f1f1f` Volt
1. `#2980b9` Vyper
1. `#5b70bd` Web Ontology Language
1. `#04133b` WebAssembly
1. `#d5c397` Whiley
1. `#fc5757` Wikitext
1. `#52d5ff` Windows Registry Entries
1. `#ff0000` Witcher Script
1. `#a23738` Wollok
1. `#f7e43f` World of Warcraft Addon Data
1. `#383838` Wren
1. `#4b6bef` X10
1. `#99da07` XC
1. `#0060ac` **XML**
    1. `#0060ac` XML Property List
    1. Maven POM
1. `#5232e7` XQuery
1. `#eb8ceb` XSLT
1. `#81bd41` Xojo
1. `#285eef` Xonsh
1. `#24255d` Xtend
1. `#cb171e` **YAML**
1. `#220000` YARA
1. `#32ab90` YASnippet
1. `#4b6c4b` Yacc
    1. `#6a463f` Bison
    1. `#56b3cb` Jison
1. `#794932` Yul
1. `#0d665e` ZAP
1. `#dc75e5` ZIL
1. `#00bcd1` ZenScript
1. `#118f9e` Zephir
1. `#d67711` Zimpl
1. `#913960` eC
1. `#00b171` hoon
1. `#1da6e0` kvlang
1. `#3d57c3` mIRC Script
1. `#e22837` mcfunction
1. `#244963` mupad
1. `#94b0c7` nesC
1. `#b0b77e` ooc
1. `#0040cd` q
1. `#141414` reStructuredText
1. `#42f1f4` wdl
1. `#7582d1` wisp
1. `#403a40` xBase


# [ ] To Learn (No Colours)

1. ABNF
1. ASL
1. ASN.1
1. Befunge
1. C-ObjDump
1. CIL
1. **COBOL**
1. CODEOWNERS
1. **CartoCSS**
1. Charity
1. Checksums
1. CoNLL-U
1. Cool
1. Cpp-ObjDump
1. Creole
1. Cue Sheet
1. Cycript
1. D-ObjDump
1. DIGITAL Command Language
1. DNS Zone
1. DTrace
1. **Diff**
1. **E-mail**
1. EBNF
1. Eagle
1. Edje Data Collection
1. Formatted
1. GDB
1. GN
1. Gettext Catalog
1. Glyph Bitmap Distribution Format
1. Graph Modeling Language
1. HyPhy
1. IRC log
1. Inform 7
1. Kit
1. Kusto
1. LTspice Symbol
1. Lean
1. Limbo
1. Linker Script
1. Linux Kernel Module
1. Logos
1. LoomScript
1. M
1. M4
    1. M4Sugar
1. Microsoft Developer Studio Project
1. Microsoft Visual Studio Solution
1. MiniD
1. Module Management System
1. Monkey
1. Moocode
1. Muse
1. Myghty
1. NASL
1. NEON
1. NL
1. NSIS
1. **Ninja**
1. ObjDump
1. Object Data Instance Notation
1. Opa
1. OpenStep Property List
1. OpenType Feature File
1. Ox
1. Pickle
1. Pod
1. Pod 6
1. Pony
1. Proguard
1. Protocol Buffer
1. Protocol Buffer Text Format
1. Public Key
1. Pure Data
1. QMake
1. REALbasic
1. RPC
1. RPM Spec
1. Raw token data
1. Redcode
1. Redirect Rules
1. RenderScript
    1. Filterscript
1. **Rich Text Format**
1. SELinux Policy
1. SMT
1. STAR
1. SWIG
1. Sage
1. ShellSession
1. Sieve
1. Smali
1. Soong
1. Spline Font Database
1. Tea
1. Texinfo
1. Turtle
1. Type Language
1. Wavefront Material
1. Wavefront Object
1. WebIDL
1. WebVTT
1. Win32 Message File
1. X Font Directory Index
1. XCompose
1. XPages
1. XProc
1. XS
1. YANG
1. Zeek
1. desktop
1. dircolors
1. edn
1. **robots.txt**


# [x] Learned (Colours)

1. `#a9157e` [Ant Build System](https://github.com/Neos21/legacy-of-ant)
1. `#d12127` [ApacheConf](https://github.com/Neos21/practice-apache-conf)
1. `#101f1f` [AppleScript](https://github.com/Neos21/practice-applescript)
1. `#ff5a03` [Astro](https://github.com/Neos21/practice-astro)
1. `#6594b9` [AutoHotkey](https://github.com/Neos21/practice-autohotkey)
1. `#c30e9b` [Awk](https://github.com/Neos21/practice-awk)
1. `#c1f12e` [Batchfile](https://github.com/Neos21/m3u8-to-mp4) : (Windows Command Prompt)
1. `#ffd539` [Browserslist](https://github.com/Neos21/practice-browserslist)
1. `#555555` [C](https://github.com/Neos21/c-cowsay)
    1. `#ed2e2d` OpenCL
    1. `#4e3617` Unified Parallel C
    1. X BitMap
    1. X PixMap
1. `#f34b7d` [C++](https://github.com/Neos21/practice-cpp)
1. `#178600` [C#](https://github.com/Neos21/poc-yukkuri-cli) : [Unity](https://github.com/Neos21/practice-unity-first-2d-game)
1. `#db5855` [Clojure](https://github.com/Neos21/practice-clojure)
1. `#da3434` [CMake](https://github.com/Neos21/practice-cmake)
1. `#244776` [CoffeeScript](https://github.com/Neos21/practice-coffeescript)
    1. `#244776` Literate CoffeeScript
1. `#3fb68b` [Common Lisp](https://github.com/Neos21/practice-common-lisp)
1. `#563d7c` [CSS](https://github.com/Neos21/neos-normalize)
    1. `#dc3a0c` PostCSS
1. `#237346` [CSV](https://github.com/Neos21/practice-csv)
1. `#384d54` [Dockerfile](https://github.com/Neos21/docker-oci-cli) : [Docker Compose](https://github.com/Neos21/practice-python-scraping)
1. `#a91e50` [EJS](https://github.com/Neos21/practice-ejs)
1. `#00add8` [Go](https://github.com/Neos21/practice-go-lang)
1. `#02303a` [Gradle](https://github.com/Neos21/practice-gradle)
1. `#4298b8` [Groovy](https://github.com/Neos21/practice-jenkins)
    1. `#4298b8` Groovy Server Pages
1. `#878787` [Hack](https://github.com/Neos21/practice-hack)
1. `#ece2a9` [Haml](https://github.com/Neos21/practice-haml)
1. `#f7931e` [Handlebars](https://github.com/Neos21/practice-handlebars)
1. `#e34c26` [HTML](https://github.com/Neos21/webrtc-video-chat) : [HTA](https://github.com/Neos21/hta-memo)
    1. `#2e1052` HTML+ECR
    1. `#6e4a7e` HTML+EEX
    1. `#701516` HTML+ERB
    1. `#4f5d95` HTML+PHP
    1. `#512be4` HTML+Razor
1. `#d1dbe0` [INI](https://github.com/Neos21/practice-git-attributes)
    1. `#fff1f2` EditorConfig
    1. `#f44d27` Git Attributes
    1. `#f44d27` Git Config
    1. `#000000` Ignore List
    1. `#cb3837` NPM Config
    1. `#2d004d` nanorc
    1. Readline Config
    1. SSH Config
    1. Wget Config
    1. cURL Config
1. `#b07219` [Java](https://github.com/Neos21/practice-javafx-opencv)
    1. `#2a6277` Java Server Pages
1. `#f1e05a` [JavaScript](https://github.com/Neos21/req-cmd) : [Browser ECMAScript](https://github.com/Neos21/bookmarklets) ・ [Node.js](https://github.com/Neos21/simple-notify) ・ [Deno](https://github.com/Neos21/google-translator)
    1. `#913960` Ecere Projects
    1. `#f1e05a` JavaScript+ERB
1. `#292929` [JSON](https://github.com/Neos21/vscode-non-italic-monokai)
    1. `#292929` JSON with Comments
1. `#a97bff` [Kotlin](https://github.com/Neos21/practice-kotlin)
1. `#1d365d` [Less](https://github.com/Neos21/practice-less)
1. `#000080` [Lua](https://github.com/Neos21/practice-lua)
1. `#427819` [Makefile](https://github.com/Neos21/practice-makefile)
1. `#083fa1` [Markdown](https://github.com/Neos21/neo.s21.xrea.com)
1. `#009639` [Nginx](https://github.com/Neos21/practice-nginx-nodes-on-docker-compose)
1. `#0298c3` [Perl](https://github.com/Neos21/practice-perl)
1. `#4f5d95` [PHP](https://github.com/Neos21/solilog)
1. `#dad8d8` [PLSQL](https://github.com/Neos21/practice-pl-sql)
1. `#336790` [PLpgSQL](https://github.com/Neos21/practice-pl-pg-sql)
1. `#012456` [PowerShell](https://github.com/Neos21/simple-toast)
1. `#a86454` [Pug](https://github.com/Neos21/practice-pug)
1. `#3572a5` [Python](https://github.com/Neos21/neos-python-note)
    1. `#069406` Easybuild
    1. `#9c8af9` NumPy
    1. `#3572a5` Python console
    1. `#3572a5` Python traceback
1. `#a71e49` [Riot](https://github.com/Neos21/practice-riot)
1. `#701516` [Ruby](https://github.com/Neos21/neos-ruby-bookmarks) : [Rails](https://github.com/Neos21/practice-dot-install-rails)
1. `#dea584` [Rust](https://github.com/Neos21/practice-wasm-rust)
1. `#a53b70` [Sass](https://github.com/Neos21/dotfiles.github.com)
1. `#c6538c` [SCSS](https://github.com/Neos21/bootstrap3-glyphicons)
1. `#c22d40` [Scala](https://github.com/Neos21/practice-scala)
1. `#89e051` [Shell](https://github.com/Neos21/gh-contributions) : (Bash)
    1. `#0d597f` Alpine Abuild
    1. `#9400ff` Gentoo Ebuild
    1. `#9400ff` Gentoo Eclass
    1. `#4aae47` fish
    1. OpenRC runscript
    1. Tcsh
1. `#ff6347` [Stylus](https://github.com/Neos21/practice-stylus)
1. `#ff3e00` [Svelte](https://github.com/Neos21/practice-svelte) : [Sapper](https://github.com/Neos21/practice-sapper)
1. `#f05138` [Swift](https://github.com/Neos21/multi-cam)
1. `#3d6117` [TeX](https://github.com/Neos21/practice-latex)
    1. `#778899` BibTeX
1. `#c1d026` [Twig](https://github.com/Neos21/practice-twig)
1. `#3178c6` [TypeScript](https://github.com/Neos21/boilerplate-typescript-express) : [Angular](https://github.com/Neos21/angular-utilities) ・ [React](https://github.com/Neos21/nemui-gacha-js)
    1. `#3178c6` TSX
1. `#867db1` [VBA](https://github.com/Neos21/open-excel-with-password-vba)
1. `#15dcdc` [VBScript](https://github.com/Neos21/unlock-excel-book-password)
1. `#507cff` [Velocity Template Language](https://github.com/Neos21/practice-velocity)
1. `#945db7` [Visual Basic .NET](https://github.com/Neos21/practice-vb-dotnet)
1. `#199f4b` [Vim Script](https://github.com/Neos21/practice-vim-script)
1. `#41b883` [Vue](https://github.com/Neos21/list-repos)
1. `#ec915c` [Zig](https://github.com/Neos21/practice-zig)
1. `#c7254e` [jq](https://github.com/Neos21/practice-jq)
1. `#64b970` [sed](https://github.com/Neos21/practice-sed)


# [x] Learned (No Colours)

1. [HCL](https://github.com/Neos21/boilerplate-terraform-private-oke-cluster-with-bastion) : (Terraform)
1. [PlantUML](https://github.com/Neos21/practice-node-uml)
1. [Text](https://github.com/Neos21/practice-detect-encoding)


## [x] Learned (Not Marked)

1. [Algol 68 Genie](https://github.com/Neos21/practice-algol-68-genie)
1. [Excel](https://github.com/Neos21/document-templates)
