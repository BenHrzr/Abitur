# Queue // Schlange

Die Schlange/Queue funktioniert nach dem FIFO-Prinzip (First In, First Out).
Das zuerst hinzugefügte Element wird zuerst entnommen. Ein neues Element wird hinten angehängt, während der Zugriff und das Entfernen vorne erfolgen.

Beispiel: Warteschlange an einer Kasse, Druckaufträge.

## Implementationsdiagramm (UML)

![Queue](./Zeichnungen/Queue.excalidraw.svg)

- `head`: Referenz auf den ersten Knoten.
- `tail`: Referenz auf den letzten Knoten.
- `content`: Im Knoten gespeicherte Referenz auf das Inhaltsobjekt.
- `next`: Referenz auf den Nachfolgeknoten; beim letzten Knoten `null`.
- Bei einer leeren Queue sind `head` und `tail` gleich `null`.

Die Knoten und Referenzen gehören zur internen Implementierung (Blackbox). Im Abitur arbeitet man normalerweise mit den öffentlichen Methoden der NRW-Klasse.

## Schematische Darstellung

![Queue](./Zeichnungen/Queue2.excalidraw.svg)

## Initialisierung

### 1. Direkte Initialisierung als Attribut

```java
private Queue<String> schlange = new Queue<String>();
```

### 2. Initialisierung im Konstruktor

```java
private Queue<String> schlange;

public Beispiel() {
    schlange = new Queue<String>();
}
```

### 3. Initialisierung durch Parameterübergabe

```java
private Queue<String> schlange;

public Beispiel(Queue<String> pSchlange) {
    schlange = pSchlange;
}
```

Es wird keine neue Queue erstellt. Beide Referenzen zeigen auf dieselbe Queue.

## Methoden

```java
schlange.isEmpty(); // boolean
```

Prüft, ob die Schlange leer ist.

```java
schlange.enqueue("A"); // void
```

Fügt ein neues Element hinten hinzu. `null` wird nicht eingefügt.

```java
schlange.dequeue(); // void
```

Entfernt das vorderste Element. Bei einer leeren Schlange passiert nichts.

```java
schlange.front(); // String
```

Liefert das vorderste Element, ohne es zu entfernen. Bei einer leeren Schlange wird `null` geliefert.

## Weitere Methoden

#### Durchlaufen der Schlange _mit_ Löschen der Elemente.

```java
public void durchlaufen(Queue<String> pSchlange) {
    while (!pSchlange.isEmpty()) {
        System.out.println(pSchlange.front());
        pSchlange.dequeue();
    }
}
```

#### Durchlaufen der Schlange _ohne_ dauerhafte Veränderung der Reihenfolge.

```java
public void durchlaufen(Queue<String> pSchlange) {
    Queue<String> hilfsSchlange = new Queue<String>();

    while (!pSchlange.isEmpty()) {
        String inhalt = pSchlange.front();
        System.out.println(inhalt);
        hilfsSchlange.enqueue(inhalt);
        pSchlange.dequeue();
    }

    while (!hilfsSchlange.isEmpty()) {
        pSchlange.enqueue(hilfsSchlange.front());
        hilfsSchlange.dequeue();
    }
}
```

Da beide Schlangen nach FIFO arbeiten, bleibt die ursprüngliche Reihenfolge erhalten. Während der Bearbeitung ist die Originalschlange vorübergehend verändert.

#### Durchlaufen mit einer For-Schleife (bei bekannter Anzahl).

```java
public void durchlaufen(Queue<String> pSchlange, int pAnzahl) {
    for (int i = 0; i < pAnzahl && !pSchlange.isEmpty(); i++) {
        String inhalt = pSchlange.front();
        System.out.println(inhalt);
        pSchlange.dequeue();
        pSchlange.enqueue(inhalt);
    }
}
```

Wenn `pAnzahl` der tatsächlichen Elementanzahl entspricht, wurde jedes Element einmal bearbeitet und die ursprüngliche Reihenfolge wiederhergestellt. Die NRW-Queue hat keine `size()`-Methode. Die While-Variante mit Hilfsschlange ist geeignet, wenn die Anzahl unbekannt ist.

## Typische Abiturfehler

- `front()` entfernt kein Element; `dequeue()` liefert kein Element zurück.
- Mit `while (!schlange.isEmpty())` und anschließendem sofortigen Wiedereinfügen in dieselbe Queue entsteht bei einer nichtleeren Queue eine Endlosschleife.
- Zugriff auf ein Inhaltsobjekt erst nach Leerheitsprüfung.
- `return` beendet die gesamte Methode und ist deshalb keine Ausgabe für einen vollständigen Durchlauf.
- Nicht mit `java.util.Queue` verwechseln.

[Offizielle NRW-Klassendokumentation](https://www.schulentwicklung.nrw.de/lehrplaene/upload/klp_SII/if/Dokumentation_ZA-IF_GK-LK_ab_2018.pdf)
