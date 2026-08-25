<div align="center">

# 📚 Stack — Der Kellerspeicher

### Gruppenarbeit Datenstrukturen · Programmiertechnik B · Elektrotechniker/-in HF

*Ein Prinzip, das überall steckt: vom Undo-Button bis zum Programmabsturz*

---

**Team:** [Namen eintragen] · **Präsentationsdauer:** 20–25 Min. · **Datum:** [Datum eintragen]

</div>

---

## 📋 Inhalt

1. [Was ist ein Stack?](#1--was-ist-ein-stack)
2. [Aufbau](#2--aufbau)
3. [Die vier Operationen](#3--die-vier-operationen)
4. [Stärken und Schwächen](#4--stärken-und-schwächen)
5. [Wo Stacks wirklich stecken](#5--wo-stacks-wirklich-stecken)
6. [Stack in C](#6--stack-in-c)
7. [Quiz](#7--quiz)

*(Aufgeteilt auf 4 Personen — siehe Dateien `Person1.md` bis `Person4.md`.)*

---

## 1 · 🍽️ Was ist ein Stack?

Ein **Stack** (auch *Kellerspeicher* oder *Stapelspeicher*) speichert Elemente nach genau einer Regel:

> **LIFO — Last In, First Out.** Was zuletzt hineinkam, kommt zuerst wieder heraus.

Die Regel kennt jeder aus dem Alltag: ein Stapel Teller. Der Teller, den man zuletzt obendrauf gelegt hat, ist auch der erste, den man wieder herunternimmt. An einen Teller in der Mitte kommt man nicht heran, ohne vorher alle darüberliegenden wegzuräumen.

Ein Stack hat genau **einen** Zugriffspunkt — den **Top**. Alles, was mit dem Stack passiert, passiert dort.

---

## 2 · 🏗️ Aufbau

Ein Stack lässt sich auf zwei Arten bauen:

| | Array-basiert | Verkettete Liste |
|---|---|---|
| **Speicher** | Ein zusammenhängender Block | Einzelne Knoten, verbunden durch Zeiger |
| **Grösse** | Fix (oder aufwendig erweiterbar) | Wächst automatisch mit |
| **Für diese Präsentation** | ✅ Diese Variante zeigen wir | wird bei den Nachteilen erwähnt |

```mermaid
graph TD
    subgraph S ["Stack — Blick von der Seite"]
        direction TB
        c["C  ⬅ hier zeigt top hin"]
        b["B"]
        a["A  (liegt zuunterst)"]
        c --- b --- a
    end
```

Der Pfeil `top` ist wie ein Post-it, das immer auf dem *obersten* Element klebt. Legt man etwas drauf, wandert das Post-it mit nach oben. Nimmt man etwas weg, wandert es nach unten.

---

## 3 · 🔧 Die vier Operationen

| Befehl | Macht was | Tempo |
|---|---|:--:|
| `push(x)` | legt `x` oben drauf | ⚡ O(1) |
| `pop()` | nimmt das oberste Element weg und gibt es zurück | ⚡ O(1) |
| `peek()` | schaut sich das oberste Element an, **lässt es aber liegen** | ⚡ O(1) |
| `isEmpty()` | prüft: ist überhaupt etwas da? | ⚡ O(1) |

Alle vier sind blitzschnell — egal ob der Stack 3 oder 3 Millionen Elemente enthält, jede Operation dauert gleich lang. Das liegt daran, dass man nie suchen muss: Man weiss immer genau, wo das oberste Element liegt.

### Push und Pop in Aktion

```mermaid
graph LR
    subgraph V ["Ausgangslage"]
        direction TB
        v1["C ⬅ top"]
        v2["B"]
        v3["A"]
        v1 --- v2 --- v3
    end
    subgraph P ["nach push(D)"]
        direction TB
        p1["D ⬅ top"]
        p2["C"]
        p3["B"]
        p4["A"]
        p1 --- p2 --- p3 --- p4
    end
    subgraph O ["nach pop() → liefert C"]
        direction TB
        o1["B ⬅ top"]
        o2["A"]
        o1 --- o2
    end
    V -- push --> P
    V -- pop --> O
```

### Die zwei Fehlerfälle, die man kennen muss

```mermaid
flowchart LR
    A["Stack ist voll + push wird versucht"] --> B["🚫 Stack Overflow"]
    C["Stack ist leer + pop wird versucht"] --> D["🚫 Stack Underflow"]
```

---

## 4 · ⚖️ Stärken und Schwächen

<table>
<tr><th>✅ Stärken</th><th>⚠️ Schwächen</th></tr>
<tr><td>

- Blitzschnell (O(1) für alles)
- Wenig Code, wenig Fehlerquellen
- Passt perfekt zu rekursiven Problemen

</td><td>

- Nur das oberste Element ist erreichbar
- Feste Grösse bei einfachem Array
- Kann bei unkontrolliertem Wachstum "überlaufen" (Overflow)

</td></tr>
</table>

---

## 5 · 🌍 Wo Stacks wirklich stecken

| Bereich | Konkretes Beispiel |
|---|---|
| 🖥️ Jede Programmiersprache | Der *Call Stack* — merkt sich, welche Funktion welche andere aufgerufen hat |
| ↩️ Texteditoren | Undo / Redo |
| 🌐 Browser | Der "Zurück"-Button |
| 🧩 Algorithmen | Tiefensuche, Backtracking (z. B. Labyrinth lösen) |
| `( )` Klammer-Prüfung | Prüft, ob `{[()]}` korrekt geschachtelt ist |
| 🧮 Taschenrechner | Auswertung von Rechenausdrücken |

---

## 6 · 💻 Stack in C

```c
#define MAX_SIZE 100

typedef struct {
    int data[MAX_SIZE];   // die Ablage selbst
    int top;               // Index des obersten Elements (-1 = leer)
} Stack;

void initStack(Stack *s) {
    s->top = -1;
}

int isEmpty(Stack *s) { return s->top == -1; }
int isFull(Stack *s)  { return s->top == MAX_SIZE - 1; }

int push(Stack *s, int value) {
    if (isFull(s)) {
        printf("Fehler: Stack Overflow\n");
        return 0;
    }
    s->top++;
    s->data[s->top] = value;
    return 1;
}

int pop(Stack *s, int *value) {
    if (isEmpty(s)) {
        printf("Fehler: Stack Underflow\n");
        return 0;
    }
    *value = s->data[s->top];
    s->top--;
    return 1;
}

int peek(Stack *s, int *value) {
    if (isEmpty(s)) return 0;
    *value = s->data[s->top];
    return 1;
}
```

**Kurz erklärt:**
- `Stack` bündelt das Array `data` und die Zahl `top` in einem gemeinsamen Paket.
- `push` prüft zuerst, ob noch Platz ist, dann erhöht es `top` und schreibt den Wert hinein.
- `pop` prüft zuerst, ob der Stack leer ist, liest dann den Wert und verringert `top`.
- Das `*` bei `int *value` sorgt dafür, dass die Funktion den gelesenen Wert nach aussen zurückgeben kann, obwohl sie selbst nur 1 oder 0 zurückgibt.

Die vollständige Datei mit Beispiel-`main()` liegt bei: **`stack.c`**

---

## 7 · ❓ Quiz — 5 Fragen zum Verständnis

| # | Frage | Lösung |
|--:|---|---|
| 1 | Warum kommt man bei einem Stack nicht direkt an ein Element in der Mitte? | Weil laut LIFO-Prinzip nur das oberste Element (top) zugänglich ist. |
| 2 | Was passiert bei einer Rekursion ohne Abbruchbedingung — wie heisst der Fehler? | Der Aufrufstack läuft voll → Stack Overflow. |
| 3 | `push(1) push(2) push(3) pop() push(4) pop()` — was liefern die pop(), was bleibt übrig? | Erst 3, dann 4. Übrig bleiben 1 und 2. |
| 4 | Warum passt ein Stack besser zur Klammer-Prüfung als eine Queue? | Klammern müssen nach LIFO geschlossen werden — zuletzt geöffnet, zuerst geschlossen. |
| 5 | Unterschied zwischen `pop()` und `peek()`? | `pop()` entfernt das oberste Element, `peek()` liest es nur, lässt es aber liegen. |
