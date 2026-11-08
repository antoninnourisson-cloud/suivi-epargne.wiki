### Pécule fonctionne-t-elle hors ligne ?

Oui. L'app installée s'ouvre sans réseau, à partir de la copie chiffrée gardée sur l'appareil. Un bandeau **Hors ligne** s'affiche, et vos modifications partent sur Drive dès le retour du réseau (si Drive a changé entre-temps, Pécule vous demande quelle version garder). Ce qui demande Internet (lecture d'une fiche de paie, veille fiscale, notifications) attend le retour de la connexion. Un écran que le téléphone n'a encore jamais ouvert (il se charge à la première visite) le dit : il a besoin du réseau la première fois. Une vraie erreur de l'app n'est jamais présentée comme une coupure réseau.

### Puis-je utiliser Pécule sur deux appareils ?

Oui, avec le même compte Google : téléphone et ordinateur partagent le même fichier sur Drive. Le verrou, les notifications et la clé Gemini se règlent sur chaque appareil. Si vous modifiez vos données sur les deux en même temps, Pécule vous demande quelle version garder, et met l'autre de côté 30 jours : voir [Sauvegardes et conflits](Sauvegardes-et-conflits).

### Pécule est-elle reliée à ma banque ?

Non. Pécule ne se connecte à aucune banque. Vous reportez vos soldes vous-même, dans **Actualiser les soldes**, et vous déclarez votre paie reçue dans le Pilotage (« J'ai reçu ma paie »), et ses virements s'y cochent. C'est volontaire : aucun identifiant bancaire n'est jamais demandé.

### Pourquoi Google me demande-t-il l'accès à mon Drive ?

Parce que vos données sont enregistrées sur votre Drive, et nulle part ailleurs. L'autorisation demandée (« drive.file ») est la plus restreinte : Pécule ne voit que les fichiers qu'elle a créés, et ceux que vous choisissez de lui ouvrir. Elle ne voit ni le reste de votre Drive, ni vos e-mails. Voir [Confidentialité et sécurité](Confidentialite-et-securite).

### Que se passe-t-il si je change de compte Google ?

Vos données sont sur le Drive du compte avec lequel vous vous êtes connecté. Avec un autre compte, Pécule démarre avec un fichier vide. Pour déménager : sur l'ancien compte, dans **Paramètres** (thème sauvegarde), **Exporter (JSON)** ; connectez-vous avec le nouveau compte, puis **Importer un fichier**. Pensez à ressaisir la clé Gemini et à réactiver les notifications.

### J'ai perdu mon téléphone. Que faire ?

Vos données ne sont pas perdues : elles sont sur Drive.

1. Depuis un autre appareil, dans **Paramètres** (thème appareils et confidentialité), **Déconnecter tous les appareils**, ou, dans la liste **Appareils connectés**, **Déconnecter** seulement l'ancien téléphone. Vous pouvez aussi le retirer de la liste des appareils qui reçoivent les notifications.
2. Si une clé Gemini était enregistrée sur ce téléphone, révoquez-la sur [Google AI Studio](https://aistudio.google.com/apikey) et créez-en une nouvelle.

Si vous aviez activé le verrou (biométrie ou code PIN), personne ne peut ouvrir Pécule sur le téléphone perdu.

### J'ai oublié mon code PIN.

Sur l'écran de verrouillage, touchez **« Code oublié ou biométrie indisponible ? »**, puis **« Demander le retrait »**. Pécule ne se déverrouille jamais sur place : le retrait devient possible **24 heures plus tard** (et pendant 7 jours), et vos autres appareils en sont prévenus. Le moment venu, **« Retirer le verrou »** déconnecte l'appareil et efface ses données locales. Reconnectez-vous avec Google (tout revient depuis Drive), puis redéfinissez un code. Seule la clé Gemini de cet appareil est à ressaisir. Si vous retrouvez votre code entre-temps, le saisir annule la demande.

### Mes parents ont-ils accès à mes données ?

Non. Pécule ne partage rien avec personne. La « part des parents » n'est qu'un montant dans votre propre fichier, pour distinguer leur argent du vôtre. Après la restitution, vous pouvez leur transmettre le relevé CSV si vous le souhaitez. Voir [Parents et restitution](Parents-et-restitution).

### Combien de temps avant que le verrou se remette ?

Vous le choisissez dans **Paramètres**, carte du verrou, champ **« Verrouiller »** : Immédiatement, après 1, 5 ou 15 minutes (5 par défaut). Passé ce délai en arrière-plan, un écran de verrou se pose par-dessus ce que vous faisiez, sans l'effacer. À l'ouverture de l'app, le verrou est toujours actif.

### Comment masquer mes montants quand quelqu'un regarde mon écran ?

Le bouton en forme d'œil, en haut de l'écran (ou dans le menu sur ordinateur), active le **mode discret** : tous les montants deviennent « •••• € ». Même réglage dans **Paramètres**, carte **Affichage**. Il est propre à l'appareil et coupé par défaut ; ce n'est pas une protection (pourcentages et courbes restent visibles).

### Où sont passés le Journal, les Virements, l'Historique ou la Part parentale ?

Ils ont été rangés en onglets. **Comptes** : Mouvements (Journal, virements, récurrents) et Parents (Part parentale). **Pilotage** : Abonnements et Fiches de paie. **Analyses** : Évolution (l'ancien Historique), Rendement, Agenda et Et si…. **Impôts** : Dons et déclaration, Calendrier fiscal (l'ancienne Horloge fiscale). Le virement entre deux comptes se fait dans le bouton **« Mouvement »**. Les anciens liens et notifications ouvrent toujours le bon onglet.

### Où est passé le bouton « Se déconnecter » sur téléphone ?

Dans **Paramètres** (feuille **Plus**), carte **Sécurité et données**. Il a quitté l'en-tête pour éviter les appuis par erreur. L'état de synchronisation (« À jour ») se touche pour voir la dernière écriture sur Drive.

### J'ai deux fiches de paie pour le même mois.

À l'enregistrement, Pécule propose de **remplacer** la fiche existante ou d'**ajouter** la nouvelle (« deux fiches ce mois-ci »). Voir [Fiches de paie](Fiches-de-paie).

### À quoi sert la carte « Appareil » des Paramètres ?

Elle montre si le navigateur protège vos données locales contre un nettoyage automatique (avec **« Demander la protection »**) et garde un **journal des 20 dernières erreurs**, sans donnée personnelle, uniquement sur l'appareil. En cas de bug, **Copier** le journal pour le joindre à un signalement, ou **Effacer**.

### Pourquoi « Placé » ne compte-t-il pas mes intérêts ?

« Placé » mesure ce que **vous** avez mis de côté : versements moins retraits. Les intérêts et les plus-values augmentent votre épargne nette, mais ce n'est pas de l'argent que vous avez versé. De même, un mouvement marqué **« Pas de l'épargne »** dans le Journal reste dans vos soldes, mais sort de « Placé ».

### Gemini est-il obligatoire ?

Non. Sans clé Gemini, tout fonctionne, sauf la lecture automatique des fiches de paie, des relevés en PDF ou en image, des relevés annuels de la clôture et de l'avis d'imposition (vous pouvez saisir les montants à la main ; un relevé OFX ou CSV se lit sans clé), et [Demander à Pécule](Demander-a-Pecule). La veille fiscale tourne sur le serveur de Pécule, sans clé ; Gemini ne sert qu'en secours. Voir [Fiscalité](Fiscalite#la-veille-fiscale).

### J'ai perdu mon code de secours.

Les copies de la sauvegarde de secours chiffrée sont alors illisibles, pour tout le monde : personne ne peut retrouver le code. Vos données, elles, sont toujours sur Drive. **Désactivez** la sauvegarde de secours (les anciennes copies sont effacées 7 jours plus tard), puis **réactivez-la** pour obtenir un nouveau code, à ranger en lieu sûr. Voir [Sauvegardes et conflits](Sauvegardes-et-conflits#la-sauvegarde-de-secours-chiffrée).

### Partager une fiche depuis Gmail ou Drive

Possible avec l'app **installée** sur Android, dans Chrome (« Installer l'application ») :
- dans **Fichiers** : appui long sur le PDF ou l'image, **Partager**, puis **Pécule** ;
- dans **Drive** : **⋮** à côté du fichier, **Envoyer une copie**, puis **Pécule** (le bouton **Partager** de Drive sert à donner accès à une personne, pas à envoyer le fichier à une app) ;
- depuis **Gmail** : téléchargez d'abord la pièce jointe, puis partagez-la depuis **Fichiers** (dossier Téléchargements).

Pécule se trouve dans la liste des applications du menu de partage (faites-la défiler), pas dans la rangée des contacts. Pécule affiche le nom, la taille et l'heure de réception du fichier, puis demande ce que c'est : **fiche de paie**, **relevé bancaire** ou **avis d'imposition** (ou **Annuler**, si vous n'avez rien partagé : le fichier est alors effacé sans être lu). Le fichier reste sur votre téléphone le temps de l'import, n'est envoyé à Gemini qu'après votre choix, et il est effacé dès que l'app l'a lu, et à la déconnexion ; un fichier jamais ouvert est effacé dès qu'il a plus de 10 minutes (à la prochaine ouverture de l'app). Il faut une clé Gemini pour une fiche de paie, un relevé en PDF ou en image et un avis d'imposition ; un relevé OFX ou CSV s'ouvre directement dans « Lire un relevé » et se lit sur le téléphone, sans clé. Pécule n'apparaît pas dans la liste du partage dans un simple onglet du navigateur, ni sur iPhone, ni sur la plupart des ordinateurs : utilisez alors **Importer depuis Drive** ou **Lire un relevé**.

Pécule n'apparaît pas alors que l'app est installée ? Chrome met à jour l'app installée de lui-même, en général sous un ou deux jours : après une ouverture de l'app, une fois l'app fermée et le téléphone en charge sur Wi-Fi. Pour aller plus vite, désinstallez l'app (appui long sur l'icône, **Désinstaller**), puis réinstallez-la depuis Chrome sur pecule-app.com (**⋮**, **Installer l'application**). Vos données restent sur votre Drive ; il faudra peut-être vous reconnecter, recoller la clé Gemini et refaire le verrou. Voir [Fiches de paie](Fiches-de-paie#partager-une-fiche-vers-pécule).

### Le sélecteur de fichiers Drive affiche « The API developer key is invalid ».

C'est la **clé API Google Picker** (Paramètres, thème IA et fiches de paie) qui n'autorise pas ce site. Dans la console Google Cloud (API et services, Identifiants), ouvrez la clé et vérifiez, sous « Restrictions relatives aux sites web » (référents HTTP), que `https://pecule-app.com` figure dans la liste. **Les deux clés du projet**, « Picker » et « Gemini API Key », doivent l'avoir : ce site a changé d'adresse le 2 octobre 2026, et la clé du Picker n'a été corrigée que le 28 octobre. Un changement de clé peut mettre quelques minutes à s'appliquer. En janvier 2027, l'ancienne adresse `antoninnourisson-cloud.github.io` sera retirée des deux clés.

### Comment changer le thème (clair ou sombre) ?

Dans **Paramètres**, carte **Affichage** : **Automatique** (par défaut : suit le réglage de votre appareil, y compris quand il change dans la journée), **Clair** ou **Sombre**. Le bouton soleil ou lune de l'en-tête choisit directement l'autre thème. Ce réglage reste sur l'appareil.

### Pécule est-elle payante ?

Non. Pécule est gratuite et sans publicité. Gemini propose une offre gratuite, mais Google peut alors utiliser les documents envoyés : voir [Confidentialité et sécurité](Confidentialite-et-securite).

### Comment supprimer toutes mes données ?

1. Dans **Paramètres** (thème appareils et confidentialité), **Supprimer mes données serveur** : le serveur efface tout de suite ce qu'il détient sur vous et retire l'accès chez Google. Les sauvegardes de secours chiffrées, s'il y en a, s'effacent 7 jours plus tard (vous pouvez annuler d'ici là).
2. Sur votre Google Drive, supprimez `suivi_epargne.json` et les copies `suivi_epargne_backup_…`.
3. Déconnectez-vous sur chaque appareil : la copie locale est effacée.

### Comment avoir la dernière version ?

Rien à faire : Pécule se met à jour toute seule et se recharge quand une nouvelle version est publiée. La fenêtre **« Quoi de neuf »** résume les changements une fois. Le numéro de version est affiché en bas du menu et dans les Paramètres.

### Y a-t-il une app sur le Play Store ou l'App Store ?

Non. Pécule est une application web installable : depuis Chrome (« Installer l'application ») ou Safari (« Sur l'écran d'accueil »), elle s'installe et s'ouvre comme une vraie app. Voir [Premiers pas](Premiers-pas).

### Puis-je utiliser Pécule pour moi ?

Pécule est une application personnelle : son serveur (connexion durable, notifications) est réservé au compte de son propriétaire. Son code est libre (licence AGPL v3) : vous pouvez l'héberger vous-même, sous un autre nom. Voir [Contribuer](Contribuer) et [Architecture](Architecture).

### J'ai trouvé un bug, j'ai une idée.

Ouvrez une [issue sur GitHub](https://github.com/antoninnourisson-cloud/suivi-epargne/issues/new/choose), sans données réelles. Pour une faille de sécurité, suivez [SECURITY.md](https://github.com/antoninnourisson-cloud/suivi-epargne/blob/main/SECURITY.md).

### Comment vous contacter ?

Par e-mail : [contact@pecule-app.com](mailto:contact@pecule-app.com). Pour un bug ou une idée, une issue reste le plus simple ; pour une faille de sécurité, le signalement privé de [SECURITY.md](https://github.com/antoninnourisson-cloud/suivi-epargne/blob/main/SECURITY.md).
