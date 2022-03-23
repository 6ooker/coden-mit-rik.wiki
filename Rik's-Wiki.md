Unten findet ihr eine kleine Sammlung an Erklärungen die sich bestimmt noch füllen wird. :)

# If-Anweisungen

**KLEINE ERLÄUTERUNG ZU IF-ANWEISUNGEN UND MEINEM CODE**

Eine IF-Anweisung erwartet immer einen boolschen Wert: true/false, 1/0, an/aus, schwarz/weiß.  

Dieser kann auch als eine logische Aussage da stehen, deshalb kann man auch etwas wie   
`if (1 + 1 = 2)`      oder        `if (Tag nach Freitag = Samstag)`  
schreiben. Da diese Aussagen nach der Evaluation "true" sind würde der Codeblock der IF-Anweisung  
ausgeführt werden.  

Etwas wie  
    `if (2 + 4 = 200)`  
würde nicht den Codeblock ausführen, da die Aussage nicht "true" ist.  

Der Code innerhalb des Körpers der If-Anweisung wird **NUR DANN** ausgeführt, wenn der boolsche  
Wert _"true"_ ist. Mit **ELSE-IF** kann man noch mehr Möglichkeiten überprüfen und mit **ELSE**, welches  
ja keine Argumente erwartet, eine Option festlegen, die ausgeführt wird falls, und nur falls,  
die IF-Anweisung ein _"false"_ bekommt und nichts ausführt, aber das nur am Rande.  

Logische Aussagen können mit logischen Operatoren verknüpft werden, wie AND, OR, XOR, etc.  
Diese sind auch in If-Anweisungen nutzbar, z.B. `if (a && b)` für eine AND-, oder `if (a || b)` für  
eine OR-Verknüpfung. Das würde aber für jetzt zu tief in die Mathematik führen, also gehe ich  
nicht weiter darauf ein.  
Auch Gleichheit kann überprüft werden, wie wir es schon oft gemacht haben,  
z.B. `if (2 + 2 == 2 * 2)`. Der Operator ist hier das doppelte Gleichheitszeichen "==".  

Was hier nun **WIRKLICH** wichtig ist, ist die NEGATION. Die Negation dreht die Wahrheit einer  
Aussage einfach um: Also währe 2 + 2 = 4, wenn wir es NEGIEREN _"false"_, da die Aussage  
eigentlich _"true"_ ist, und wir das einfach umkehren.  
Der logische Operator für die Negation ist das Rufzeichen "!", vor eine Aussage gestellt wird  
diese negiert.  
So wäre dann etwas wie  
    A -> 2 + 4 = 200  
    if (!A)  
tatsächlich _"true"_ und würde den Code ausführen, da die Aussage A zwar falsch ist, wir sie aber  
negieren und so zu richtig ändern.  


***

Hier nun die Erklärung zu meinem Code:  

Das flag steht quasi für "die Zahl ist schon vorhanden und somit doppelt" und wird deshalb am  
Anfang immer auf _"false"_ gesetzt weil wir ja davon ausgehen, dass die Zahl nicht doppelt ist.  
Dann wird in der for-Schleife geprüft **OB** die Zahl schon vorhanden ist. **WENN** dem so ist, wird  
das flag auf "true" gesetzt und signalisiert "Achtung, die Zahl ist doppelt!".  

Der Code     `if (!flag)`     bedeutet also: nimm den Wert von "flag", und negier ihn.  
Nur wenn das **ERGEBNIS** dieser Negation _"true"_ lautet wird der Codeblock ausgeführt.  
Sprich, wenn die Zahl schon vorhanden ist ist `flag = "true"`, wird negiert und ist somit _"false"_  
und die If-Anweisung wird **NICHT **ausgeführt, da sie dieses _"false"_ erhält.  
Man könnte diesen ganzen scheiß auch 20x verständlicher darstellen mit  
`if (flag == false)`  da dann viel ersichtlicher ist, dass der Code nur dann ausgeführt wird,  
wenn das flag auf _"false"_ gesetzt ist.  
Die von Bartelt in der Schule und mir hier genutzte Schreibweise ist allerdings deutlich kürzer  
und wenn mans verstanden hat auch leichter. Außerdem good-to-know.  

So, vielen Dank für eure Aufmerksamkeit, ich hoffe es war halbwegs verständlich und mehr als  
eine Person liest das hier. Schickt mir gerne 200€ an paypal.me/erikkatzenberger  