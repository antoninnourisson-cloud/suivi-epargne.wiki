Pécule est une application personnelle, mais les signalements, les idées et les corrections sont bienvenus. Cette page vous oriente ; les règles détaillées sont dans le dépôt.

## Signaler un bug ou proposer une idée

Ouvrez une [issue](https://github.com/antoninnourisson-cloud/suivi-epargne/issues/new/choose) et choisissez un modèle :

- **Bug** : quelque chose ne marche pas comme prévu ;
- **Idée** : une fonctionnalité ou une amélioration.

**Aucune donnée réelle** dans une issue, une capture ou un test : ni montants, ni fiche de paie, ni avis d'imposition. Utilisez le mode démo.

Une **faille de sécurité** ne se publie pas : suivez [SECURITY.md](https://github.com/antoninnourisson-cloud/suivi-epargne/blob/main/SECURITY.md) (signalement privé).

Pour tout le reste : [contact@pecule-app.com](mailto:contact@pecule-app.com). Les échanges autour du projet suivent le [code de conduite](https://github.com/antoninnourisson-cloud/suivi-epargne/blob/main/CODE_OF_CONDUCT.md) (Contributor Covenant 2.1).

Pour une fonctionnalité importante, discutons-en dans une issue avant d'écrire du code. Les pistes déjà prévues sont dans la [feuille de route (ROADMAP.md)](https://github.com/antoninnourisson-cloud/suivi-epargne/blob/main/ROADMAP.md).

## Lancer le projet en mode démo

Prérequis : Node.js 22 ou plus.

```bash
npm ci
npm run dev
```

Ouvrez ensuite <http://localhost:5173/?demo=1> : l'app se charge avec des données fictives, sans compte Google, et n'écrit rien sur Drive. Ce mode n'existe qu'en développement. Il permet aussi de répéter une restitution du capital parental sans risque.

Le reste (serveur local, configuration Google Cloud, déploiement) est dans le [README](https://github.com/antoninnourisson-cloud/suivi-epargne#démarrage-rapide) et le [README du serveur](https://github.com/antoninnourisson-cloud/suivi-epargne/blob/main/worker/README.md).

## Avant une pull request

Lisez [CONTRIBUTING.md](https://github.com/antoninnourisson-cloud/suivi-epargne/blob/main/CONTRIBUTING.md). En bref :

- une branche depuis `main` (`fix/…`, `feat/…`, `docs/…`) ;
- les vérifications de la CI passent en local : `npm run lint`, `npm run typecheck`, `npm run test:coverage` (tests et seuils de couverture), `npm run e2e` (tests de bout en bout Playwright, en mode démo) et `npm run build` ;
- un nouvel écran ou un nouveau parcours ajoute son test dans `e2e/` ;
- toute modification visible ajoute une entrée **en tête** de `src/changelog.ts` (elle alimente « Quoi de neuf » et les Releases) ;
- tout chiffre fiscal cite sa source officielle (service-public.gouv.fr, impots.gouv.fr, Légifrance) ;
- les textes de l'interface sont en français, vouvoient et évitent le jargon.

## Les invariants à ne pas casser

Ils sont listés, avec leurs raisons, dans [MAINTENANCE.md § 1](https://github.com/antoninnourisson-cloud/suivi-epargne/blob/main/MAINTENANCE.md#1-invariants-à-ne-pas-casser). Les plus importants :

- tout changement de solde passe par `src/lib/accountOps.ts`, et le total d'un compte est toujours la part propre plus la part des parents ;
- le capital des parents n'est jamais proposé comme source d'un retrait ;
- tout ce qui entre dans l'app passe par `migrate()` (`src/lib/schema.ts`), et les champs inconnus sont conservés ;
- seul `isSavingsFlow` décide de ce qui compte comme épargne ;
- la clé Gemini ne quitte jamais l'appareil.

MAINTENANCE.md couvre aussi la publication d'une mise à jour, le calendrier fiscal de l'année et les procédures en cas de panne.

## Pour aller plus loin

- [Architecture](Architecture) : vue d'ensemble en une page.
- Licence : [AGPL-3.0-or-later](https://github.com/antoninnourisson-cloud/suivi-epargne/blob/main/LICENSE). Le nom « Pécule » et le logo ne sont pas couverts : une version modifiée doit porter un autre nom.
