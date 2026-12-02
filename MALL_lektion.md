# Mall för lektioner i Del 1 och Del 2

> **Syfte:** varje lektion ska se likadan ut, så att eleven känner igen sig och aldrig behöver fundera över *var* informationen står. Mallen är obligatorisk. Avvikelser ska vara medvetna.

---

## 1. Rubriker – exakt två nivåer

| Nivå | Används till | Antal per lektion |
|---|---|---|
| `#` | dokumentets titel, en gång | 1 |
| `##` | ett steg eller en fast slutdel | 10–13 (8–10 steg + 0–3 slutdelar) |
| `###` | **förbjuden** | 0 |

Stegrubriken säger **ämnet**, aldrig handlingen:

```markdown
## Steg 4 – tre sätt för en AI att lära sig
```

Tre fasta slutrubriker får förekomma, med exakt dessa texter:

```markdown
## Sammanfattning
## 🎫 Exit-ticket
## Självfacit
```

## 2. Fast första rad i varje textcell

Direkt under rubriken står **alltid** en av tre fetstilta rader. Den talar om vad eleven ska göra:

| Rad | Betydelse |
|---|---|
| `**Läs:**` | text att läsa, ingen kod i steget |
| `**Kör bara:**` | kör cellen, ändra inget |
| `**Din tur:**` | eleven ska ändra något själv |

Ingen annan formulering används. Ingen `###`-rubrik för att peka ut elevens uppgift.

**Två undantag:** exit-ticketets svarsruta börjar med sin egen rubrikrad (`**Mina svar – exit-ticket, lektion N**`), och självfacit börjar med `<details>` direkt efter `**Läs:**`.

## 3. Emojis – tre stycken, med fast betydelse

| Tecken | Betyder | Får bara stå |
|---|---|---|
| 🧠 | dokumenttitel | `#`-raden |
| ✏️ | eleven skriver eller gissar | snabbkoll och `Gissa först` |
| 🎫 | exit-ticket | `## 🎫 Exit-ticket` |

Stegrubriker har **ingen** emoji. Inga andra emojis används i rubriker.

## 4. Listor – en sort per cell

| Listtyp | Används till | Max |
|---|---|---|
| `-` punktlista | räkna upp begrepp eller delar | 3 punkter |
| `1.` numrerad lista | göra saker i ordning, samt exit-ticket | 5 punkter |

Punktlista och numrerad lista får **aldrig** blandas i samma cell.

## 5. Citatblock `>` – två fasta användningar

```markdown
> 💡 **Regel:** kör alltid cellerna uppifrån och ned
> ✏️ **Gissa först:** ____
```

Inget annat använder `>`. Svarsrutor gör det inte.

## 6. Avdelare och tabeller

- `---` används **inte**. Rubriken avgränsar redan.
- Tabell används **högst en gång per lektion**, och bara när tre saker jämförs sida vid sida. I övrigt punktlista.

## 7. Cellstruktur per steg

Ett steg består av högst två celler, i den här ordningen:

```
[textcell]   ## Steg N – ämne
             **Din tur:** en mening, max två rader.
             > ✏️ **Gissa först:** ____

[kodcell]    koden (vid behov)
```

Två textceller i rad innebär alltid att en av dem är en snabbkoll – se avsnitt 8.

## 8. Snabbkoll – egen cell, ingen rubrik

En snabbkoll är en repetition mitt i flödet. Den har ingen rubrik, består av **en** fråga och svaras inline. En snabbkoll är den enda textcell som får följa direkt efter en annan textcell:

```markdown
**Snabbkoll 2:** vad är label i exemplet med banklån? → ____
```

En snabbkoll räknas inte som ett steg och läggs direkt efter det steg den hör till.

## 9. Exit-ticket – lektionens enda inlämning

Frågorna i en numrerad lista (1–5), svaren i en egen textcell med samma numrering:

```markdown
## 🎫 Exit-ticket

Svara kort och med egna ord innan du går vidare.

1. **Regler mot ML:** ____
2. …
```

```markdown
**Mina svar – exit-ticket, lektion N**

1. **Regler mot ML:**
2. …
```

## 10. Självfacit – alltid hopfällt

```markdown
## Självfacit

<details>
<summary><b>Klicka här för att visa självfacit – efter att du testat själv</b></summary>

- **Snabbkoll 1:** …

</details>
```

Facit får aldrig ligga synligt.

## 11. Fasta svenska termer

| Använd alltid | Använd aldrig |
|---|---|
| överanpassning (overfitting) | överfittning, overfittat |
| utvärderingsmått | evalueringsmått |
| foderblad (sepal) | kalkblad, sepal enbart |
| kronblad (petal) | petal enbart |
| träningsdata, testdata | träningsset, testset |
| features (egenskaper), label (facit) | feature utan svensk gloss första gången |

Engelska inom parentes **första** gången termen nämns, därefter bara den svenska termen.

## 12. Checklista före commit

1. En `#`-rubrik, alla steg på `##`, noll `###`.
2. Ingen emoji i stegrubriker.
3. Varje textcell börjar med `**Läs:**`, `**Kör bara:**` eller `**Din tur:**`.
4. En listtyp per cell, högst 3 punkter.
5. Noll `---`, högst en tabell.
6. `>` används bara till `💡 Regel` och `✏️ Gissa först`.
7. Självfacit ligger i `<details>`.
8. Alla kodceller går att köra uppifrån och ned utan fel.
