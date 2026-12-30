# Array // Feld

Ein Array speichert eine feste Anzahl von Elementen desselben Datentyps. Jedes Element hat einen Index, über den direkt auf den Inhalt zugegriffen werden kann. Der erste Index ist `0`, der letzte `length - 1`.

Ein Array ist keine generische NRW-Datenstrukturklasse und hat keine internen Node-Verknüpfungen.

## Schematische Darstellung

### Eindimensionales Array

![Eindimensionales Array](./Zeichnungen/Array.excalidraw.svg)

### Zweidimensionales Array

![Zweidimensionales Array](./Zeichnungen/Array2.excalidraw.svg)

Bei einem zweidimensionalen Array wird zuerst die Zeile (äußeres Array) und anschließend die Spalte (inneres Array) angegeben.

## Initialisierung

### 1. Direkte Initialisierung als Attribut

```java
private int[] feld = new int[4];
private int[][] tabelle = new int[3][4];
```

### 2. Initialisierung im Konstruktor

```java
private int[] feld;
private int[][] tabelle;

public Beispiel() {
    feld = new int[4];
    tabelle = new int[3][4];
}
```

### 3. Initialisierung durch Parameterübergabe

```java
private int[] feld;
private int[][] tabelle;

public Beispiel(int[] pFeld, int[][] pTabelle) {
    feld = pFeld;
    tabelle = pTabelle;
}
```

### 4. Initialisierung mit vorgegebenen Werten

```java
int[] feld = { 7, 3, 9, 2 };
int[][] tabelle = {
    { 4, 8, 1 },
    { 6, 2, 9 }
};
```

| Datentyp                   | Standardwert bei `new` |
| -------------------------- | ---------------------- |
| `int`                      | `0`                    |
| `double`                   | `0.0`                  |
| `boolean`                  | `false`                |
| Referenztyp (z. B. String) | `null`                 |

## Operationen

```java
int anzahl = feld.length; // Länge des Feldes
```

```java
int wert = feld[0]; // Zugriff
feld[1] = 15; // Wert verändern
```

```java
int zeilen = tabelle.length;
int spaltenDerErstenZeile = tabelle[0].length; // nur falls mindestens eine Zeile existiert
int wert = tabelle[1][2]; // Zeile 1, Spalte 2
```

<ins> Die Länge eines Arrays ist NICHT dynamisch. Sie kann nur beim erstellen verändert werden. <ins>

## Weitere Methoden

#### Durchlaufen eines eindimensionalen Arrays.

For-Schleife:

```java
public void durchlaufen(int[] pFeld) {
    for (int i = 0; i < pFeld.length; i++) {
        System.out.println(pFeld[i]);
    }
}
```

For-each-Schleife, wenn der Index nicht benötigt wird:

```java
for (int wert : feld) {
    System.out.println(wert);
}
```

#### Durchlaufen eines zweidimensionalen Arrays.

```java
public void durchlaufen(int[][] pTabelle) {
    for (int i = 0; i < pTabelle.length; i++) {
        for (int j = 0; j < pTabelle[i].length; j++) {
            System.out.println(pTabelle[i][j]);
        }
    }
}
```

Die innere Schleife verwendet die Länge der jeweiligen Zeile. Damit funktionieren auch Arrays mit unterschiedlich langen Zeilen (sofern jede Zeile initialisiert ist).

#### Suche nach einem Wert (lineare Suche).

```java
public int suchen(int[] pFeld, int pGesucht) {
    for (int i = 0; i < pFeld.length; i++) {
        if (pFeld[i] == pGesucht) {
            return i;
        }
    }
    return -1; // nicht gefunden
}
```

#### Wert entfernen / Feld vergrößern.

Ein Element kann z. B. durch einen Standardwert überschrieben werden. Das verkleinert jedoch nicht das Array. Für ein größeres Array muss ein neues Array erzeugt und der Inhalt kopiert werden.

```java
public int[] vergroessern(int[] pFeld) {
    int[] neu = new int[pFeld.length + 1];
    for (int i = 0; i < pFeld.length; i++) {
        neu[i] = pFeld[i];
    }
    return neu;
}
```
