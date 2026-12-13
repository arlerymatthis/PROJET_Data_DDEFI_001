# Cahier des charges · équipe Cadence
## La question
Pour quels lanceurs en service (au moins 4 tentatives sur les 12 derniers mois) le directeur des opérations de lancement d'Orbis Placement doit-il, tous les mois, réserver une place de secours sur un autre lanceur pour les 3 mois suivants afin d'éviter que des satellites clients restent bloqués au sol sans payer inutilement ?

## 1. La décision
* **Qui décide et quand :** Le directeur des opérations de lancement d'Orbis Placement, chaque mois. Orbis est fictive, mais le métier existe : courtier et intégrateur de lancements (équivalents réels : Exolaunch, SEOPS, ISILaunch). Orbis place des petits satellites en passagers secondaires sur tout type de lanceur. 
* * **Quoi :** Réserver une place secondaire de secours sur un autre lanceur, ou ne rien faire.
* **Ce que coûte une erreur :**
  * Fausse alerte (réserver inutilement) : $\approx 50$ k$.
  * Non-détection (ne pas réserver alors qu'un blocage survient) : $\approx 400$ k$.

## 2. La cible
* **Nom et règle de calcul :** Variable binaire `y` $(y \in \{0, 1\})$ pour chaque couple (famille de lanceurs, mois $t$) ayant au moins 4 tentatives sur $[t-12\text{ mois}, t]$. $y = 1$ : sur les 3 mois suivants $(t+1$, $t+2$ et $t+3)$, la famille de lanceurs ne fait aucune tentative de lancement orbital, réussie ou non (trou de cadence) ; $y = 0$ sinon.
* **Horizon :** Prédiction à l'instant $t$ (fin de mois) sur un horizon de 3 mois $[t+1, t+3]$.
* **Connu quand :** À l'issue de la fenêtre trimestrielle $t+3$ (ex. pour une décision prise fin 2016 sur Falcon 9, la vérité terrain est connue après le 1er trimestre 2017).

## 3. La métrique
* **Décision :** Coût attendu par décision au seuil retenu :
  $C(t^{\ast}) = 50\text{ kUSD} \cdot \text{FP} + 400\text{ kUSD} \cdot \text{FN}$
Le seuil théorique optimal sur probabilités calibrées est calculé de la façon suivante :
On réserve si 
$p \times 400 > (1 - p) \times 50$
soit
  $p > t^{\ast} = \frac{50}{50 + 400} \approx 0{,}11$
  Ce seuil est réajusté sur la validation.
* **Seuil d'utilité :** 

## 4. Les garde-fous


## 5. Les données


## 6. Le plan


## Qui nous sommes

### La persona
* **Entreprise incarnée :** **Équipe Cadence**, équipe de data science d'**Orbis Placement** (fictif, inspiré d'Exolaunch et SEOPS qui place des petits satellites en passagers secondaires sur tout type de lanceur).
* **Client / interlocuteur :** La direction des opérations de lancement d'Orbis Placement.
* **Qui signe :** Le directeur des opérations de lancement.

### Les vraies personnes
* **A. Maelig Depoid :** Centrale Méditerranée (option données et apprentissage automatique), double diplôme Sciences Po Aix ; *métier visé :* analyse de la performance opérationnelle / aide à la décision ; *pourquoi ce track :* relier la modélisation prédictive à une décision opérationnelle chiffrée ; *centres d'intérêt :* secteur spatial, économie de l'espace en Europe.
* **B. Zoé SERRA :** Centrale Méditerranée, alternante chez Sopra Steria en développement web ; *métier visé :* développeuse ; *pourquoi ce track :* découvrir l'analyse de données pour comprendre comment exploiter les données produites par les systèmes ; *centres d'intérêt :* gymnastique artistique, rugby.
* **C. Matthis ARLERY :** Centrale méditerranée ; *métier visé :* je n'ai pas encore d'idée très précise, probablement quelque chose en lien avec la gestion de projet ; *pourquoi ce track :* maitriser de nouveau outils en lien avec la gestion de données, avoir une idée plus précise de ce à quoi ressemble les métiers liés à la data ; *centres d'intérêt :* gestion de projet, énergie, sports de montagne (randonnée, ski, parapente...).

* **C. [Prénom Nom] :** [Formation / stages] ; *métier visé :* [ex. Data Engineer / Consultant Data / je ne sais pas encore] ; *pourquoi ce track :* [...] ; *centres d'intérêt :* [...][cite: 975].
