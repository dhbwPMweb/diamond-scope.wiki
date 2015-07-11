# Inhalt define.js

## Allgemeines

- Spieleranzahl (max): 5
- Rundenanzahl (max): 10
- Fragen pro Runde (max): 15

***
# Klassen

## Fragen

|Attribut|Beschreibung|
|--------|------------|
|id|Fragen ID|
|question|Frage|
|answers|Array mit den 4 Antwortmöglichkeiten|
|rightAnswer|ID der Richtigen Antwort im Array (0->A, 1->B, ...)|
|difficulty|ID siehe oben|

## Spieler

|Attribut|Beschreibung|
|--------|------------|
|id|Spieler ID|
|name|Spieler Name|
|questionCount|Anzahl der bereits beantworteten Fragen|
|joker.fifty|1 - noch nicht benutzt<br> 0 - benutzt|
|joker.audience|1 - noch nicht benutzt<br> 0 - benutzt|

## Spiel

|Attribut|Beschreibung|
|--------|------------|
|round|Anzahl der bereits gespielten Runden|
|player|Array mit Spieler Objekten (s.o.)|
|ranking|Array mit Punkten für gewonnene Runde/richtig beantwortete Karten als Objekt<br>ranking.rounds, ranking.points|