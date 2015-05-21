> definiert in define.js

## Schwierigkeitsgrade

|Index|im Code|
|-----|-------|
|0|difficulty.low|
|1|difficulty.intermediate|
|2|difficulty.hard|
|3|difficulty.extreme|

## Interface Elemente

|ID|Beschreibung|
|-----|-------|
|$startBtn|Startschaltfläche|
|$settingsBtn|Einstellungsschaltfäche|
|$questionCnt|Frage Nr (im Spiel, rechts Oben)|
|$playerID|Spieler Name (o.ä., im Spiel, rechts Oben)|
|$question|Frage div (oderso)|
|$answer.a|Antwort A div (oderso)|
|$answer.b|Antwort B div (oderso)|
|$answer.c|Antwort C div (oderso)|
|$answer.d|Antwort D div (oderso)|
|$joker.fifty|1 aus 2 Joker Schaltfläche|
|$joker.audience|Publikums Joker Schaltfläche|

## Fragen

|Attribut|Beschreibung|
|--------|------------|
|id|Fragen ID|
|question|Frage|
|answers|Array mit den 4 Antwortmöglichkeiten|
|rightAnswer|ID der Richtigen Antwort im Array (0->A, 1->B, ...)|
|difficulty|ID siehe oben|