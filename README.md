# Liu-labbar

* Labbar från kursen **Att undervisa artificiell intelligens på gymnasial nivå – tekniska perspektiv (961G56 2026VT RU)**
* https://liuonline.sharepoint.com/sites/Lisam_961G56_2026VT_RU

## Kursöversikt
Detta repository innehåller labbmaterial och notebooks för en kurs i undervisning av AI på gymnasienivå. Materialet är organiserat modulvis där varje modul fokuserar på en annan ansats (systematisk problemlösning eller datadrivet lärande).

## Hur man använder repot
- Öppna notebooks direkt i Google Colab via de delade länkarna eller genom att öppna filerna i mappen och ladda upp dem till Colab.
- Följ lektionens steg, kör cellerna i ordning och använd `Lab_Facit`-notebooks för att jämföra lösningar.

## AI i problemlösning
Laborationerna körs i Google Colab.

### Modul 1 — Systematisk Problemlösning med AI
- Lab 1 - Tic-Tac-Toe: https://colab.research.google.com/drive/1gkpfWGcvf7lou8EvgobUF53qUs4mRCeB
- Lab 1 - Cleaner Robot: https://colab.research.google.com/drive/1ZussaSozESQoxXxftDJbvWLFlRL8DwE8

### Modul 2 — Datadriven Problemlösning med AI
- Lab 2 - Supervised Learning: https://colab.research.google.com/drive/1IUGt1gDSr0nFpyUirpKlfJ6ZJChS3T7y
- Lab 2 - Image Classification: https://colab.research.google.com/drive/1EEm-q8iB9UeOtTf20zhBaMafrWmJOQt6

  ## Innehåll i repot
  Här är en översikt över mapparna och huvudfilerna i detta repository.

  - `Labb_1_Luffarschack_lektioner/`: Lektioner för Tic-Tac-Toe (luffarschack).
    - `Lab_2_Facit.ipynb` — Lösningar / facit.
    - `Lab_2_Lektion_1_Forsta_Spelet.ipynb` — Första spelet, introduktion.
    - `Lab_2_Lektion_2_Spela_Sjalv.ipynb` — Spela själv, spel-API/interaction.
    - `Lab_2_Lektion_3_Slumpmassig_AI.ipynb` — Enkel slumpmässig AI.
    - `Lab_2_Lektion_4_Din_Egen_AI.ipynb` — Bygg din egen AI.
    - `Lab_2_Lektion_5_Sokalgoritmerna.ipynb` — Sökalgoritmer introduceras.
    - `Lab_2_Lektion_6_Minimax.ipynb` — Minimax-algoritmen och förbättringar.
    - `Lab_2_Snabbguide_För_Elever.md` — Snabbguide för elever.

  - `Labb_2_Städrobot_lektioner/`: Lektioner om att programmera en städrobot.
    - `Lab_1_Facit.ipynb` — Lösningar / facit.
    - `Lab_1_Lärarguide.md` — Lärarguide för övningarna.
    - `Lab_1_Lektion_1_Forsta_Världen.ipynb` — Första värld och miljö.
    - `Lab_1_Lektion_2_Kontrollera_Roboten.ipynb` — Robotkontroll.
    - `Lab_1_Lektion_3_Robotens_Sinnen.ipynb` — Sensordata och tolkning.
    - `Lab_1_Lektion_4_Enkel_AI.ipynb` — Enkel beslutslogik/AI.
    - `Lab_1_Lektion_5_Intelligenta_Algoritmer.ipynb` — Avancerade algoritmer.
    - `Lab_1_Snabbguide_För_Elever.md` — Snabbguide för elever.

  - `Labb_3_Del1_LM_lektioner/`: **Del 1 av 2 – Grundkurs i Maskininlärning** (interaktiv med sliders, Colab-grunder i Lektion 1, quiz, elevguide och facit). Börja i `START_HAR_Del1.md`.
    - `START_HAR_Del1.md` — Översikt och direkta Colab-länkar för Del 1.
    - `Lab_3_Lektion_1_Vad_Ar_ML.ipynb` — Notebook-grunder i Colab (Del 0) + Intro till ML.
    - `Lab_3_Lektion_2_Utforska_Iris.ipynb` — Utforska Iris-datasetet.
    - `Lab_3_Lektion_3_Trana_Modell.ipynb` — Träna en modell (beslutsträd & overfitting).
    - `Lab_3_Lektion_4_Confusion_Matrix.ipynb` — Utvärdering med confusion matrix, Precision, Recall & F1.
    - `Lab_3_Lektion_5_Fraud_Detection.ipynb` — Bedrägeridetektion, threshold & ROC (leder vidare till Del 2).
    - `Lab_3_Facit.ipynb` — Lösningar / facit.
    - `Lab_3_Lärarguide.md` — Lärarguide.
    - `Lab_3_Snabbguide_För_Elever.md` — Snabbguide för elever.
    - `PLAN_SupervisedLearning_Lärkurs.md` — Plan/didaktik för kursdelen.

  - `Labb_3_Del2_LM_lektioner/`: **Del 2 av 2 – Fortsättning: Ren Python-kod, XGBoost & B–A-fördjupning (AI-1)**. Börja i `START_HAR_Del2.md`.
    - `START_HAR_Del2.md` — Studieplan med direktspår (`Lektion 6 → 7 → 8`) och valfritt repetitionsspår (`Lektion 1–5`).
    - `Lektion_1_Intro_Data.ipynb` – `Lektion_5_Bedragerier.ipynb` — Valfri repetition i ren kod (samt XGBoost-intro på Iris i Lektion 3–4).
    - `Lektion_6_Trana_Bedrageri_AI.ipynb` — XGBoost på bedrägeridata med stratifierad split.
    - `Lektion_7_Battre_Utvardering.ipynb` — `scale_pos_weight`, Precision/Recall och etik.
    - `Lektion_8_Fordjupning_BA.ipynb` — Fördjupning och självständig B–A-uppgift (overfitting, validering/korsvalidering, modelljämförelse, F1/PR-kurva, beslutströskel, självrättande koduppgifter och skriftlig analys).

  - `Original/`: Ursprungliga notebooks och resurser från kursmaterialet.
    - Exempelnotebooks: `Lab_1_Cleaner_Robot.ipynb`, `Lab_1_Tic_Tac_Toe.ipynb`, bildklassificering och supervised learning-notebooks.

  Fler filer och detaljer finns i respektive mapp.

  ## Målgrupp och lärandemål
  Materialet är avsett för lärare och elever på gymnasienivå. Efter genomförda labbar ska deltagarna kunna formulera enkla AI-problem, implementera grundläggande sök- och beslutsalgoritmer och bygga enkla maskininlärningsmodeller.

  ## Licens och användning
  Använd materialet fritt för undervisning och anpassning, ange ursprung om materialet delas vidare.

  Vill du att jag gör en detaljerad innehållsförteckning för någon specifik mapp eller exporterar en lista över filer i repot?
