# Devis bornes · We Green

Outil de devis pour les bornes de recharge, ouvert depuis Odoo par n° de bon de commande :
`https://we-green.github.io/devis-borne/?ref=S0xxxx`

- Offres enregistrées dans Supabase (projet WGE Feuille de Chantier), table `devis_bornes` (une ligne par n° de SO) ; versions automatiques dans `devis_bornes_versions`.
- Client importé depuis Odoo via la fonction `fetch-odoo-order`.
- Articles lus dans la base produits centrale (projet Gestion de commandes, table `produits`).
- `plateforme/` : plateforme stock / compatibilité / strings.

Code d'origine : Wissam El Hage (historique complet dans son dépôt privé `wegreen-outils`).
