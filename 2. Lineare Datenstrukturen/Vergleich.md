# Vergleich der linearen Datenstrukturen

| Eigenschaft         | [Stack](<./2. Stack.md>)                            | [Queue](<./3. Queue.md>)                      | [List](<./4. List.md>)         | [Array](./Array.md)         |
| ------------------- | --------------------------------------------------- | --------------------------------------------- | ------------------------------ | --------------------------- |
| Prinzip             | LIFO                                                | FIFO                                          | Aktuelle Position              | Index                       |
| Größe               | Dynamisch                                           | Dynamisch                                     | Dynamisch                      | Fest nach Erzeugung         |
| Lesen               | top()                                               | front()                                       | getContent()                   | feld[i]                     |
| Hinzufügen          | push(pContent)                                      | enqueue(pContent)                             | append(), insert()             | Überschreiben / neues Array |
| Entfernen           | pop()                                               | dequeue()                                     | remove()                       | Überschreiben / neues Array |
| Leerheitsprüfung    | isEmpty()                                           | isEmpty()                                     | isEmpty()                      | length == 0                 |
| Durchlaufen         | Hilfsstack, falls Reihenfolge erhalten bleiben soll | Hilfsqueue oder Rotation bei bekannter Anzahl | toFirst(), hasAccess(), next() | For-Schleife mit Index      |
| Typische Verwendung | Rückgängig-Funktion                                 | Warteschlange                                 | Veränderbare Sammlung          | Tabelle, feste Feldgröße    |

## Node // Knoten

Stack, Queue und List werden in der NRW-Implementierung mit verketteten Knoten verwaltet. Ein Knoten speichert den Inhalt (`content`) und kennt seinen Nachfolger (`next`). Der letzte Knoten verweist auf `null`. Die äußere Klasse verwaltet die relevanten Knotenreferenzen.

- Stack: `top` (oberster Knoten).
- Queue: `head` und `tail` (erster und letzter Knoten).
- List: `first`, `last` und `current` (Anfang, Ende und aktuelle Position).

Diese privaten Attribute sind von den öffentlichen Anfragen und Aufträgen zu unterscheiden.

## Anfrage und Auftrag

- **Anfrage**: liefert einen Wert zurück, z. B. `isEmpty()`, `top()`, `front()`, `getContent()`.
- **Auftrag**: führt eine Operation aus und hat in der NRW-API den Rückgabetyp `void`, z. B. `push()`, `dequeue()`, `next()`, `remove()`.

Beim Lesen muss man ggf. gesondert entfernen. `return` in einer Schleife beendet die gesamte Methode; zur Ausgabe sämtlicher Elemente kann man z. B. `System.out.println(...)` verwenden.

## Laufzeit (typische einfach verkettete Implementierung)

| Operation                                          | Zeitaufwand                                                      |
| -------------------------------------------------- | ---------------------------------------------------------------- |
| Array: Zugriff über Index                          | O(1)                                                             |
| Stack: push, pop, top                              | O(1)                                                             |
| Queue: enqueue, dequeue, front (mit head und tail) | O(1)                                                             |
| List: next, getContent, append (mit last)          | O(1)                                                             |
| List: Suche bzw. vollständiger Durchlauf           | O(n)                                                             |
| List: insert / remove am aktuellen Knoten          | im ungünstigsten Fall O(n), da der Vorgänger gesucht werden muss |
| Vollständiger Array-, Stack- oder Queue-Durchlauf  | O(n)                                                             |

`n` bezeichnet die Anzahl der Elemente. Die Laufzeiten beziehen sich auf die beschriebene Implementierung; sie sind keine zusätzlichen Methoden.

## Quellen

- [NRW-Abiturvorgaben Informatik 2027, Grundkurs](https://www.standardsicherung.schulministerium.nrw.de/system/files/media/document/file/informatik_2027_gg.pdf) – lineare Strukturen.
- [Offizielle NRW-Klassendokumentation](https://www.schulentwicklung.nrw.de/lehrplaene/upload/klp_SII/if/Dokumentation_ZA-IF_GK-LK_ab_2018.pdf) – öffentliche Schnittstellen der Datenstrukturklassen.
