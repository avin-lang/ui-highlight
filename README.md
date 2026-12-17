# ui-highlight

TextMate syntax highlighting for [ui](https://github.com/avin-lang/ui)'s code editor: a highlighter
chosen by a file's extension from the grammars the `highlighter` package carries, or made from a
grammar a program reads itself, coloured by a palette, and handed to `codeEditor` as it is.

The package binds the Sysl package **syslui-highlight**, whose highlighters are syslui's
`LineHighlighter`, the same type ui's `codeEditor` takes as `LineHighlighter`; every highlighter
answered here goes into an editor unchanged. Under it is the Sysl package **highlighter**, which
tokenizes a row by a TextMate grammar.

The package's module is **`dev.avinlang.uihighlight`**, written in Avin. A program depends on it in
its `avin.hocon`, beside ui:

```hocon
dependencies {
  ui { git = "github.com/avin-lang/ui", version = "0.0.7" }
  ui-highlight { git = "github.com/avin-lang/ui-highlight", version = "0.0.2" }
}
```

or with `avin add github.com/avin-lang/ui-highlight@0.0.2`. ui-highlight 0.0.2 needs avin 0.0.73
or later and ui 0.0.7.

```text
import dev.avinlang.ui.{codeEditor, document, plainHighlighter}
import dev.avinlang.uihighlight.textmateHighlighter

val h = textmateHighlighter("avin") match
  Some(h) -> h
  None -> plainHighlighter()
val editor = codeEditor(document("val n = 42 // note"), 1, 640, 24, h)
```

## Why a package of its own

`highlighter` matches a grammar's patterns with **Oniguruma**, the regular expression library
TextMate grammars are written for, and links the system's copy, found through `pkg-config`. Kept
out of ui, that library is on the link line of only the programs that highlight; a program using
ui's editor with `plainHighlighter()` needs nothing more than ui does.

A program depending on ui-highlight needs Oniguruma installed, with its `pkg-config` file
(`oniguruma.pc`) where `pkg-config` finds it. On macOS:

```sh
brew install oniguruma
```

On Debian or Ubuntu the package is `libonig-dev`.

## Highlighters

| Function | Highlighter |
| --- | --- |
| `textmateHighlighter(extension, palette = darkPalette())` | For files ending in `.extension` (no dot, any case), from the grammars `highlighter` carries: `avin`, `lavin`, `sysl`, `md`, `hocon`, `conf`, `rs`, `py`, `ts`, `js`, `json`, `yml`, `sh`, `html`, `xml`, `css`, `go` and the rest (a Markdown fence in avin, sysl, lavin, bash, json, yaml or hocon is coloured as that language); an `Option[LineHighlighter]`, `None` for an extension it carries no grammar for |
| `textmateFromJson(grammar, palette = darkPalette())` | For a grammar's `.tmLanguage.json` text the program read itself; a `Result[LineHighlighter, string]`, `Err` saying why text that is no grammar is not one |
| `textmateFrom(h, palette = darkPalette())` | For a grammar already loaded as a `Highlighter` |

A highlighter colours a row a token at a time: each token whose scopes fall in one of the palette's
categories gets a span in that category's colour, and a run of neighbours in one colour is one span.
A token in no category is drawn in the theme's ink. The state a row ends in is carried to the next,
so a construct that spans rows, such as a fenced block of a literate file, is coloured across them.

## Palettes

`Palette` holds a colour, `0xRRGGBB`, for each of the eight categories a token's scopes fall in:

```text
data Palette(
  keyword: int, strings: int, comment: int, number: int, type: int, function: int, variable: int,
  punctuation: int
)
```

The field for string literals is called `strings` in Avin; it is syslui-highlight's `string`. A
palette is built in Avin like any other value, and `colorOf(category)` answers a category's colour by
its name (`"keyword"`, `"string"`, `"comment"`, `"number"`, `"type"`, `"function"`, `"variable"`
or `"punctuation"`), or `None` for any other name.

| Function | Palette |
| --- | --- |
| `darkPalette()` | Atom's One Dark, for ui's dark theme; the palette a highlighter takes when given none |
| `lightPalette()` | Atom's One Light, for ui's light theme |

## Grammars

| Function | Answers |
| --- | --- |
| `grammarForExtension(extension)` | The `.tmLanguage.json` text of the grammar `highlighter` carries for `.extension`, or `None` |
| `grammarForLanguage(name)` | The grammar's text for a language by name in any case (`avin`, `sysl`, `rust`, `python`, …), or `None` |
| `Highlighter.fromJson(text)` | The grammar in a `.tmLanguage.json` text, loaded, or why it is not one |

A loaded `Highlighter` answers `loadWarnings()`, each pattern of the grammar that did not compile
with the reason (a rule holding one is left out and the rest of the grammar still works), and
`highlight(code)`, the code as HTML with each token in a `<span>` whose class names its category.

## Tests

`avin test` runs the package's tests, each in a process of its own. The editor's rendering test draws
on syslui's recording canvas and opens no window.

## License

ISC; see [LICENSE](LICENSE).
