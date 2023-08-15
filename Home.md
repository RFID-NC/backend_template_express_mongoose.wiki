# Template API avec Mongoose et Express.js

Ce template permet d'éviter la mise en place d'un système d'authentification à chaque nouvelle application. Il suffit de télécharger le fichier et de l'adapter à la nouvelle application grâce au fichier `.env`.

Un modèle utilisateur basique est déjà configuré pour l'authentification. Vous pouvez facilement l'adapter à vos besoins. Il contient :
- Un champ `email` pour l'identification.
- Un champ `mot de passe`.
- La possibilité de se connecter via le contrôleur et la route `AUTH`.

- **Se connecter** : `/auth/login`
- **S'inscrire** : `/auth/register`
- **Obtenir l'utilisateur connecté** : `/auth/me`

etc... La rédaction de la suite de ce wiki est en cours.