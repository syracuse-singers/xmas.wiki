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
C: composer
M: meter
L: unit note length
Q: tempo
P: parts (probably not relevant)
V:1 clef=treble name="Soprano" sname="S"
V:2 clef=treble name="Alto"    sname="A"
V:3 clef=treble name="Tenor"   sname="T"
V:4 clef=bass   name="Bass"    sname="B"
%%score [S A T B] 
U: H = fermata
Z: transcriber attribution
R: rhythm (e.g., reel, jig, hornpipe - probably not relevant)
K: key (required to be last)
```

## Formatting Directives

These and others are described in [Section 11. Stylesheet directives and pseudo-comments](https://abcnotation.com/wiki/abc:standard:v2.1#stylesheet_directives_and_pseudo-comments). See especially, [11.4. Formatting directives](https://abcnotation.com/wiki/abc:standard:v2.1#formatting_directives)

### Voice grouping

According to [11.1 Voice grouping](https://abcnotation.com/wiki/abc:standard:v2.1#voice_grouping)

>  Both %%score and %%staves directives accept the same parameters, but measure bar indications work the opposite way. Therefore, `%%staves [S|A|T|B] `is equivalent to `%%score [S A T B]` and means that continued bar lines are not drawn between the associated staves, while `%%staves [S A T B]` is equivalent to `%%score [S|A|T|B]` and means that they are drawn.

We've been using both, but an effort will be made to prefer `%%score` going forward, as it seems easier to get right. 

Since our songbook has been created piecemeal for several decades, there have been a number of formatting conventions used. Optimally, every voice would have its own line:

```
%%score [S A T B] 
```

In practice, we compromise in the interest of saving space -- i.e., ensuring that a score spans the fewest number of pages. 

```
%%score [(S A) (T B)] 
```

Often, however, the parts are not explicitly split out into SATB voices -- e.g., The Boar's Head, where the verses are all unison and only the chorus breaks into separate parts. In cases like these, we use this as a common variant in the header:

```
V:1 clef=treble
V:2 clef=treble
V:3 clef=bass
V:4 clef=bass
```

with the formatting directive being: 

```
%%score [(1 2) (3 4)]
```

### Drumming Notes

Although we sing a cappella, we've recently added a member who plays a frame drum. This has been especially helpful for when we sing in noisier venues. To that end, we are beginning to add a note that follows directly after the K: field and before the music block. This example is typical, but wording can vary appropriate to the song.

```
%
%%textfont Times-Italic 14
%%begintext fill
%%Drumming: 4 beat lead in; drumming throughout
%%endtext
%%vskip 1.0cm
%
```

Here are some of the wording variations we are currently using:

```
Drumming: 3 beat lead in; drumming throughout
Drumming: 4 beat lead in; quiet drumming throughout
Drumming: 5 beat lead in; drumming throughout
Drumming: 7 beat lead in; drumming throughout
```

BTW, I learned the hard way that any text inside the `%%begintext` and `%%endtext` directives needs to be prefaced with `%%`, as in the example. Otherwise, should you ever transpose the key, all letters in the text between a-g will be treated as notes to be transposed. At least that's the case when using the EasyABC program. It makes for some interesting encryption possibilities, but isn't otherwise terribly useful. This is true no matter where in your abc file such notes occur.

Note to self: at some point go back and fix all the notes to add the `%%` before the drumming instruction. And possibly some of the text in the word blocks.

### Separators

Add a separator line between the music score and the word block if the latter starts on the same page as the former:

```
%
%%vskip 1.0cm
%%sep 0.2cm 0.2cm 7cm
%%vskip 0.8cm
%
```

If, instead, need to start the word block on a new page, use the `%%newpage` directive: 

```
%
%%newpage
%
```

### Other Useful Directives

- When we want each staff to contain ⟨n⟩ measures, we use the `%%barsperstaff ⟨n⟩` directive in the source. This is treated by `abcm2ps` as merely a suggestion, so don't count on uniformity of execution. I'm going to try out `abc2svg` as an alternative, since `abcm2ps` is no longer supported.
- If the last line contains fewer measures that do not extend to the entire width of the page, we can force the alignment using the `%%stretchlast` directive. Again, `abcm2ps` treats this as merely a suggestion. 