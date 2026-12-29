# nuni/html

Pages as values, written as in Elm, and an HTML reader, in [nuni](https://github.com/nuni-lang/nuni).

```sh
nuni add github.com/nuni-lang/html
```

```nuni
module Main exposing (main)

import Html exposing (Html, text)
import Html.Attributes as Attr


main : String
main =
    Html.toString (comments [ { author = "Ana", words = "1 < 2" } ])


comments : List { author : String, words : String } -> Html
comments all =
    Html.ul [ Attr.class "comments" ]
        (List.map (\{ author, words } -> Html.li [] [ Html.b [] [ text author ], text (": " ++ words) ]) all)
```

Use `Html.text` for ordinary text and `Html.Attributes` for attribute values. They escape markup.

`Html.Parser.page` reads the whole input with scripting disabled. It returns the `html` element, dropping the doctype
and comments outside it. `fragment` uses a template context. Neither reports parse errors or positions. The reader
limits nesting to about 512 levels and omits the browser's copy of an option into `selectedcontent`.
`toHtml` preserves scripts. It neither sanitizes the tree nor guarantees a round trip for arbitrary markup.
For example, a `plaintext` element consumes the rest of the input, including any closing tags.

All of it: `nuni doc Html`, `nuni doc Html.Attributes` and `nuni doc Html.Parser`.

## Status

nuni is an alpha version, so both the language and this package may change.

It is under the [MIT licence](LICENSE).
