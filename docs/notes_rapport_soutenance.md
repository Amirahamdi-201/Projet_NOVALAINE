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
- 8 763 commandes valides sur 9 493 (valide = unique, client réel, date au plus tard le 30/09/2026, montant vérifié ou reconstitué). Une commande annulée ou retournée peut être valide : elle compte simplement pour 0 dans le CA.
- Écart avec le CA net provisoire de l'audit (1 373 626 €) : −97 641 €. Il s'explique par ce que l'audit ne pouvait pas encore trancher : commandes non vérifiables (dont P083 et P092), orphelines, commandes datées de 2027, et quantités ou prix corrigés en phase 2.

## Contrôles automatiques

- 13 contrôles codés comme des fonctions ; le notebook s'arrête si l'un échoue.
- Après la phase 3 : 10 contrôles sur 13 passent, dont C10 (le pont du CA boucle au centime). Les 3 derniers attendent les tables des phases 4 et 5.
- Chaque contrôle a été testé en injectant volontairement une erreur (doublon, quantité à 0, montant faux, pays inconnu, date future non signalée, opt-in sans consentement) : le bon contrôle passe en échec. Ce test peut servir pour la démonstration « un contrôle qui échoue puis réussit ».
