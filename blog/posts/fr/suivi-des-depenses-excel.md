---
title: Suivi des dépenses Excel : modèle de tableau en 6 étapes
description: Suivi des dépenses sur Excel ou Google Sheets : un modèle de tableau à recopier, les formules SOMME.SI.ENS, un mois chiffré et quand une appli est plus simple.
date: 2026-11-30
updated: 2026-12-22
key: expense-spreadsheet
cluster: expense-tracker-no-bank
keywords: suivi des dépenses excel, suivre ses dépenses excel, tableau suivi des dépenses, modèle suivi des dépenses excel, budget mensuel excel, comment faire un budget sur excel, budget familial excel, suivre ses dépenses mensuelles, excel ou application budget
---

Un suivi des dépenses sur Excel n'a besoin que de deux onglets : un journal où chaque achat occupe une ligne (date, montant, catégorie, qui a payé, note), et un récapitulatif qui additionne chaque catégorie avec SOMME.SI.ENS et la compare à votre budget. Cela suffit pour suivre ses dépenses sur Excel, Google Sheets ou Numbers. Le tableau pose rarement problème : le plus dur, c'est d'y entrer les chiffres chaque jour. C'est là qu'une application sur le téléphone peut aider.

Voici une structure à monter en dix minutes, les formules nécessaires, un mois chiffré et une comparaison honnête : quand le tableur est le bon outil, et quand il ne l'est pas.

## Comment faire un suivi des dépenses sur Excel

Créez un fichier avec deux onglets, **Journal** et **Récap**. Laissez tout le reste de côté pour l'instant : pas de graphiques, pas de couleurs, pas de vue annuelle. Vous les ajouterez quand l'habitude sera prise.

L'onglet **Journal** compte cinq colonnes :

| Colonne | Ce qu'on y met | Exemple |
|---|---|---|
| A – Date | le jour du paiement | 03/11 |
| B – Montant | la dépense, en nombre simple | 42,80 |
| C – Catégorie | un mot de votre liste de catégories | Courses |
| D – Qui | la personne qui a payé, si vous partagez les frais | Léa |
| E – Note | seulement si elle servira plus tard | sortie scolaire |

Deux règles gardent le journal propre. D'abord, tapez le montant sans le signe €, pour que les formules puissent le calculer. Ensuite, transformez la colonne Catégorie en liste déroulante (Données → Validation des données dans Excel comme dans Google Sheets). Une faute de frappe comme « Coures » fausse discrètement tous les totaux ; la liste déroulante l'empêche tout simplement.

## L'onglet récap : budget, dépensé, reste

Dans l'onglet **Récap**, vos catégories occupent la colonne A – 8 à 10 suffisent largement ; notre liste de [catégories pour la méthode des enveloppes](/fr/blog/methode-des-enveloppes-categories/) est un bon point de départ. Ajoutez trois colonnes :

- **B – Budget :** le montant prévu pour la catégorie ce mois-ci.
- **C – Dépensé :** `=SOMME.SI.ENS(Journal!B:B; Journal!C:C; A2)` – additionne tous les montants du journal dont la catégorie correspond à A2. Recopiez la formule vers le bas.
- **D – Reste :** `=B2-C2`.

Dans un Excel en français, la fonction s'appelle SOMME.SI.ENS et les arguments sont séparés par des points-virgules ; en anglais, c'est SUMIFS. Si votre mois budgétaire ne commence pas le 1er – parce que le salaire tombe le 28, par exemple –, ajoutez une condition de date : `=SOMME.SI.ENS(Journal!B:B; Journal!C:C; A2; Journal!A:A; ">="&$G$1; Journal!A:A; "<="&$G$2)`, avec le premier et le dernier jour de votre mois en G1 et G2. Pour voir qui a dépensé quoi, la même formule fonctionne avec la colonne Qui à la place de la catégorie.

C'est tout le système. Le reste des modèles sophistiqués – barres de progression, camemberts, un onglet par mois – n'est que de la décoration posée sur ces trois colonnes.

## Un mois chiffré : à quoi ressemble le récap

Un foyer de deux personnes en fin de mois, avec un budget prévu de 2 700 € :

| Catégorie | Budget | Dépensé | Reste |
|---|---|---|---|
| Logement et charges | 1 150 | 1 150 | 0 |
| Courses | 600 | 571 | 29 |
| Transport | 220 | 236 | -16 |
| Restaurants et cafés | 150 | 178 | -28 |
| Abonnements et téléphone | 60 | 60 | 0 |
| Santé | 70 | 22 | 48 |
| Divers | 450 | 392 | 58 |
| **Total** | **2 700** | **2 609** | **91** |

Le récap répond en quelques secondes aux vraies questions. Le transport dépasse de 16 €, les restaurants de 28 €, les courses restent 29 € sous le budget, et 91 € du plan ne sont pas encore dépensés. Le mois prochain, vous déplacerez peut-être un peu des courses vers les sorties – ou vous constaterez que le vrai sujet, ce sont les livraisons. Dans les deux cas, la décision repose sur des chiffres réels.

## Modèle de tableau de suivi des dépenses à recopier

Pas envie de lire les formules ligne par ligne ? Voici toute la structure sous forme de modèle. Ouvrez un fichier vierge dans Excel ou Google Sheets et tapez exactement ceci :

| Où | Quoi taper |
|---|---|
| Journal, ligne 1 | Date · Montant · Catégorie · Qui · Note |
| Récap, ligne 1 | Catégorie · Budget · Dépensé · Reste |
| Récap, A2 à A9 | vos catégories, une par ligne |
| Récap, B2 à B9 | le montant mensuel de chaque catégorie |
| Récap, C2 | `=SOMME.SI.ENS(Journal!B:B; Journal!C:C; A2)` |
| Récap, D2 | `=B2-C2` |
| Récap, ligne 10 | « Total » en A10, `=SOMME(B2:B9)` en B10, puis recopiez la formule en C10 et D10 |

Ensuite, six étapes courtes rendent le tableau prêt à l'emploi :

1. **Recopiez C2 et D2 jusqu'à la ligne 9**, pour que chaque catégorie ait sa propre somme. Avec plus de huit catégories, insérez d'abord des lignes au-dessus de la ligne 10.
2. **Transformez la colonne C du Journal en liste déroulante** qui reprend les valeurs de Récap A2:A9. Une nouvelle catégorie ne s'ajoute alors qu'à un seul endroit.
3. **Mettez la colonne A au format date** et la colonne B au format nombre à deux décimales.
4. **Figez la première ligne** des deux onglets (Affichage → Figer les volets), pour garder les en-têtes visibles quand le journal s'allonge.
5. **Ajoutez une mise en forme conditionnelle qui passe Reste en rouge sous 0.** C'est la seule couleur dont le tableau a besoin.
6. **Saisissez les charges fixes du mois** – loyer ou crédit immobilier, électricité, box internet, forfait mobile – pour que le journal démarre avec de vrais chiffres.

Dans Google Sheets, le modèle fonctionne de la même façon, et en partageant le fichier, tout le foyer voit les mêmes totaux. L'appli Google Sheets permet aussi d'ajouter des lignes depuis le téléphone, même si taper dans de petites cellules à la caisse reste laborieux.

## Excel ou application budget : que choisir ?

Un tableur est un bon outil de suivi des dépenses. La question est de savoir si vous allez l'alimenter. Comparons honnêtement :

| | Excel ou Google Sheets | Application budget sur mobile |
|---|---|---|
| Noter en caisse | pénible sur un téléphone, les tickets s'accumulent | quelques touches, c'est fait avant de sortir du magasin |
| Espèces | facile à oublier jusqu'au soir | notées au moment de payer |
| À deux | possible avec un fichier partagé, mais les modifications peuvent entrer en conflit | chacun saisit dans le même budget |
| Analyses sur mesure | tout ce que vous savez construire | les vues que propose l'appli |
| Mise en place | vous le construisez et l'entretenez | prête à l'emploi |

Si vous préparez votre budget au bureau et ne saisissez que quelques factures, le tableur convient très bien. Si l'essentiel de vos dépenses se fait dehors – supermarché, carburant, boulangerie, espèces au marché –, c'est l'écart entre le paiement et la saisie qui fait échouer le suivi. La plupart des gens n'abandonnent pas à cause des formules, mais parce qu'il faut rattraper trois jours de tickets.

{{app-cta}}

Inutile de choisir l'un ou l'autre. [Bill Tracker](/fr/) prend en charge le quotidien : vous tapez le montant sur un grand pavé numérique, choisissez l'enveloppe et enregistrez – sans connexion bancaire, sans compte à créer, et ça fonctionne hors ligne. Chaque enveloppe peut avoir son propre budget mensuel, vous voyez donc ce qui reste au fil du mois, et le mois peut commencer le jour de la paie. Quand vous voulez la vue tableur, exportez toutes les opérations d'un espace en CSV et ouvrez le fichier dans Excel ou Google Sheets – vous pouvez y construire le même récap avec SOMME.SI.ENS. Si vous partagez les frais, l'offre gratuite permet à deux personnes de tenir le même budget dans un espace commun.

## Comment tenir son tableau de suivi des dépenses

Si vous restez sur le tableur, quelques habitudes font toute la différence :

- **Saisissez chaque jour, pas chaque semaine.** Programmez un rappel chaque soir à la même heure et entrez les dépenses de la journée d'un coup. Trois jours de retard, c'est là que s'arrêtent la plupart des suivis.
- **Gardez les tickets au même endroit jusqu'à leur saisie.** Une poche du portefeuille, vidée chaque soir.
- **Saisissez les charges fixes le premier jour du mois budgétaire.** Loyer, électricité, box internet et abonnements bougent peu : une seule saisie, et il ne reste chaque jour que les dépenses variables.
- **Vérifiez l'écart.** Une fois par semaine, comparez le total du journal avec la baisse du solde de votre compte. Un gros écart signale des oublis – souvent des espèces.
- **Un nouvel onglet chaque mois.** Copiez le récap, videz le journal et gardez le mois précédent pour comparer.

Pour l'habitude elle-même – catégories, espèces, point hebdomadaire –, lisez notre guide pour [suivre ses dépenses](/fr/blog/suivre-ses-depenses/). Et si vous préférez vous passer du tableur, notre page sur l'[application budget sans connexion bancaire](/fr/application-budget-sans-connexion-bancaire/) explique comment fonctionne la saisie manuelle sur mobile.

## FAQ

### Un tableur suffit-il pour suivre ses dépenses ?

Oui. Deux onglets – un journal et un récap avec SOMME.SI.ENS – donnent tous les totaux utiles. Le point faible n'est pas le tableur mais l'habitude de noter chaque dépense peu après l'avoir payée, plus difficile quand le fichier reste sur l'ordinateur.

### Comment faire un budget mensuel sur Excel ?

Créez un onglet Journal avec date, montant, catégorie, qui et note, une ligne par achat. Dans l'onglet Récap, listez les catégories, calculez chacune avec `=SOMME.SI.ENS(Journal!B:B; Journal!C:C; A2)`, puis soustrayez le résultat du budget pour voir ce qui reste.

### Ce tableau fonctionne-t-il dans Google Sheets ?

Oui. La fonction de somme conditionnelle, les listes déroulantes et les conditions de date fonctionnent de la même façon dans Google Sheets, et le partage permet à votre conjoint d'ajouter des lignes. Sur téléphone, en revanche, saisir dans un tableur reste plus lent que dans une application conçue pour cela.

### Peut-on revenir d'une application budget à Excel ?

Avec Bill Tracker, vous pouvez à tout moment exporter toutes les opérations d'un espace dans un fichier CSV et l'ouvrir dans Excel, Google Sheets ou Numbers. Beaucoup notent sur le téléphone et analysent dans un tableur une fois par mois.

### Faut-il un onglet par personne dans un budget familial Excel ?

Non – un seul journal pour tout le foyer, avec une colonne Qui, fonctionne mieux. Des onglets séparés compliquent les totaux et masquent la vue d'ensemble. Pour voir les dépenses d'une personne, filtrez simplement la colonne Qui.

### Quelles colonnes mettre dans un tableau de suivi des dépenses ?

Pour le journal, cinq suffisent : date, montant, catégorie, qui a payé et une courte note. Le récap en demande quatre : catégorie, budget, dépensé et reste. Le reste – moyen de paiement, magasin, numéro de ticket – est facultatif, et chaque colonne en plus ralentit un peu la saisie quotidienne.
