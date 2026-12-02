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