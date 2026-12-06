# Journal des décisions et des prompts IA

Projet NOVALAINE, groupe 3. Ce journal suit le format demandé par le brief : pour chaque décision, les alternatives et la justification ; pour chaque prompt, l'outil, le texte, la réponse obtenue, ce qui a été corrigé ou rejeté et pourquoi.

Cette première version couvre le travail fait du 28/11 au 06/12/2026 : revue de l'audit (phase 1), nettoyage (phase 2), contrôles automatiques et dédoublonnage avec réconciliation du CA (phase 3). Les parties des autres membres et les phases 4 à 7 restent à ajouter.

Outils utilisés :
- **Claude (Anthropic), dans l'application Claude** : revue de code, écriture et exécution du code pandas des phases 2 et 3, rédaction des tickets Jira et des notes. Le code a été exécuté et vérifié à chaque étape avant d'être intégré au notebook principal.
- **ChatGPT** : notebook d'audit de la phase 1 (Hayat). Les chemins `/mnt/data` et `/home/oai` dans ses sorties le montrent. Les prompts exacts de cette partie sont à ajouter par Hayat.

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

## 3. Erreurs de l'IA relevées

- Lecture des années à deux chiffres (ChatGPT, audit) : 91 dates fausses.
- Retours soustraits du CA net (audit) alors qu'ils valent déjà 0.
- Code incompatible avec pandas 3 (type `Float64` nullable).
- Fichier annoncé comme mis à jour alors que la copie sur le PC était ancienne.
- Nom de colonne trompeur (`fiches_dans_un_groupe`).
- Défauts d'affichage dans les figures et tableaux (virgule supprimée dans un titre, `NaN` au lieu de `<NA>`).

Toutes ont été repérées par une relecture humaine ou par un contrôle chiffré, puis corrigées.

## 4. Revue de code croisée

- 28/11/2026 : revue du notebook d'audit (Hayat) par Pierre, `docs/revue_audit_qualite.md`.
- Phases 2 et 3 : relecture à faire par un autre membre (ticket NDP-8), avec la grille du brief.
