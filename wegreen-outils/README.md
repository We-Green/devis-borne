# Outils We Green

Code des outils internes We Green Energy.

| Dossier | Site Netlify | Contenu |
|---|---|---|
| `devis-bornes/` | wegreen-devis-bornes.netlify.app | Devis bornes de recharge : chantier, calcul du prix, base de données, briefing installateur, devis PDF, onglet « Outils We Green » |
| `plateforme/` | we-green-energy-4e4aa7.netlify.app | Plateforme interne : gestion des commandes / stock, compatibilité produits, tableau de strings |
| `export-odoo/` | — | `produits-odoo.csv` : base produits, prête à importer dans Odoo (séparateur `;`, UTF-8) |

Chaque outil est **un seul fichier `index.html`** (HTML + CSS + JavaScript, sans compilation).

## Base de données principale

Supabase, projet **« Gestion de commande »** (`nfhwcsflyzayywvpsgrm`).

| Table | Rôle |
|---|---|
| `produits` | **Base produits unique** : tous les articles (onduleurs, batteries, bornes, accessoires, EMS, matériel électrique, main d'œuvre). `code` = référence interne (= « Référence interne » Odoo). `actif = false` = article retiré. |
| `compatibilites` | Liens de compatibilité entre produits (`produit` ↔ `compatible`, `note`, `niveau` ok / warn / no) |
| `notes_produits` | Remarques générales par produit |
| `produits_historique` | Historique des modifications (qui, quand, avant / après) |
| `chantiers` | Commandes / suivi de stock (outil Gestion des commandes) |

- **Lecture** : libre avec la clé publique (les outils lisent directement les tables).
- **Écriture** : uniquement via la fonction `wg_save_produit(pwd, p, who)`, protégée par mot de passe (le mot de passe est stocké chiffré dans `private.settings`).
- Supabase renvoie au maximum 1000 lignes par requête : lire par pages (`Range` ou `limit` / `offset`).

L'ancien projet Supabase **« Devis bornes »** (`tmsrfcbpbgaqxlgadjtj`) n'est plus utilisé ; il est gardé comme sauvegarde.

## Intégrations

- **Odoo** : import du client et du gestionnaire via la fonction Supabase `fetch-odoo-order` (projet de Benjamin, identifiants Odoo côté serveur).
- **Photos du briefing** : copiées dans le bucket `chantier-photos` (projet de Benjamin), dossier `bornes/<réf. Odoo>/`.

## Mettre à jour un site

Avec Netlify relié à ce dépôt : modifier le fichier → valider (« Commit ») → le site se met à jour automatiquement.
