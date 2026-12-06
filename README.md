# Zoho Desk: Feiertagslisten automatisch pflegen

Eine Deluge Custom Function, die die Holiday Lists in Zoho Desk jedes Jahr mit den aktuellen gesetzlichen Feiertagen befüllt. Quelle ist die kostenlose API von [api-feiertage.de](https://api-feiertage.de).

Im Beispiel werden zwei Listen gepflegt:

| Desk-Liste | Inhalt | Feld in der API |
|---|---|---|
| `Feiertage_Deutschland` | bundesweite Feiertage | `all_states` |
| `Feiertage_Bayern` | Feiertage in Bayern | `by` |

## Funktionsweise

1. Das aktuelle Jahr wird ermittelt (`zoho.currentdate.getYear()`).
2. Alle Feiertage des Jahres werden **mit einem einzigen API-Aufruf** abgerufen. Jeder Eintrag enthält Kennzeichen, für welche Bundesländer er gilt.
3. Für jede konfigurierte Zielliste werden die passenden Feiertage herausgefiltert und als `MM-TT` in die Liste geschrieben (`PATCH /api/v1/holidayList/{id}`). Die bisherigen Einträge der Liste werden dabei ersetzt.
4. Absicherungen:
   - Meldet die API einen Fehler, wird **nichts** aktualisiert.
   - Findet der Filter für eine Liste keine Einträge, wird diese Liste übersprungen und nicht geleert.
   - Das Ergebnis jedes Updates wird per `info` protokolliert.

## Vorbereitung

### 1. OAuth-Verbindung anlegen

1. *Setup > Developer Space > Connections* öffnen
2. *Create Connection* klicken
3. *Zoho OAuth* wählen
4. Connection Name und Connection Link Name: `holidayup`
5. Scopes: `Desk.settings.READ` (nur zum Ermitteln der IDs) und `Desk.settings.UPDATE`
6. *Create and Connect* > *Connect* > *Accept*

### 2. Holiday Lists in Desk anlegen

Unter *Setup > Business Hours > Holiday List* die gewünschten Listen anlegen (z. B. `Feiertage_Deutschland` und `Feiertage_Bayern`) und den passenden Business Hours zuordnen.

### 3. IDs der Listen ermitteln

Einmalig in einer Custom Function ausführen:

```javascript
lists = invokeurl
[
	url :"https://desk.zoho.eu/api/v1/holidayList"
	type :GET
	connection:"holidayup"
];
info lists;
```

In der Ausgabe stehen die `id`-Werte der einzelnen Listen.

## Konfiguration

Am Anfang von `holidaylist.dg` die IDs eintragen:

```javascript
idDE = "<HOLIDAYLISTID_DE>";   // Desk-Liste "Feiertage_Deutschland"
idBY = "<HOLIDAYLISTID_BY>";   // Desk-Liste "Feiertage_Bayern"
```

### Weitere Bundesländer

Für jede zusätzliche Liste eine Zeile in `targets` ergänzen. `name` muss dem Namen der Liste in Desk entsprechen, `field` ist das Länderkürzel aus der API:

```javascript
targets.add({"id":idNW,"name":"Feiertage_NRW","field":"nw"});
```

Verfügbare Kürzel: `bw`, `by`, `be`, `bb`, `hb`, `hh`, `he`, `mv`, `ni`, `nw`, `rp`, `sl`, `sn`, `st`, `sh`, `th` sowie `all_states` für bundesweite Feiertage.

### Andere Rechenzentren

Die URLs verwenden `desk.zoho.eu`. Wer in einem anderen Rechenzentrum ist, passt die Domain an (z. B. `desk.zoho.com`, `desk.zoho.in`).

## Einrichtung als Schedule

Die Function als jährlichen Schedule einrichten, am besten **Anfang Januar** (z. B. am 2. Januar). Das Skript nimmt immer das laufende Jahr. Ein Lauf im Dezember würde also noch die Feiertage des alten Jahres eintragen.

Nach dem ersten Lauf das Protokoll prüfen: Für jede Liste sollte eine erfolgreiche Antwort von Desk stehen.

## Hinweis

Der Code wird „as is“ zur Verfügung gestellt, ohne Haftung oder Support.
