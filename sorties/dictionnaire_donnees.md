# Dictionnaire des données

Projet NOVALAINE. Généré par le notebook principal (section 5.3) à partir des tables livrées.

## clients_360.csv

| Variable | Type | Définition | Formule ou règle | Source | Valeurs possibles |
| --- | --- | --- | --- | --- | --- |
| `client_unique_id` | texte | Identifiant du client réel (une personne), après dédoublonnage des fiches | « U » + plus petit client_id du groupe de fiches rapprochées (phase 3) | clients.csv, phase 3 | 4 006 valeurs distinctes |
| `tranche_age` | texte | Tranche d'âge du client à la date de coupure | âge en années révolues, découpé en 18-24 à 65 et + ; « inconnue » si la date de naissance manque | clients.csv (date_naissance), phases 2 et 3 | 18-24 / 25-34 / 35-44 / 45-54 / 55-64 / 65 et + / inconnue |
| `anciennete_jours` | entier | Ancienneté du client dans la base | date de coupure − date d'entrée (la plus ancienne entre l'inscription et le premier achat) | clients.csv, commandes.csv | de 15 à 1 733 |
| `pays` | texte | Pays du client, normalisé | référentiel PAYS_REFERENCE (phase 2), valeur de la fiche gardée par la règle de survie | clients.csv | France / Luxembourg / Belgique / Suisse |
| `canal_acquisition` | texte | Canal par lequel le client est arrivé | référentiel CANAUX_ACQUISITION (phase 2) | clients.csv | Instagram / Google Ads / Boutique / Newsletter / Parrainage / Direct / Marketplace |
| `email_valide` | booléen | L'adresse e-mail a un format valide | contrôle de format après réparation (phase 2) | clients.csv | True (94 %) / False |
| `opt_in_email` | booléen | Le client a donné son accord pour recevoir des e-mails | opt-in explicite ; absent = refus (phase 2) ; refus prioritaire si deux fiches se contredisent | clients.csv | True (58 %) / False |
| `contactable_email` | booléen | Le client peut recevoir une campagne e-mail | email_valide et opt_in_email | calcul phase 4 | True (54 %) / False |
| `recence_jours` | entier | Jours écoulés depuis le dernier achat | date de coupure − date du dernier achat ; vide si aucun achat | commandes.csv | de 1 à 1 717 ; vide pour 368 lignes |
| `frequence` | entier | Nombre d'achats | commandes valides livrées, et retournées si le taux de retour du client ≤ 50 % ; annulées exclues | commandes.csv | de 0 à 18 |
| `montant_total_ttc` | décimal | Chiffre d'affaires net du client | somme des montants TTC des commandes livrées (une commande retournée vaut 0 €) | commandes.csv | de 0 à 2 347,26 |
| `nb_commandes_livrees` | entier | Nombre de commandes livrées | commandes valides au statut livrée | commandes.csv | de 0 à 16 |
| `panier_moyen` | décimal | Montant moyen d'un achat conservé | montant_total_ttc / nb_commandes_livrees ; vide si aucune commande livrée | commandes.csv | de 16,72 à 859,40 ; vide pour 368 lignes |
| `score_r` | entier | Score de récence (5 = achat le plus récent) | quintile de recence_jours parmi les acheteurs à la date de coupure | calcul phase 4 | 1 / 2 / 3 / 4 / 5 ; vide pour 368 lignes |
| `score_f` | entier | Score de fréquence | 1 achat = 1, 2 = 2, 3 = 3, 4 ou 5 = 4, 6 et plus = 5 | calcul phase 4 | 1 / 2 / 3 / 4 / 5 ; vide pour 368 lignes |
| `score_m` | entier | Score de montant (5 = les plus dépensiers) | quintile de montant_total_ttc parmi les acheteurs | calcul phase 4 | 1 / 2 / 3 / 4 / 5 ; vide pour 368 lignes |
| `segment_rfm` | texte | Segment marketing du client | règle ordonnée sur score_r et score_f (tableau 4.4) ; « Sans achat » sans achat | calcul phase 4 | Champions / Fidèles / Nouveaux / À risque / En sommeil / Occasionnels / Sans achat |
| `part_commandes_web` | décimal | Part des achats passés sur le site de la marque | achats au canal « web » / achats (la marketplace n'est pas comptée) | commandes.csv | de 0 à 1 ; vide pour 368 lignes |
| `part_commandes_promo` | décimal | Part des achats avec un code promo | achats avec code promo / achats | commandes.csv | de 0 à 1 ; vide pour 368 lignes |
| `delai_moyen_entre_achats` | décimal | Écart moyen entre deux achats successifs | moyenne des jours entre achats consécutifs ; vide si un seul achat | commandes.csv | de 0 à 1 428 ; vide pour 1 980 lignes |
| `nb_categories_distinctes` | entier | Nombre de catégories de produits achetées | catégories distinctes des lignes des achats (produits hors catalogue ignorés) | lignes_commande.csv, produits.csv | de 0 à 6 |
| `categorie_preferee` | texte | Catégorie la plus achetée | plus grande quantité d'articles, puis plus gros montant, puis ordre alphabétique | lignes_commande.csv, produits.csv | Accessoires / Écharpes et bonnets / Gilets / Pantalons / Robes / Pulls ; vide pour 373 lignes |
| `matiere_preferee` | texte | Matière la plus achetée | même règle que categorie_preferee | lignes_commande.csv, produits.csv | laine mérinos / alpaga / lin / coton bio / cachemire recyclé ; vide pour 373 lignes |
| `a_utilise_code_bienvenue` | booléen | Le client a utilisé le code de bienvenue | au moins un achat avec le code BIENVENUE10 | commandes.csv | True (26 %) / False |
| `marge_brute_estimee` | décimal | Marge brute estimée sur les achats conservés | somme sur les lignes livrées de montant_ligne / 1,2 − quantité × cout_revient (hors port ; lignes sans coût ignorées) | lignes_commande.csv, produits.csv | de 0 à 1 045,27 |
| `taux_retour` | décimal | Part des commandes reçues que le client a renvoyées | retournées / (livrées + retournées), tous retours compris ; vide si rien reçu | commandes.csv | de 0 à 1 ; vide pour 237 lignes |
| `cible_vip` | booléen | Client de la liste de campagne VIP | score_f ≥ 4, score_m = 5, recence_jours ≤ 365, contactable_email | calcul phase 4 | True (4 %) / False |
| `cible_reactivation` | booléen | Client de la liste de campagne de réactivation | recence_jours entre 181 et 365, contactable_email, hors VIP | calcul phase 4 (fiche de cadrage) | True (8 %) / False |
| `cible_nouveau_client` | booléen | Client de la liste de campagne nouveau client | frequence = 1 et recence_jours ≤ 90, contactable_email, hors VIP et réactivation | calcul phase 4 (fiche de cadrage) | True (3 %) / False |

## dataset_rachat_6m.csv

| Variable | Type | Définition | Formule ou règle | Source | Valeurs possibles |
| --- | --- | --- | --- | --- | --- |
| `client_unique_id` | texte | Identifiant du client réel (une personne), après dédoublonnage des fiches | « U » + plus petit client_id du groupe de fiches rapprochées (phase 3) | clients.csv, phase 3 | 2 959 valeurs distinctes |
| `tranche_age` | texte | Tranche d'âge du client à la date de coupure | âge en années révolues, découpé en 18-24 à 65 et + ; « inconnue » si la date de naissance manque | clients.csv (date_naissance), phases 2 et 3 | 18-24 / 25-34 / 35-44 / 45-54 / 55-64 / 65 et + / inconnue |
| `anciennete_jours` | entier | Ancienneté du client dans la base | date de coupure − date d'entrée (la plus ancienne entre l'inscription et le premier achat) | clients.csv, commandes.csv | de 3 à 1 550 |
| `pays` | texte | Pays du client, normalisé | référentiel PAYS_REFERENCE (phase 2), valeur de la fiche gardée par la règle de survie | clients.csv | France / Luxembourg / Belgique / Suisse |
| `canal_acquisition` | texte | Canal par lequel le client est arrivé | référentiel CANAUX_ACQUISITION (phase 2) | clients.csv | Instagram / Google Ads / Boutique / Parrainage / Newsletter / Direct / Marketplace |
| `email_valide` | booléen | L'adresse e-mail a un format valide | contrôle de format après réparation (phase 2) | clients.csv | True (94 %) / False |
| `opt_in_email` | booléen | Le client a donné son accord pour recevoir des e-mails | opt-in explicite ; absent = refus (phase 2) ; refus prioritaire si deux fiches se contredisent | clients.csv | True (58 %) / False |
| `contactable_email` | booléen | Le client peut recevoir une campagne e-mail | email_valide et opt_in_email | calcul phase 4 | True (55 %) / False |
| `date_derniere_commande` | date | Date du dernier achat à la date de coupure | date maximale des commandes qui comptent comme achat (4.1) | commandes.csv | du 17/01/2022 au 31/03/2026 |
| `recence_jours` | entier | Jours écoulés depuis le dernier achat | date de coupure − date du dernier achat ; vide si aucun achat | commandes.csv | de 0 à 1 534 |
| `frequence` | entier | Nombre d'achats | commandes valides livrées, et retournées si le taux de retour du client ≤ 50 % ; annulées exclues | commandes.csv | de 1 à 18 |
| `montant_total_ttc` | décimal | Chiffre d'affaires net du client | somme des montants TTC des commandes livrées (une commande retournée vaut 0 €) | commandes.csv | de 17,91 à 2 347,26 |
| `nb_commandes_livrees` | entier | Nombre de commandes livrées | commandes valides au statut livrée | commandes.csv | de 1 à 16 |
| `panier_moyen` | décimal | Montant moyen d'un achat conservé | montant_total_ttc / nb_commandes_livrees ; vide si aucune commande livrée | commandes.csv | de 17,91 à 859,40 |
| `score_r` | entier | Score de récence (5 = achat le plus récent) | quintile de recence_jours parmi les acheteurs à la date de coupure | calcul phase 4 | 1 / 2 / 3 / 4 / 5 |
| `score_f` | entier | Score de fréquence | 1 achat = 1, 2 = 2, 3 = 3, 4 ou 5 = 4, 6 et plus = 5 | calcul phase 4 | 1 / 2 / 3 / 4 / 5 |
| `score_m` | entier | Score de montant (5 = les plus dépensiers) | quintile de montant_total_ttc parmi les acheteurs | calcul phase 4 | 1 / 2 / 3 / 4 / 5 |
| `segment_rfm` | texte | Segment marketing du client | règle ordonnée sur score_r et score_f (tableau 4.4) ; « Sans achat » sans achat | calcul phase 4 | Champions / Fidèles / Nouveaux / À risque / En sommeil / Occasionnels |
| `part_commandes_web` | décimal | Part des achats passés sur le site de la marque | achats au canal « web » / achats (la marketplace n'est pas comptée) | commandes.csv | de 0 à 1 |
| `part_commandes_promo` | décimal | Part des achats avec un code promo | achats avec code promo / achats | commandes.csv | de 0 à 1 |
| `delai_moyen_entre_achats` | décimal | Écart moyen entre deux achats successifs | moyenne des jours entre achats consécutifs ; vide si un seul achat | commandes.csv | de 0,80 à 1 428 ; vide pour 1 405 lignes |
| `nb_categories_distinctes` | entier | Nombre de catégories de produits achetées | catégories distinctes des lignes des achats (produits hors catalogue ignorés) | lignes_commande.csv, produits.csv | de 0 à 6 |
| `categorie_preferee` | texte | Catégorie la plus achetée | plus grande quantité d'articles, puis plus gros montant, puis ordre alphabétique | lignes_commande.csv, produits.csv | Accessoires / Écharpes et bonnets / Gilets / Robes / Pulls / Pantalons ; vide pour 4 lignes |
| `matiere_preferee` | texte | Matière la plus achetée | même règle que categorie_preferee | lignes_commande.csv, produits.csv | laine mérinos / lin / alpaga / coton bio / cachemire recyclé ; vide pour 4 lignes |
| `a_utilise_code_bienvenue` | booléen | Le client a utilisé le code de bienvenue | au moins un achat avec le code BIENVENUE10 | commandes.csv | True (29 %) / False |
| `marge_brute_estimee` | décimal | Marge brute estimée sur les achats conservés | somme sur les lignes livrées de montant_ligne / 1,2 − quantité × cout_revient (hors port ; lignes sans coût ignorées) | lignes_commande.csv, produits.csv | de 0 à 1 045,27 |
| `taux_retour` | décimal | Part des commandes reçues que le client a renvoyées | retournées / (livrées + retournées), tous retours compris ; vide si rien reçu | commandes.csv | de 0 à 0,75 |
| `rachat_6m` | entier | Cible : le client a racheté dans les six mois suivant la coupure | 1 si au moins une commande valide livrée ou retournée du 01/04/2026 au 30/09/2026, sinon 0 | commandes.csv | 0 / 1 |

## table_correspondance_clients.csv

| Variable | Type | Définition | Formule ou règle | Source | Valeurs possibles |
| --- | --- | --- | --- | --- | --- |
| `client_id` | texte | Identifiant d'une fiche client dans l'export d'origine | repris tel quel | clients.csv | 4 160 valeurs distinctes |
| `client_unique_id` | texte | Identifiant du client réel (une personne), après dédoublonnage des fiches | « U » + plus petit client_id du groupe de fiches rapprochées (phase 3) | clients.csv, phase 3 | 4 006 valeurs distinctes |
| `taille_groupe` | entier | Nombre de fiches regroupées sous le même client réel | nombre de client_id ayant le même client_unique_id | phase 3 | 1 / 2 |
| `regles_rapprochement` | texte | Règles qui ont relié la fiche à une autre fiche du même client | R1 (e-mail + nom), R2 (nom + date de naissance), R3 (commande partagée) ; « aucune » si la fiche est seule | phase 3 | aucune / R1+R2 / R1 / R2 / R1+R3 / R3 |
