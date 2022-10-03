- [Repositories](https://github.com/Neos21?tab=repositories) : [List Repos](https://neos21.github.io/list-repos/?user=Neos21)
- <https://github.com/search?type=Repositories&l=LANGUAGE-NAME&q=KEYWORD>
- [linguist/languages.yml](https://github.com/github/linguist/blob/master/lib/linguist/languages.yml)
    - ```bash
      $ wget https://raw.githubusercontent.com/github/linguist/master/lib/linguist/languages.yml
      $ yq -j eval ./languages.yml > ./languages.json
      $ jq -r 'keys[]' ./languages.json > ./linguist.txt
      ```
- Add Counters And ToC Links [Bookmarklet](https://neos21.github.io/bookmarkletify/)
    - ```javascript
      javascript:((total = 0, elems = [...document.querySelectorAll('#wiki-body h1')], count, links) => {
        links = elems.map(h1 => {
          count = h1.nextElementSibling.children.length;
          total += count;
          h1.innerHTML += ` ... ${count}`;
          return `<li><a href="${h1.querySelector('a').href}">${h1.textContent}</a></li>`;
        });
        elems[0].previousElementSibling.insertAdjacentHTML('afterend', `<ul><li><strong>Total : ${total}</strong></li>${links.join('')}</ul>`);
      })();
      ```


# [ ] To Learn (High Priority)

1. Assembly
1. Astro
1. COBOL
1. CSON
1. CSV
1. CartoCSS
1. Crystal
1. Cuda
1. Cycript
1. Cython
1. D
1. Dart
1. Diff
1. E-mail
1. Elixir
1. Elm
1. Emacs Lisp
1. Erlang
1. F#
1. Fortran
1. FreeMarker
1. Gemfile.lock
1. Git Attributes
1. Git Config
1. Git Revision List
1. Gradle
1. GraphQL
1. Graphviz (DOT)
1. Groovy
1. Groovy Server Pages
1. HTML+ECR
1. HTML+EEX
1. HTML+ERB
1. HTML+PHP
1. HTML+Razor
1. HTTP
1. Haskell
1. Haxe
1. Idris
1. JSON with Comments
1. JSON5
1. Java Properties
1. Java Server Pages
1. JavaScript+ERB
1. Jsonnet
1. Julia
1. Jupyter Notebook
1. KakouneScript
1. Kotlin
1. LLVM
1. LiveScript
1. Lua
1. MATLAB
1. MiniYAML
1. Mustache
1. NewLisp
1. Nginx
1. Nim
1. NumPy
1. OCaml
1. Objective-C
1. Objective-C++
1. PLSQL
1. PLpgSQL
1. Pascal
1. Pep8
1. PostCSS
1. PostScript
1. Prisma
1. Processing
1. Procfile
1. Protocol Buffer
1. Public Key
1. Puppet
1. PureBasic
1. PureScript
1. Q#
1. Qt Script
1. R
1. RDoc
1. RMarkdown
1. Raku
1. Regular Expression
1. Rich Text Format
1. Roff
1. SELinux Policy
1. SQL
1. SSH Config
1. SVG
1. SaltStack
1. Scaml
1. Scheme
1. Smalltalk
1. Smarty
1. Standard ML
1. Starlark
1. Stylus
1. TOML
1. TSV
1. TSX
1. Text
1. Textile
1. Vim Help File
1. Vim Snippet
1. WebAssembly
1. Wget Config
1. XML
1. XML Property List
1. YAML
1. cURL Config
1. dircolors
1. fish
1. robots.txt


# [ ] To Learn (Others)

1. 1C Enterprise
1. 2-Dimensional Array
1. 4D
1. ABAP
1. ABAP CDS
1. ABNF
1. AGS Script
1. AIDL
1. AL
1. AMPL
1. ANTLR
1. API Blueprint
1. APL
1. ASL
1. ASN.1
1. ASP.NET
1. ATS
1. ActionScript
1. Ada
1. Adblock Filter List
1. Adobe Font Metrics
1. Agda
1. Alloy
1. Alpine Abuild
1. Altium Designer
1. AngelScript
1. Antlers
1. ApacheConf
1. Apex
1. Apollo Guidance Computer
1. Arc
1. AsciiDoc
1. AspectJ
1. Asymptote
1. Augeas
1. AutoIt
1. Avro IDL
1. BASIC
1. Ballerina
1. Beef
1. Befunge
1. Berry
1. BibTeX
1. Bicep
1. Bikeshed
1. Bison
1. BitBake
1. Blade
1. BlitzBasic
1. BlitzMax
1. Bluespec
1. Boo
1. Boogie
1. Brainfuck
1. BrighterScript
1. Brightscript
1. C-ObjDump
1. C2hs Haskell
1. CAP CDS
1. CIL
1. CLIPS
1. CODEOWNERS
1. COLLADA
1. CUE
1. CWeb
1. Cabal Config
1. Cadence
1. Cairo
1. CameLIGO
1. Cap'n Proto
1. Ceylon
1. Chapel
1. Charity
1. Checksums
1. ChucK
1. Cirru
1. Clarion
1. Clarity
1. Classic ASP
1. Clean
1. Click
1. Closure Templates
1. Cloud Firestore Security Rules
1. CoNLL-U
1. CodeQL
1. ColdFusion
1. ColdFusion CFC
1. Common Workflow Language
1. Component Pascal
1. Cool
1. Coq
1. Cpp-ObjDump
1. Creole
1. Csound
1. Csound Document
1. Csound Score
1. Cue Sheet
1. Curry
1. D-ObjDump
1. DIGITAL Command Language
1. DM
1. DNS Zone
1. DTrace
1. Dafny
1. Darcs Patch
1. DataWeave
1. Debian Package Control File
1. DenizenScript
1. Dhall
1. DirectX 3D File
1. Dogescript
1. Dylan
1. E
1. EBNF
1. ECL
1. ECLiPSe
1. EQ
1. Eagle
1. Earthly
1. Easybuild
1. Ecere Projects
1. EditorConfig
1. Edje Data Collection
1. Eiffel
1. Elvish
1. EmberScript
1. Euphoria
1. F*
1. FIGlet Font
1. FLUX
1. Factor
1. Fancy
1. Fantom
1. Faust
1. Fennel
1. Filebench WML
1. Filterscript
1. Fluent
1. Formatted
1. Forth
1. Fortran Free Form
1. FreeBasic
1. Frege
1. Futhark
1. G-code
1. GAML
1. GAMS
1. GAP
1. GCC Machine Description
1. GDB
1. GDScript
1. GEDCOM
1. GLSL
1. GN
1. GSC
1. Game Maker Language
1. Gemini
1. Genero
1. Genero Forms
1. Genie
1. Genshi
1. Gentoo Ebuild
1. Gentoo Eclass
1. Gerber Image
1. Gettext Catalog
1. Gherkin
1. Gleam
1. Glyph
1. Glyph Bitmap Distribution Format
1. Gnuplot
1. Go Checksums
1. Go Module
1. Golo
1. Gosu
1. Grace
1. Grammatical Framework
1. Graph Modeling Language
1. HAProxy
1. HLSL
1. HOCON
1. HXML
1. Hack
1. Harbour
1. HiveQL
1. HolyC
1. Hy
1. HyPhy
1. IDL
1. IGOR Pro
1. INI
1. IRC log
1. Ignore List
1. ImageJ Macro
1. Inform 7
1. Inno Setup
1. Io
1. Ioke
1. Isabelle
1. Isabelle ROOT
1. J
1. JAR Manifest
1. JFlex
1. JSONLD
1. JSONiq
1. Janet
1. Jasmin
1. Jest Snapshot
1. JetBrains MPS
1. Jinja
1. Jison
1. Jison Lex
1. Jolie
1. KRL
1. Kaitai Struct
1. KiCad Layout
1. KiCad Legacy Layout
1. KiCad Schematic
1. Kit
1. Kusto
1. LFE
1. LOLCODE
1. LSL
1. LTspice Symbol
1. LabVIEW
1. Lark
1. Lasso
1. Latte
1. Lean
1. Lex
1. LigoLANG
1. LilyPond
1. Limbo
1. Linker Script
1. Linux Kernel Module
1. Liquid
1. Literate Agda
1. Literate CoffeeScript
1. Literate Haskell
1. Logos
1. Logtalk
1. LookML
1. LoomScript
1. M
1. M4
1. M4Sugar
1. MAXScript
1. MLIR
1. MQL4
1. MQL5
1. MTML
1. MUF
1. Macaulay2
1. Mako
1. Marko
1. Mask
1. Mathematica
1. Maven POM
1. Max
1. Mercury
1. Meson
1. Metal
1. Microsoft Developer Studio Project
1. Microsoft Visual Studio Solution
1. MiniD
1. Mint
1. Mirah
1. Modelica
1. Modula-2
1. Modula-3
1. Module Management System
1. Monkey
1. Monkey C
1. Moocode
1. MoonScript
1. Motoko
1. Motorola 68K Assembly
1. Move
1. Muse
1. Myghty
1. NASL
1. NCL
1. NEON
1. NL
1. NPM Config
1. NSIS
1. NWScript
1. Nasal
1. Nearley
1. Nemerle
1. NetLinx
1. NetLinx+ERB
1. NetLogo
1. Nextflow
1. Ninja
1. Nit
1. Nix
1. Nu
1. Nunjucks
1. ObjDump
1. Object Data Instance Notation
1. ObjectScript
1. Objective-J
1. Odin
1. Omgrofl
1. Opa
1. Opal
1. Open Policy Agent
1. OpenCL
1. OpenEdge ABL
1. OpenQASM
1. OpenRC runscript
1. OpenSCAD
1. OpenStep Property List
1. OpenType Feature File
1. Org
1. Ox
1. Oxygene
1. Oz
1. P4
1. PEG.js
1. POV-Ray SDL
1. Pan
1. Papyrus
1. Parrot
1. Parrot Assembly
1. Parrot Internal Representation
1. Pawn
1. Pic
1. Pickle
1. PicoLisp
1. PigLatin
1. Pike
1. Pod
1. Pod 6
1. PogoScript
1. Pony
1. Portugol
1. PowerBuilder
1. Proguard
1. Prolog
1. Promela
1. Propeller Spin
1. Protocol Buffer Text Format
1. Pure Data
1. Python console
1. Python traceback
1. QML
1. QMake
1. Quake
1. RAML
1. REALbasic
1. REXX
1. RPC
1. RPGLE
1. RPM Spec
1. RUNOFF
1. Racket
1. Ragel
1. Rascal
1. Raw token data
1. ReScript
1. Readline Config
1. Reason
1. ReasonLIGO
1. Rebol
1. Record Jar
1. Red
1. Redcode
1. Redirect Rules
1. Ren'Py
1. RenderScript
1. Ring
1. RobotFramework
1. Roff Manpage
1. Rouge
1. RouterOS Script
1. SAS
1. SMT
1. SPARQL
1. SQF
1. SQLPL
1. SRecode Template
1. STAR
1. STL
1. STON
1. SWIG
1. Sage
1. Scilab
1. Self
1. ShaderLab
1. ShellCheck Config
1. ShellSession
1. Shen
1. Sieve
1. Singularity
1. Slash
1. Slice
1. Slim
1. SmPL
1. Smali
1. Solidity
1. Soong
1. SourcePawn
1. Spline Font Database
1. Squirrel
1. Stan
1. Stata
1. StringTemplate
1. SubRip Text
1. SugarSS
1. SuperCollider
1. SystemVerilog
1. TI Program
1. TLA
1. TSQL
1. TXL
1. Talon
1. Tcl
1. Tcsh
1. TeX
1. Tea
1. Terra
1. Texinfo
1. TextMate Properties
1. Thrift
1. Turing
1. Turtle
1. Type Language
1. Unified Parallel C
1. Unity3D Asset
1. Unix Assembly
1. Uno
1. UnrealScript
1. UrWeb
1. V
1. VCL
1. VHDL
1. Vala
1. Valve Data Format
1. Verilog
1. Volt
1. Vyper
1. Wavefront Material
1. Wavefront Object
1. Web Ontology Language
1. WebIDL
1. WebVTT
1. Whiley
1. Wikitext
1. Win32 Message File
1. Windows Registry Entries
1. Witcher Script
1. Wollok
1. World of Warcraft Addon Data
1. Wren
1. X BitMap
1. X Font Directory Index
1. X PixMap
1. X10
1. XC
1. XCompose
1. XPages
1. XProc
1. XQuery
1. XS
1. XSLT
1. Xojo
1. Xonsh
1. Xtend
1. YANG
1. YARA
1. YASnippet
1. Yacc
1. Yul
1. ZAP
1. ZIL
1. Zeek
1. ZenScript
1. Zephir
1. Zimpl
1. desktop
1. eC
1. edn
1. hoon
1. kvlang
1. mIRC Script
1. mcfunction
1. mupad
1. nanorc
1. nesC
1. ooc
1. q
1. reStructuredText
1. wdl
1. wisp
1. xBase


# [x] Learned

1. [Ant Build System](https://github.com/Neos21/legacy-of-ant)
1. [AppleScript](https://github.com/Neos21/practice-applescript)
1. [AutoHotKey](https://github.com/Neos21/practice-autohotkey)
1. [Awk](https://github.com/Neos21/practice-awk)
1. [Batchfile (Windows Batch)](https://github.com/Neos21/m3u8-to-mp4)
1. [Browserslist](https://github.com/Neos21/practice-browserslist)
1. [C](https://github.com/Neos21/c-cowsay)
1. [C++](https://github.com/Neos21/practice-cpp)
1. [C#](https://github.com/Neos21/poc-yukkuri-cli) : [Unity](https://github.com/Neos21/practice-unity-first-2d-game)
1. [Clojure](https://github.com/Neos21/practice-clojure)
1. [CMake](https://github.com/Neos21/practice-cmake)
1. [CoffeeScript](https://github.com/Neos21/practice-coffeescript)
1. [Common Lisp](https://github.com/Neos21/practice-common-lisp)
1. [CSS](https://github.com/Neos21/neos-normalize)
1. [Dockerfile](https://github.com/Neos21/docker-oci-cli) : [Docker Compose](https://github.com/Neos21/practice-python-scraping)
1. [EJS](https://github.com/Neos21/practice-ejs)
1. [Go](https://github.com/Neos21/practice-go-lang)
1. [Haml](https://github.com/Neos21/practice-haml)
1. [Handlebars](https://github.com/Neos21/practice-handlebars)
1. [HCL (Terraform)](https://github.com/Neos21/boilerplate-terraform-private-oke-cluster-with-bastion)
1. [HTML](https://github.com/Neos21/webrtc-video-chat) : [HTA](https://github.com/Neos21/hta-memo)
1. [Java](https://github.com/Neos21/practice-javafx-opencv)
1. [JavaScript](https://github.com/Neos21/req-cmd) : [Browser ECMAScript](https://github.com/Neos21/bookmarklets) ・ [Node.js](https://github.com/Neos21/simple-notify) ・ [Deno](https://github.com/Neos21/google-translator)
1. [JSON](https://github.com/Neos21/vscode-non-italic-monokai)
1. [Less](https://github.com/Neos21/practice-less)
1. [Makefile](https://github.com/Neos21/practice-makefile)
1. [Markdown](https://github.com/Neos21/neo.s21.xrea.com)
1. [Perl](https://github.com/Neos21/practice-perl)
1. [PHP](https://github.com/Neos21/solilog)
1. [PlantUML](https://github.com/Neos21/practice-node-uml)
1. [PowerShell](https://github.com/Neos21/simple-toast)
1. [Pug](https://github.com/Neos21/practice-pug)
1. [Python](https://github.com/Neos21/neos-python-note)
1. [Riot](https://github.com/Neos21/practice-riot)
1. [Ruby](https://github.com/Neos21/neos-ruby-bookmarks) : [Rails](https://github.com/Neos21/practice-dot-install-rails)
1. [Rust](https://github.com/Neos21/practice-wasm-rust)
1. [Sass](https://github.com/Neos21/dotfiles.github.com)
1. [SCSS](https://github.com/Neos21/bootstrap3-glyphicons)
1. [Scala](https://github.com/Neos21/practice-scala)
1. [Sed](https://github.com/Neos21/practice-sed)
1. [Shell (Bash)](https://github.com/Neos21/gh-contributions)
1. [Svelte](https://github.com/Neos21/practice-svelte) : [Sapper](https://github.com/Neos21/practice-sapper)
1. [Swift](https://github.com/Neos21/multi-cam)
1. [Twig](https://github.com/Neos21/practice-twig)
1. [TypeScript](https://github.com/Neos21/boilerplate-typescript-express) : [Angular](https://github.com/Neos21/angular-utilities) ・ [React](https://github.com/Neos21/nemui-gacha-js)
1. [VBA](https://github.com/Neos21/open-excel-with-password-vba)
1. [VBScript](https://github.com/Neos21/unlock-excel-book-password)
1. [Velocity Template Language](https://github.com/Neos21/practice-velocity)
1. [Visual Basic .NET](https://github.com/Neos21/practice-vb-dotnet)
1. [Vim Script](https://github.com/Neos21/practice-vim-script)
1. [Vue](https://github.com/Neos21/list-repos)
1. [Zig](https://github.com/Neos21/practice-zig)
1. [jq](https://github.com/Neos21/practice-jq)


# [x] Learned (Not Marked)

1. [Algol 68 Genie](https://github.com/Neos21/practice-algol-68-genie)
1. [Excel](https://github.com/Neos21/document-templates)
