# Analyse E-commerce : ventes et comportement client

Projet d'analyse de données réalisé avec Python (pandas, matplotlib, seaborn) à partir d'un extrait du jeu de données « Online Retail » (DataCamp).

## Objectif

Comprendre comment se répartit le chiffre d'affaires d'une boutique en ligne entre ses clients, ses pays et ses produits, et illustrer une méthode d'analyse complète : chargement, exploration, préparation, agrégation et visualisation.

## Données

- Extrait de **100 lignes** : 14 factures, 7 clients, 2 pays (Royaume-Uni et France).
- Toutes les ventes ont lieu le **1er décembre 2010**, entre 8h26 et 9h37.
- Colonnes : numéro de facture, code produit, description, quantité, date, prix unitaire, identifiant client, pays.

## Méthode

1. Exploration : dimensions, types de colonnes, valeurs manquantes (aucune) et doublons (aucun).
2. Préparation : conversion de la date en vrai type date, création du montant par ligne (`TotalPrice = Quantity × UnitPrice`).
3. Analyse : indicateurs clés, puis chiffre d'affaires par pays, par client et par produit avec `groupby`.
4. Visualisation : deux graphiques à barres.

## Résultats

- Chiffre d'affaires total : **3 122,93** (unité monétaire du jeu de données, vraisemblablement la livre sterling).
- Panier moyen : **223,07** par facture.
- Le Royaume-Uni représente 2 267,07 du chiffre d'affaires et la France 855,86.

![Chiffre d'affaires par client](images/ca_par_client.png)

![Top 5 des produits](images/top_produits.png)

## Conclusion

Sur cet échantillon, la fréquence d'achat ne suffit pas à désigner les meilleurs clients : le client 17850 a passé 6 factures pour 725,44, alors que le client 12583 dépense davantage (855,86) en une seule. Le produit en tête, la « Victorian Sewing Box Large » (350,40), provient d'un seul achat d'un seul client, ce qui montre qu'un classement de produits est fragile quand le volume est faible. Un suivi par client (nombre de factures et montant) serait plus utile qu'un simple classement des produits pour repérer les clients à fidéliser.

## Limites

L'extrait est très petit et ne couvre qu'une matinée : il ne permet ni d'étudier la saisonnalité, ni de segmenter les clients, ni de comparer les pays (la France n'y compte qu'un seul client). Ces résultats illustrent une méthode et ne doivent pas être généralisés.

## Pour aller plus loin

Refaire l'analyse sur le jeu complet (environ 540 000 lignes sur un an) pour étudier l'évolution des ventes dans le temps et segmenter les clients.

## Reproduire le projet

```bash
git clone https://github.com/mrouillat/ecommerce-data-analysis.git
cd ecommerce-data-analysis
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Puis ouvrir `notebook/01_exploration.ipynb`.