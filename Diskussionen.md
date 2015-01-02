# Allgemeine Begriffe

## Exit Criteron
Übersetzung: *Abbruchbedingung*

**Bernd**: Ist es wirklich "Abbruch" oder nicht eher "austrittsbedingung"? Klingt aber doof.

**Malte**: Sehr gute Frage :) Durch das Exit Criterion geht eine Task/Stage in den Zusand _Terminated_ über, deswegen finde ich _Abbruch_ passender.

## On part
Übersetzung: *Wachereignis*

**Bernd**: Finde ich nicht gut - habe aber gerade keinen besseren Vorschlag

**Malte**: _Wenn-Teil_?  
Sobald das im Wenn-Teil beschriebene Ereignis eintritt und die im Falls-Teil beschriebene Bedingung logisch wahr ist, dann ist der Wächter erfüllt.

## If part
Übersetzung: _Wachbedingung_

**Bernd**: Finde ich nicht gut - habe aber gerade keinen besseren Vorschlag

**Malte**: _Falls-Teil_?

## Event Listener
Übersetzung: _Ereignisempfänger_

**Bernd**: Finde ich nicht ganz ideal - habe aber gerade keinen besseren Vorschlag

**Malte**: Das ganze Konzept des EventListeners dient doch nur dazu, für Timer- und User-Events Lifecycle-Events bereitzustellen, auf die man in gewohnter Weise mit Sentrys lauschen kann. Insofern ist es eigentlich ein Adapter von der äußeren in die innere Ereigniswelt.   
Mein Vorschlag: _Externes Ereignis_

# Zustände

## disabled
Übersetzung: _gesperrt_

**Bernd**: evtl. "deaktiviert"?

**Malte**: Wenn wir die dazugehörigen Transitionen _disable_ und _re-enable_ mit _sperren_ und _entsperren_ übersetzen, dann fände ich es nur konsequent, diesen Zustand auch mit "Gesperrt" zu übersetzen. :)  
> This state is reached when a Case worker (human) decides the Stage or Task
> instance should not execute in this instance of the Case.

Der Task ist für die weitere Verarbeitung gesperrt.

# Transitionen

## parent suspend
Übersetzung: _Elternteil pausieren_

**Bernd**: "Elternteil pausieren" - "Elternteil ist auch nicht so doll - aber keine bessere Idee

## parent resume
Übersetzung: _Elternteil fortsetzen_

**Malte**: Elternteil ist auch hier nicht so doll ;)


