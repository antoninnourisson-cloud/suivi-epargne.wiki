Une vue d'ensemble pour qui veut lire le code. Le détail (schéma, routes du serveur, structure complète du dépôt) est dans le [README](https://github.com/antoninnourisson-cloud/suivi-epargne#architecture).

## Les morceaux

| Morceau | Rôle | Où |
|---|---|---|
| **L'app** | PWA React 19 + TypeScript + Vite + Tailwind 4, servie sur pecule-app.com par GitHub Pages. Tous les calculs se font dans le navigateur. | `src/` |
| **Google Drive** | Le stockage : un seul fichier JSON par utilisateur, `suivi_epargne.json`, avec la portée `drive.file`. Pas de base de données. | `src/services/googleDriveService.ts` |
| **Le serveur** (facultatif) | Un Cloudflare Worker : session Google persistante, notifications push quotidiennes, veille fiscale hebdomadaire avec Workers AI (pages publiques seulement), sauvegarde de secours chiffrée par l'app (illisible pour lui). Stockage KV. Sans lui, l'app marche entièrement dans le navigateur (session d'une heure, pas de notifications, veille par Gemini). | `worker/` ([README du serveur](https://github.com/antoninnourisson-cloud/suivi-epargne/blob/main/worker/README.md)) |
| **Le Worker des en-têtes** | `pecule-edge`, devant GitHub Pages sur pecule-app.com : ajoute les en-têtes de sécurité HTTP (HSTS, anti-iframe…), sans toucher au contenu. | `edge/` |

S'y ajoute **Gemini** (Google), appelé directement depuis le navigateur avec la clé de l'utilisateur, pour les fiches de paie, l'avis d'imposition et, en secours, la veille fiscale.

## Le trajet des données

1. Au chargement, l'app lit le fichier Drive et le fait passer par **`migrate()`** (`src/lib/schema.ts`), seule porte d'entrée de toute donnée (Drive, import, restauration, autre onglet, serveur).
2. L'état vit dans le hook **`usePortfolioData`** (`src/hooks/usePortfolioData.ts`) : écritures en série, contrôle de révision Drive avant d'écrire, vérification de l'historique après, quarantaine locale chiffrée des modifications non synchronisées, coordination entre onglets, mode hors ligne.
3. Une copie chiffrée (AES-GCM, clé non exportable) est gardée dans IndexedDB (`src/services/localVault.ts`).
4. Une fois par jour, le **cron du serveur** lit le fichier Drive en lecture seule, calcule les rappels avec **le même code que l'app** (`src/lib/`, `src/types.ts`, `src/constants.ts`) et envoie des notifications chiffrées (RFC 8291). Il ne garde aucune donnée financière.
5. Chaque lundi, un second cron relève les valeurs fiscales officielles (`worker/src/fiscalWatchJob.ts`) ; l'app compare ce relevé à ses paramètres (`src/hooks/useFiscalWatch.ts`, `src/lib/fiscalWatch.ts`).
6. Si la sauvegarde de secours est activée, l'app chiffre ses données (`src/lib/cloudBackupCrypto.ts`, `src/services/cloudBackup.ts`) avant de les envoyer au serveur.

## Où vivent les règles métier

Les écrans (`src/components/`) affichent et confirment ; les règles sont des **fonctions pures et testées** dans `src/lib/` :

| Sujet | Fichier |
|---|---|
| Seule voie de modification des soldes (part propre + part des parents) | `src/lib/accountOps.ts` |
| Opérations qui changent les soldes (ajout rapide, suppression, fiche de compte, restitution) et leur annulation exacte | `src/lib/commands/` |
| Ce qui compte comme épargne (`isSavingsFlow`) | `src/lib/finance/savings.ts` |
| Salaire, impôt, fiscalité du capital, intérêts (quinzaines), placement, plan de paie, dons, restitution | `src/lib/finance/` |
| Bons mois, série, jalons, point de paie, contrôle des fiches de paie | `src/lib/motivation.ts` |
| Simulateur « Et si… » | `src/lib/simulator.ts` |
| Alertes chiffrées en euros de « À faire » | `src/lib/alerts.ts` |
| Veille fiscale (propositions bornées et sourcées) | `src/lib/fiscalWatch.ts`, côté serveur `worker/src/fiscalWatchJob.ts` |
| Écriture Drive vérifiée (conflits entre appareils) | `src/lib/driveWriteCheck.ts` |
| Chiffrement de la sauvegarde de secours, code de secours | `src/lib/cloudBackupCrypto.ts` |
| LEP, agenda, projection, bilan annuel, préférences de notification | `src/lib/lep.ts`, `agenda.ts`, `projection.ts`, `yearReview.ts`, `notificationPrefs.ts` |
| Format du fichier, migrations, version du schéma | `src/lib/schema.ts` |
| Paramètres fiscaux par défaut (barème, plafonds) | `src/constants.ts` |
| Navigation (une ligne par écran) | `src/navigation.ts` |
| Historique des mises à jour | `src/changelog.ts` |

Les règles à ne pas casser sont dans [MAINTENANCE.md § 1](https://github.com/antoninnourisson-cloud/suivi-epargne/blob/main/MAINTENANCE.md#1-invariants-à-ne-pas-casser).

## Déploiement

Un push sur `main` lance les vérifications une seule fois (lint, types, tests et couverture, tests de bout en bout Playwright, build testé tel quel). Si tout passe, **trois parties partent ensemble** : l'app sur GitHub Pages, le serveur et le Worker des en-têtes, puis une Release est créée à partir du changelog. Pour revenir à une version précédente sans terminal, on relance le workflow « Déploiement » depuis la page GitHub en indiquant la version voulue (procédure : MAINTENANCE.md § 5). Une surveillance quotidienne vérifie le site, le serveur et le certificat, et ouvre une issue « panne » en cas de problème. Détails : [README, section Déploiement](https://github.com/antoninnourisson-cloud/suivi-epargne#déploiement) et [MAINTENANCE.md § 2](https://github.com/antoninnourisson-cloud/suivi-epargne/blob/main/MAINTENANCE.md#2-publier-une-mise-à-jour).

## Sécurité

Portée Google minimale (`drive.file`), CSP stricte sans script intégré, en-têtes de sécurité HTTP, jeton Google du serveur chiffré, sessions hachées et limitées dans le temps, liste blanche de comptes, clé Gemini propre à l'appareil, sauvegarde de secours chiffrée de bout en bout, CodeQL et Dependabot sur le dépôt. Voir le [README, section Sécurité](https://github.com/antoninnourisson-cloud/suivi-epargne#sécurité-et-confidentialité) et [SECURITY.md](https://github.com/antoninnourisson-cloud/suivi-epargne/blob/main/SECURITY.md).
