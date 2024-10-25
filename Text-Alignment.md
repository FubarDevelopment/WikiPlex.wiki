# Text Alignment

_Allows for alignment of text on the page. Indentation allows for n-level depth._

## Source Markup

```wiki
<{this is left aligned content}<
>{this is right aligned content}>

: this is indented
:: this is double-indented
```

or Multi-line indentation

```wiki
:{
|cell 1|cell 2|
|cell 3|cell 4|
:}
```

## Rendered Markup

| left align | right align |
|--------|-------:|
| this is left aligned content | super looooooooooooooooooooooooooooooooooong text |
| super looooooooooooooooooooooooooooooooooong text | this is right aligned content |

> this is indented
>> this is double-indented

or Multi-line indentation

```text
|cell 1|cell 2|
|cell 3|cell 4|
```
