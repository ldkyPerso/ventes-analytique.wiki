Une ligne par colonne. À mettre à jour à chaque nouvelle table.

## clients
| Colonne | Type | Description |
| --- | --- | --- |
| client_id | INTEGER | Identifiant unique du client |
| nom | VARCHAR(100) | Nom complet |
| courriel | VARCHAR(200) | Adresse courriel, donnée personnelle |
| ville | VARCHAR(100) | Ville de résidence |
| date_creation | DATE | Date d'ouverture du compte |

## produits
| Colonne | Type | Description |
| --- | --- | --- |
| produit_id | INTEGER | Identifiant unique du produit |
| nom | VARCHAR(100) | Nom du produit |
| categorie | VARCHAR(50) | Catégorie commerciale |
| prix | NUMBER(10,2) | Prix unitaire en dollars |



## commandes
| Colonne | Type | Description |
| --- | --- | --- |
| commande_id | INTEGER | Identifiant unique de la commande |
| client_id | INTEGER | Identifiant unique du client |
| produit_id | INTEGER | Identifiant unique du produit |
| date_commande | DATE | Date de la commande |
| quantite | INTEGER | Quantité de la commande |
| montant | NUMBER(10,2) | Montant de la commande  |