# Gestion Paiement Écolage ISINFO

## Prérequis
- XAMPP (Apache + MySQL/MariaDB) avec **PHP 8.1 ou plus récent**
- Extensions PHP : `pdo_mysql`, `mbstring`, `iconv` (activées par défaut dans XAMPP)

## Installation avec XAMPP (Apache)
1. Copiez le dossier `ISINFO_ECOLAGE_PHP` dans `C:\xampp\htdocs\`.
2. Copiez `.env.example` en `.env`, puis renseignez votre base :
   ```
   DB_HOST=localhost
   DB_PORT=3306
   DB_USER=root
   DB_PASSWORD=
   DB_NAME=gestion_ecolage
   SECRET_KEY=une-longue-phrase-secrete
   ```
3. Importez `sql/schema_gestion_ecolage.sql` dans phpMyAdmin.
4. Vérifiez la connexion : `C:\xampp\php\php.exe outils\test_connexion.php`
5. Ouvrez **http://localhost/ISINFO_ECOLAGE_PHP/**

> `mod_rewrite` doit être actif (il l'est par défaut dans XAMPP). Le fichier `.htaccess`
> fourni redirige toutes les adresses vers `index.php` et bloque l'accès à `app/`, `views/`,
> `outils/`, `sql/` et `.env`.

## Lancement sans Apache (serveur intégré PHP)
Double-cliquez `demarrer.bat`, puis ouvrez http://localhost:8000
(MySQL doit quand même être démarré dans XAMPP).

## Comptes
- Créer ou réinitialiser un compte :
  `php outils/creer_compte.php --user=responsable --password=NouveauMotDePasse`

## Structure
```
index.php          point d'entrée + routes
.htaccess          réécriture d'URL et protections
app/               configuration, base de données, modèles, calculs, PDF, contrôleurs
views/             pages (gabarit commun : views/layout.php)
static/            CSS, images, photos des étudiants (static/uploads/photos)
outils/            scripts en ligne de commande
sql/               schéma_gestion_ecolage.sql
```
