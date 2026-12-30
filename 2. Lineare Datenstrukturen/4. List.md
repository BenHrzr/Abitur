# List // Lineare Liste

Die lineare Liste speichert beliebig viele Elemente in einer bestimmten Reihenfolge. Im Gegensatz zu Stack und Queue kann über eine aktuelle Position (current) nacheinander auf jedes Element zugegriffen werden. Es gibt keinen direkten Indexzugriff wie bei einem Array.

Beispiel: Schülerliste, Sammlung von Datensätzen.

## Implementationsdiagramm (UML)

![List](./Zeichnungen/List.excalidraw.svg)

- `first`: Referenz auf den ersten Knoten.
- `last`: Referenz auf den letzten Knoten.
- `current`: Referenz auf den aktuellen Knoten (oder `null`).
- Jeder Knoten speichert `content` und `next`. Der letzte Knoten hat keinen Nachfolger.

Diese Referenzen gehören zur internen Implementierung (Blackbox). Sie werden im normalen Abiturcode nur indirekt durch die öffentlichen Methoden verändert.

## Schematische Darstellung

![List](./Zeichnungen/List2.excalidraw.svg)

**Wichtig:** Eine Liste kann Elemente enthalten, obwohl kein aktuelles Element existiert (`isEmpty() == false`, aber `hasAccess() == false`).

## Initialisierung

### 1. Direkte Initialisierung als Attribut

```java
private List<String> liste = new List<String>();
```

### 2. Initialisierung im Konstruktor

```java
private List<String> liste;

public Beispiel() {
    liste = new List<String>();
}
```

### 3. Initialisierung durch Parameterübergabe

```java
private List<String> liste;

public Beispiel(List<String> pListe) {
    liste = pListe;
}
```

Es wird keine neue Liste erstellt. Beide Referenzen zeigen auf dasselbe Listenobjekt.

## Methoden

```java
liste.isEmpty(); // boolean
```

Prüft, ob die Liste leer ist.

```java
liste.hasAccess(); // boolean
```

Prüft, ob ein aktuelles Element vorhanden ist.

```java
liste.toFirst(); // void
```

Setzt den aktuellen Knoten auf den Listenanfang.

```java
liste.toLast(); // void
```

Setzt ihn auf das Listenende.

```java
liste.next(); // void
```

Wechselt zum Nachfolger. Hinter dem letzten Element gibt es keinen Zugriff mehr. Ein fehlender Zugriff wird dadurch nicht wiederhergestellt.

```java
liste.getContent(); // String
```

Liefert den aktuellen Inhalt; ohne aktuelle Position wird `null` geliefert.

```java
liste.setContent("X"); // void
```

Ersetzt den aktuellen Inhalt, sofern ein aktuelles Element existiert und der neue Inhalt nicht `null` ist.

```java
liste.append("X"); // void
```

Hängt ein Element ans Ende. Die aktuelle Position bleibt unverändert (auch bei einer bisher leeren Liste).

```java
liste.insert("X"); // void
```

Fügt ein Element **vor** der aktuellen Position ein. Die aktuelle Position bleibt beim bisherigen Element. In eine leere Liste kann auch ohne Zugriff eingefügt werden. Bei nichtleerer Liste ohne aktuelle Position passiert nichts.

```java
liste.remove(); // void
```

Entfernt das aktuelle Element. Sein Nachfolger wird aktuell; beim Entfernen des letzten Elements entfällt der Zugriff. Ohne aktuelle Position geschieht nichts.

```java
liste.concat(pAndereListe); // void
```

Hängt die Elemente der anderen Liste an und leert diese dabei. Die aktuelle Position der ersten Liste bleibt erhalten. Bei derselben Liste, einer leeren Liste oder `null` passiert nichts.

`append(null)` und `insert(null)` ändern nichts.

## Weitere Methoden

#### Durchlaufen der Liste _ohne_ Löschen der Elemente.

While-Schleife:

```java
public void durchlaufen(List<String> pListe) {
    pListe.toFirst();
    while (pListe.hasAccess()) {
        System.out.println(pListe.getContent());
        pListe.next();
    }
}
```

For-Schleife:

```java
public void durchlaufen(List<String> pListe) {
    for (pListe.toFirst(); pListe.hasAccess(); pListe.next()) {
        System.out.println(pListe.getContent());
    }
}
```

Die Elemente und ihre Reihenfolge bleiben erhalten; nach dem vollständigen Durchlauf ist jedoch kein Element mehr aktuell.

#### Durchlaufen der Liste _mit_ Löschen der Elemente.

```java
public void loeschen(List<String> pListe) {
    pListe.toFirst();
    while (pListe.hasAccess()) {
        System.out.println(pListe.getContent());
        pListe.remove();
    }
}
```

Kein zusätzliches `next()` aufrufen: `remove()` wechselt bereits zum Nachfolger.

#### Suche nach einem Element.

```java
public boolean suchen(List<String> pListe, String pGesucht) {
    pListe.toFirst();
    while (pListe.hasAccess()) {
        if (pListe.getContent().equals(pGesucht)) {
            return true;
        }
        pListe.next();
    }
    return false;
}
```

Bei einem Treffer bleibt die Position beim gefundenen Element. Bei keinem Treffer gibt es danach keinen Zugriff mehr.

## Typische Abiturfehler

- `isEmpty()` ist kein geeigneter Ersatz für `hasAccess()` beim Durchlaufen.
- Vor der Schleife `toFirst()` ausführen.
- In einer nichtlöschenden Schleife das `next()` nicht vergessen.
- Nach `remove()` nicht zusätzlich `next()` ausführen, sofern jedes Element geprüft werden soll.
- `append()` und `insert()` setzen nicht automatisch die aktuelle Position auf das neue Element.
- `concat()` leert die übergebene Liste.
- Strings mit `.equals()` auf gleichen Inhalt prüfen, nicht mit `==`.
- Nicht mit `java.util.List` oder `ArrayList` verwechseln.

[Offizielle NRW-Klassendokumentation](https://www.schulentwicklung.nrw.de/lehrplaene/upload/klp_SII/if/Dokumentation_ZA-IF_GK-LK_ab_2018.pdf)
