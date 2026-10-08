L'essentiel en une page. Le texte de référence est la page **[Règles de confidentialité](https://pecule-app.com/confidentialite.html)**.

## Vos données

- **Sur votre Google Drive**, dans un fichier créé par Pécule. Pécule n'a pas de base de données.
- **Sur chaque appareil**, une copie chiffrée, pour ouvrir l'app vite et hors ligne. La déconnexion l'efface.
- **Aucune publicité, aucune mesure d'audience, aucune revente de données.** Pécule n'envoie aucun e-mail.

## Ce que Google autorise

Pécule demande l'autorisation Google la plus restreinte, **« drive.file »** : elle ne voit et ne modifie **que les fichiers qu'elle a créés**, ou ceux que vous choisissez de lui ouvrir (une fiche de paie, un reçu de don). Elle n'a aucun accès au reste de votre Drive, ni à vos e-mails.

Votre adresse e-mail Google sert seulement à vous identifier auprès du petit serveur de Pécule.

## Le serveur

Un petit serveur (Cloudflare) apporte ce qu'un navigateur seul ne sait pas faire : vous garder connecté, envoyer les notifications, tenir la veille fiscale et, si vous l'activez, garder une sauvegarde de secours chiffrée. Il est réservé au compte Google de son propriétaire.

Il conserve un jeton Google chiffré, votre adresse e-mail et votre identifiant Google, les sessions de vos appareils (sous forme d'empreintes), vos abonnements aux notifications, et des marqueurs « déjà envoyé ». Une fois par jour, il lit votre fichier pour calculer les rappels, **sans rien en garder**.

Si vous activez la **sauvegarde de secours**, il garde aussi vos copies, mais **chiffrées sur votre appareil** avec un code que lui ne reçoit jamais : il ne peut pas les lire (voir [Sauvegardes et conflits](Sauvegardes-et-conflits#la-sauvegarde-de-secours-chiffrée)). Aucune donnée financière lisible n'est stockée sur le serveur.

Pour la **veille fiscale**, il envoie à l'IA de Cloudflare (Workers AI) le texte de pages publiques de service-public.gouv.fr, et rien d'autre.

Une session expire après 30 jours sans utilisation, et au plus tard 60 jours après la connexion.

## Gemini

Gemini n'est utilisé que si vous ajoutez **votre propre clé**, et seulement quand vous le demandez :

- **fiche de paie** et **avis d'imposition** : le document est envoyé à Google pour en extraire les montants. Il contient des informations personnelles ;
- **veille fiscale**, en secours seulement (quand le serveur n'a pas de relevé récent) : seuls des textes publics sont envoyés, aucune donnée personnelle ni paramètre de votre fichier.

Avec l'**offre gratuite**, Google peut utiliser les contenus envoyés pour améliorer ses modèles, et des personnes peuvent les relire. N'importez un document que si cela vous convient, ou utilisez une clé d'une offre payante.

Votre clé Gemini **reste sur l'appareil** : jamais sur Drive, jamais sur le serveur, jamais dans les exports.

## Sur vos appareils

- **Verrou** : biométrie (Face ID, empreinte, Windows Hello) ou code PIN de 6 à 8 chiffres, réactivé dès que l'app passe en arrière-plan (voir [Premiers pas](Premiers-pas)).
- **Notifications discrètes** : aucun montant sur l'écran verrouillé (voir [Notifications](Notifications)).

## Tout révoquer

Dans **Paramètres**, thème appareils et confidentialité :

- **Déconnecter tous les appareils** : toutes les sessions sont fermées, plus aucune notification n'est envoyée ;
- **Supprimer mes données serveur** : le serveur efface tout ce qu'il détient sur vous, sauvegardes de secours comprises, et retire l'accès chez Google.

Vous pouvez aussi retirer l'accès depuis [myaccount.google.com/permissions](https://myaccount.google.com/permissions) : le serveur efface alors tout, sauf les sauvegardes de secours chiffrées (illisibles pour lui, effacées au bout d'un an, ou tout de suite avec **Désactiver**). Votre fichier de données reste sur votre Drive : vous pouvez le supprimer vous-même.

## Une question ?

Écrivez à [contact@pecule-app.com](mailto:contact@pecule-app.com).

## Signaler une faille

Ne publiez rien dans une issue : suivez [SECURITY.md](https://github.com/antoninnourisson-cloud/suivi-epargne/blob/main/SECURITY.md) (signalement privé depuis l'onglet **Security** du dépôt). Le détail technique des protections est dans le [README](https://github.com/antoninnourisson-cloud/suivi-epargne#sécurité-et-confidentialité).
