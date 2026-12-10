# Serve Smart

Application PHP de gestion de restaurant. Le parcours client démarre par le QR code d’une table, puis propose menu, panier, commande, suivi et ticket. Le code comprend des interfaces distinctes pour la cuisine, la caisse et l’administration.

## Organisation

- `public/` : point d’entrée et ressources servies par le navigateur.
- `app/` : configuration, contrôleurs et routeur MVC.
- `views/` et `lang/` : vues et traductions.
- `database/schema.sql` : structure de la base ; `database/seed.sql` : données d’amorçage à relire avant import.

## Préparer un essai

Prévoyez PHP 8.1 ou supérieur et l’extension PDO MySQL. Le `Dockerfile` fournit un environnement PHP 8.2 et Apache avec réécriture des URL. Configurez une base de test dans votre environnement selon `app/Config/database.php`, puis importez le schéma. Configurez `public/` comme racine web et ne servez pas les fichiers de configuration ou de base. Utilisez des données fictives ; le flux de paiement n’a pas été validé pour la production.
