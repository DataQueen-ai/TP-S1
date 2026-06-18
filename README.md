# TP-S1
# TP Individuel — Data Mining & KDD | Master 1 UKAG

**Consigne** : Pour chaque cas, identifier l'approche (DM / ML / Big Data / IA), justifier en 2-3 phrases, nommer 1 outil.

---

## Cas 1 — Orange Guinée analyse 5 ans de logs d'appels (500 Go) pour détecter des fraudes SIM en temps réel.

**Approche : Big Data + Data Mining**

Le volume de données (500 Go, 5 ans de logs) dépasse les capacités des systèmes de traitement classiques, ce qui impose une infrastructure Big Data. La détection de fraude consiste à identifier des patterns anormaux dans de grands ensembles de données non étiquetées ou semi-étiquetées — c'est une tâche typique du Data Mining (détection d'anomalies). Le traitement en temps réel renforce la dimension Big Data (vélocité).

**Outil : Apache Spark (Spark Streaming)** — traitement distribué de flux de données massifs en quasi temps réel.

---

## Cas 2 — Une banque guinéenne de microfinance prédit si un demandeur de crédit va rembourser ou non.

**Approche : Machine Learning (ML)**

Il s'agit d'un problème de **classification supervisée** : à partir d'un historique de demandeurs étiquetés (remboursé / non remboursé), on entraîne un modèle pour prédire le comportement de nouveaux demandeurs. C'est l'application classique du ML dans le secteur financier (scoring de crédit). Les données sont structurées et de taille raisonnable, donc Big Data n'est pas requis.

**Outil : Scikit-learn** (Python) — bibliothèque ML offrant Random Forest, Logistic Regression, SVM, etc., idéale pour le scoring de crédit.

---

## Cas 3 — Un hôpital de Conakry regroupe des patients en profils similaires SANS diagnostic préalable.

**Approche : Data Mining — Apprentissage non supervisé (Clustering)**

L'absence de diagnostic préalable signifie qu'il n'y a **pas de variable cible étiquetée** : on ne cherche pas à prédire, mais à **découvrir des structures cachées** dans les données. C'est exactement la définition du clustering, technique phare du Data Mining. Le résultat permettra à l'hôpital d'identifier des profils de patients homogènes pour adapter les soins.

**Outil : Weka** ou **Scikit-learn (K-Means / DBSCAN)** — Weka étant particulièrement adapté en contexte académique médical pour le clustering exploratoire.

---

### Tableau récapitulatif

| Cas | Approche | Tâche | Outil |
|-----|----------|-------|-------|
| Cas 1 | Big Data + Data Mining | Détection d'anomalies (fraude) | Apache Spark |
| Cas 2 | Machine Learning | Classification supervisée | Scikit-learn |
| Cas 3 | Data Mining | Clustering non supervisé | Scikit-learn / Weka |
