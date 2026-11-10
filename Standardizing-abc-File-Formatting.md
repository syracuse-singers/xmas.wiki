## Ordering abc Information Fields

Section 3 "Information fields" of the [abc Standard v.2.1 (Dec 2011)](https://abcnotation.com/wiki/abc:standard:v2.1#information_fields) discusses the ordering of the fields in a tune. 

> Although information fields in the tune header may be written in any order (subject to X:, T: and K: coming first, second and last, respectively), it does make sense for users to stick to a common ordering, if for no other reason than it makes public domain abc code more readable. Typical ordering of the tune header puts fundamental tune identification details first (X, T, C, O, R), with information fields relating to how the tune is played last (P, V, M, L, Q, K). Background information (B, D, F, G, H, N, S, Z) and information on how the abc code should be interpreted (I, m, U) then tends to appear in the middle of the tune header. Words (W) may be included in the tune header but are usually placed at the end of the tune body.

Additionally, it notes that 

> All information fields, with the exception of X:, may appear more than once in an
abc tune.

To that end, an effort will be made to standardize ordering of the fields in abc files in the xmas repository to the following ordering:

```
X: reference number
T: tune title
C: - composer
M: - meter
L: - unit note length
Q: - tempo
P: - parts
Z: - transcriber attribution
R: - rhythm (e.g., reel, jig, hornpipe)
K: key (required to be last)
```

## Formatting Directives

These and others are described in [Section 11. Stylesheet directives and pseudo-comments](https://abcnotation.com/wiki/abc:standard:v2.1#stylesheet_directives_and_pseudo-comments) and especially [11.4. Formatting directives](https://abcnotation.com/wiki/abc:standard:v2.1#formatting_directives)

### Separators

Add a separator line between the music score and the word sections. 

```
%
%%vskip 1.0cm
%%sep 0.2cm 0.2cm 7cm
%%vskip 0.8cm
%
```