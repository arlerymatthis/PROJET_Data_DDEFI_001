# Cahier des charges · équipe Cadence
## La question
Pour quels lanceurs en service (au moins 4 tentatives sur les 12 derniers mois) le directeur des opérations de lancement d'Orbis Placement doit-il, tous les mois, réserver une place de secours sur un autre lanceur pour les 3 mois suivants afin d'éviter que des satellites clients restent bloqués au sol sans payer inutilement ?

## 1. La décision
* **Qui décide et quand :** Le directeur des opérations de lancement d'Orbis Placement, chaque mois. Orbis est fictive, mais le métier existe : courtier et intégrateur de lancements (équivalents réels : Exolaunch, SEOPS, ISILaunch). Orbis place des petits satellites en passagers secondaires sur tout type de lanceur. 
* * **Quoi :** Réserver une place secondaire de secours sur un autre lanceur, ou ne rien faire.
* **Ce que coûte une erreur :**
  * Fausse alerte (réserver inutilement) : $\approx 50€ k$.
  * Non-détection (ne pas réserver alors qu'un blocage survient) : $\approx 400€ k$.

## 2. La cible
* **Nom et règle de calcul :** Variable binaire `y` $(y \in \{0, 1\})$ pour chaque couple (famille de lanceurs, mois $t$) ayant au moins 4 tentatives sur $[t-11\text{ mois}, t]$. $y = 1$ : sur les 3 mois suivants $(t+1$, $t+2$ et $t+3)$, la famille de lanceurs ne fait aucune tentative de lancement orbital, réussie ou non (trou de cadence) ; $y = 0$ sinon.
* **Horizon :** Prédiction à l'instant $t$ (fin de mois) sur un horizon de 3 mois $[t+1, t+3]$.
* **Connu quand :** À l'issue de la fenêtre trimestrielle $t+3$ (ex. pour une décision prise fin 2016 sur Falcon 9, la vérité terrain est connue après le 1er trimestre 2017).

## 3. La métrique
* **Décision :** Coût total sur la période évaluée, au seuil retenu :
  $C(t^{\ast}) = 50\text{ k€} \cdot \text{FP} + 400\text{ k€} \cdot \text{FN}$
Le seuil théorique optimal sur probabilités calibrées est calculé de la façon suivante :
On réserve si 
$p \times 400 > (1 - p) \times 50$
soit
  $p > t^{\ast} = \frac{50}{50 + 400} \approx 0{,}11$
  Ce seuil est réajusté sur la validation.
* **Seuil d'utilité :** Le modèle n'est utile que s'il génère un coût strictement inférieur à la meilleure règle constante sur la validation :
  * « Toujours réserver » : `11,75 M€`
  * « Ne jamais réserver » : `19,20 M€` (malgré une exactitude de `83 %`, ce qui confirme que l'accuracy est inadaptée ici).
* **Suivi statistique :** Log-loss, score de Brier, PR-AUC (pertinente avec `17 %` de positifs en validation) et ROC-AUC. Compte tenu du volume de positifs en validation (`48` cas), chaque estimation de coût est accompagnée d'un intervalle de confiance calculé par *bootstrap* par mois.

## 4. Les garde-fous

* **Variables interdites :**
  * Toute information postérieure à la fin du mois $t$.
  * Tout calendrier prévisionnel ou annonce publique (manifestes de lancement, dates prévues, presse), absents de GCAT sur l'historique complet et biaisés par l'optimisme des opérateurs (ex. : Ariane 6 avec 6 vols annoncés en 2025 pour 4 réalisés).
  * L'identifiant ou le nom de la famille de lanceurs : le modèle doit apprendre la dynamique de cadence et non mémoriser des lanceurs spécifiques.
* **Prévention des fuites de données (*data leakage*) :** Deux mois consécutifs partageant deux mois de fenêtre cible, une zone tampon (*embargo*) de 3 mois est retirée entre chaque découpage temporel :
* **Apprentissage :** janvier 2000 à septembre 2019
  * **Validation :** janvier 2020 à septembre 2022
  * **Test :** janvier 2023 à juillet 2026 (ouvert une seule fois en fin de projet)
* **Protection des personnes et gouvernance :** Aucune donnée personnelle n'est traitée (catalogue purement technique). Le modèle est un outil d'aide à la décision : il émet une alerte, mais le directeur des opérations décide et signe.
* **Vérifications automatisées dans le code :** Tests unitaires garantissant l'absence de fuite temporelle (aucune feature du mois $t$ n'utilise de donnée $> t$) et la stricte séparation des trois blocs temporels.
* **Signé :** Le directeur des opérations de lancement.

## 5. Les données

* **Source et licence :** Catalogue **GCAT** (*General Catalog of Artificial Space Objects*, Jonathan McDowell), fichier `launch.tsv` (version du 2 novembre 2026, [planet4589.org/space/gcat](https://planet4589.org/space/gcat)), sous licence **CC-BY** (compatible avec un dépôt public sous réserve de citation).
* **Périmètre et volumétrie :** Tentatives de lancement orbital de 1995 à octobre 2026 (1995–1999 servant uniquement à initialiser les premières fenêtres glissantes de 12 mois). La table de travail couvre janvier 2000 à juillet 2026 :
  * **Total :** `2 454` observations $(\text{famille}, \text{mois})$ sur `41` familles, dont `513` trous de cadence (`21 %`).
  * **Apprentissage :** `1 631` lignes (`23 %` de positifs).
  * **Validation :** `283` lignes (`17 %` de positifs).
  * **Test :** `482` lignes (`14 %` de positifs).
* **Ce qui manque :** Aucun carnet de commandes ni calendrier prévisionnel ; le regroupement des variantes en familles repose sur des règles appliquées au champ `LV_Type` revues manuellement ; certaines dates anciennes ne sont connues qu'au mois près.
* **Biais et limites connus :**
  * Baisse tendancielle du taux de positifs au fil des décennies (`23 %` en apprentissage contre `14 %` en test), traduisant une fiabilisation globale du secteur.
  * `29` trous de cadence correspondent à des retraits définitifs de lanceurs.
  * Surreprésentation des familles chinoises (`30 %` des lignes).
  * **Limite structurelle :** Le modèle n'observe que la cadence passée ; il anticipe l'essoufflement progressif d'un lanceur mais ne peut pas prédire un accident soudain (l'explosion de Falcon 9 en septembre 2016 était invisible dans les données d'août 2016).

## 6. Le plan
* **Naïf :** on prédit un trou de cadence si la famille n'a fait aucune tentative sur les 2 derniers mois. C'est la règle qu'un opérateur appliquerait spontanément ; elle sert de référence, avec les deux règles constantes (« toujours réserver » et « ne jamais réserver »).
* **Meilleur :** régression logistique, à partir de la cadence passée (nombre de tentatives sur 1, 3, 6 et 12 mois, mois écoulés depuis la dernière tentative), des échecs récents, de l'ancienneté du lanceur et du mois de l'année ; puis calibration des probabilités et choix du seuil sur la validation.
* **Lourd :** gradient boosting, conservé seulement s'il fait baisser le coût sur la validation par rapport à la régression logistique.
* **Jalons :**
  * **Jalon 1 :** cahier des charges, avant le 15 décembre 2026.
  * **Jalon 2 :** modèle de référence, choix du seuil et ablation, le 29 janvier 2027.
  * **Projet final :** modèle final, code et présentation, la veille de la soutenance.
* **Qui fait quoi :** trois rôles (Données, Modèle, Revue), qui tournent à chaque jalon.
  * **Jalon 1 :** Données A. et E. ; Modèle B. et C. ; Revue D.
  * **Jalon 2 :** Données B. et D. ; Modèle A. et E. ; Revue C.
  * **Projet final :** Données C. ; Modèle B. et D. ; Revue A. et E.

## Qui nous sommes

### La persona
* **Entreprise incarnée :** **Équipe Cadence**, équipe de data science d'**Orbis Placement** (fictif, inspiré d'Exolaunch et SEOPS qui place des petits satellites en passagers secondaires sur tout type de lanceur).
* **Client / interlocuteur :** La direction des opérations de lancement d'Orbis Placement.
* **Qui signe :** Le directeur des opérations de lancement.

### Les vraies personnes
* **A. Maelig Depoid :** Centrale Méditerranée, double diplôme Sciences Po Aix, TFE chez ArianeGroup à partir d'avril 2027 ; *métier visé :* analyste dans le secteur spatial, idéalement dans une institution ou un acteur industriel européen du spatial ; *pourquoi ce track :* maitriser les outils de l'analyse de données, apprendre à construire un modèle dont le résultat se traduit en décision chiffrée ; *centres d'intérêt :* spatial, nouvelles technologies, tennis, voile. 
* **B. Zoé SERRA :** Centrale Méditerranée, alternante chez Sopra Steria en développement web ; *métier visé :* développeuse ; *pourquoi ce track :* découvrir l'analyse de données pour comprendre comment exploiter les données produites par les systèmes ; *centres d'intérêt :* gymnastique artistique, rugby.
* **C. Matthis ARLERY :** Centrale méditerranée ; *métier visé :* je n'ai pas encore d'idée très précise, probablement quelque chose en lien avec la gestion de projet ; *pourquoi ce track :* maitriser de nouveau outils en lien avec la gestion de données, avoir une idée plus précise de ce à quoi ressemble les métiers liés à la data ; *centres d'intérêt :* gestion de projet, énergie, sports de montagne (randonnée, ski, parapente...).
* **D. Morgane PANSIOT :** Centrale méditerranée ; *métier visé :* je n'ai pas encore d'idée précise, peut-être quelque chose dans le domaine du conseil, de la gestion de projet ou de la conduite du changement ; *pourquoi ce track :* apprendre à utiliser de nouveaux outils, produire une analyse d'un jeu de données et y baser une modélisation concrète  ; *centres d'intérêt :* Natation, scrapbooking, conduite du changement.

* **E. Hugo LAGEDAMON :** Centrale Méditerranée (option finance de marché) / Stage en assurance vie luxembourgeoise maintenant en alternance en asset management à la BPMED; *métier visé :* trader, sales ou ingénieur en R&D dans le sport automobile ; *pourquoi ce track :* appliquer la modélisation de séries temporelles et la gestion du risque asymétrique à des décisions concrètes sous incertitude ; *centres d'intérêt :* Le vélo de route, l'automobile.
