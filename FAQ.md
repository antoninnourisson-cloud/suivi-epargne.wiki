### Pécule fonctionne-t-elle hors ligne ?

Oui. L'app installée s'ouvre sans réseau, à partir de la copie chiffrée gardée sur l'appareil. Un bandeau **Hors ligne** s'affiche, et vos modifications partent sur Drive dès le retour du réseau. Ce qui demande Internet (lecture d'une fiche de paie, veille fiscale, notifications) attend le retour de la connexion.

### Puis-je utiliser Pécule sur deux appareils ?

Oui, avec le même compte Google : téléphone et ordinateur partagent le même fichier sur Drive. Le verrou, les notifications et la clé Gemini se règlent sur chaque appareil. Si vous modifiez vos données sur les deux en même temps, Pécule vous demande quelle version garder : voir [Sauvegardes et conflits](Sauvegardes-et-conflits).

### Pécule est-elle reliée à ma banque ?

Non. Pécule ne se connecte à aucune banque. Vous reportez vos soldes vous-même, dans **Actualiser les soldes**, et vos virements de paie se cochent dans le Pilotage. C'est volontaire : aucun identifiant bancaire n'est jamais demandé.

### Pourquoi Google me demande-t-il l'accès à mon Drive ?

Parce que vos données sont enregistrées sur votre Drive, et nulle part ailleurs. L'autorisation demandée (« drive.file ») est la plus restreinte : Pécule ne voit que les fichiers qu'elle a créés, et ceux que vous choisissez de lui ouvrir. Elle ne voit ni le reste de votre Drive, ni vos e-mails. Voir [Confidentialité et sécurité](Confidentialite-et-securite).

### Que se passe-t-il si je change de compte Google ?

Vos données sont sur le Drive du compte avec lequel vous vous êtes connecté. Avec un autre compte, Pécule démarre avec un fichier vide. Pour déménager : sur l'ancien compte, dans **Paramètres** (thème sauvegarde), **Exporter (JSON)** ; connectez-vous avec le nouveau compte, puis **Importer un fichier**. Pensez à ressaisir la clé Gemini et à réactiver les notifications.

### J'ai perdu mon téléphone. Que faire ?

Vos données ne sont pas perdues : elles sont sur Drive.

1. Depuis un autre appareil, dans **Paramètres** (thème appareils et confidentialité), **Déconnecter tous les appareils**. Vous pouvez aussi retirer l'ancien téléphone de la liste des appareils qui reçoivent les notifications.
2. Si une clé Gemini était enregistrée sur ce téléphone, révoquez-la sur [Google AI Studio](https://aistudio.google.com/apikey) et créez-en une nouvelle.

Si vous aviez activé le verrou (biométrie ou code PIN), personne ne peut ouvrir Pécule sur le téléphone perdu.

### J'ai oublié mon code PIN.

Sur l'écran de verrouillage, touchez **« Code oublié / biométrie indisponible ? »**, puis **Me déconnecter**. Pécule ne se déverrouille pas : elle efface les données de cet appareil et vous déconnecte. Reconnectez-vous avec Google (tout revient depuis Drive), puis redéfinissez un code. Seule la clé Gemini de cet appareil est à ressaisir.

### Mes parents ont-ils accès à mes données ?

Non. Pécule ne partage rien avec personne. La « part des parents » n'est qu'un montant dans votre propre fichier, pour distinguer leur argent du vôtre. Après la restitution, vous pouvez leur transmettre le relevé CSV si vous le souhaitez. Voir [Parents et restitution](Parents-et-restitution).

### Pourquoi « Placé » ne compte-t-il pas mes intérêts ?

« Placé » mesure ce que **vous** avez mis de côté : versements moins retraits. Les intérêts et les plus-values augmentent votre épargne nette, mais ce n'est pas de l'argent que vous avez versé. De même, un mouvement marqué **« Pas de l'épargne »** dans le Journal reste dans vos soldes, mais sort de « Placé ».

### Gemini est-il obligatoire ?

Non. Sans clé Gemini, tout fonctionne, sauf la lecture automatique des fiches de paie et de l'avis d'imposition (vous pouvez saisir les montants à la main). La veille fiscale tourne sur le serveur de Pécule, sans clé ; Gemini ne sert qu'en secours. Voir [Fiscalité](Fiscalite#la-veille-fiscale).

### J'ai perdu mon code de secours.

Les copies de la sauvegarde de secours chiffrée sont alors illisibles, pour tout le monde : personne ne peut retrouver le code. Vos données, elles, sont toujours sur Drive. **Désactivez** la sauvegarde de secours (les anciennes copies sont effacées), puis **réactivez-la** pour obtenir un nouveau code, à ranger en lieu sûr. Voir [Sauvegardes et conflits](Sauvegardes-et-conflits#la-sauvegarde-de-secours-chiffrée).

### Pécule est-elle payante ?

Non. Pécule est gratuite et sans publicité. Gemini propose une offre gratuite, mais Google peut alors utiliser les documents envoyés : voir [Confidentialité et sécurité](Confidentialite-et-securite).

### Comment supprimer toutes mes données ?

1. Dans **Paramètres** (thème appareils et confidentialité), **Supprimer mes données serveur** : le serveur efface tout ce qu'il détient sur vous, sauvegardes de secours chiffrées comprises, et retire l'accès chez Google.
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
