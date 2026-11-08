Où sont vos données, comment elles sont protégées contre les pertes, et que faire quand deux appareils ne sont pas d'accord.

## Drive, la source de vérité

Toutes vos données vivent dans **un seul fichier**, `suivi_epargne.json`, sur votre Google Drive. Chaque modification y est enregistrée automatiquement, quelques instants après. L'indicateur en haut de l'écran dit où vous en êtes : **« Sur Drive à 14:32 »**, **Sauvegarde…**, **Hors ligne**, **Conflit** ou **Erreur**. Sur téléphone, l'état est court (**« À jour »**) ; touchez-le (ou, sur ordinateur, l'indicateur du menu) pour voir l'état en clair, la date de la dernière écriture sur votre Drive et les modifications en attente, avec **« Réessayer »** ou **« Se reconnecter »**.

Avant chaque écriture, Pécule vérifie que le fichier n'a pas changé entre-temps. Après l'écriture, il relit l'historique du fichier pour s'assurer qu'aucun autre appareil n'a écrit au même moment. Il n'écrase jamais rien en silence.

## Les copies mensuelles sur Drive

Au premier enregistrement de chaque mois, Pécule crée une copie complète de vos données sur Drive (`suivi_epargne_backup_AAAA-MM.json`). Les **12 dernières** sont gardées.

Pour revenir en arrière : dans **Paramètres**, thème sauvegarde, **Copies mensuelles sur Drive**, puis choisissez un mois. Toutes vos données actuelles sont remplacées par cette copie (confirmation demandée). Exportez avant si vous avez un doute.

**Copie mensuelle surveillée.** Si la copie du mois échoue (Drive indisponible, par exemple), Pécule réessaie **une fois par jour**, sans bruit. Si aucune copie n'a réussi depuis plus de **45 jours**, la carte **Copies mensuelles sur Drive** des Paramètres le dit clairement (« La copie mensuelle sur Drive n'a pas pu être faite depuis… ») et propose **« Réessayer maintenant »**.

En dernier recours, Google Drive garde aussi l'historique des versions du fichier pendant 30 jours.

## La copie locale chiffrée

Chaque appareil garde une copie de vos données, **chiffrée**, pour que l'app s'ouvre vite et fonctionne hors ligne. La clé de chiffrement est propre à l'appareil et ne peut pas en sortir. La déconnexion efface cette copie.

**Hors ligne**, vous pouvez continuer à utiliser Pécule, même en l'ouvrant sans réseau : elle démarre sur la dernière copie chiffrée connue, un bandeau l'indique, et vos modifications partent sur Drive au retour du réseau. Si Drive a changé entre-temps (autre appareil), Pécule ne l'écrase pas : elle vous propose de choisir la version à garder (voir plus bas).

Si des modifications n'ont jamais atteint Drive (app fermée hors ligne, session expirée…), Pécule vous propose à la prochaine ouverture : **« Restaurer cette sauvegarde »** ou **Ignorer**.

## Si le fichier Pécule a disparu de Drive

Il arrive que le fichier `suivi_epargne.json` soit introuvable : mis à la corbeille par erreur, supprimé, ou accès retiré. Si cet appareil garde encore vos données, Pécule **ne repart pas d'un fichier vide** et **n'écrase rien** : il affiche une fenêtre **« Votre fichier Pécule est introuvable sur Drive »**. Elle ne se ferme pas toute seule, il faut choisir :

- **Restaurer la copie de cet appareil** (avec sa date) : Pécule recrée le fichier sur Drive à partir de la copie chiffrée gardée sur l'appareil. Ce choix n'apparaît que si l'appareil a une copie lisible ;
- **Chercher à nouveau le fichier** : à utiliser si vous l'avez sorti de la corbeille de Drive. Pécule le retrouve et reprend normalement ;
- **Copies mensuelles Drive** : la liste des copies `suivi_epargne_backup_AAAA-MM.json` est dans la même fenêtre ; en choisir une recrée le fichier à partir d'elle ;
- **Repartir de zéro** : après une confirmation, un nouveau fichier **vide** est créé sur Drive, et la copie de l'appareil est **mise de côté 30 jours** (Paramètres, thème sauvegarde). C'est le dernier choix : ne le prenez qu'en ayant essayé les autres.

La **sauvegarde de secours chiffrée** (voir plus bas) ne se restaure pas depuis cette fenêtre : recréez d'abord le fichier par l'un des choix ci-dessus, puis restaurez-la dans Paramètres. Si la copie de l'appareil ne peut plus être lue (la clé qui la protégeait a disparu), la fenêtre le dit : prenez alors une copie mensuelle ou la sauvegarde de secours. Si la création du fichier échoue, rien n'est modifié : réessayez un peu plus tard.

## Export et import

Dans **Paramètres**, thème sauvegarde :

- **Exporter (JSON)** télécharge une copie complète de vos données (sans votre clé Gemini). L'Accueil vous le rappelle tous les trois mois.
- **Importer un fichier** remplace les données actuelles par celles du fichier, puis les enregistre sur Drive.

L'Accueil propose aussi un **Export CSV** de vos comptes, lisible dans un tableur.

## La sauvegarde de secours chiffrée

Une seconde copie, **hors de Google**, pour le jour où le fichier Drive serait abîmé ou supprimé. Elle est facultative et demande le serveur de Pécule (connexion durable).

**Comment ça marche.** Vos données sont **chiffrées sur votre appareil** avant de partir sur le serveur, avec une clé tirée d'un **code de secours** (28 caractères, du type `XXXX-XXXX-XXXX-XXXX-XXXX-XXXX-XXXX`). Ce code n'est envoyé nulle part et n'est enregistré nulle part : ni le serveur, ni son hébergeur, ni personne d'autre ne peut lire ces copies. Votre clé Gemini n'en fait pas partie.

### Activer

1. Dans **Paramètres**, thème sauvegarde, carte **Sauvegarde de secours chiffrée** : **Activer**.
2. Votre **code de secours** s'affiche, **une seule fois**. Copiez-le et rangez-le **hors de cet appareil** (gestionnaire de mots de passe, papier dans un endroit sûr).
3. Touchez **« Je l'ai mis en lieu sûr »** : une première copie part aussitôt.

Ensuite, une copie part **au plus une fois par semaine**, quand l'app est ouverte et que vos données ont changé. **Envoyer maintenant** force un envoi. Le serveur garde au plus **24 copies** (une par jour au plus) : les 7 plus récentes, une par semaine sur les 5 dernières semaines et une par mois sur les 12 derniers mois, pour qu'une série d'envois récents ne remplace jamais toutes les copies anciennes. Chacune est effacée d'elle-même au bout d'un an. La carte indique la date de la dernière copie. Si le dernier envoi date de plus de 30 jours, ou a échoué récemment, une tâche apparaît dans l'**À faire** de l'Accueil.

### Sur un autre appareil

Sur votre deuxième appareil, même carte : **« J'ai déjà un code de secours »**, puis saisissez le même code. Les deux appareils envoient alors des copies lisibles avec ce code.

### Restaurer

1. Sur n'importe quel appareil connecté : **Restaurer**.
2. Choisissez la **copie à restaurer** (par date), saisissez le **code de secours**, puis **Déchiffrer et restaurer**.
3. Le déchiffrement a lieu sur l'appareil. La copie passe les mêmes contrôles qu'un import de fichier, **remplace toutes vos données actuelles**, puis est enregistrée sur Drive. Exportez avant si vous avez un doute.

Majuscules, minuscules, tirets et espaces n'ont pas d'importance, et les confusions courantes (O et 0, I, L et 1) sont corrigées. Une faute de frappe est repérée avant tout essai.

### Code perdu

Sans le code, les copies sont **définitivement illisibles** : personne ne peut le retrouver, pas même l'auteur de Pécule. Vos données restent sur Drive. Pour repartir : **Désactiver** (les anciennes copies sont effacées), puis **Activer** pour obtenir un nouveau code.

### Désactiver

**Désactiver**, comme **Supprimer mes données serveur**, **programme** l'effacement des copies existantes **7 jours plus tard** : si quelqu'un prenait la main sur l'une de vos sessions, il ne pourrait pas les détruire sur-le-champ. Vos autres appareils reçoivent une alerte, l'app affiche l'effacement prévu à chaque ouverture, et vous pouvez l'**annuler** d'ici là. Retirer l'accès de Pécule depuis votre compte Google, en revanche, ne les efface pas (pour pouvoir encore restaurer après vous être reconnecté) ; elles s'effacent alors d'elles-mêmes au bout d'un an.

## Les conflits entre appareils

Si vous modifiez vos données sur deux appareils en même temps (téléphone et ordinateur, par exemple), Pécule s'en aperçoit et affiche : *« Vos données ont été modifiées sur un autre appareil. Choisissez la version à garder. »*

Une fenêtre **« Vos données ont changé sur un autre appareil »** compare les deux versions : date, type d'appareil, épargne totale, votre part et **principales différences**. Deux boutons :

- **Garder la version de cet appareil** : elle remplace celle de Drive ;
- **Garder la version de Drive** : les modifications de cet appareil sont remplacées.

**« Décider plus tard »** laisse le choix en attente : rien n'est écrasé. Pendant l'attente, les boutons disent ce qu'ils font (**« Envoi… »**, **« Chargement… »**).

**La version écartée n'est pas perdue** : elle est mise de côté, chiffrée, **30 jours** sur cet appareil. Retrouvez-la dans **Paramètres**, thème sauvegarde, **« Versions mises de côté »**. La déconnexion l'efface : exportez-la avant si vous voulez la garder plus longtemps. De même, une restauration (copie mensuelle, sauvegarde de secours, import) met d'abord vos données actuelles de côté, et un message **« Annuler »** permet de revenir en arrière.

Si deux fichiers de données existent sur votre Drive, une fenêtre similaire (**« Deux fichiers de données sur votre Drive »**) montre les différences et vous laisse choisir celui à garder ; l'autre est aussi mis de côté 30 jours.

**Que choisir ?** Gardez la version où vous avez fait les changements les plus importants. En cas de doute, regardez les différences affichées, ou faites d'abord un **Exporter (JSON)**.

Pour éviter les conflits, laissez une modification « partir » (indicateur **Sur Drive**) avant de passer à l'autre appareil.

## Reconnexion

- **Session expirée** : un bandeau propose **Se reconnecter**. Vos modifications faites entre-temps vous sont proposées après la reconnexion, au lieu d'être perdues.
- **La dernière sauvegarde a échoué** : touchez **Réessayer**.
- **Version plus récente** : si un autre appareil utilise une version plus récente de Pécule, l'app vous demande de **Mettre à jour** et n'enregistre rien d'ici là, pour ne rien abîmer.
