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

```markdown
stapel.isEmpty();
```

```markdown
stapel.push(<T>);
```

```markdown
stapel.pop();
```

```markdown
stapel.top();
```
