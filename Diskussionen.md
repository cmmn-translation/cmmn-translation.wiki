# Allgemeine Begriffe

**Simon**: Ich wäre dafür eine vernünftige deutsche Begriffswelt zu schaffen, die _semantisch_ und _sprachlich_ konsistent und passend klingt. Das bedeutet für mich, dass man keine wörtliche dict/wahrig/langenscheidt Übersetzung sucht, sondern sich nach Inhalt orientieren sollte. 

**Bernd**: Grundsatz-Zustimmung :-)


## On part
Übersetzung: *Wachereignis*

**Bernd**: Finde ich nicht gut - habe aber gerade keinen besseren Vorschlag

**Malte**: _Wenn-Teil_?  
Sobald das im Wenn-Teil beschriebene Ereignis eintritt und die im Falls-Teil beschriebene Bedingung logisch wahr ist, dann ist der Wächter erfüllt.

**Simon**: Mein Vorschlag wäre: _Auslöser_, _auslöserndes Ereignis_ oder _internes Ereignis_. Macht sich im Satz auch nicht verkehrt, wenn man über einen Wächter spricht, der auf einen Auslöser/Ereignis reagiert, falls eine Bedingung erfüllt ist. (_internes_ wäre konsistent zum _externen Ereignis_, welches Event Listener ist). 

**Bernd**: _Auslöser_ und _Bedigung_ eines Wächters. Finde ich sprachlich rund - aber den "Part" wegzulassen auch gewagt

## If part
Übersetzung: _Wachbedingung_

**Bernd**: Finde ich nicht gut - habe aber gerade keinen besseren Vorschlag

**Malte**: _Falls-Teil_?

**Simon**: Einfach nur _Bedingung_. Es gibt im CMMN gar keine andere Bedingungen - es wäre also eindeutig.

## Event Listener
Übersetzung: _Ereignisempfänger_

**Bernd**: Finde ich nicht ganz ideal - habe aber gerade keinen besseren Vorschlag

**Malte**: Das ganze Konzept des EventListeners dient doch nur dazu, für Timer- und User-Events Lifecycle-Events bereitzustellen, auf die man in gewohnter Weise mit Sentrys lauschen kann. Insofern ist es eigentlich ein Adapter von der äußeren in die innere Ereigniswelt.   
Mein Vorschlag: _Externes Ereignis_

**Simon**: +1 für Maltes Vorschlag (_Externes Ereignis_)

**Bernd**: Ich finde das nicht optimal - da der Listener auf ein Ereignis REAGIERT, und kein Ereignis ist. 

## Stage

**Bernd**: Ich finde Phase nicht gut, das suggeriert dass es nacheinander passiert und man nicht in 2 Phasen gleichzeitig sein kann. Ich könnte mir _Stadium_ oder _Abschnitt_ besser vorstellen. Ganz happy bin ich damit aber auch nicht.

# Zustände

## disabled
Übersetzung: _gesperrt_

**Bernd**: evtl. "deaktiviert"?

**Malte**: Wenn wir die dazugehörigen Transitionen _disable_ und _re-enable_ mit _sperren_ und _entsperren_ übersetzen, dann fände ich es nur konsequent, diesen Zustand auch mit "Gesperrt" zu übersetzen. :)  
> This state is reached when a Case worker (human) decides the Stage or Task
> instance should not execute in this instance of the Case.

Der Task ist für die weitere Verarbeitung gesperrt.

**Simon**: +1 für Malte.
 

# Transitionen

## parent suspend
Übersetzung: _Elternteil pausieren_

**Bernd**: "Elternteil pausieren" - "Elternteil ist auch nicht so doll - aber keine bessere Idee

## parent resume
Übersetzung: _Elternteil fortsetzen_

**Malte**: Elternteil ist auch hier nicht so doll ;)

**Simon**: Auch hier würde ich nicht wörtlich übersetzen. Das bezieht sich immer auf die Schachtelung. Bei BPMN sprechen wir bei "Kindern" über Sub-Prozesse. Das könnte ich mir in CMMN auch vorstellen. Diese Wort brauchen wir auch, wenn wir darüber sprechen wann eine Phase abgeschlossen ist - wenn alle Sub-Aufgaben... Man könnte es aber auch tatsächlich im Sinne von _enthaltenen_ Aufgaben übersetzen. Dann wäre der Parent _Kontainer_ oder _Behalter_. Das hört sich etwas ungewöhnt an, aber _Behälter gesperrt_ oder _Behälter pausiert_ wäre für mich tatsächlich diskussionswürdig. Was denkt ihr?




# Erledigt

## Exit Criteron
Übersetzung: *Abbruchbedingung*

**Bernd**: Ist es wirklich "Abbruch" oder nicht eher "aAustrittsbedingung"? Klingt aber doof.

**Malte**: Sehr gute Frage :) Durch das Exit Criterion geht eine Task/Stage in den Zusand _Terminated_ über, deswegen finde ich _Abbruch_ passender.