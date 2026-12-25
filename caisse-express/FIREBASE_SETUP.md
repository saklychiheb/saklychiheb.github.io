# Configuration Firebase pour Caisse Express

Firestore permet de partager les produits, le stock et les ventes entre plusieurs caisses. Les ventes mettent à jour le stock dans une transaction afin d’éviter les ventes simultanées au-delà du stock disponible.

1. Créez un projet Firebase, ajoutez une application Web, puis copiez sa configuration SDK.
2. Créez la base Firestore en mode production.
3. Dans Authentication, activez la connexion par e-mail/mot de passe et créez un compte pour chaque caisse. L’application ne propose pas d’inscription.
4. Pour chaque compte, copiez son UID depuis Authentication. Dans Firestore, créez un document `authorizedUsers/{UID}` (ID du document = UID) avec les champs `email` et `role` (par exemple `caisse`).
5. Collez le contenu de `firestore.rules` dans l’onglet Rules de Firestore et publiez-le. Seuls les comptes dont l’UID existe dans `authorizedUsers` accèdent aux ventes et au stock.
6. Dans Authentication → Settings → Authorized domains, ajoutez `saklychiheb.github.io` si Firebase le demande.
7. Sur chaque appareil, ouvrez Caisse Express → Paramètres, collez la configuration Web JSON, puis connectez-vous avec le compte créé. La première connexion à une base vide y copie les données locales ; les appareils suivants chargent les données partagées.

La configuration Web Firebase n’est pas un mot de passe. La sécurité des données repose sur les comptes Firebase et les règles Firestore. Ne partagez pas les mots de passe des comptes.
