# Journal des décisions et des prompts IA

Projet NOVALAINE, groupe 3. Ce journal suit le format demandé par le brief : pour chaque décision, les alternatives et la justification ; pour chaque prompt, l'outil, le texte, la réponse obtenue, ce qui a été corrigé ou rejeté et pourquoi.

Cette version couvre le travail fait du 28/11 au 06/12/2026 : revue de l'audit (phase 1), nettoyage (phase 2), contrôles automatiques, dédoublonnage avec réconciliation du CA (phase 3), vue client 360 (phase 4), segmentation K-means en bonus (section 4 bis), jeu prédictif du rachat à 6 mois avec un modèle de référence et dictionnaire des données (phase 5), restitution (phase 6) et industrialisation (phase 7), ainsi que les prompts de l'audit de la phase 1 (P20 à P24, ajoutés le 07/12/2026).

Outils utilisés :
- **Claude (Anthropic), dans l'application Claude** : revue de code, écriture et exécution du code pandas des phases 2 et 3, rédaction des tickets Jira et des notes. Le code a été exécuté et vérifié à chaque étape avant d'être intégré au notebook principal.
- **ChatGPT** : notebook d'audit de la phase 1 (Hayat). Les chemins `/mnt/data` et `/home/oai` dans ses sorties le montrent. L'historique de cette conversation n'a pas été conservé : les prompts de cette partie sont reconstitués (P20 à P24).

## 1. Décisions

| # | Décision | Alternatives écartées | Justification | Volume touché |
|---|---|---|---|---|
| D1 | Corriger les 18 montants multipliés par 100 en les divisant par 100 | Les garder tels quels ; les supprimer | Le rapport montant déclaré / somme des lignes vaut exactement 100. Sans correction, le CA des commandes livrées est gonflé d'environ 15 % | 18 commandes, −309 105 € |
| D2 | Relire les années à deux chiffres comme 19xx quand l'année lue tombe dans le futur | Garder la lecture par défaut de pandas (21-07-60 lu comme 2060) | 91 des 102 « naissances futures » de l'audit venaient de cette lecture. Il n'en reste que 11, toutes au 12/05/2031, traitées comme des dates bouchons | 91 dates corrigées |
| D3 | Supprimer uniquement les 86 doublons exacts de commandes ; garder les 81 lignes de commande identiques | Supprimer aussi les lignes identiques | Pour 74 commandes, le montant ne se retrouve qu'avec ces lignes : ce sont de vrais articles achetés deux fois | 86 commandes supprimées |
| D4 | Quantités nulles ou négatives remplacées par 1 quand le montant de la commande le confirme | Valeur absolue ; suppression de la ligne | Testé sur les données : la règle « 1 » retrouve le montant dans 42 cas sur 51, la valeur absolue dans 19 | 42 lignes corrigées, 9 mises en manquant et signalées |
| D5 | Prix catalogue de P083 et P092 (0 €) mis en manquant ; les commandes concernées sortent des commandes valides (option a) | (b) compter ces commandes avec leur montant déclaré et assouplir la définition de « commande valide » | Ce sont des robes au coût de revient de 34 € et 73 € : 0 € est une erreur d'export. Inventer un prix n'est pas justifiable. Décision prise le 06/12 faute de temps pour une autre option | 630 commandes non vérifiables, 66 120 € présentés comme limite |
| D6 | Opt-in absent compté comme un refus | Le compter comme un accord ; le laisser inconnu | Prudence RGPD : on ne contacte pas quelqu'un sans consentement prouvé | 163 fiches |
| D7 | Commandes datées de 2027 et inscriptions postérieures au 30/09/2026 gardées et signalées | Les supprimer | Les 47 commandes appartiennent à des clients connus et 44 ont un montant vérifié : ce sont des erreurs de date. Supprimer effacerait une trace et rendrait des commandes orphelines | 47 commandes, 7 inscriptions |
| D8 | Dédoublonnage par 3 règles reliées par un « ou » : R1 même e-mail valide et même nom, R2 même nom et même date de naissance, R3 même commande portée par deux fiches | Nom seul ; correspondance floue sur les noms | Le nom seul ne prouve rien : 4 114 fiches sur 4 160 ont un homonyme. Le brief exige un dédoublonnage explicable, règle par règle | 154 fiches fusionnées, 4 006 clients réels |
| D9 | Exclusion : deux fiches aux dates de naissance connues et différentes ne sont jamais fusionnées | Fusionner dès qu'une règle est vérifiée | Les deux « Manon Robert » partagent un e-mail mais sont nées en 1953 et 1979 : probablement une mère et sa fille | 1 paire isolée |
| D10 | Ne pas utiliser la numérotation C004xxx comme règle de rapprochement | L'utiliser comme indice | 153 des 160 fiches C004 sont en double, mais la numérotation changera au prochain export. Elle sert seulement de contrôle | aucun |
| D11 | Règle de survie champ par champ : prénom bien écrit, date de naissance connue, inscription la plus ancienne, refus d'opt-in prioritaire | Garder la fiche la plus récente en bloc | Fondée sur l'analyse des champs qui diffèrent dans les paires. Garder l'inscription la plus ancienne corrige au passage les 7 inscriptions futures | 64 prénoms, 57 dates, 154 inscriptions |
| D12 | 161 commandes orphelines gardées et signalées, sans créer de client | Créer un client par identifiant inconnu ; supprimer les commandes | 114 faux clients à une seule commande, sans contact ni consentement, fausseraient la RFM. Ces commandes restent dans le pont du CA comme limite | 161 commandes, 21 688 € |
| D13 | Dans le pont du CA, une commande écartée pour plusieurs raisons est comptée à la première raison (statut, date, montant, client) | Compter chaque raison séparément | Sinon le pont ne boucle pas : 235 € auraient été retirés deux fois | pont bouclé au centime |
| D14 | Une commande annulée ne compte ni dans la récence ni dans la fréquence ; une commande retournée y compte, à 0 € dans le montant | (a) toutes les commandes valides comptent ; (b) seules les livrées comptent | Une commande annulée n'a jamais été honorée : l'intérêt est retombé avant la livraison. Un retour montre un intérêt réel pour le produit (souvent un problème de taille) | 420 annulées écartées, 486 retours comptés |
| D15 | Les retours ne comptent plus comme achats si le client renvoie plus de 50 % de ses commandes reçues | Seuils de 25 %, 33 %, 75 %, ou pas de seuil | Analyse d'impact dans le notebook (4.1.1) : sous 50 %, la règle pénalise des clients fidèles (412 touchés à 25 %) ; à 50 %, elle vise surtout les 131 clients qui ont tout renvoyé. Taux calculé à la date de coupure (pas de fuite) | 165 retours écartés, 145 clients |
| D16 | Âge remplacé par une tranche (18-24 à 65 et +, « inconnue ») ; nom, prénom, e-mail, ville et code postal absents de clients_360 | Garder l'âge exact ou la date de naissance | Variable utile au marketing sans donnée identifiante (exigence RGPD du brief) | 369 âges inconnus |
| D17 | Clients sans achat gardés dans clients_360, avec une récence vide, une fréquence et un montant à 0, segment « Sans achat » | Les exclure ; leur donner une récence arbitraire | Une ligne par client réel ; on n'invente pas de valeur | 368 clients |
| D18 | Panier moyen = montant / commandes livrées | Montant / fréquence | Diviser par la fréquence ferait baisser le panier à chaque retour ; les retours se lisent dans le taux de retour | 3 638 clients |
| D19 | Scores R et M par quintiles ; F par seuils fixes (1, 2, 3, 4-5, 6 et plus) | F par quintiles | 44 % des acheteurs n'ont qu'un achat : les bornes des quintiles de F se confondraient. Les seuils fixes se lisent directement | 3 638 clients notés |
| D20 | Segments par une règle ordonnée sur R et F (Champions, Fidèles, Nouveaux, À risque, En sommeil, Occasionnels, Sans achat) ; M hors de la règle | Règle sur R, F et M ; règle sur toutes les variables | Lisible par le métier ; M suit en grande partie F ; une règle sur dix variables serait illisible et ses seuils arbitraires | 7 segments |
| D21 | Catégorie et matière préférées comptées en quantité d'articles | En montant | Le montant favoriserait les produits chers (une robe pèserait plus que trois écharpes) | 3 633 clients |
| D22 | Marge brute estimée en HT (prix payé ÷ 1,2 moins coût de revient), lignes livrées seulement | En TTC | Le coût de revient est hors taxe : en TTC, la marge serait gonflée de la TVA | marge totale 586 060 € |
| D23 | VIP : F ≥ 4, M = 5 et dernier achat il y a un an au plus. Listes cibles exclusives, priorité VIP, puis réactivation, puis nouveau client, contactables seulement | VIP sans condition de récence (468 éligibles) ; top 10 % du montant ; listes qui se recoupent | Un client absent depuis deux ans n'est plus un VIP. Un client ne reçoit qu'une campagne et le budget se répartit sans double compte | 180 VIP, 337 réactivation, 112 nouveaux clients |
| D24 | Réactivation selon la fiche de cadrage (181 à 365 jours) ; les clients « À risque » sont présentés dans les recommandations | Élargir la fenêtre de réactivation | Respecter la définition votée par le groupe ; les À risque (292 clients, 190 028 € de CA) méritent une campagne de reconquête à part | 292 clients |
| D25 | Segmentation K-means en bonus, hors de clients_360 ; essais à 4 et 6 groupes, sur R, F, M puis sur R, F, M et comportement | Remplacer la règle par le K-means ; ajouter une colonne de groupe à clients_360 | La règle est lisible et stable d'un export à l'autre ; les groupes du K-means changent à chaque export. Le K-means enrichi à 4 groupes est instable et n'est pas interprété | 3 638 acheteurs |
| D26 | Jeu prédictif limité aux clients ayant au moins un achat au 31/03/2026. Écart assumé avec le brief, qui parle de « une ligne par client réel connu au 31/03/2026 » | Suivre le brief à la lettre : tous les clients connus, avec un indicateur « déjà acheteur » | Un rachat suppose un premier achat ; pour un client sans achat, la question serait celle d'un premier achat, et ses variables de comportement sont vides. Écart relevé en relisant le brief au moment du dictionnaire, et maintenu par l'équipe, avec la justification écrite dans le notebook | 2 959 clients gardés, 661 exclus |
| D27 | rachat_6m = au moins une commande valide livrée ou retournée du 01/04 au 30/09/2026 | Toutes les commandes valides, annulées comprises (17,7 % de rachats) ; livrées seulement (16,0 %) | Cohérent avec la phase 4 : une commande annulée n'est pas un achat. Pas de seuil de retour ici : un retour pendant la période cible montre que le client est revenu acheter | 504 clients à 1 (17,0 %) |
| D28 | Régression logistique (bonus) sans le montant total, la marge, le nombre de commandes livrées ni le pays ; classes équilibrées | Garder toutes les variables | Le montant est presque exactement la fréquence multipliée par le panier moyen : avec les trois, les coefficients se compensaient et devenaient illisibles. 96 % des clients sont en France | AUC test 0,69 (0,65 pour le segment seul) |
| D29 | Dictionnaire des données généré par le notebook : définitions écrites à la main, type et valeurs possibles calculés sur les tables | Dictionnaire rédigé entièrement à la main | Il reste juste si les données ou les règles changent ; le notebook s'arrête si une colonne n'a pas de définition | 34 variables, 3 tables |
| D30 | Trois recommandations : reconquête des À risque, VIP sans remise, deuxième achat sous 90 jours | Recommandations par segment pour les sept segments | Trois actions chiffrées et réalisables valent mieux qu'une liste ; chacune s'appuie sur un chiffre des phases 4 à 6 | 292, 180 et 112 clients |
| D31 | `executer_pipeline` enchaîne seulement la production (tables livrables, contrôles, journal des volumes) | Tout relancer, audit, K-means, régression et figures compris | Les analyses servent à décider une fois ; ce qu'on relance chaque trimestre, ce sont les tables. La fonction reste rapide et lisible | 9 étapes |
| D32 | `date_coupure` = date de l'export, celle où clients_360 et son RFM sont calculés ; jeu prédictif six mois avant, cible sur les six mois jusqu'à l'export | `date_coupure` = date des variables du jeu prédictif (31/03) ; trois dates à saisir | La table qui sert à agir est celle de la date de l'export ; prédire une période déjà connue ne sert qu'à apprendre le modèle. Une seule date à saisir évite les incohérences | 30/09/2026 donne 31/03/2026 |
| D33 | La fonction réutilise les fonctions des phases 2 à 6 en remplaçant temporairement les variables du notebook qu'elles lisent | Réécrire toutes les fonctions avec la date en paramètre | Le code validé phase par phase n'est pas réécrit ; les valeurs d'origine sont remises même en cas d'erreur | aucune fonction réécrite |
| D34 | Date de création figée dans le PDF (aucune) et dans le fichier Excel (date de l'export) | Exclure ces deux fichiers de la comparaison | Deux exécutions donnent alors exactement les mêmes 58 fichiers | 58 sur 58 |

## 2. Prompts et analyse critique

Les prompts sont cités tels que Pierre les a écrits dans l'application Claude. Les réponses sont résumées.

### P1. Vérifier l'audit qualité (phase 1)

- **Outil** : Claude
- **Prompt** : « J'ai pour l'instant rajouté le notebook de la personne qui a fait l'audit des données [...]. Il faut dans un premier temps vérifier si l'audit est bon et cohérent. »
- **Réponse** : Claude a recalculé chaque indicateur directement sur les quatre CSV. Tous les chiffres de l'audit étaient justes, mais trois problèmes sont apparus : le notebook ne trouvait pas le dossier des données, 18 montants étaient multipliés par 100 sans être isolés, et 91 dates de naissance « futures » venaient d'une mauvaise lecture des années à deux chiffres.
- **Corrigé ou rejeté** : la lecture des dates par `pd.to_datetime(format="mixed")`, produite par ChatGPT dans l'audit, a été rejetée (voir D2). Le premier calcul du CA net, qui soustrayait les retours, a aussi été corrigé : une commande retournée n'apparaît qu'une fois, avec son statut final, et vaut 0.
- **Analyse** : un code plausible peut produire un chiffre faux sans erreur visible. Seul le recalcul indépendant l'a montré. La revue complète est dans `docs/revue_audit_qualite.md`.

### P2. Nettoyer et standardiser les exports (phase 2)

- **Outil** : Claude
- **Prompt** : « Tu peux commencer la partie nettoyer et standardiser les exports. » Puis, après la première version : « Ok tu as bien fait le nettoyage basé sur l'audit ? Et aussi en phase 0, normalement dans la doc tu as les définitions de ces mots que tu peux rajouter. »
- **Réponse** : 46 règles, chacune codée comme une fonction et inscrite dans un journal (règle, justification, volume). Après la relance, Claude a ajouté le tableau des définitions de la fiche de cadrage (commande valide, CA net…) avec, pour chacune, l'endroit du code qui l'applique.
- **Corrigé ou rejeté** : la première version ne reliait pas explicitement les règles aux définitions de la phase 0 ; c'est la question de Pierre qui l'a fait ajouter. Pour les quantités aberrantes, les deux règles possibles ont été testées sur les données avant de choisir (D4).
- **Analyse** : l'IA écrit vite des règles cohérentes entre elles, mais elle ne pense pas d'elle-même à les rattacher aux définitions déjà votées par l'équipe. Il faut le demander.

### P3. Rendre le code compatible avec pandas 3

- **Outil** : Claude
- **Prompt** : pas de prompt séparé. Le test d'exécution sous pandas 3 a échoué, et Claude a corrigé.
- **Réponse** : la fonction de lecture des montants renvoyait un type `Float64` nullable sous pandas 3, ce qui cassait `np.select` et les opérations booléennes. Correction : conversion explicite avec `.astype(float)`.
- **Analyse** : le code généré avait été testé sur une seule version de pandas. Le notebook est maintenant vérifié sous pandas 2.2 et 3, avec des sorties identiques.

### P4. Contrôles automatiques

- **Outil** : Claude
- **Prompt** : « On va proposer des contrôles, dont les contrôles auto de la NDP-13, que l'on va coder directement. » Puis : « Je ne vois rien dans le notebook pour les contrôles. »
- **Réponse** : 13 contrôles codés comme des fonctions (C01 à C13), qui arrêtent le notebook en cas d'échec. Chaque contrôle a été testé en injectant volontairement une erreur.
- **Corrigé ou rejeté** : le fichier copié sur le PC était une ancienne version, sans les contrôles. L'IA avait annoncé un travail qui n'était pas arrivé dans le fichier. Depuis, chaque copie est vérifiée sur le PC (empreinte du fichier, recherche des fonctions) avant d'annoncer qu'elle est faite.
- **Analyse** : ne jamais croire « c'est fait » sans ouvrir le fichier.

### P5. Garder le notebook présentable comme livrable

- **Outil** : Claude
- **Prompt** : « Dans le notebook, ne précise pas les noms de qui le fait ou des tickets, c'est un livrable qu'on doit rendre après. »
- **Réponse** : retrait des noms et des numéros de tickets dans les cellules, en gardant seulement la ligne d'équipe en tête.
- **Analyse** : l'IA avait mélangé la documentation de travail et le livrable. C'est une décision de présentation qui revient à l'équipe.

### P6. Comprendre les règles de dédoublonnage avant de les valider (phase 3)

- **Outil** : Claude
- **Prompt** : « Du coup les règles R1, R2 et R3 veulent dire que si plusieurs fiches respectent une de ces règles alors elles sont considérées comme étant du même client ? » Puis : « Ça veut dire quoi fiches_dans_un_groupe ? »
- **Réponse** : confirmation que les règles sont reliées par un « ou », et que les groupes sont formés par union de paires. Le nom de colonne `fiches_dans_un_groupe` était trompeur : il comptait les fiches qui partagent une clé, pas les fiches d'un groupe final.
- **Corrigé ou rejeté** : colonne renommée en `fiches_partageant_la_cle`.
- **Analyse** : un nom de colonne approximatif suffit à fausser la lecture d'un tableau. Poser la question avant de valider a évité une erreur d'interprétation à la soutenance.

### P7. Fonder la règle de survie sur les données

- **Outil** : Claude
- **Prompt** : « Regardons d'abord quels champs diffèrent en général dans les doublons. » Puis : « Il faudra un journal qui enregistre les modifications faites par chaque règle. »
- **Réponse** : comparaison champ par champ des 154 paires. Le prénom (fautes de frappe), la date de naissance (absente d'un côté) et la date d'inscription diffèrent ; l'e-mail et l'opt-in ne se contredisent jamais. La règle de survie (D11) en découle. Un journal de 22 lignes trace chaque étape de la phase 3.
- **Analyse** : l'IA aurait proposé une règle générique (« garder la fiche la plus récente »). Partir des écarts réels a donné une règle plus juste, qui corrige en plus les 7 inscriptions futures.

### P8. Commandes orphelines

- **Outil** : Claude
- **Prompt** : « Commençons par ces 161 commandes orphelines. » Puis, devant les options proposées : « Non, on va faire le 1., on ne va pas créer de client qui fausserait la RFM, on va juste les garder, les signaler (dans le journal et dans les notes pour le rapport). »
- **Réponse** : Claude a montré que ces commandes ressemblent aux autres (même part de livrées, même montant moyen, même répartition par canal et par année) et a proposé trois traitements.
- **Corrigé ou rejeté** : la création de clients fictifs a été rejetée par l'équipe (D12).
- **Analyse** : l'IA a mis les options sur la table ; la décision métier est restée à l'équipe.

### P9. Réconciliation du chiffre d'affaires

- **Outil** : Claude
- **Prompt** : « Ok on attaque le CA, et n'oublie pas de toujours modifier les notes lorsque c'est intéressant. »
- **Réponse** : pont en 10 étapes, du CA déclaré brut (1 844 676 €) au CA net des commandes valides livrées (1 275 985 €), bouclé au centime et vérifié par le contrôle C10.
- **Corrigé ou rejeté** : dans la figure, un remplacement de virgules avait fait disparaître une virgule du titre, et des valeurs manquantes s'affichaient `NaN` au lieu de `<NA>`. Les deux points ont été corrigés après relecture des sorties. Pour les commandes écartées pour plusieurs raisons (235 € sont à la fois datés de 2027 et non vérifiables), une règle d'attribution a été fixée pour ne rien compter deux fois (D13).
- **Analyse** : un pont qui ne boucle qu'à quelques euros près cache un double comptage ou un oubli. Le contrôle au centime oblige à expliquer chaque euro.

### P10. Quelles commandes comptent comme un achat (phase 4)

- **Outil** : Claude
- **Prompt** : « Je pense qu'une commande retournée doit compter dans la fréquence et la récence, mais une commande annulée ne doit pas compter. » Puis : « Pour une commande retournée, j'aimerais possiblement définir un threshold : en dessous de ce pourcentage de commandes retournées, elles sont comptées dans la récence et la fréquence, au-dessus, non. » Puis : « Il faudra juste mettre un code d'analyse dans le notebook qui montre comment le 50 % a été analysé et choisi. »
- **Réponse** : Claude avait proposé de ne compter que les commandes livrées. L'équipe a choisi une autre règle, et l'idée du seuil vient de l'équipe. Claude a ensuite mesuré la répartition des taux de retour et l'effet de cinq seuils, puis a codé cette analyse dans le notebook.
- **Analyse** : l'IA a proposé une règle simple ; la règle retenue est plus juste métier et vient d'une décision humaine, chiffrée ensuite.

### P11. Comprendre un tableau avant de le valider

- **Outil** : Claude
- **Prompt** : « Avant ça, que représente ce tableau ? » (tableau des scores R, F, M sans titre)
- **Réponse** : explication (nombre d'acheteurs par note, environ 20 % par note pour R et M, seuils fixes pour F).
- **Corrigé** : le tableau a reçu un titre et des noms de colonnes explicites.
- **Analyse** : une sortie sans titre n'est pas lisible par un relecteur ; ce sont les questions de l'équipe qui ont fait corriger la présentation.

### P12. Segmenter sur d'autres variables que la RFM

- **Outil** : Claude
- **Prompt** : « Pour la segmentation RFM, non seulement rien n'oblige à la baser uniquement sur le RFM, mais en plus elle n'utilise pas toutes les variables calculées avant : les groupes d'âge, le web et autres. »
- **Réponse** : Claude a rappelé ce que demande le brief (un segment RFM lisible), montré à quoi servent les autres variables (décrire les segments, personnaliser les campagnes, prédire le rachat) et proposé de les tester dans un K-means plutôt que dans la règle.
- **Analyse** : la remarque était juste ; elle a mené au K-means enrichi, qui a fait apparaître deux groupes que la RFM ne voit pas (chasseurs de promos, retourneurs).

### P13. Stabilité du K-means

- **Outil** : Claude
- **Prompt** : « On est d'accord qu'il y a moyen de relancer le K-means pour d'autres résultats, ou là ce sont nos meilleurs résultats ? »
- **Réponse** : Claude a expliqué le rôle du départ aléatoire et des 10 lancements, puis a relancé l'algorithme avec 20 graines et comparé les groupes (indice de Rand ajusté).
- **Corrigé ou rejeté** : ce test a montré que le K-means enrichi à 4 groupes est instable (ARI jusqu'à 0,44) : ce découpage n'est pas interprété.
- **Analyse** : sans la question, un résultat instable aurait pu être présenté comme une conclusion.

### P14. Poids des axes dans le K-means enrichi

- **Outil** : Claude
- **Prompt** : « Tu peux faire le K-means enrichi, et dans ce cas il faudrait analyser le poids de ces axes sur la segmentation. »
- **Réponse** : trois mesures (part des écarts expliquée par les groupes, effet du retrait de chaque variable, profil des centres). Le taux de retour et la part promo pèsent le plus ; l'âge ne joue aucun rôle.
- **Analyse** : Claude a ajouté une limite de méthode : les variables très concentrées (beaucoup de 0) attirent naturellement un groupe dans un K-means, ce qui gonfle en partie leur poids.

### P15. Sorties introuvables

- **Outil** : Claude
- **Prompt** : « Par contre je ne vois pas où tu as exporté la fin de l'étape 4. »
- **Réponse** : les fichiers étaient écrits par le notebook exécuté dans l'environnement de Claude, mais seul le notebook avait été copié sur le PC.
- **Corrigé** : les sorties sont copiées à chaque étape, en plus du notebook.

### P16. Ce qui reste dans la phase 5

- **Outil** : Claude
- **Prompt** : « Ok donc tout ce qui reste pour la phase 5 c'est la régression logistique, rachat_6m et dataset_rachat_6m.csv, c'est ça ? »
- **Réponse** : Claude a distingué ce que le brief exige (cible, jeu de données, contrôles) du bonus (régression logistique), puis a posé deux décisions : quelles commandes comptent comme un rachat, et quels clients mettre dans le jeu.
- **Analyse** : relire le brief avant de coder a évité de traiter un bonus comme une obligation et a fait apparaître deux choix de définition qui changent la cible.

### P17. Régression logistique sur rachat_6m (bonus)

- **Outil** : Claude
- **Prompt** : validation du plan proposé (découpage 70/30 stratifié, variables, AUC, comparaison avec le segment RFM, coefficients).
- **Réponse** : AUC 0,69 sur le test contre 0,65 pour le segment seul ; la récence et le canal d'acquisition pèsent le plus.
- **Corrigé ou rejeté** : la première version gardait le montant, la fréquence et le panier moyen ensemble. Les coefficients se compensaient (montant fortement positif, fréquence et panier négatifs) : ils étaient illisibles. Le montant, la marge, le nombre de commandes livrées et le pays ont été retirés ; l'AUC est passée de 0,70 à 0,69, mais les coefficients ont retrouvé un sens.
- **Analyse** : un modèle peut bien prédire avec des coefficients absurdes. Pour l'interpréter, il faut retirer les variables redondantes, même au prix d'un point d'AUC.

### P18. Restitution (phase 6)

- **Outil** : Claude
- **Prompt** : « Oui on attaque la phase 6, on peut le faire directement sur le notebook principal pour le reste, on veillera juste à supprimer les sorties avant de push sur le git », puis validation des trois recommandations.
- **Réponse** : analyse des codes promo et des retours par catégorie, trois recommandations chiffrées, page de synthèse en PDF.
- **Corrigé ou rejeté** : étiquettes de graphes qui se chevauchaient et mise en page de la synthèse, corrigées après relecture des images.
- **Analyse** : travailler directement dans le notebook principal fait gagner du temps, à condition de vider les sorties avant chaque commit.

### P19. Fonction de relance et vérifications (phase 7)

- **Outil** : Claude
- **Prompt** : « le choix 2 oui date_coupure est une variable de la fonction qui a le même rôle que le 30/09/2026 ce sera la date de coupure que quelqu'un rentrera dans la fonction pour une prochaine analyse, et tu peux faire les 2 verifs du choix 3 ? »
- **Réponse** : fonction `executer_pipeline`, comparaison de ses tables avec celles du notebook, trois exécutions complètes et comparaison des empreintes des fichiers.
- **Corrigé ou rejeté** : (0) une version intermédiaire a donné à `date_coupure` le sens de date des variables du jeu prédictif (31/03). Rejetée par Pierre : le RFM de clients_360 est calculé à la date de l'export, et prédire sur une période déjà connue ne sert qu'à apprendre ; retour à la date de l'export. (1) le tableau des listes cibles de la phase 6 portait le même nom qu'une fonction de la phase 4 et l'écrasait ; repéré par l'erreur à la première exécution, renommé. (2) À la relance un trimestre plus tôt, le contrôle C11 échouait : il exigeait tous les clients réels dans clients_360, y compris ceux inscrits après la date. Règle corrigée. (3) Le PDF et le fichier Excel changeaient à chaque exécution à cause de leur date de création ; date figée.
- **Analyse** : relancer à une autre date a servi de test. Deux défauts invisibles au 30/09/2026 sont apparus dès qu'on a changé la date.

### Prompts de l'audit qualité (phase 1, ChatGPT)

Les formulations des prompts P20 à P24 sont reconstituées à partir du notebook d’audit, des livrables et des demandes de travail disponibles. Elles décrivent les objectifs et les opérations réalisées, mais ne sont pas présentées comme des citations mot à mot d’un historique de conversation.

### P20. Construire le notebook d’audit des quatre fichiers

- **Outil** : ChatGPT
- **Prompt (reconstitué)** : « À partir du brief NOVALAINE et des quatre fichiers clients.csv, commandes.csv, lignes_commande.csv et produits.csv, construis un notebook Python/pandas d’audit qualité. Commence par charger les données sans modifier les sources, contrôler les volumes, les types, les valeurs manquantes et les doublons. Organise le notebook en sections claires et rends les chemins de fichiers faciles à adapter. »
- **Réponse** : Le notebook charge les quatre tables, conserve les fichiers bruts et produit les premières analyses de volumétrie, de complétude, d’unicité et de cohérence.
- **Corrigé ou rejeté** : Les chemins dépendants de l’environnement d’exécution et certaines interprétations de dates ont dû être revus. Le notebook a été adapté à l’arborescence du projet et relu par Pierre. Le principe de travailler sur des copies a été conservé.
- **Analyse** : L’IA accélère la mise en place de la structure, mais un notebook n’est reproductible que si les chemins et les fichiers d’entrée sont vérifiés dans l’environnement partagé.

### P21. Mesurer les anomalies et l’intégrité référentielle

- **Outil** : ChatGPT
- **Prompt (reconstitué)** : « Réalise un audit détaillé des quatre fichiers : valeurs manquantes, doublons exacts, identifiants absents ou inconnus, dates incohérentes, e-mails invalides, prix et quantités aberrants. Pour chaque anomalie, indique le fichier, la colonne, le volume, le pourcentage, la gravité et un traitement prudent. Ne supprime pas une ligne sans justification métier. »
- **Réponse** : Le notebook établit les tableaux de volumétrie, de valeurs manquantes, d’intégrité référentielle, de validité et une synthèse des anomalies.
- **Corrigé ou rejeté** : Les 81 lignes de commande exactement répétées ont été conservées, car elles correspondent à de véritables articles achetés plusieurs fois dans 74 commandes. Les 86 doublons exacts d’en-têtes de commandes ont, eux, été supprimés dans le nettoyage. Les commandes sans client et les produits inconnus sont signalés plutôt que supprimés arbitrairement.
- **Analyse** : La détection technique d’une répétition ne suffit pas à conclure à un doublon métier. La décision dépend de la granularité de la table et de la réconciliation avec les montants.

### P22. Fiabiliser l’interprétation des dates de naissance

- **Outil** : ChatGPT
- **Prompt (reconstitué)** : « Analyse les dates de naissance avec les formats présents dans le fichier. Distingue les formats jour/mois/année et jour-mois-année à deux chiffres. Pour les années à deux chiffres, évite de transformer automatiquement une naissance en date future : explicite la règle de siècle et signale les valeurs impossibles ou bouchons sans inventer de date. »
- **Réponse** : Une première interprétation automatique a fait apparaître 102 naissances futures. La revue a établi que 91 cas venaient de l’interprétation d’années à deux chiffres (par exemple 21-07-60 lu comme 2060). Après parsing explicite, 11 dates restent futures, toutes au 12/05/2031. Les 39 valeurs bouchons (01/01/1900 et 03/03/1850) sont mises en manquant.
- **Corrigé ou rejeté** : La lecture par défaut / mixed utilisée dans une première version a été rejetée. Le code final traite explicitement les formats ; les 11 dates futures restantes au 12/05/2031 sont mises en manquant comme valeurs bouchons, et les fiches sont conservées.
- **Analyse** : C’est un exemple important d’erreur possible de l’IA : le code pouvait s’exécuter sans erreur tout en produisant une interprétation erronée. La validation métier et la revue croisée ont été indispensables.

### P23. Vérifier la cohérence des montants et mesurer l’impact sur le CA

- **Outil** : ChatGPT
- **Prompt (reconstitué)** : « Recalcule le montant théorique de chaque commande à partir des lignes : quantité × prix unitaire × (1 − remise), puis ajoute 4,90 € de livraison pour les commandes web ou marketplace dont le sous-total est inférieur à 90 €. Compare ce montant au montant TTC déclaré, repère les montants multipliés par 100, négatifs ou manquants, et distingue les commandes livrées, annulées et retournées. Justifie chaque correction et mesure son impact sur le chiffre d’affaires. »
- **Réponse** : Le contrôle a identifié 18 montants multipliés par 100, des montants négatifs et manquants, ainsi que des commandes dont le total ne pouvait pas être reconstitué faute de lignes complètes. Le pont final fourni par l’équipe part de 1 844 676,48 € et aboutit à 1 275 984,57 € de CA net des commandes valides livrées.
- **Corrigé ou rejeté** : La première logique qui soustrayait les commandes retournées a été corrigée : une commande retournée n’apparaît qu’une fois avec son statut final et contribue à 0 € au CA net. Le montant des retours est informatif et n’est pas soustrait une seconde fois. Le pont final tient aussi compte des exclusions et corrections des phases suivantes.
- **Analyse** : La définition métier du CA doit être fixée avant le calcul. Il faut éviter le double comptage des retours et expliquer chaque étape du pont jusqu’à l’écart nul au centime.

### P24. Produire des livrables d’audit vérifiables

- **Outil** : ChatGPT
- **Prompt (reconstitué)** : « À partir des résultats d’audit, prépare une synthèse exploitable par l’équipe : un tableau des anomalies avec volume, pourcentage, gravité et traitement proposé ; des tableaux de réconciliation et d’impact ; des exports CSV séparés ; et une conclusion qui distingue les corrections certaines des anomalies restant à arbitrer. Ne modifie jamais les fichiers sources. »
- **Réponse** : Le notebook produit neuf tableaux de phase 1, quatre tables auditées et une figure. La revue de code a demandé de compléter les colonnes de l’audit et de clarifier la différence entre comptages d’anomalies et contrôles automatiques.
- **Corrigé ou rejeté** : Le tableau de comptage d’anomalies a été nommé p1_comptage_anomalies.csv pour éviter de le confondre avec les assertions automatiques de phase 5. Les contrôles finaux sont documentés séparément : les 13 contrôles C01 à C13 sont au statut OK dans le rapport fourni.
- **Analyse** : Un livrable doit être vérifiable indépendamment : conserver les CSV, documenter les règles et distinguer un comptage descriptif d’un contrôle automatisé qui peut faire échouer le pipeline.

## 3. Erreurs de l'IA relevées

- Lecture des années à deux chiffres (ChatGPT, audit) : 91 dates fausses.
- Retours soustraits du CA net (audit) alors qu'ils valent déjà 0.
- Code incompatible avec pandas 3 (type `Float64` nullable).
- Fichier annoncé comme mis à jour alors que la copie sur le PC était ancienne.
- Nom de colonne trompeur (`fiches_dans_un_groupe`).
- Défauts d'affichage dans les figures et tableaux (virgule supprimée dans un titre, `NaN` au lieu de `<NA>`).

- Commandes valides mal comptées en phase 3 : une commande annulée ou retournée était déclarée valide sans vérifier sa date, son client ni son montant (8 763 au lieu de 8 668). Repérée en préparant la phase 4 ; le CA net n'était pas touché.
- Comparaison de dates avec les heures : « date ≤ 30/09/2026 » excluait les commandes passées dans la journée du 30/09. Corrigée en comparant des jours.
- Sorties de la phase 4 produites dans l'environnement de l'IA mais pas copiées sur le PC.
- Tableau de scores affiché sans titre ; même erreur de format qu'en phase 3 (remplacement de virgules qui supprimait une virgule dans un texte), répétée une fois.

- Régression logistique avec des variables redondantes (montant = fréquence × panier) : coefficients de signe trompeur dans la première version.
- Phase 7 : variable de la phase 6 qui écrasait une fonction de la phase 4 du même nom ; contrôle C11 trop strict pour une relance à une date antérieure.
Toutes ont été repérées par une relecture humaine, une question de l'équipe ou un contrôle chiffré, puis corrigées.

## 4. Revue de code croisée

- 28/11/2026 : revue du notebook d'audit (Hayat) par Pierre, `docs/revue_audit_qualite.md`.
- Phases 2 et 3 : relecture à faire par un autre membre (ticket NDP-8), avec la grille du brief.
