# Pool Maker

Pool Maker baut aus einem Projekt einen ISOBUS-Objektpool (`.iop`) und prüft ihn. Die Angaben dieser Seite stammen von der Pool-Maker-Entwicklung und sind dort gegen den Code des Programms geprüft. Einzelheiten, Installation und Bedienung stehen im öffentlichen Repository: [pool-maker](https://github.com/Meisterschulen-am-Ostbahnhof-Munchen/pool-maker).

## JVER.xml

Die Datei `JVER.xml` liegt neben der `.jvp`. Pool Maker liest daraus:

- die Maße von Maske und Softkeys (`MaskWidth`, `MaskHeight`, `KeyWidth`, `KeyHeight`): Sie kommen immer aus der `JVER.xml`, wenn sie vorhanden ist. Die Angaben unter `[display]` in der `poolmaker.toml` gelten nur, wenn die `JVER.xml` fehlt, und überschreiben sie nicht.
- die Anordnung der Softkeys: Hier haben die Einträge unter `[softkeys]` in der `poolmaker.toml` Vorrang. Die `JVER.xml` liefert nur, was dort fehlt.

Fehlen die Maße ganz, bricht der Build ab. Die Meldung lautet: „Die Masse von Maske und Softkeys fehlen. Sie stehen in der JVER.xml neben dem Projekt oder in der poolmaker.toml unter [display]“. Die Oberfläche nimmt dann 480x480 (Maske) und 80x80 (Softkeys) an und warnt.

Die `JVER.xml` gehört deshalb mit ins Git. In `4diac_training1` ist sie seit PR #495 auf `main` eingecheckt, vorher stand sie in der `.gitignore`.

## poolmaker.toml

Die Datei `poolmaker.toml` liegt ebenfalls neben der `.jvp`. Sie enthält nur Einstellungen von Pool Maker und ist freiwillig.

| Abschnitt | Schlüssel | Bedeutung |
| :-------- | :-------- | :-------- |
| `[display]` | `mask_width`, `mask_height`, `key_width`, `key_height` | Ersatz für die Maße, wenn die `JVER.xml` fehlt |
| `[softkeys]` | `real`, `navigation`, `virtual`, `place`, `per_line` | Softkey-Einstellungen |
| `[terminal]` | `file` | Einstellung zum Terminal |
| `[[4diac]]` | `folder`, `name`, `package` | je Zielordner ein Abschnitt, der Build legt dort die `.gcf` an |

Die Abschnitte `[softkeys]` und `[terminal]` stellt man in der Oberfläche unter den Projekteinstellungen ein, nicht von Hand. Bei `[[4diac]]` muss der Ordner schon existieren, sonst bricht der Build ab.

## Meldung „Unbekannter Objekttyp“

Beispiel: „Unbekannter Objekttyp 99 (ID 25185) bei Offset 40174“.

Objekttypen gibt es nur von 0 bis 48. Die genannte Zahl ist also kein echter Typ. Die Länge eines Objekts davor weicht von der ISO 11783-6 ab, ab dort wird verschoben gelesen. Der genannte Offset ist die Stelle, an der es auffällt, nicht die Ursache.

Beispiele für abweichende Längen aus Testpools:

- Graphics Context: Cursor X/Y mit je 4 statt 2 Bytes (Tabelle B.59)
- Colour Palette: 1 statt 2 Bytes für die Anzahl der Farben (Tabelle B.73)
- Working Set Special Controls: ohne das Längenfeld (Tabelle B.78)

Abhilfe: den Pool aus dem Projekt mit Pool Maker neu bauen und prüfen:

```text
python -m poolmaker.validate Pool.iop --vt 4
```

Siehe auch [Ungültige Objektpools](Ungueltige_Pools.md).
