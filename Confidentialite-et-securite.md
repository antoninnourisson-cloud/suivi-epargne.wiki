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

Il conserve un jeton Google chiffré, votre adresse e-mail et votre identifiant Google, les sessions de vos appareils (sous forme d'empreintes, avec le type d'appareil, par exemple « téléphone Android (Chrome) »), vos abonnements aux notifications, et des marqueurs « déjà envoyé ». **Chaque session est liée à son appareil** par une clé que les pages web ne peuvent pas lire : un jeton de session copié seul ne sert à rien. La liste **Appareils connectés** (Paramètres, thème appareils et confidentialité) montre vos sessions et permet de **Déconnecter** l'une d'elles. Les journaux d'appels de Cloudflare sont désactivés : aucune adresse IP n'est enregistrée. Une fois par jour, il lit votre fichier pour calculer les rappels, **sans rien en garder**.

Si vous activez la **sauvegarde de secours**, il garde aussi vos copies, mais **chiffrées sur votre appareil** avec un code que lui ne reçoit jamais : il ne peut pas les lire (voir [Sauvegardes et conflits](Sauvegardes-et-conflits#la-sauvegarde-de-secours-chiffrée)). Aucune donnée financière lisible n'est stockée sur le serveur.

Pour la **veille fiscale**, il envoie à l'IA de Cloudflare (Workers AI) le texte de pages publiques de service-public.gouv.fr (et de l'INSEE pour l'inflation), et rien d'autre.

Une session expire après 30 jours sans utilisation, et au plus tard 60 jours après la connexion.

## Gemini

Gemini n'est utilisé que si vous ajoutez **votre propre clé**, et seulement quand vous le demandez :

- **fiche de paie**, **avis d'imposition** et **relevé annuel d'un placement** (clôture de l'année) : le document est envoyé à Google pour en extraire les montants. Il contient des informations personnelles ;
- **relevé bancaire en PDF ou en capture** (« Lire un relevé ») : le fichier que vous choisissez part directement de votre appareil vers Gemini, jamais vers le serveur de Pécule ni sur votre Drive. Seuls les soldes et opérations que vous validez sont enregistrés, avec les longs numéros de compte retirés ou réduits à 4 chiffres. Un relevé **OFX ou CSV** est lu **sur votre appareil** par Pécule lui-même : rien n'est envoyé, nulle part ;
- **fichier partagé vers Pécule** (« Partager » depuis Gmail, Drive… avec l'app installée sur Android) : il reste sur votre appareil, rien n'est lu avant le déverrouillage ni avant que l'app vous ait montré son nom, sa taille et son heure d'arrivée (avec « Vous n'avez rien partagé ? Annulez »), et il n'est envoyé à Gemini qu'après votre choix (fiche, relevé ou avis). Il est effacé dès que l'app l'a lu, à l'annulation et à la déconnexion, et un fichier jamais ouvert disparaît à la prochaine ouverture de l'app dès qu'il a plus de 10 minutes. Une fiche de paie partagée n'est pas copiée sur Drive ;
- **« Demander à Pécule »** : votre question, la conversation en cours et un résumé de vos chiffres (sans e-mail, identifiant Drive, clé ni texte libre) partent de votre appareil vers Gemini. Pécule ne garde rien de la conversation, effacée à la fermeture et à la déconnexion (le verrouillage la garde en mémoire, derrière le verrou). Voir [Demander à Pécule](Demander-a-Pecule) ;
- **veille fiscale**, en secours seulement (quand le serveur n'a pas de relevé récent) : seuls des textes publics sont envoyés, aucune donnée personnelle ni paramètre de votre fichier.

Avec l'**offre gratuite**, Google peut utiliser les contenus envoyés pour améliorer ses modèles, et des personnes peuvent les relire. N'importez un document ou ne posez une question à « Demander à Pécule » que si cela vous convient, ou utilisez une clé d'une offre payante.

Votre clé Gemini **reste sur l'appareil** : jamais sur Drive, jamais sur le serveur, jamais dans les exports.

## Sur vos appareils

- **Verrou** : biométrie (Face ID, empreinte, Windows Hello) ou code PIN de 6 à 8 chiffres, réactivé après le délai que vous choisissez (Immédiatement, 1, 5 ou 15 minutes ; 5 par défaut). Il se pose par-dessus l'écran en cours, qui reste figé et inaccessible au clavier comme au toucher, et il est toujours actif à l'ouverture de l'app. Un script ou les outils du navigateur peuvent toutefois lire ce qui se trouve derrière : le verrou protège contre l'accès occasionnel à votre appareil. En cas de code oublié, le retrait du verrou se demande puis n'est possible que 24 heures plus tard (voir [Premiers pas](Premiers-pas)).
- **Versions mises de côté** : quand vous choisissez entre deux versions ou restaurez une copie, l'ancienne est gardée chiffrée 30 jours sur l'appareil (voir [Sauvegardes et conflits](Sauvegardes-et-conflits)).
- **Mode discret** : masque les montants à l'écran (Paramètres, Affichage, ou bouton œil). Un confort d'affichage : vos données et ce qui part vers Drive ou Gemini ne changent pas ;
- **Journal des erreurs et stockage** : Paramètres, carte **Appareil**. Le journal garde les 20 dernières erreurs de l'app, sans chiffre, texte saisi ni adresse e-mail, uniquement sur l'appareil (**Copier** pour les envoyer en cas de bug, **Effacer**). La carte indique aussi si le navigateur protège vos données contre un nettoyage automatique (**Demander la protection**) ;
- **Notifications discrètes** : aucun montant sur l'écran verrouillé (voir [Notifications](Notifications)).

## Tout révoquer

Dans **Paramètres**, thème appareils et confidentialité :

- **Déconnecter tous les appareils** : toutes les sessions sont fermées, plus aucune notification n'est envoyée ;
- **Supprimer mes données serveur** : le serveur efface tout de suite ce qu'il détient sur vous et retire l'accès chez Google ; ses sauvegardes de secours chiffrées, s'il y en a, sont effacées **7 jours plus tard** (annulable) ;

Vous pouvez aussi retirer l'accès depuis [myaccount.google.com/permissions](https://myaccount.google.com/permissions) : le serveur efface alors tout, sauf les sauvegardes de secours chiffrées (illisibles pour lui, effacées au bout d'un an, ou 7 jours après **Désactiver**). Votre fichier de données reste sur votre Drive : vous pouvez le supprimer vous-même.

## Une question ?

Écrivez à [contact@pecule-app.com](mailto:contact@pecule-app.com).

## Signaler une faille

Ne publiez rien dans une issue : suivez [SECURITY.md](https://github.com/antoninnourisson-cloud/suivi-epargne/blob/main/SECURITY.md) (signalement privé depuis l'onglet **Security** du dépôt). Le détail technique des protections est dans le [README](https://github.com/antoninnourisson-cloud/suivi-epargne#sécurité-et-confidentialité).
