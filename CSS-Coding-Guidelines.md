## General
CSS Styles sehen wie folgt aus:
```css
selector {
    property: value;
}
```
Die öffnende geschweifte Klammer muss direkt hinter dem Selektor mit einem Leerzeichen (_nicht Leerzeile_) stehen.
Hinter der Eigenschaft, vor dem eigentlichen Wert, muss ebenfalls ein Leerzeichen sein.
Die Eigenschaften müssen mit *einem* Tab ( = 4 Leerzeichen ) eingerückt werden.

Klassennamen und IDs werden _nicht_ in CamelCase geschrieben sondern mit Bindestrich und Kleinbuchstaben
```css
#div-name
.class-name
```

## Shorthands
Wie diese:
```css
.text {
    font: 1em/1.1em bold italic small-caps Verdana, Arial, Helvetica, sans-serif;
}
```
dürfen aufgrund der schlechten Lesbarkeit nicht verwendet werden!
Bitte aufschachteln:
```css
.text {
    font-size: 10em;
    line-height: 1.1em;
    font-weight: bold;
    font-style: italic;
    font-variant: small-caps;
    font-family: Verdana, Arial, Helvetica, sans-serif;
}
```
*Ausnahme!*
Die border-Eigenschaft darf in Shorthand zusammengefasst werden. Reihenfolge: width color style.
Beispiel:
```css
.some-div {
    border: 1px #ff0000 solid;
}
```

## Font Size
Die Schriftgröße sollte wenn möglich in _em_ und nicht in _%_ oder _px_ angegeben werden.

## !important
!important sollte wenn möglich vermieden werden und nur in wirklich notwendigen Fällen verwendet werden.

## Vendor Prefixes
Bitte bei den nötigen Eigenschaften die Vendor-Prefixes nicht vergessen! 
Beispiel: Opacity
```css
.opacity{
  /* IE filter extension */
  filter: progid:DXImageTransform.Microsoft.Alpha(opacity=60);
  width:100%;                /* Required for IE filter */
  -moz-opacity: 0.6;         /* Mozilla extension */
  opacity: 0.6;              /* the correct CSS3 syntax */
}
```