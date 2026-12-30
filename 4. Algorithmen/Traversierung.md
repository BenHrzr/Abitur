Traversierung

Beim Durchlaufen eines Binärbaums können dieselben Methoden rekursiv auf den linken und rechten Teilbaum angewendet werden.

[Rekursion](../4.%20Algorithmen/rekursion.md) · [Traversierung (Algorithmen)](../4.%20Algorithmen/Traversierung.md)

Beispielbaum:

```text
        A
       / \
      B   C
     / \   \
    D   E   F
```

| Traversierung | Reihenfolge                                   | Ergebnis         |
| ------------- | --------------------------------------------- | ---------------- |
| Preorder      | Wurzel – links – rechts                       | A, B, D, E, C, F |
| Inorder       | links – Wurzel – rechts                       | D, B, E, A, C, F |
| Postorder     | links – rechts – Wurzel                       | D, E, B, F, C, A |
| Levelorder    | Ebenen von oben nach unten, links nach rechts | A, B, C, D, E, F |

### Preorder // Wurzel zuerst

```java
public void preorder(BinaryTree<String> pBaum) {
    if (pBaum != null && !pBaum.isEmpty()) {
        System.out.println(pBaum.getContent());
        preorder(pBaum.getLeftTree());
        preorder(pBaum.getRightTree());
    }
}
```

### Inorder // Wurzel in der Mitte

```java
public void inorder(BinaryTree<String> pBaum) {
    if (pBaum != null && !pBaum.isEmpty()) {
        inorder(pBaum.getLeftTree());
        System.out.println(pBaum.getContent());
        inorder(pBaum.getRightTree());
    }
}
```

### Postorder // Wurzel zuletzt

```java
public void postorder(BinaryTree<String> pBaum) {
    if (pBaum != null && !pBaum.isEmpty()) {
        postorder(pBaum.getLeftTree());
        postorder(pBaum.getRightTree());
        System.out.println(pBaum.getContent());
    }
}
```

Der einzige Unterschied zwischen diesen drei Grundmustern ist die Position der Verarbeitung des Wurzelinhalts. Die Reihenfolge links vor rechts bleibt gleich.

### Levelorder // Breitensuche (zusätzlich)

Für die ebenenweise Traversierung wird eine [Queue](../2.%20Lineare%20Datenstrukturen/3.%20Queue.md) genutzt. Sie speichert noch zu bearbeitende nichtleere Teilbäume.

```java
public void levelorder(BinaryTree<String> pBaum) {
    if (pBaum == null || pBaum.isEmpty()) {
        return;
    }

    Queue<BinaryTree<String>> schlange =
        new Queue<BinaryTree<String>>();
    schlange.enqueue(pBaum);

    while (!schlange.isEmpty()) {
        BinaryTree<String> aktuell = schlange.front();
        schlange.dequeue();

        System.out.println(aktuell.getContent());

        if (!aktuell.getLeftTree().isEmpty()) {
            schlange.enqueue(aktuell.getLeftTree());
        }
        if (!aktuell.getRightTree().isEmpty()) {
            schlange.enqueue(aktuell.getRightTree());
        }
    }
}
```
