# 🚀 Del 2 av 2 – fördjupning och kreditkortsbedrägerier (mot B–A i AI-1)

Välkommen till **Del 2**! Den här delen bygger direkt vidare på **[Del 1 (`Labb_3_Del1_LM_lektioner`, Lektion 1–4)](../Labb_3_Del1_LM_lektioner/START_HAR_Del1.md)** – utan onödigt överlapp.

Här tar du steget från Iris i sliders till **ren Python-kod, XGBoost, korsvalidering, kreditkortsbedrägerier (extrem obalans)** och en **självständig B–A-uppgift i AI-1**.

Alla lektioner har tydliga `✏️`-svarsrutor samt hopfällbart **självfacit** längst ner.

---

## 📚 Lektioner i del 2 (öppna i ordning i Colab)

1. **[Del 2 – Lektion 1: Iris-fördjupning i ren kod, XGBoost & Korsvalidering](https://colab.research.google.com/github/karye/Liu-labbar/blob/main/Labb_3_Del2_LM_lektioner/Del2_Lektion_1_Iris_Fordjupning_XGBoost.ipynb)**  
   *Snabb kodrepetition på Iris utan sliders → XGBoost, `stratify=y`, 5-faldig `StratifiedKFold` och overfitting i ren kod.*
2. **[Del 2 – Lektion 2: Kreditkortsbedrägerier och Klassobalans](https://colab.research.google.com/github/karye/Liu-labbar/blob/main/Labb_3_Del2_LM_lektioner/Del2_Lektion_2_Bedragerier_Obalans_Interaktiv.ipynb)**  
   *Nytt verkligt problem (0,17 % bedrägerier), Accuracy Paradox, interaktiv modelljämförelse, threshold-slider och ROC-kurva.*
3. **[Del 2 – Lektion 3: XGBoost, Metodik (Data Leakage) & PR-AUC](https://colab.research.google.com/github/karye/Liu-labbar/blob/main/Labb_3_Del2_LM_lektioner/Del2_Lektion_3_XGBoost_Metodik_och_PRAUC.ipynb)**  
   *Stratifierad trevägsuppdelning (Träning/Validering/Låst Test), `scale_pos_weight`, overfitting-kurva (F1), `Pipeline` + `StandardScaler`, PR-AUC och `predict_proba`.*
4. **[Del 2 – Lektion 4: Självständig B–A-uppgift (Examination i AI-1)](https://colab.research.google.com/github/karye/Liu-labbar/blob/main/Labb_3_Del2_LM_lektioner/Del2_Lektion_4_Sjalvstandig_BA_Uppgift.ipynb)**  
   *Självrättande koduppgifter (`assert`) med korsvalidering och tröskeloptimering på `X_val` + sluttest på låst `X_test`, skriftlig B–A-analys och C/B/A-bedömningsmatris.*
