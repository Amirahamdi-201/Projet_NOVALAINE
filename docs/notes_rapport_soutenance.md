# Notes pour le rapport qualité et la soutenance

Constats, chiffres et arguments relevés en construisant le pipeline. À reprendre dans le rapport qualité, la synthèse « Ce que dit la base » et le support de soutenance. Les chiffres viennent du notebook principal et des notebooks de travail dans `Archives/`.

## Phase 1 : audit

- 18 commandes ont un montant multiplié par 100 (décimale perdue à l'export) : 312 227 € déclarés pour 3 122 € réels. Sans correction, le CA des commandes livrées serait gonflé d'environ 15 % (238 311 €).
- Les 102 « naissances futures » de la première version de l'audit venaient pour 91 d'entre elles d'une mauvaise lecture des années à deux chiffres (21-07-60 lu comme 2060). Il n'en reste que 11, toutes au 12/05/2031. Bon exemple d'erreur produite par du code généré par IA et repérée en relecture.
- 81 lignes de commande strictement identiques ont été gardées : pour 74 commandes, le montant ne se retrouve qu'avec ces lignes. Ce sont de vrais articles achetés deux fois, pas des doublons d'export.
- Le premier calcul du CA net soustrayait les retours. Une commande retournée n'apparaît qu'une fois, avec son statut final : elle vaut 0 et n'a jamais été comptée comme vendue.

## Phase 2 : nettoyage

- 46 règles, chacune avec sa justification et le nombre de valeurs touchées (`sorties/tableaux/p2_journal_regles.csv`).
- Seule suppression de lignes : les 86 doublons exacts de commandes. Le reste est corrigé, ou mis en manquant et signalé.
- Quantités nulles ou négatives : remplacer par 1 retrouve le montant de la commande dans 42 cas sur 51, contre 19 avec la valeur absolue. La règle a été choisie en testant les deux sur les données.
- E-mails : 79 réparés sans ambiguïté (44 « at » à la place de « @ », 35 domaines à une lettre près, comme yahoo.f ou gmail.con). 33 restent invalides, car leur domaine a disparu.
- 245 fiches n'ont pas d'e-mail valide. Elles restent des clients (525 commandes, comptées dans le CA et la RFM), mais ne peuvent pas recevoir de campagne e-mail.
- Opt-in absent compté comme un refus (163 fiches), par prudence RGPD.

## Décision sur P083 et P092

- Ces deux robes ont un prix catalogue à 0 € alors que leur coût de revient est de 34 € et 73 € : c'est une erreur d'export, pas une gratuité.
- Le vrai prix n'a pas été inventé. Les commandes qui les contiennent ont un montant non vérifiable : 630 commandes au total, dont 530 avec ces robes, 94 sans aucune ligne et 6 avec une quantité douteuse.
- Conformément à la définition de « commande valide » de la fiche de cadrage, ces commandes sortent des commandes valides. Les 66 120 € de montants déclarés qu'elles représentent sur les commandes livrées sont présentés comme une limite.

## Dates futures

- 47 commandes datées de 2027 et 7 inscriptions postérieures au 30/09/2026 ont été gardées et signalées, pas supprimées. Les 47 commandes appartiennent toutes à des clients connus, dont 38 ont aussi des commandes passées, et 44 ont un montant vérifié : ça ressemble à des erreurs de date, pas à des commandes fantômes.
- Les 7 inscriptions futures ont toutes été corrigées par le dédoublonnage : elles étaient toutes sur la fiche la plus récente d'un client en double, et la règle de survie garde la date d'inscription la plus ancienne. On n'a pas supprimé ces fiches, et le dédoublonnage les a résolues.

## Phase 3 : dédoublonnage

- Le nom seul ne prouve rien : 4 114 fiches sur 4 160 ont un homonyme (58 prénoms pour 30 noms, jusqu'à 13 personnes avec le même prénom et le même nom). D'où l'exigence d'un e-mail ou d'une date de naissance.
- Trois règles, reliées par un « ou » : R1 même e-mail valide et même nom (146 paires), R2 même nom et même date de naissance (80 paires), R3 même commande portée par deux fiches (4 paires). Chaque règle apporte des paires que les autres ne voient pas.
- Exclusion : deux fiches « Manon Robert » partagent la même adresse e-mail, mais sont nées en 1953 et 1979, dans deux villes différentes. Probablement deux personnes (par exemple une mère et sa fille) : paire isolée comme cas ambigu, pas fusionnée.
- R3 en action : les deux fiches d'Antoine Martinez n'ont aucune donnée d'identité commune (une sans date de naissance, aucune avec un e-mail). Seule leur commande commune les relie.
- Résultat : 4 160 fiches donnent 4 006 clients réels (154 fiches fusionnées). Aucun groupe de plus de 2 fiches.
- Contre-intuition : les doublons ne mélangent pas web et boutique, alors que le brief le laisse entendre. Toutes les paires sont web/web ou boutique/boutique : ce sont des réinscriptions sur le même système.
- La numérotation trahit les doublons : 153 des 160 fiches numérotées C004001 à C004160 sont dans une paire. On ne s'en sert pas comme règle (la numérotation changera au prochain export), mais c'est un bon contrôle de qualité du dédoublonnage.
- Limite : 30 fiches n'ont ni e-mail valide ni date de naissance, dont 6 fiches C004 probablement en double. Aucune règle fiable ne peut les rapprocher ; elles restent des clients distincts.
- Le dédoublonnage ne rend aucune adresse e-mail : les deux fiches d'un même client ont toujours le même état d'e-mail.
- Règle de survie : prénom bien écrit (64 clients), date de naissance connue d'un seul côté (57), inscription la plus ancienne (154), refus d'opt-in prioritaire en cas de conflit (aucun cas ici).
- Rattachement des commandes : 9 332 commandes rattachées à un client réel. Chez 53 clients, les commandes étaient réparties sur les deux fiches ; elles sont maintenant réunies, ce qui change leur fréquence et leur montant dans la RFM.
- Les 4 commandes portées par deux fiches sont devenues, après fusion, deux lignes identiques pour le même client : une seule ligne est gardée (9 497 commandes deviennent 9 493).
- Les commandes antérieures à l'inscription passent de 43 à 1 une fois la date d'inscription du client réel utilisée : presque toutes venaient de la seconde fiche, créée après des achats déjà faits. Encore un problème résolu par le dédoublonnage, sans rien supprimer.

## Commandes orphelines

- 161 commandes n'ont pas de client connu : 47 sans client_id, 114 avec un client_id absent de clients.csv (de C910739 à C999618, alors que les vrais vont de C000001 à C004160, et jamais réutilisés).
- Ce sont de vraies ventes : même part de commandes livrées, même montant moyen, même répartition par canal et par année que les autres. Probablement des clients absents de l'export clients.
- Aucun moyen de retrouver le client : une commande ne contient ni nom ni e-mail. Elles sont gardées, signalées (client_identifie = False) et inscrites dans le journal.
- Pas de client créé pour elles : 114 « clients » à une seule commande, sans contact ni consentement, auraient faussé la RFM (tous comptés comme nouveaux clients) sans pouvoir recevoir de campagne.
- Elles ne comptent pas parmi les commandes valides, qui exigent un client réel. Les 21 688 € de commandes livrées au montant vérifié qu'elles représentent (134 commandes) sont présentés à part dans le pont du CA, comme une limite.

## Réconciliation du chiffre d'affaires (pont du CA)

Du CA déclaré dans l'export brut au CA net des commandes valides livrées, en 10 étapes qui bouclent au centime (`sorties/tableaux/p3_pont_ca.csv`, figure `p3_pont_ca.png`) :

| Étape | Montant | Commandes |
|---|---|---|
| CA déclaré dans l'export brut (toutes commandes, tous statuts) | 1 844 676 € | 9 583 |
| Doublons exacts de commandes supprimés | −11 791 € | −86 |
| Correction des montants multipliés par 100 | −309 105 € | 18 |
| Correction des montants négatifs | +7 176 € | 26 |
| Montants manquants reconstitués à partir des lignes | +32 922 € | 176 |
| Commandes partagées par deux fiches, comptées une fois | −705 € | −4 |
| Commandes annulées ou retournées (valent 0) | −191 711 € | −1 166 |
| Commandes datées après le 30/09/2026 | −7 905 € | −43 |
| Commandes au montant non vérifiable (dont P083 et P092) | −65 884 € | −553 |
| Commandes sans client réel (orphelines) | −21 688 € | −134 |
| **CA net des commandes valides livrées** | **1 275 985 €** | **7 597** |

- La correction la plus lourde est celle des montants ×100 : −309 105 €, soit 17 % du CA déclaré, pour 18 commandes seulement.
- Une commande écartée pour plusieurs raisons n'est comptée qu'une fois, à la première raison dans l'ordre du pont (statut, date, montant, client). C'est pourquoi les commandes non vérifiables pèsent ici 65 884 € et non 66 120 € : 235 € concernent des commandes déjà écartées comme datées de 2027.
- 8 668 commandes valides sur 9 493 (valide = unique, client réel, date au plus tard le 30/09/2026, montant vérifié ou reconstitué). Une commande annulée ou retournée peut être valide : elle compte simplement pour 0 dans le CA.
- Correction faite en phase 4 : la première version comptait 8 763 commandes valides, car une commande annulée ou retournée était déclarée valide sans vérifier sa date, son client et son montant (95 commandes en trop). Le CA net ne change pas, puisque ces commandes valent 0 €.
- Écart avec le CA net provisoire de l'audit (1 373 626 €) : −97 641 €. Il s'explique par ce que l'audit ne pouvait pas encore trancher : commandes non vérifiables (dont P083 et P092), orphelines, commandes datées de 2027, et quantités ou prix corrigés en phase 2.

## Phase 4 : vue client 360

- Règle sur les statuts : une commande annulée ne compte ni dans la récence ni dans la fréquence (jamais honorée : l'intérêt est retombé avant la livraison). Une commande retournée compte dans la récence et la fréquence, à 0 € dans le montant, car le client a reçu le produit et le retour vient souvent de la taille ; sauf si le client renvoie plus de la moitié de ses commandes.
- Seuil de taux de retour à 50 %, choisi sur les données (tableau p4_analyse_seuil_retour.csv). 585 clients ont au moins un retour ; ils ont surtout peu de commandes, donc leur taux avance par paliers (1 sur 2, 1 sur 3). Sous 50 %, le seuil pénaliserait des clients fidèles (412 clients touchés à 25 %, 303 à 33 %) ; à 50 %, il touche 145 clients, dont 131 qui ont tout retourné (127 avec une seule commande).
- Le taux de retour est calculé à la date de coupure, sur les seules commandes reçues (livrées ou retournées) avant cette date : pas de fuite temporelle en phase 5.
- Résultat au 30/09/2026 : 8 083 commandes comptent comme un achat (7 597 livrées, 486 retournées ; 420 annulées et 165 retours au-dessus du seuil écartés). 3 638 clients réels ont au moins un achat ; 368 n'en ont aucun : 166 sans commande valide, 71 avec seulement des annulations, 131 qui ont tout renvoyé.
- La règle change la date du dernier achat de 105 clients par rapport à « toutes les commandes valides », ce qui joue directement sur la cible de réactivation.
- Identité fiabilisée (4.2) : la date de naissance devient une tranche d'âge à la date de coupure ; nom, prénom, e-mail, ville et code postal ne passent pas dans clients_360. Répartition équilibrée de 25 à 64 ans (16 % par tranche), 19 % de 65 ans et plus, 6 % de 18-24 ans, 9 % d'âge inconnu (369 clients sans date de naissance).
- 2 175 clients sur 4 006 (54 %) sont contactables par e-mail (e-mail valide et opt-in). C'est le plafond de toute campagne e-mail, et un chiffre utile pour la question de Camille sur l'arrêt de la newsletter envoyée à toute la base.
- Au 31/03/2026, 386 clients ne sont pas encore inscrits : ils sortent du jeu prédictif, puisqu'ils n'existaient pas à cette date.
- RFM brut (4.3) : les 368 clients sans achat restent dans la table avec une fréquence et un montant à 0 et une récence vide (pas de valeur inventée). Le panier moyen divise le montant par les seules commandes livrées, pour qu'un retour ne le fasse pas baisser.
- Contrôle de cohérence : la somme des montants des clients retombe au centime sur le CA net du pont (1 275 984,57 €).
- Chez les 3 638 acheteurs : récence médiane 344 jours, 2,2 achats en moyenne, montant moyen 351 €, panier moyen 169 €. 44 % n'ont qu'un achat (1 612 clients) : un score de fréquence par quantiles est impossible tel quel, il faut traiter ces égalités.
- Scores (4.4) : R et M par quintiles des acheteurs ; F par seuils fixes (1, 2, 3, 4-5, 6 et plus), car 44 % des acheteurs n'ont qu'un achat et les quintiles de F se confondraient. Les seuils fixes se lisent directement : « F = 3 », c'est 3 achats.
- Segments, règle lisible sur R et F, appliquée dans l'ordre : Champions (R ≥ 4 et F ≥ 4) 353 clients, 22 % du CA ; Fidèles (R ≥ 3 et F ≥ 3) 447, 19 % ; Nouveaux (R ≥ 4 et F = 1) 504, 7 % ; À risque (R ≤ 2 et F ≥ 3) 292, 15 % ; En sommeil (R ≤ 2 et F ≤ 2) 1 160, 20 % ; Occasionnels 882, 18 % ; Sans achat 368.
- Message clé : Champions et À risque, c'est 16 % des clients pour 37 % du CA net. Les À risque sont de bons clients (4,2 achats en moyenne) absents depuis plus de deux ans en médiane : la réactivation la plus rentable.
- Le panier moyen varie peu d'un segment à l'autre (166 à 176 €) : ce qui distingue les bons clients, c'est la fréquence, pas le montant d'un achat. Argument pour une stratégie CRM centrée sur le réachat.
- Comportement (4.5), chez les 3 638 acheteurs : 69 % des achats en moyenne passent par le site (la marketplace n'est pas comptée comme site), 27 % avec un code promo ; 29 % des acheteurs ont utilisé le code de bienvenue (1 041 clients). Délai médian entre deux achats : 116 jours, pour les 2 026 clients qui ont au moins deux achats. 2,6 catégories différentes achetées en moyenne.
- Catégorie et matière préférées comptées en quantité d'articles, pas en montant (sinon les produits chers l'emportent). Accessoires en tête (768 clients), laine mérinos en tête des matières (908). 5 acheteurs n'ont aucun article du catalogue : pas de préférence calculable.
- Rentabilité (4.6) : la marge brute estimée passe le prix payé en HT (÷ 1,2) avant de retirer le coût de revient, sinon elle serait gonflée de la TVA. Seules les lignes livrées comptent (un retour est remboursé), sans les frais de port. Marge totale 586 060 € pour 1 050 952 € de ventes HT, soit 55,8 % de taux de marge. Aucun client à marge négative. 80 lignes hors catalogue (78 clients) n'ont pas de coût et sont ignorées.
- La marge suit le CA par segment : Champions 22 % de la marge (366 € par client), À risque 15 % (298 € par client, presque autant que les Fidèles à 247 €). Réactiver un client À risque rapporte autant que fidéliser un Fidèle.
- Taux de retour = retournées / (livrées + retournées), tous retours compris : 7,7 % en moyenne sur les 3 769 clients qui ont reçu au moins une commande ; 585 ont au moins un retour, 131 ont tout renvoyé. Les Nouveaux retournent très peu (0,5 %).
- Listes cibles (4.7), contactables seulement (e-mail valide et opt-in), exclusives avec priorité VIP > réactivation > nouveau client : VIP 180 clients (171 120 € de CA net), réactivation 337 (94 203 €), nouveau client 112 (18 920 €). 629 clients dans une liste sur 2 175 contactables.
- VIP : F ≥ 4, M = 5 et dernier achat il y a 365 jours au plus (318 éligibles, 23 % du CA). Sans la condition de récence, on aurait 468 éligibles, dont 150 absents depuis plus d'un an : plus vraiment des VIP.
- 91 VIP auraient aussi été dans la cible réactivation : listes exclusives pour qu'un client ne reçoive qu'une campagne et que le budget se répartisse sans double compte.
- Assemblage (4.8) : construire_features enchaîne les étapes et produit clients_360.csv, 4 006 clients réels × 29 colonnes, sans aucune donnée identifiante (ni nom, ni prénom, ni e-mail, ni date de naissance, ni ville, ni code postal). Contrôles : un client réel par ligne, exactement les clients de la table de correspondance, montant total = CA net du pont au centime.
- Test de non-fuite : au 31/03/2026, retirer les 2 394 commandes postérieures à la coupure ne change aucune valeur de la table. C'est la preuve que la fonction peut servir telle quelle pour le jeu prédictif (phase 5). Bonne démonstration pour la soutenance.
- Journal de la phase 4 : 26 règles (p4_journal_regles.csv). Figure p4_segments.png : part des clients et du CA par segment.

## Phase 5 : jeu prédictif du rachat à 6 mois

- Clients du jeu : les 2 959 clients qui avaient au moins un achat au 31/03/2026 (sur 3 620 clients connus à cette date). Les 661 sans achat sont exclus : pour eux, la question serait celle d'un premier achat, pas d'un rachat.
- Écart avec le brief à assumer devant le jury : le brief parle d'« une ligne par client réel connu au 31/03/2026 ». Choix maintenu : prédire un rachat n'a de sens que pour un client qui a déjà acheté, et les 661 non-acheteurs n'ont ni récence, ni fréquence, ni panier. Les mélanger reviendrait à prédire deux phénomènes différents (premier achat et rachat) avec un seul modèle. Justification écrite dans le notebook (5.1) et dans le journal IA (D26).
- Variables : les mêmes que clients_360, calculées au 31/03/2026 par construire_features avec les seules commandes antérieures (test de non-fuite).
- Cible rachat_6m : au moins une commande valide livrée ou retournée entre le 01/04 et le 30/09/2026. Une commande annulée n'est pas un rachat, comme en phase 4. Effet du choix : 504 clients à 1 (17,0 %) ; en comptant les annulées, 523 (17,7 %) ; avec les seules livrées, 472 (16,0 %).
- Taux de rachat selon le segment au 31/03/2026 : Champions 33,7 %, Fidèles 25,6 %, Nouveaux 22,2 %, Occasionnels 21,0 %, En sommeil 7,3 %, À risque 7,0 %. Les À risque rachètent aussi peu que les En sommeil, malgré leur passé de bons clients : sans action, ils ne reviennent pas. Argument chiffré pour la campagne de reconquête.
- Contrôles : 13 sur 13 passent avec le jeu prédictif (C12 : aucune donnée identifiante dans clients_360 ni dans dataset_rachat ; C13 : toutes les dates de dernière commande au plus tard le 31/03/2026, cible binaire).
- Bonus 5.2, régression logistique sur rachat_6m (70 % apprentissage, 30 % test, stratifié, graine fixée) : AUC 0,69 sur le test, contre 0,65 pour la référence « taux de rachat du segment RFM ». En ciblant les 20 % de clients au score le plus haut, on touche 36 % des racheteurs (32 % avec le segment, 20 % au hasard). Gain réel mais modeste : à présenter honnêtement.
- Variables les plus fortes : la récence (plus le dernier achat est ancien, moins le client rachète) ; le canal d'acquisition (clients venus par Google Ads ou la newsletter : environ 1,6 fois plus de chances de racheter que ceux venus par la boutique) ; la fréquence, plus faiblement. L'âge joue peu, comme dans le K-means.
- Choix de méthode à savoir défendre : montant total, marge et nombre de commandes livrées retirés, car le montant est presque exactement fréquence × panier moyen. Dans une première version avec les trois, les coefficients se compensaient (montant fortement positif, panier et fréquence négatifs), ce qui les rendait illisibles. Pays retiré (96 % de France, autres pays trop petits).
- Limite : apprentissage et test sur la même date de coupure ; le modèle décrit des associations, pas des causes.
- Dictionnaire des données (livrable) : généré par le notebook (section 5.3) pour les trois tables livrées, 34 variables. Définitions et formules écrites à la main ; type et valeurs possibles calculés sur les tables, donc toujours à jour. Le notebook s'arrête si une colonne n'a pas de définition. Exporté en sorties/dictionnaire_donnees.md et .xlsx.

## Phase 6 : restitution

- Codes promo : 24,5 % des commandes et 21,8 % du CA net. Panier moyen de 150 € avec un code contre 174 € sans (−14 %). BIENVENUE10 pèse le plus (1 074 commandes, 12 % du CA).
- Taux de retour par catégorie très proche partout (7,2 % pour les accessoires à 8,3 % pour les pantalons) : les retours ne viennent pas d'une catégorie en particulier. Ils sont un peu plus fréquents avec un code (8,9 % avec SOLDES20, 13 % avec ETE30 sur 46 commandes seulement) que sans (7,8 %).
- Trois recommandations, chacune avec ses chiffres :
  1. Reconquérir les « À risque » par une campagne dédiée : 292 anciens bons clients, 155 contactables, 190 028 € de CA historique ; sans action, 7 % rachètent en six mois contre 34 % des Champions.
  2. Fidéliser les VIP sans remise (avant-premières, nouvelle collection dans leur matière préférée) : 180 VIP contactables, 171 120 € de CA ; une remise fait baisser le panier de 14 %.
  3. Déclencher un deuxième achat sous 90 jours au lieu d'une newsletter unique : 112 nouveaux clients contactables ; 44 % des acheteurs n'ont jamais racheté ; seuls 54 % des clients peuvent recevoir un e-mail.
- Livrables : synthèse d'une page « Ce que dit la base » (PDF), listes cibles (629 clients contactables, une seule liste par client).

## Phase 7 : industrialisation

- Une fonction `executer_pipeline(dossier_brut, dossier_sortie, date_coupure)` enchaîne la production : chargement, nettoyage, dédoublonnage, pont du CA, vue client 360, jeu prédictif, listes cibles, contrôles, exports. Elle s'arrête si un contrôle échoue.
- Choix : la fonction ne relance pas les analyses ponctuelles (audit de la phase 1, K-means, régression logistique, figures). Elles servent à décider une fois ; ce qu'on relance chaque trimestre, ce sont les tables.
- `date_coupure` = date de l'export (30/09/2026 dans le projet), date à laquelle clients_360 et son RFM sont calculés. Le jeu prédictif en découle : variables au 31/03/2026, cible du 01/04 au 30/09. Argument à savoir défendre : prédire sur une période déjà connue ne sert qu'à apprendre et évaluer le modèle ; la table utile pour agir est celle de la date de l'export.
- Pour réutiliser les fonctions des phases 2 à 6 sans les réécrire, la fonction remplace le temps de son exécution les variables du notebook qu'elles lisent (date de référence, journaux), puis remet les valeurs d'origine.
- Vérification 1 (dans le notebook, section 7.1) : au 30/09/2026, la fonction redonne exactement les six tables calculées pas à pas, et neuf fichiers identiques octet par octet.
- Vérification 2 (hors du notebook) : deux « Restart & Run All » complets donnent les 58 fichiers de sorties/ identiques ; 57 sur 58 entre pandas 3.1 et 2.2. Il a fallu figer la date de création écrite dans le PDF et dans le fichier Excel.
- Démonstration utile en soutenance (7.2) : la même fonction lancée au 30/06/2026 donne 3 811 clients connus, 3 255 acheteurs, 1 099 782 € de CA net, et un jeu prédictif de 2 634 clients dont 455 rachètent.
- Effet de bord trouvé grâce à cette relance : le contrôle C11 exigeait que clients_360 contienne tous les clients réels. À une date antérieure, ceux inscrits après la date en sont absents à raison ; C11 vérifie maintenant que les seuls absents sont des clients inscrits après la date.

- Question probable du jury : « en relançant, vous nettoyez tout à nouveau ? » Non. Chaque règle repère d'abord l'anomalie dans les données brutes et ne corrige que les lignes concernées ; les lignes propres passent sans changement. Le journal des règles, réécrit à chaque relance, donne le nombre de lignes touchées par règle : sur cet export, plusieurs sont à 0 (espaces dans les noms, prix nuls avec prix catalogue, naissances avant 1910, codes postaux de mauvaise longueur, écarts de montant non expliqués). Les règles d'harmonisation (civilité, pays, statut, canal) passent sur toutes les lignes mais laissent une valeur déjà correcte telle quelle. Seule la suppression des doublons exacts retire des lignes (86), et C03 vérifie qu'aucune autre ligne n'est perdue.
- Limite à assumer : les règles viennent des anomalies de cet export (8 domaines d'e-mail, 4 pays, 7 canaux, deux formats de date). Une anomalie d'un type nouveau n'est pas corrigée. Protection : les contrôles vérifient le résultat, pas les règles ; un canal ou un pays inconnu fait échouer C08 et la fonction s'arrête. L'audit de la phase 1 ne fait pas partie de la relance : à chaque nouvel export, comparer les volumes du journal des règles avec le trimestre précédent, et relancer l'audit si un volume change fortement.

## Bonus 4 bis : K-means comparé aux segments par règles

- K-means sur R, F et M des 3 638 acheteurs (log1p puis standardisation, sinon quelques très gros clients décident seuls des groupes). Coude à 4 groupes ; silhouette faible partout (0,30 à 0,38) : les clients ne forment pas de groupes naturellement séparés, la RFM est plutôt un continuum. Argument pour une règle par seuils.
- Stabilité : avec 10 départs par essai, 20 graines différentes redonnent presque la même partition (ARI ≥ 0,97). Sans cette précaution, une seule initialisation peut donner des groupes très différents (ARI 0,29 à 3 groupes).
- Concordance avec les segments par règles faible (ARI ≈ 0,2) : le K-means découpe d'abord selon la valeur (montant et fréquence), la règle d'abord selon la récence, qui décide de l'action CRM. Exemple : à 4 groupes, les « Meilleurs clients » réunissent 314 Champions, 281 Fidèles et 174 À risque.
- Ce que le K-means ajoute : la distinction petits / moyens paniers chez les clients peu actifs (« Petits paniers uniques », 581 clients, 3 % du CA, la population la moins prioritaire).
- Ce qu'il confirme : à 6 groupes, un groupe de « Gros clients qui s'éloignent » (464 clients, 30 % du CA, dernier achat il y a 314 jours) recouvre les À risque et une partie des Fidèles. La recommandation de reconquête est confirmée par deux méthodes indépendantes.
- Conclusion : la règle reste la segmentation de clients_360 (lisible, stable, orientée action) ; le K-means sert de contrôle et d'éclairage.
- K-means enrichi (R, F, M + part web, part promo, taux de retour, nombre de catégories, ancienneté, âge estimé au milieu de la tranche ; 331 âges inconnus remplacés par la médiane) : silhouette encore plus basse (environ 0,2). Le découpage à 4 groupes est instable (ARI jusqu'à 0,44 selon la graine), il n'est pas interprété ; celui à 6 groupes est stable (ARI moyen 0,97).
- Six groupes : Chasseurs de promos (532 clients, 98 % de leurs achats avec un code), Clients boutique et marketplace (386, presque jamais sur le site), Anciens acheteurs du site (921), Retourneurs (297, 43 % de retours), Nouveaux actifs (613), Meilleurs clients multi-catégories (889, 51 % du CA).
- Poids des axes (part des écarts expliquée par les groupes, R²) : taux de retour 0,84, part promo 0,71, fréquence 0,65, nombre de catégories 0,60, montant et part web 0,47, récence 0,37, ancienneté 0,27, âge 0,004. L'âge ne distingue aucun comportement d'achat : tous les groupes ont 47 à 50 ans en moyenne.
- Limite de méthode : les variables très concentrées (beaucoup de 0, quelques valeurs fortes, comme le taux de retour ou la part promo) attirent naturellement un groupe à elles dans un K-means.

## Recommandations CRM (pistes)

- Les clients « À risque » (292, dont 155 contactables, 190 028 € de CA net, 298 € de marge par client) ne sont dans aucune cible : la réactivation de la fiche de cadrage s'arrête à 365 jours, alors que leur dernier achat date de 746 jours en médiane. Recommandation : une campagne de reconquête dédiée, avec une offre plus forte que la réactivation classique. Décision du groupe : garder la définition de la fiche de cadrage et présenter ce point en recommandation.
- Chasseurs de promos (K-means enrichi, 532 acheteurs qui n'achètent presque qu'avec un code) : ne pas les inclure dans des campagnes de remise supplémentaires, pour ne pas les habituer davantage aux promotions ; tester plutôt des offres sans réduction (nouveauté, contenu).
- Retourneurs (297 acheteurs, 43 % de retours) : coût des retours à surveiller ; piste d'un meilleur guide des tailles sur les fiches produits.

## Contrôles automatiques

- 13 contrôles codés comme des fonctions ; le notebook s'arrête si l'un échoue.
- Après la phase 3 : 10 contrôles sur 13 passent, dont C10 (le pont du CA boucle au centime). Les 3 derniers attendent les tables des phases 4 et 5.
- Après la phase 4 : 11 contrôles sur 13 passent. C11 (un client réel = une ligne) vérifie désormais que clients_360 contient exactement les 4 006 clients de la table de correspondance. C12 interdit aussi la date de naissance, la ville et le code postal dans les tables finales ; il attend, comme C13, le jeu de la phase 5.
- Chaque contrôle a été testé en injectant volontairement une erreur (doublon, quantité à 0, montant faux, pays inconnu, date future non signalée, opt-in sans consentement) : le bon contrôle passe en échec. Ce test peut servir pour la démonstration « un contrôle qui échoue puis réussit ».
