# Stack // Stapel

Der Stapel/Stack funktioniert nach dem LIFO-Prinzip (Last In, First Out).
Das bedeutet, dass das zuletzt in den Stapel gegebene Element, das erste zurückgegebene Element ist. Ein neu hinzugefügtes Element, wird auf das zuvor oberste Element gelegt.

## Implementationsdiagramm (UML)

![Stack](./Zeichnungen/Stack.excalidraw.svg)

## Schematische Darstellung

![Stack](./Zeichnungen/Stack2.excalidraw.svg)

## Initialisierung

### 1. Direkte Initialisierung als Attribut

```java
private Stack<String> stapel = new Stack<String>();
```

### 2. Initialisierung im Konstruktor

```java
private Stack<String> stapel;

public Beispiel() {
    stapel = new Stack<String>();
}
```

### 3. Initialisierung durch Parameterübergabe

```java
private Stack<String> stapel;

public Beispiel(Stack<String> pStapel) {
    stapel = pStapel;
}
```

Hierbei wird kein neuer Stapel erstellt, sondern auf ein bereits existierenden zugegriffen.

## Methoden

```java
stapel.isEmpty();
```

```java
stapel.push(<T>);
```

```java
stapel.pop();
```

```java
stapel.top();
```

## Weitere Methoden

#### Durchlaufen des Stapels _mit_ Löschen der Elemente.

While-Schleife:

```java
while (!stapel.isEmpty()) {
  return stapel.top();
  stapel.pop();
}
```

Eine While-Schleife ist deutlich simpler, als eine For-Schleife.

#### Durchlaufen des Stapels _ohne_ dauerhafte Verändrung des Stacks.

```java
Stack<ContentType> hilfsStapel = new Stack<>(); // erstellt einen zweiten Stack.

// Verschiebt die Elemente des Stapels auf den Hilfsstapel und gibt sie dabei aus.
while (!stapel.isEmpty()) {
    return stapel.top();
    hilfsStapel.push(stapel.top());
    stapel.pop();
}

//Der Hilfsstapel hat alle Elemente, aber in der falschen Reihenfolge. Daher werden sie wieder zurück übergeben.
while (!hilfsStapel.isEmpty()) {
    stapel.push(hilfsStapel.top());
    hilfsStapel.pop();
}
```
