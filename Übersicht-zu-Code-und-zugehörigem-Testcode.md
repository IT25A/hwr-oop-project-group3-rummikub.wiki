Damit jeder weiß, was unser Code an welcher Stelle macht und warum, ist es wichtig, dass sich jeder den gesamten Code anschaut. 
Damit wir im Blick behalten, welcher Test zu welchem Code gehört und was die anderen gecodet haben, hier eine Übersicht:

Code: möglichst kleinteiliger Codeausschnitt (Methodenname, enum Klasse usw.)
Test: zugehöriger Test
Name: 
-> Wer hat mit gecodet? **c **
-> Wer hat es sich angeschaut und verstanden?** x**
-> Wer hat Fragen offen? ?
-> Wer hat Verbesserungsvorschläge?** !**

| Code          | Test          | S             | R             | G             | T             | C             |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Farbe.kt  | BasicGamepieceCreationTest.`alle Farben existieren`  | c             | c             | c             | c             |  c            |
| Zahl.kt  | BasicGamepieceCreationTest.`alle Zahlen existieren`  |               |               |               |               |               |
| Stein.kt  | BasicGamepieceCreationTest.`alle Zahlen, jede Farbe existiert`, BasicGamepieceCreationTest.`alle Farben, jede Zahl existiert`  |               |               |               |               |               |