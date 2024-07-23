Firstly, the code is divided into **stars** separated by newlines, where the last star (its last character is EOF) is the main star. The last star is used to execute like functions, and may use its own star (conditionally) or its previous star. A star as a monad is called **ringstar**, while a star as a dyad is called **midstar**. Some parts of midstar may be ringstar, or viceversa.

A keyword is either a value (like `3`, `99`), function or operator (changes how functions work).

If you want to write a program, but don't know how the syntax of the language works, then the tables below will help you write programs.

## Ringstar

Let's denote:

- nilads using digits,
- monads using uppercase letters,
- dyads using operator symbols `+`, `×`, `÷`.

If there's a nilad in the beginning of the star, then it's used as a `α` value, else take the first input as `α` if there's input, else by default, use 0 as `α`.

Some star patterns may convert to midstar, while defining `γ`. See the midstar section for more details.

If a star pattern happens, then the star gets updated, with keywords getting removed, but some keywords of star patterns don't get removed, and that is in brackets like `[1]`.

|Star pattern|New α           |New γ     |
|-----------:|----------------|----------|
|`M ... `    | `M(α)`         | N/A      |
|`1 ... ÷`   | `1÷α`          | N/A      |
|`÷ ... 1`   | `1÷α`          | N/A      |
|`1 ... [2]` | `1`            | `α`      |
|`+ ... M`   | `α+M(α)`       | N/A      |
|`1 ... 2`*  | `(α f 1) f 2`&dagger; | N/A      |

<sup>(* If the `...` can't be a midstar)</sup>

<sup>(&dagger; Both `f`s are dyad functions that depend on the code. Both `f`s may be different. As of now, this feature isn't implemented. This may change soon.)</sup>

TODO