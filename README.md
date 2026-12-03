# Plugin Yash pour Dotclear 2

[![Release](https://img.shields.io/github/v/release/franck-paul/yash)](https://github.com/franck-paul/yash/releases)
[![Date](https://img.shields.io/github/release-date/franck-paul/yash)](https://github.com/franck-paul/yash/releases)
[![Issues](https://img.shields.io/github/issues/franck-paul/yash)](https://github.com/franck-paul/yash/issues)
[![License](https://img.shields.io/github/license/franck-paul/yash)](https://github.com/franck-paul/yash/blob/main/LICENSE)

## Présentation

Intègre SyntaxHighlighter pour afficher avec coloration syntaxique les extraits de code des billets.

Basé sur le script [SyntaxHighlighter](http://alexgorbatchev.com/SyntaxHighlighter) créé par Alex Gorbatchev.

## Langages disponibles

| Code du langage | Syntaxe              |
| ------------- | ------------------- |
| plain         | Texte brut          |
| applescript   | AppleScript         |
| as3           | ActionScript3       |
| bash          | Bash/shell          |
| cf            | ColdFusion          |
| csharp        | C#                  |
| cpp           | C/C++               |
| css           | CSS                 |
| delphi        | Delphi              |
| diff          | Diff/Patch          |
| erl           | Erlang              |
| groovy        | Groovy              |
| haxe          | Haxe                |
| js            | Javascript/JSON     |
| java          | Java                |
| jfx           | JavaFX              |
| pl            | Perl                |
| php           | PHP                 |
| ps            | PowerShell          |
| python        | Python              |
| ruby          | Ruby                |
| sass          | SASS                |
| scala         | Scala               |
| sql           | SQL                 |
| tap           | Tap                 |
| ts            | TypeScript          |
| vb            | Visual Basic        |
| xml           | XML/XSLT/XHTML/HTML |
| yaml          | YAML                |

## Utilisation

Activez le plugin pour le blog depuis sa page principale de réglages.

## Syntaxe

Wiki :

```
///yash language_code
… code …
///
```

HTML/Markdown :

```html
<pre class="brush: language_code">
… code …
</pre>
```

Un bouton de la barre d’outils de dcLegacyEditor permet de sélectionner le langage (en modes wiki, Markdown et WYSIWYG avec l’éditeur source).

## Options

SyntaxeHL : si cette option est activée dans les réglages, Yash prend en charge la macro wiki `///[language_code]` pour les langages suivants :

| SyntaxeHL     | Code de langage Yash |
| ------------- | ----------------- |
| 4cs           |                   |
| abap          |                   |
| actionscript  | as3               |
| ada           |                   |
| apache        |                   |
| applescript   | applescript       |
| apt_sources   |                   |
| asm           |                   |
| asp           |                   |
| autoconf      |                   |
| autohotkey    |                   |
| autoit        |                   |
| avisynth      | 	                |
| awk           |                   |
| bash          | bash              |
| basic4gl      |                   |
| bf            |                   |
| bibtex        |                   |
| blitzbasic    |                   |
| bnf           |                   |
| boo           |                   |
| c             | cpp               |
| c_mac         | cpp               |
| caddcl        |                   |
| cadlisp       |                   |
| cfdg          |                   |
| cfm           | cf                |
| chaiscript    |                   |
| cil           |                   |
| clojure       |                   |
| cmake         |                   |
| cobol         |                   |
| cpp-qt        | cpp               |
| cpp           | cpp               |
| csharp        | csharp            |
| css           | css               |
| cuesheet      |                   |
| d             |                   |
| dcs           |                   |
| delphi        | delphi            |
| diff          | diff              |
| div           |                   |
| dos           |                   |
| dot           |                   |
| ecmascript    | js                |
| eiffel        |                   |
| email         |                   |
| erlang        | erlang            |
| fo            |                   |
| fortran       |                   |
| freebasic     |                   |
| fsharp        |                   |
| gambas        |                   |
| gdb           |                   |
| genero        |                   |
| genie         |                   |
| gettext       |                   |
| glsl          |                   |
| gml           |                   |
| gnuplot       |                   |
| groovy        | groovy            |
| gwbasic       |                   |
| haskell       |                   |
| hicest        |                   |
| hq9plus       |                   |
| html4strict   | xml               |
| icon          |                   |
| idl           |                   |
| ini           |                   |
| inno          | delphi            |
| intercal      |                   |
| io            |                   |
| j             |                   |
| java          | java              |
| java5         | java              |
| javascript    | js                |
| jquery        | js                |
| kixtart       |                   |
| klonec        | cpp               |
| klonecpp      | cpp               |
| latex         |                   |
| lisp          |                   |
| locobasic     |                   |
| logtalk       |                   |
| lolcode       |                   |
| lotusformulas |                   |
| lotusscript   |                   |
| lscript       |                   |
| lsl2          |                   |
| lua           |                   |
| m68k          |                   |
| magiksf       |                   |
| make          |                   |
| mapbasic      |                   |
| matlab        |                   |
| mirc          |                   |
| mmix          |                   |
| modula2       |                   |
| modula3       |                   |
| mpasm         |                   |
| mxml          | xml               |
| mysql         | sql               |
| newlisp       |                   |
| nsis          |                   |
| oberon2       |                   |
| objc          |                   |
| ocaml-brief   |                   |
| ocaml         |                   |
| oobas         |                   |
| oracle11      | sql               |
| oracle8       | sql               |
| oxygene       | delphi            |
| oz            |                   |
| pascal        |                   |
| pcre          |                   |
| per           |                   |
| perl          | pl                |
| perl6         | pl                |
| pf            |                   |
| php-brief     | php               |
| php           | php               |
| pic16         |                   |
| pike          |                   |
| pixelbender   |                   |
| plsql         | sql               |
| postgresql    | sql               |
| povray        |                   |
| powerbuilder  |                   |
| powershell    | ps                |
| progress      |                   |
| prolog        |                   |
| properties    |                   |
| providex      |                   |
| purebasic     |                   |
| python        | python            |
| q             |                   |
| qbasic        |                   |
| rails         | ruby              |
| rebol         |                   |
| reg           |                   |
| robots        |                   |
| rpmspec       |                   |
| rsplus        |                   |
| ruby          | ruby              |
| sas           |                   |
| scala         | scala             |
| scheme        |                   |
| scilab        |                   |
| sdlbasic      |                   |
| smalltalk     |                   |
| smarty        |                   |
| sql           | sql               |
| systemverilog |                   |
| tcl           |                   |
| teraterm      |                   |
| text          |                   |
| thinbasic     |                   |
| tsql          | sql               |
| typoscript    |                   |
| unicon        |                   |
| vala          |                   |
| vb            | vb                |
| vbnet         | vb                |
| verilog       |                   |
| vhdl          |                   |
| vim           |                   |
| visualfoxpro  |                   |
| visualprolog  |                   |
| whitespace    |                   |
| whois         |                   |
| winbatch      |                   |
| xbasic        |                   |
| xml           | xml               |
| xorg_conf     |                   |
| xpp           |                   |
| z80           |                   |
