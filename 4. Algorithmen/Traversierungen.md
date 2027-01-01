# Traversierungen

Eine Traversierung ist das Durchlaufen und Ausgeben eines Baumes. Dieses Vorgehen heisst bei eienr Liste 'Iteration'.
Beim Durchlaufen eines Binärbaums können dieselben Methoden rekursiv auf den linken und rechten Teilbaum angewendet werden.

## Beispiel

![Beispielbaum](./Zeichnungen/Traversierungen1.excalidraw.svg)

| Traversierung | Vorgehen            | Ausgabe                   |
| ------------- | ------------------- | ------------------------- |
| Pre-Order     | Wurzel-Links-Rechts | 1-4-5-2-1-7-8-9-432-34-77 |
| In-Order      | Links-Wurzel-Rechts | 6-2-4-1-1-8-9-7-34-432-77 |
| Post-Order    | Links-Rechts-Wurzel | 2-6-1-4-9-8-34-77-432-7-1 |

Traversierungen sind ausschlaggebend von der Poistion an der die Wurzel ausgegeben wird. Links und Rechts können bei allen traversierungsarten umgekehrt verwendet werden.

## Universelle Lösung

![beispiel für ein generelles Lösungsystem](./Zeichnungen/Traversierungen2.excalidraw.svg)

| Traversierung | Farbe  | Pfeilausrichtung   |
| ------------- | ------ | ------------------ |
| Pre-Order     | Rot    | Links; Horizontal  |
| In-Order      | Grün   | Mitte; Senkrecht   |
| Post-Order    | Orange | Rechts; Horizontal |

### Vorgehen

1. Einzeichnen einer Hilfslinie (im Beispiel Lila). Diese beginnt links von der Wurzel. _Falls_ die Traversierung beispielsweise Wurzel-Rechts-Links ist und somit Rechts und Links vertauscht sind, dann müsste von der rechten Seite begonnen werden und der Pfeil liegt an der linken Seite an.
2. Traversierungsart identifizieren.
3. Passende Hilfsspfeile für die jeweilige einzeichnen.
4. Den verlauf der Hilfslinie Folgen. (In Richtung des Pfeiles vom entgegengesetzten Ende)
5. Dabei den Inhalt der Knoten aufschreiben, an dem Punkt, an dem sich Hilfslinie und hilfspfeil schneiden.

## Methoden

### Preorder

```java
public void preorder(BinaryTree<String> pBaum) {
    if (pBaum == null && pBaum.isEmpty()) {
        return;
        }


        System.out.println(pBaum.getContent()); // Wurzel
        preorder(pBaum.getLeftTree());          // linker Teilbaum
        preorder(pBaum.getRightTree());         // rechter Teilbaum

}
```

### Inorder

```java
public void inorder(BinaryTree<String> pBaum) {
    if (pBaum != null && !pBaum.isEmpty()) {
        inorder(pBaum.getLeftTree());
        System.out.println(pBaum.getContent());
        inorder(pBaum.getRightTree());
    }
}
```

### Postorder

```java
public void postorder(BinaryTree<String> pBaum) {
    if (pBaum != null && !pBaum.isEmpty()) {
        postorder(pBaum.getLeftTree());
        postorder(pBaum.getRightTree());
        System.out.println(pBaum.getContent());
    }
}
```
