# Changelog

Tous les changements notables de ce projet sont consignés dans ce fichier.

Le format s'inspire de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/),
et le projet suit le [versionnage sémantique](https://semver.org/lang/fr/). En
phase `0.x`, des ruptures d'API peuvent survenir en *minor* (cf. GOUVERNANCE §6).

## [Non publié]

### Sécurité

- **Porte `cargo-deny` de la CI** (scan quotidien rouge depuis le 2026-12-03) :
  `pin-project-lite` **0.2.17 → 0.2.19** (0.2.14 à 0.2.18 retirées de
  crates.io ; 0.2.19 corrige des acceptations de syntaxe qui contournaient
  les contrôles `Drop` / `PinnedDrop` de la macro), `serde_json`
  **1.0.154 → 1.0.157** (RUSTSEC-2026-0649, RUSTSEC-2026-0650,
  RUSTSEC-2026-0659), `serde` / `serde_core` / `serde_derive`
  **1.0.229 → 1.0.230** (1.0.229 retirée) et `url` **2.5.8 → 2.5.9**
  (RUSTSEC-2026-0592 : `Url::origin()` déborde la pile sur des URL `blob:`
  imbriquées ; `form_urlencoded` 1.2.2 → 1.2.3, tiré par `url`). La 0650 est
  atteignable : `axum` 0.8 active `raw_value`, et l'adapter HTTP parse du
  JSON non fiable en `Value`. Bornes basses du workspace relevées à
  `serde_json = "1.0.157"` et `url = "2.5.9"`, héritées par la prochaine
  publication de `carbonfr-sdk` (la 0.3.0 sur crates.io exige encore
  `serde_json ^1.0.145`) et de `carbonfr-core`. Aucun changement d'API.

### Modifié

- **Libellés servis de la bande `low` de l'index** (`GET /v1/intensity/index`,
  [addendum ADR-0033 du 2026-11-01](docs/adr/0033-index-qualitatif-intensite.md)) :
  la description de la bande et la source de la borne 64,8 parlaient
  d'électricité « pleinement renouvelable » sans les conditions de l'article
  4 §2 du règlement délégué (UE) 2023/1184. Elles disent désormais que la
  bande reprend le **chiffre** du seuil (18 gCO₂eq/MJ × 3,6), pas la grandeur
  à laquelle il s'applique — intensité annuelle de la zone de dépôt calculée
  selon le règlement délégué (UE) 2023/1185, accords d'achat d'électricité
  renouvelable, corrélations temporelle et géographique —, et qu'une mesure
  `low` n'est jamais un constat d'éligibilité. Barème `index@1`, schéma et
  instantané OpenAPI inchangés ; fixture du SDK Rust alignée ; un test d'API
  garde les deux textes. **SemVer : patch** (texte libre de deux champs).

### CI

- **`cargo clippy --all-features`** dans le job `fmt + clippy` : le code sous
  feature (`stream` de `carbonfr-sdk`, que MSRV, semver, rustdoc et les
  tests compilaient déjà avec) est désormais linté ; commandes alignées dans
  README, CONTRIBUTING, GOUVERNANCE et `CLAUDE.md`. **Sonde Postgres en
  TCP** (`pg_isready -h 127.0.0.1`) dans le job `tests (avec PostgreSQL)`,
  comme les tests eux-mêmes, au lieu du socket Unix que sert déjà le serveur
  temporaire de l'init de l'image. Noms des 8 contrôles requis inchangés.
- **ADR-0030/0031, addenda 2026-11-02** : `cargo-semver-checks` reste en
  `--baseline-rev` sur le dernier tag de release (qui est la dernière version
  publiée) plutôt qu'en mode registre — choix assumé, documenté.

### Documentation

- **ADR-0007, addendum 2026-11-02 : l'item « site / doc / playground » est
  clos.** Le site vitrine statique (<https://carbon-fr.kovelt.fr>) est en
  ligne depuis le 2026-06-16 sur l'hébergement o2switch, sans SSG (pages
  servies telles quelles, dépôt séparé, synchronisation `rsync`) ; l'addendum
  du 2026-06-20 ne le mentionnait pas et l'ADR-0029 le disait « non
  concrétisé » (en-tête corrigé, addendum du même jour). Le site a été
  rafraîchi pour l'API 0.11.1 et redéployé le 2026-11-02 : playground à
  21 routes (dont `/v1/intensity/now/all`, `/v1/regions`,
  `/v1/intensity/index` et `?format=csv`), quickstart sur les crates publiées
  (`carbonfr-sdk`, `carbonfr-core`, `carbonfr-eligibility`) au lieu d'une
  crate `carbonfr-client` qui n'a jamais existé, horodatages en UTC,
  pré-rendus de la référence, du journal des versions et du registre ADR
  régénérés depuis les sources. README (feuille de route) et plan alignés ;
  la ligne « en attente d'un déclencheur » du plan disparaît. **SemVer :
  aucun** (documentation seule).

## [0.11.1] - 2026-11-02

Première publication de l'itération I10 du [plan](docs/plan-iterations.md) —
version *patch* (ADR-0019) : rien d'ajouté ni de retiré dans le contrat
`/v1`, aucune migration, aucune variable d'environnement nouvelle. Deux
correctifs de comportement ramènent l'API à son contrat documenté : la
**prévision servie depuis le cache** est ré-ancrée sur le `from` de chaque
requête (issue #161 — `from` = premier point, horizon couvert, créneaux de
`greenest-window`/`schedule`/`slots`/`below` jamais antérieurs à la requête,
verdict de `/v1/schedule?deadline=` indépendant des autres appelants du
quart d'heure) et les **horodatages `/v1` sont toujours rendus en UTC**
(`+02:00` reçu → `Z` renvoyé ; `400` hors des années 0000-9999, au lieu d'une
connexion coupée). Effets visibles pour un client : suffixe `Z` systématique,
créneaux de prévision décalés de moins de 15 min par rapport à la v0.11.0.
S'y ajoutent le `503` du plafond SSE journalisé en `warn`, quatre advisories
RustSec (`rustls-webpki`, `webpki-roots`, `webpki-root-certs`, `ctutils`) et
`tokio` 1.54.1 (1.54.0 retirée), les exemples et en-têtes de l'OpenAPI, le
test de parité SDK TS ↔ OpenAPI et les tests `stream` du SDK Rust en CI, le
rattrapage documentaire et ses addenda. L'instantané OpenAPI ne change que
par ses descriptions et exemples ; SDK TypeScript 0.5.0 et Rust 0.3.0
inchangés, non republiés ; `carbonfr-core` et `carbonfr-eligibility` sont
republiées en 0.11.1 (rustdoc seule : contrat du port `ForecastModel`). Au
déploiement Kovelt : image `0.11.1` épinglée, rien d'autre à changer dans le
compose ni le `.env`.

### Ajouté

- **OpenAPI : exemples et en-têtes** (PROD-API-6, plan I10) : un exemple de
  réponse `200` sur les quatre lectures les plus consultées
  (`/v1/intensity/now`, `/v1/mix`, `/v1/intensity/forecast`,
  `/v1/intensity/greenest-window`), tirés de réponses réelles du 2026-10-20
  (horodatages tels que servis, valeurs arrondies, paramètres cités dans la
  description), `now` et `forecast` portant l'`index` (ADR-0033) — Swagger UI
  les affiche pré-remplis ; deux tests les valident contre leur schéma (clés,
  types, enum, bornes, propriétés requises) et contre eux-mêmes (`index` =
  bande de la valeur, `count` = taille de `data`, parts du mix à 1). Les
  réponses et en-têtes posés par les middlewares, jusqu'ici absents du spec,
  sont documentés en lisant les constantes du code (`CACHEABLE_PATHS`,
  valeur du `Cache-Control`, noms des en-têtes de quota) :
  `Cache-Control: public, max-age=60` sur la réponse `200` des 23 lectures
  stables ; pour le tier hébergé (ADR-0015, opt-in), sur les 29 opérations
  `/v1` : `RateLimit-Limit`/`RateLimit-Remaining` sur chaque réponse `2xx`
  (posés sur toute réponse admise par le quota), et les réponses partagées
  `429` `rate_limited` (`RateLimit-*` + `Retry-After`) et `401`
  `unauthorized` (`WWW-Authenticate`) — jamais sur `/health*` ni sur un
  préflight. Un test d'intégration confronte la spec aux en-têtes réellement
  envoyés par un routeur au tier hébergé actif ; instantané régénéré. Les
  descriptions de `end` et du paramètre `window_minutes`
  (`/v1/intensity/greenest-window`), comme celles de `end` et de
  `duration_minutes` (`/v1/schedule`), précisent que la durée demandée est
  arrondie au quart d'heure supérieur (`window_minutes=20` → créneau de
  30 min) ; le code le fait depuis l'origine, deux tests l'épinglent
  (`/v1/intensity/greenest-window` ; `/v1/schedule`, avec et sans échéance),
  et la rustdoc de `carbonfr-sdk` (options) et de `carbonfr-core`
  (cas d'usage) dit la même chose.
  **SemVer : aucun** (documentation du contrat, aucun comportement modifié).
  Au passage, l'issue #161 (série prévue servie du cache : premier point ≠
  `from`) a été ouverte, puis corrigée (voir « Corrigé »).

### Modifié

- **`tokio` 1.54.0 → 1.54.1** (lockfile seul, aucune borne modifiée) : la
  1.54.0 (2026-10-19) a été **retirée de crates.io** (*yank*) le 2026-10-21
  pour une régression des timers (la 1.54.1 revient sur « remove the runtime
  handle from timers », tokio-rs/tokio#8692) ; `cargo-deny` refuse les
  versions retirées, et la porte CI était rouge sur toute PR depuis.
- Trace HTTP : le `503` du plafond de connexions SSE (reconnaissable à son
  `Retry-After`) n'est plus classé en défaillance par `TraceLayer` — il était
  journalisé en `error` à chaque client refusé, alors que c'est un refus de
  charge nominal, compté par `carbonfr_sse_connections_rejected_total`. Le
  handler le journalise désormais en `warn` (plafond et total des refus). Les
  autres 5xx, dont le 503 du délai de traitement, restent en `error`
  (classifieur `ExpectedOverloadAsSuccess`, testé unitairement).

### Corrigé

- **Prévision servie depuis le cache : série ré-ancrée sur le `from` de
  chaque requête** (issue #161). Le `CachedForecaster` (audit perf 2026-08)
  partage une série par quart d'heure, calculée pour le `from` exact du
  premier appelant du seau ; les requêtes suivantes du même seau la
  recevaient telle quelle : `from` différait du premier point (jusqu'à
  15 min, dans les deux sens, décalage horaire du premier appelant compris),
  la queue de l'horizon demandé manquait, un créneau de `greenest-window`,
  `schedule`, `schedule/slots` ou `below` pouvait commencer avant la requête,
  et une échéance de `/v1/schedule` était jugée depuis l'instant du premier
  appelant (faux positif reproduit en prod le 2026-10-21, requêtes dans la
  PR). La série en cache est désormais **translatée** sur le `from` de la
  requête (horodatages décalés de `from − from₀`, valeurs inchangées, rendue
  dans le décalage horaire de `from`, que la couche HTTP ramène en UTC — voir
  plus bas) : le contrat déjà documenté —
  `from` = premier point, `timestamp = from + k × 15 min`,
  `[from, from + horizon)` couvert, `start ≥ from` — redevient vrai à
  l'exécution. Effet visible : chaque requête reçoit la réponse qu'elle
  aurait sans cache — sur `/v1/schedule?deadline=`, le verdict ne dépend plus
  des autres requêtes du même quart d'heure (une échéance qui ne laisse pas la
  place au job depuis `from` répond `404`, comme sans cache, au lieu d'un
  créneau déjà entamé) ; les horodatages de `greenest-window` (overlay
  `?eligibility=` compris), `schedule/slots` et `below` peuvent se décaler de
  moins de 15 min par rapport à la v0.11.0. Hypothèse consignée dans la
  rustdoc : à historique égal, le modèle enrobé est invariant par translation
  dans le quart d'heure (vrai pour `climatology@1` et `acv-clim@1`,
  climatologie par créneau de semaine au pas de 15 min ; faux pour `gbdt@1`,
  non servi) — un `from` pile sur la borne du quart d'heure, dont la fenêtre
  d'historique diffère, a sa propre entrée de cache, et un test épingle que le
  pas servi est un multiple du seau. La rustdoc du port `ForecastModel`
  (`carbonfr-core`) énonce désormais ce contrat de série (doc seule). Sept
  tests unitaires (reproduction de l'issue à la nanoseconde, décalage
  négatif, décalage horaire, équivalence avec un calcul direct, créneau et
  échéance, entrée propre d'un `from` sur la grille, pas servi) et un test
  d'intégration HTTP qui vérifie aussi qu'un seul calcul a lieu. **SemVer :
  patch** — contrat `/v1`, instantané OpenAPI et SDK inchangés.
- `carbonfr-adapter-webhook` : trois liens rustdoc vers des items privés ou
  `#[cfg(test)]` faisaient échouer `cargo doc` strict sur tout le workspace
  (sans effet sur la CI, qui ne documente que les crates publiées) ; remplacés
  par de simples mentions de code.
- **Horodatages `/v1` : toujours en UTC, quel que soit le décalage fourni**.
  `parse_timestamp` conservait le décalage du texte reçu : un `from`/`to` en
  `+02:00` (`%2B02:00` dans la query) revenait tel quel dans l'écho de
  `/v1/intensity/date`, `/v1/intensity/stats`, `/v1/exchanges/date`,
  `/v1/weather/date`, `/v1/price/date` et `/v1/intensity/forecast`, et chaque
  point dérivé de `from` — `timestamp` de la prévision, `start`/`end` de
  `greenest-window` (et `timestamp` des créneaux de son overlay
  `?eligibility=`) et de `/v1/schedule`, `timestamp` de `/v1/schedule/slots`
  et de `/v1/intensity/below` — sortait lui aussi en `+02:00`, à côté de
  points de série en `Z` et contre l'en-tête de types du SDK TypeScript
  (« horodatages en RFC 3339 UTC ») et, pour `ForecastResponse.from`,
  `ForecastPointBody.timestamp` et `GreenestWindowResponse.start`, contre
  l'OpenAPI (« RFC 3339, UTC »). Les instants reçus (`from`, `to`,
  `deadline`) sont
  désormais ramenés en UTC dès la lecture du paramètre : l'instant ne change
  pas, seule sa représentation (`+02:00` → `Z`). Un instant qui, une fois en
  UTC, sort des années 0000-9999 répond `400`. Au-delà (fin du 31 décembre
  9999 avec un décalage négatif), `checked_to_offset` évite une panique de
  `to_offset`, que la v0.11.0 déclenchait déjà avec Postgres : l'instant
  passait `parse_timestamp`, puis l'encodage sqlx de la borne
  (`to_offset(UTC)`) paniquait et la connexion était coupée sans réponse HTTP.
  En deçà (début du 1er janvier 0000 avec un décalage positif), l'an -1 ne
  s'écrit pas en RFC 3339 et l'écho, désormais en UTC, échouerait en `500` :
  ces instants, jusqu'ici acceptés (`/v1/intensity/date` répondait `200`,
  série vide, écho dans le décalage reçu), sont désormais refusés. Trois tests
  d'intégration. **SemVer :
  patch** — le comportement rejoint le contrat déjà documenté ; instantané
  OpenAPI, SDK et crates publiées inchangés. Un client qui comparait l'écho au
  texte envoyé, décalage compris, ou qui lisait l'heure locale dans les
  horodatages renvoyés, doit comparer des instants (ou les reconvertir dans
  son fuseau).

### Sécurité

- **`ctutils` 0.4.2 → 0.4.7 sur l'advisory RustSec RUSTSEC-2026-0385**
  (publiée le 2026-10-23 ; porte `cargo-deny` de la CI rouge sur `main` à
  chaque run planifié depuis ce jour — issue #169 — et sur toute PR) : avant
  la 0.4.4, les fonctions `const fn` de génération de masque de
  `ctutils::Choice` (et les comparaisons `u128` sur cibles 32 bits)
  pouvaient compiler en un **branchement dépendant du secret**, donc fuir
  par canal temporel ; la 0.4.4 passe par `black_box` (vérifié par BINSEC).
  **Exposition réelle de carbon-fr : limitée** — `ctutils` n'est tiré que par
  `digest` 0.11, c'est-à-dire la génération RustCrypto « 0.11 » de
  `sqlx-postgres` 0.9 (`hmac`/`hkdf`/`md-5`/`sha2` 0.11 : authentification
  SCRAM-SHA-256 à l'ouverture des connexions Postgres, entre le conteneur
  de l'API et sa base sur le réseau Docker interne) ; les signatures HMAC
  des webhooks (`sha2` 0.10.9 → `digest` 0.10, `carbonfr-core` et
  adaptateur HTTP) ne passent pas par `ctutils`. Montée imposée par la porte
  CI, `cargo update -p ctutils` seul ; aucun changement d'API ni de borne
  dans `Cargo.toml`.

- **`rustls-webpki`, `webpki-roots` et `webpki-root-certs` mis à jour sur trois
  advisories RustSec** publiées le 2026-10-20 (porte `cargo-deny` de la CI,
  rouge sur toute PR à partir de ce jour) : RUSTSEC-2026-0382 (`rustls-webpki`
  0.103.15 → **0.103.16** : la vérification de chemin pouvait accepter des
  intermédiaires emSign retirés de confiance, dont les clés privées sont
  désormais connues ; la 0.103.16 rejette les chemins contenant ces clés),
  RUSTSEC-2026-0381 (`webpki-roots` 1.0.7 → **1.0.10**) et RUSTSEC-2026-0383
  (`webpki-root-certs` 1.0.9 → **1.0.10**) : les racines embarquées
  contenaient `emSign ECC Root CA - G3`, qui ouvrait ces chemins ; la 1.0.10
  retire cette racine. **Exposition réelle de carbon-fr : limitée** —
  `rustls-webpki` est sur le chemin de tous les clients TLS (`reqwest` des
  adapters ODRÉ/ENTSO-E/météo/webhook et du SDK Rust, via
  `rustls-platform-verifier` et le magasin système) ; `webpki-roots` n'est
  tiré que par `sqlx-core` (racines embarquées d'une connexion Postgres TLS,
  que le déploiement n'utilise pas) ; `webpki-root-certs` reste dans le
  lockfile sans être résolu dans aucun jeu de features. Montée imposée par la
  porte CI ; aucun changement d'API ni de borne dans `Cargo.toml`.

### SDK TypeScript

- **Test de parité SDK TS ↔ OpenAPI** (DX-3, plan I10, ADR-0032) :
  `sdk/typescript/test/parity.test.mjs`, symétrique de
  `crates/sdk/tests/parity.rs`, lu par le job CI `sdk-typescript` à chaque
  run — une table `operationId → méthode` vérifiée contre
  `crates/adapter-http/tests/openapi.snapshot.json` dans les deux sens (29
  opérations couvertes, `health`/`health_ready` exclues), chaque méthode du
  client attribuée à une opération ou déclarée utilitaire (`get`, `request`,
  `buildUrl`, `authHeaders`), et le chemin + la méthode HTTP de chaque méthode
  REST vérifiés par un `fetch` injecté, sans réseau. Une route ajoutée côté
  serveur sans méthode SDK, une route renommée ou une méthode mal routée font
  désormais échouer la CI (la dérive constatée à la sortie de la 0.2.0).
  Aucun changement du SDK publié.

### CI

- **Tests de la feature `stream` du SDK Rust joués par la CI** : la
  feature est désactivée par défaut et aucun autre membre du workspace ne
  dépend de `carbonfr-sdk`, si bien que `cargo test --workspace` ne
  compilait pas `crates/sdk/src/stream.rs` — ses 7 tests (backoff, `index`
  optionnel et, contre un serveur `axum` local sur 127.0.0.1 sans réseau,
  keep-alive, reconnexion sur coupure et sur délai de lecture, reconnexion
  désactivée) n'étaient joués par aucun job. Le job `tests (avec PostgreSQL)`
  gagne une étape `cargo test -p carbonfr-sdk --all-features` ; nom du job et
  checks requis du *ruleset* inchangés. `CONTRIBUTING.md` (« Tests
  d'intégration », « Crates publiées / publiables ») et `GOUVERNANCE.md` §5
  décrivent désormais cette étape. **SemVer : aucun** (CI et documentation,
  aucun fichier de la crate touché).
- **Commentaires de `ci.yml` et description de la CI réalignés** (reliquats
  de la PR #168) : sept commentaires périmés ou imprécis de `ci.yml`
  corrigés (job semver qui couvre bien `carbonfr-sdk`, SDK publié depuis I6,
  `cargo test` qui compile les exemples, tests `node:test` du SDK TS dont la
  parité OpenAPI, limite du health-check PostgreSQL, trois familles de tests
  live, permissions du job d'alerte) ; `GOUVERNANCE.md` §5, `deny.toml` et
  le gabarit de PR citent la commande de la CI (`cargo deny --all-features
  --workspace check`), `GOUVERNANCE.md` les tests `node:test` du job
  `sdk-typescript` ; commentaire caduc de `release-rust-sdk.yml` daté.
  **SemVer : aucun** (commentaires et documentation).

### Documentation

- **Rattrapage documentaire** (DOCS-7, DX-7, plan I10) : `README.md`
  §Feuille de route et `docs/ARCHITECTURE.md` §8 gagnent la phase 7
  « Fiabilité & écosystème Rust » (v0.7.0 → v0.11.0, puis `main` : audit
  2026-08, fenêtre glissante et auto-réparation, quota ODRÉ réel, plafond SSE
  et délais, compression, crates.io et SDK Rust, montées
  `utoipa`/`reqwest`/`sqlx`, API groupée, index qualitatif, export CSV,
  parité SDK ↔ OpenAPI, gouvernance) ; `CONTRIBUTING.md` : section « Tests
  d'intégration » (Postgres piloté par `DATABASE_URL` — sans elle les tests
  s'auto-sautent en vert —, PostgreSQL jetable configuré comme le service du
  job CI, rôle `anonymous` de `sqlx` sans utilisateur dans l'URL, sonde TCP
  avant les tests, tests live ODRÉ/ENTSO-E/Open-Meteo en `--ignored`, tests
  `stream` du SDK Rust à lancer avec leur feature). Les chiffres énumérés
  ci-après ont été revérifiés contre le code : le quota ODRÉ est compté
  **par jeu de données** (le régional consomme ≈ 70 % de ses 50 000
  appels/mois, et non « 80 % » d'un quota unique ; quatre jauges
  `carbonfr_odre_quota_*`), `IngestRecent` a remplacé `IngestLatest` dans le
  poller (0.9.5), l'historique consolidé est au pas de 30 min et n'entre en
  base que par `backfill`, l'upsert écrase à millésime « supérieur ou égal »,
  index réels de `measurement`, partitionnement tranché en I7 (148 Mo
  mesurés, 221 Mo après le comblement régional), prérequis Rust (1.94 pour
  le serveur via `sqlx` 0.9, MSRV 1.88 des crates publiées), 10 semaines
  d'historique pour la prévision, `version=2` acceptée par quatre lectures
  d'intensité seulement (`/factors` sert aussi la table `@2`), `index` dans
  l'exemple du parcours local, `carbonfr-sdk` 0.3.0, noms exacts des
  contrôles CI, `cargo deny --all-features --workspace check`, URL canonique
  RTE, jeu régional consolidé dans les sources, `CARBONFR_BACKFILL_SCOPE`
  (`all` ajoute les régions, `regional` les rapatrie seules), site vitrine
  statique en ligne (<https://carbon-fr.kovelt.fr>, playground à rafraîchir) ;
  aucune « élection de leader » du poller (déploiement mono-instance).
  `CLAUDE.md`, `bruno/README.md` et `bruno/forecast.bru` alignés sur les
  mêmes faits.
- **Reliquats documentaires d'I10** (signalés par la PR #168 et le
  2026-10-22, chacun vérifié contre le code puis réfuté le 2026-11-01) :
  **brief du ruleset de `main`** (`docs/brief-claude-code-ruleset-main.md`) —
  l'état déclaratif cible, le bloc JSON de mise en œuvre et les contrôles de
  *Vérification* en étaient restés à **5** status checks requis, alors que le
  ruleset réel et `.github/ruleset-main-phaseA.json` en exigent **8** depuis
  le 2026-09-24 (recopier ce bloc au lieu de passer le fichier par `--input`
  risquait de ramener le ruleset à 5 checks) : alignés sur les 8, neuvième
  job de `ci.yml` (alerte du scan planifié, non requis) signalé, relecture du
  ruleset réel datée du 2026-11-01 (lectures seules de l'API ; deux
  paramètres réels de la règle `pull_request` absents du fichier consignés),
  ADR-0027 complété d'un addendum (« tous les jobs » = les 8 jobs de
  contrôle) ; **docstring de `crates/adapter-postgres/tests/pg.rs`** —
  l'exemple `DATABASE_URL` porte l'utilisateur et le mot de passe du service
  de la CI (sans utilisateur, `sqlx` 0.9 se connecte sous le rôle `anonymous`
  et le test n'affiche qu'un message générique), les tests sautés comptent
  comme réussis, renvoi à la section « Tests d'intégration » de
  `CONTRIBUTING.md` ; **quota ODRÉ par jeu dans les ADR** — addenda du
  2026-11-01 aux ADR-0003 et ADR-0010 : leurs « ~80 % du quota » de septembre
  rapportaient à un plafond unique les appels de deux jeux ; recompté sur le
  poller, ≈ 70 % pour `eco2mix-regional-tr` (1 152 appels/jour) et ≈ 12 %
  pour `eco2mix-national-tr` (192/jour), plus un export par jour et par jeu
  pour l'auto-réparation ; décisions inchangées, commentaire de
  `spawn_poller` aligné ; **ADR-0033, addendum 2026-11-01** — la borne 64,8 de
  la bande `low` reprend le seuil de 18 gCO₂eq/MJ de l'article 4 §2 du
  règlement délégué (UE) 2023/1184, et non un seuil de la couche éligibilité
  (ADR-0025/0026 ne retiennent que le paragraphe 1 : 90 % de renouvelable) ;
  ce seuil exige aussi des accords d'achat d'électricité renouvelable et les
  corrélations temporelle et géographique, et porte sur l'intensité annuelle
  de la zone de dépôt calculée selon le règlement délégué (UE) 2023/1185, pas
  sur une mesure carbon-fr : une bande `low` n'est pas un constat
  d'éligibilité RFNBO ; barème `index@1` inchangé ; **ADR-0003, addendum
  2026-11-01** — l'heure répétée du passage à l'heure d'hiver est absente de
  la source (ODRÉ ne publie qu'une occurrence : 92 points au lieu de 96 le
  2026-10-25, même trou dans le consolidé du 2025-10-26), assumé sans
  interpolation ni correctif d'ingestion ; **ADR-0014, addendum 2026-11-01** —
  la borne effective de `/v1/schedule` est `deadline − ⌈duration/15 min⌉ ×
  15 min`, non `deadline − duration` ; **`docs/roadmap-hydrogene.md`** —
  veille du 2026-11-01 (deux actes délégués RFNBO planifiés sur *Have your
  say*, adoption visée T4 2026, aucun texte ; CELLAR : aucun nouvel acte ne
  modifie 2023/1184 depuis 2024/1408 (terminologique) ; H3 reste bloqué) ;
  **`CLAUDE.md`** (I9 close, échéances
  vérifiées, correctif #161 livré, tests live des trois adapters) et
  **`deploy/README.md`** (exemples `X.Y.Z` au lieu de `0.3.2`). Le site
  vitrine (rafraîchissement, puis addendum de clôture de l'ADR-0007) reste en
  attente de la décision produit. **SemVer : aucun**.

## [0.11.0] - 2026-10-20

Clôture côté code de l'itération I9 du [plan](docs/plan-iterations.md) —
**ce qui différencie carbon-fr** : l'**index qualitatif d'intensité** `index`
(PROD-API-1, [ADR-0033](docs/adr/0033-index-qualitatif-intensite.md),
catalogue `GET /v1/intensity/index`), l'**export CSV** de l'historique
(PROD-API-3), la **compression** gzip/brotli des réponses (PERF-1), le
**repli** de la carte `/hydrogene` quand le flux SSE est refusé, le parcours
local documenté (DX-1), l'environnement Bruno « Production » (DX-5) et la
**reconnexion automatique** du SDK TypeScript (DX-2) ; plus le défaut de
`CARBONFR_HEADER_READ_TIMEOUT_SECS` relevé à 180 s et la limite de
descripteurs documentée. Version *minor* (champ `index` et route
`/v1/intensity/index` ajoutés, ADR-0019), aucune migration, rien de retiré
ni de modifié dans le contrat `/v1` : `index` est additif sur `now`,
`now/all`, `date` (JSON et dernière colonne du CSV), `forecast` et le flux ;
le CSV et la compression sont des réponses nouvelles, négociées par en-tête
(`Accept`, `Accept-Encoding`) ou par `?format=csv`. `carbonfr-core` ne gagne
que des ajouts compatibles (`IntensityIndex`, barème `index@1`), vérifiés par
`cargo-semver-checks` en CI ; elle est republiée en 0.11.0 avec
`carbonfr-eligibility`. SDK : TypeScript **0.5.0** (tag `sdk-v0.5.0` ; cumule
la reconnexion de la 0.4.0 et l'index) et Rust **0.3.0** (tag
`rust-sdk-v0.3.0`) — leur `intensityIndex()`/`intensity_index()` répond 404
face à un serveur ≤ 0.10, et `index` y est optionnel. Au déploiement Kovelt :
poser `ulimits: nofile` (soft 65 536, hard 524 288) dans le compose de prod —
le conteneur démarre à 1 024 descripteurs, sous `CARBONFR_MAX_CONNECTIONS`
10 000 — ; la valeur explicite `CARBONFR_HEADER_READ_TIMEOUT_SECS=120` y
reste (derrière Traefik).

### Ajouté

- **Index qualitatif d'intensité `index`** (PROD-API-1, plan I9, ADR-0033) :
  une lecture à cinq bandes (`very-low`, `low`, `moderate`, `high`,
  `very-high`) de l'intensité, sur un barème **absolu et unique** pour toutes
  les méthodologies et toutes les régions, bornes basses incluses et hautes
  exclues. Domaine : type `IntensityIndex` `#[non_exhaustive]` dans
  `carbonfr-core`, barème `index@1` en constante de domaine
  `THRESHOLDS_V1 = [20, 64.8, 100, 200]` (gCO₂eq/kWh ; sources : facteurs ACV
  ADEME, seuil RFNBO 18 gCO₂eq/MJ × 3,6, seuil de la taxonomie européenne,
  demi-facteur gaz), calcul pur, **jamais stocké** — dérivé à la projection,
  sans migration, et un futur `index@2` se servirait sur tout l'historique.
  API : champ `index` sur `/v1/intensity/now`, sur chaque entrée de
  `/v1/intensity/now/all`, sur chaque point de `/v1/intensity/date` (JSON, et
  **colonne `index` ajoutée en dernière position du CSV**, après `vintage` :
  les sept premières colonnes ne bougent pas), sur chaque point de
  `/v1/intensity/forecast` (calculé sur `expected`) et sur chaque événement
  SSE de `/v1/intensity/stream` ; pas sur `/v1/intensity/stats` (l'index
  d'une moyenne n'est pas la moyenne des index) ni sur
  `/v1/intensity/greenest-window`. Nouveau catalogue
  **`GET /v1/intensity/index`** : `version`, `unit`, cinq bandes (`label`,
  `min`, `max`, `description`), quatre bornes (`value`, `below`, `above`,
  `source`, `url`), une `note` sur les limites de lecture et la `source` ;
  `Cache-Control: public, max-age=60` comme les autres catalogues. OpenAPI :
  enum `IntensityIndexLabel`, schémas `IntensityIndexResponse`, `IndexBand` et
  `IndexThreshold`, nouvelle route, instantané régénéré. Carte `/hydrogene` :
  légende lue dans le catalogue au chargement (plus de classes codées en dur
  `25 · 45 · 70 · 100` ; repli sur les bornes d'`index@1` si le catalogue est
  injoignable), couleur de chaque région par l'`index` servi, bande du
  national dans le bandeau. Requête Bruno `intensity-index.bru`.
  **SemVer : minor** (v0.11.0 — champ et route ajoutés, ADR-0019).
- **Compression HTTP des réponses** (PERF-1, plan I9) : gzip ou brotli selon
  `Accept-Encoding`, par `tower_http::compression::CompressionLayer` posée au
  plus près des handlers, niveau explicite 4 (le défaut brotli, qualité 11,
  coûte plusieurs secondes par Mo). Mesure de prod du 2026-09-26 :
  `/v1/intensity/date` sur un an = 1,6 Mo en clair, ÷22 en gzip, et ni
  Traefik ni l'API ne compressaient. Jamais appliquée au flux SSE
  `/v1/intensity/stream` (`text/event-stream` exclu par le prédicat, test de
  bout en bout sur la première trame) ni aux corps < 32 octets ;
  `Vary: accept-encoding` posé. Nouvelles crates dans l'arbre : `brotli`,
  `brotli-decompressor`, `alloc-no-stdlib`, `alloc-stdlib` (BSD-3-Clause/MIT,
  `cargo deny` vert). **SemVer : patch.**
- **Export CSV de l'historique** (PROD-API-3, plan I9) :
  `GET /v1/intensity/date` répond en CSV avec `?format=csv` ou l'en-tête
  `Accept: text/csv`. `format` prime sur `Accept`, `format=json` force le
  JSON, toute autre valeur répond 400 `bad_request`. Réponse 200
  `text/csv; charset=utf-8` servie en pièce jointe (`Content-Disposition`
  `attachment; filename="carbon-fr_intensity_<région>_<from>_<to>.csv"`,
  bornes en UTC compactes), écrite **en flux** par paquets de 256 lignes —
  le CSV n'est jamais construit en entier —, colonnes
  `timestamp,intensity,unit,region,methodology,methodology_version,vintage`
  (+ `index` en dernière colonne, cf. « Index qualitatif » ci-dessus),
  séparateur `,`, fin de ligne `\n`, mêmes valeurs que `data` en JSON ;
  `methodology_version` (entier, propre au CSV) distingue `acv-ademe` 1
  (production) de 2 (consommation) et vaut 1 pour `rte-direct`. Une plage
  sans mesure donne l'en-tête seul. Les erreurs (400, 404, 5xx) restent en
  `application/problem+json` même quand le CSV est demandé. Sans `format` ni
  `Accept: text/csv`, le JSON est inchangé (aucun changement de schéma) ; les
  réponses 200 de la route portent désormais `Vary: Accept`. Plafonds
  inchangés (366 j ; 92 j en `acv-ademe@2`). Un `format` inconnu, jusqu'ici
  ignoré, est désormais refusé en 400. OpenAPI : second type de contenu
  `text/csv` sur la réponse 200 et paramètre `format` (enum `json`/`csv`).
  Requête Bruno ajoutée. **SemVer : patch** (ajout rétro-compatible).

### Modifié

- Défaut de `CARBONFR_HEADER_READ_TIMEOUT_SECS` relevé de 30 s à **180 s**
  (revue de release du 2026-10-19, plan I9) : 30 s passait sous les délais
  d'inactivité des pools amont courants (Traefik 90 s, Caddy 2 min, `reqwest`
  et Go 90 s) — un auto-hébergeur gardant le défaut s'exposait à des `502`
  intermittents sur les POST (`/v1/stats/visit`, webhooks) quand le serveur
  fermait une connexion de pool que le proxy réutilisait. Le délai reste
  borné face à un client lent sur ses en-têtes ; la prod Kovelt garde sa
  valeur explicite de 120 s. `.env.example`, `deploy/Caddyfile` (keepalive
  amont) et `deploy/README.md` alignés. **SemVer : patch.**
- **`/hydrogene` : repli en polling quand le flux SSE est refusé** (plan I9).
  Au plafond de connexions (`CARBONFR_SSE_MAX_CONNECTIONS`) le serveur répond
  `503` + `Retry-After` ; un `EventSource` natif passe alors en `CLOSED` et ne
  reconnecte jamais : la carte restait figée. La page détecte ce cas
  (`readyState === EventSource.CLOSED`) et, toutes les 60 s, interroge
  `/v1/intensity/now` (bandeau : le national reste en `rte-direct`, comme
  avec le flux) et `/v1/intensity/now/all?methodology=acv-ademe` (couleurs
  régionales ; carte redessinée seulement si une valeur change), indicateur
  « live » éteint et infobulle « actualisée chaque minute ». Elle retente
  d'ouvrir le flux toutes les 5 min et arrête le polling dès qu'il s'ouvre
  (jamais deux timers). Une coupure réseau ordinaire (`CONNECTING`) reste
  gérée par le navigateur seul. Test de présence du mécanisme ; comportement
  vérifié dans Chromium 155 (plafond atteint puis libéré, coupure simulée,
  `EventSource` absent).
  **SemVer : patch.**

### Corrigé

- Collection Bruno : 10 requêtes sur 46 (`schedule`, `schedule-slots`,
  `intensity-below`, `factors-acv-ademe`, `price-date`, les trois
  `*-consumption`, `error-factors-rte-direct`,
  `error-cost-reference-source`) imbriquaient un bloc `query { }` dans
  `get { }` — syntaxe invalide, ignorée par le Bruno CLI récent (« Skipping
  invalid file ») : réécrites en bloc `params:query { }` séparé, comme les
  36 autres.

### SDK TypeScript

- **`@carbon-fr/sdk` 0.4.0** (DX-2, publication npm par le tag `sdk-v0.4.0`
  après merge) : `stream()` se **reconnecte automatiquement**, en parité avec
  le SDK Rust, au lieu de s'arrêter en silence à la première coupure.
  Fermeture du flux par le serveur, erreur de transport, délai d'inactivité
  dépassé (aucun octet reçu, keep-alive compris ; il borne aussi l'attente
  des en-têtes) ou réponse `408`/`429`/`5xx` — dont le `503` du plafond de
  connexions SSE, `Retry-After` non lu — relancent une connexion après un
  backoff exponentiel (×2, plafonné, remis au délai initial dès qu'une
  connexion aboutit), sans limite de tentatives ni erreur intermédiaire.
  Pas de `Last-Event-ID` : des événements peuvent être perdus pendant une
  coupure (documenté).
- **Options** (type exporté `StreamOptions` ; appel sans option inchangé) :
  `idleTimeoutMs` (défaut `DEFAULT_IDLE_TIMEOUT_MS`, 45 000) et `reconnect`
  — `false`, ou une `ReconnectPolicy` `{ initialBackoffMs, maxBackoffMs }`
  (défauts `DEFAULT_INITIAL_BACKOFF_MS`, 1 000, et `DEFAULT_MAX_BACKOFF_MS`,
  30 000). Une durée nulle, négative ou `NaN` lève une `RangeError`.
- **Écart assumé avec le SDK Rust** : les autres 4xx (clé ou paramètre
  invalide) lèvent aussitôt une `CarbonFrError`, sans rejouer — erreur de
  configuration, pas panne passagère ; le Rust rejoue toute réponse.
- **Changements de comportement** : aborter le `signal` termine désormais la
  boucle proprement, sans exception, même pendant un backoff ou une lecture
  bloquée (l'`AbortError` remontait à l'appelant en 0.3.0) ; un `break` ferme
  la connexion. Avec `reconnect: false`, une fermeture serveur termine la
  boucle et une erreur de transport ou HTTP est levée, comme en 0.3.0 ; le
  délai d'inactivité y lève une `DOMException` nommée `TimeoutError`.
- **Tests** : premiers tests du SDK TS, `node:test` sans dépendance (31 cas,
  ~1,5 s, serveur `node:http` local) — réception et keep-alive, reconnexion
  (fermeture, transport, inactivité, en-têtes), statuts rejoués ou levés,
  arrêt, reconnexion désactivée, options. `npm test` (build puis
  `node --test`) ; nouvelle étape « Tests (node:test) » du job CI du SDK.
- **`@carbon-fr/sdk` 0.5.0** (publication npm par le tag `sdk-v0.5.0`) : type
  `IntensityIndex`, champ optionnel `index?` sur `IntensityResponse`,
  `HistoryPoint`, `ForecastPoint` et `StreamEvent` (absent face à un serveur
  ≤ 0.10), méthode `intensityIndex()` et types `IntensityIndexResponse`,
  `IndexBand` et `IndexThreshold` ; README à jour.

### SDK Rust

- **`carbonfr-sdk` 0.3.0** (tag `rust-sdk-v0.3.0` ; ADR-0030 §3 : un champ
  public ajouté sur des structs à champs publics = *minor*) : enum ouvert
  `IntensityIndex` (`#[non_exhaustive]` + `Other` : un libellé inconnu n'est
  jamais rejeté), champ `index: Option<IntensityIndex>` (`#[serde(default)]`)
  sur `IntensityResponse`, `HistoryPoint`, `ForecastPointBody` et
  `IntensityEvent`, méthode `intensity_index()`, DTO du catalogue ; parité
  29 opérations `/v1` (test `parity.rs`).

### CI

- `release-sdk.yml` (publication npm sur tag `sdk-v*`) : les tests
  `node:test` du SDK TypeScript (0.4.0) tournent avant `npm publish`, même
  commande que le job CI.

### Documentation

- Limite de descripteurs de fichiers (constat du déploiement du 2026-10-19) :
  `deploy/README.md` §2 documente `ulimits: nofile` (soft 65 536) pour le
  service compose — le conteneur démarre à 1 024, sous
  `CARBONFR_MAX_CONNECTIONS` 10 000 —, `deploy/carbonfr.service` pose
  `LimitNOFILE=65536`, l'exemple `docker run` du README passe
  `--ulimit nofile`, la docstring de `bin/server` le rappelle. Reste à poser
  dans le compose de prod au prochain déploiement.
- Plan : itération I8 close après le déploiement de la v0.10.0 sur Kovelt le
  2026-10-19 (mesures du déploiement, PROD-4 rejoué : 8 règles d'alerte) ;
  nouvel item I9 sur la limite de descripteurs du conteneur (`ulimit -n`
  soft 1 024 face à `CARBONFR_MAX_CONNECTIONS` 10 000).
- README : sous-section « Lancer l'API en local » (DX-1, plan I9) —
  PostgreSQL jetable via `podman`/`docker`, `DATABASE_URL` et
  `CARBONFR_VISIT_SALT` minimaux, `cargo run -p server`, sondes `curl`,
  premières données du poller, `backfill`, pas de `.env` chargé
  automatiquement. Parcours rejoué de bout en bout, PostgreSQL froid compris
  (le serveur retente sa connexion tant que la base démarre) ; le renvoi de
  `bruno/README.md`, qui visait une section inexistante, y mène enfin.
- Bruno : environnement `Production` (`bruno/environments/Production.bru`,
  `baseUrl: https://carbon-fr-api.kovelt.fr`, DX-5, plan I9), documenté dans
  `bruno/README.md` (`bru run --env Production`) avec l'avertissement sur la
  limite de débit anonyme et sur les requêtes qui écrivent (visite, webhooks).
- ADR-0014, addendum 2026-10-20 : le SDK TypeScript 0.4.0 reconnecte (DX-2),
  ce qui date la raison « couperait le SDK TS » donnée à « pas de durée de
  vie maximale » et le dernier point des « Comportements clients » ; repli de
  la carte `/hydrogene` mentionné. Doc du crate `carbonfr-sdk` : parité avec
  les **28** opérations du SDK TypeScript **0.3.0** (27 méthodes REST + SSE),
  au lieu de « 26 … 0.2.0 ».
- ADR-0033 (accepté le 2026-10-20) : index qualitatif d'intensité `index` (very-low →
  very-high), cinq bandes absolues à seuils sourcés (20 · 64,8 · 100 ·
  200 gCO₂eq/kWh : facteurs ADEME, RFNBO 18 gCO₂eq/MJ, taxonomie 100 g,
  demi-facteur gaz), un seul barème pour toutes les méthodes et régions,
  catalogue `GET /v1/intensity/index`, carte `/hydrogene` alignée — avec
  les distributions nationales 2023-2026 et régionales 2025-2026 à l'appui ;
  les quatre points de la proposition (seuils, libellés, catalogue, carte)
  retenus tels quels par Morgan le 2026-10-20, implémentation à suivre
  (plan I9, PROD-API-1).
- ADR-0033 passé à *Accepté, implémenté* ; ADR-0029, addendum 2026-10-20
  (légende de la carte `/hydrogene` alignée sur l'index) ; README : ligne
  `GET /v1/intensity/index` du tableau « Fonctionnalités », paragraphe
  « Index qualitatif » (barème, sources, limites), exemple de réponse et
  en-tête CSV mis à jour ; `CLAUDE.md` (repère d'implémentation) ; plan I9 :
  item PROD-API-1 coché.

## [0.10.0] - 2026-10-19

Clôture côté code de l'itération I8 du [plan](docs/plan-iterations.md),
après la livraison intermédiaire 0.9.6 : les **petites victoires API
additives** (PROD-API-2/4/5 : `/v1/intensity/now/all`, parts dans `/v1/mix`,
`/v1/regions`, `region` en enum dans l'OpenAPI), **plafonner les connexions
SSE concurrentes + timeouts HTTP entrants** (SEC-1, PERF-2, SEC-4), la
**gouvernance remise à niveau** (DOCS-1, DOCS-2) et `rustls` 0.23.46 sur
quatre advisories RustSec (sans exposition réelle — voir Sécurité). Version
*minor* (deux routes nouvelles = fonctionnalité ajoutée, SemVer), aucune
migration. `carbonfr-core` ne gagne que des ajouts compatibles (méthode de
port `IntensityRepository::latest_all` à corps par défaut,
`GetCurrentIntensity::execute_all`, `mix_shares` public), vérifiés par
`cargo-semver-checks` en CI ; elle est republiée en 0.10.0 avec
`carbonfr-eligibility`. Contrat `/v1` : deux routes et un champ (`shares`,
tableau racine de `/v1/mix`) ajoutés, une réponse `503` documentée en plus
sur `/v1/intensity/stream`, `region` documenté en enum dans l'OpenAPI ;
aucun comportement existant retiré ni modifié. Les SDK qui consomment ces
routes (TypeScript 0.3.0, Rust 0.2.0) sont publiés depuis le 2026-09-27 :
leurs `intensityNowAll()`/`regions()` répondent 404 face à un serveur
≤ 0.9.6. Au déploiement Kovelt : `CARBONFR_HEADER_READ_TIMEOUT_SECS=120`
(derrière Traefik, cf. Sécurité) et resynchronisation de
`deploy/prometheus/alerts.yml` (8 règles, dont les deux règles SSE
nouvelles) ; l'auto-réparation régionale (`CARBONFR_SELF_HEAL_REGIONAL=1`,
PERF-3, livrée désactivée en 0.9.6) y est active depuis le 2026-10-01
(≈ 8 040 lignes régionales relues chaque nuit, quota régional
28 731/50 000 restants au 19/10).

### Ajouté

- **`GET /v1/intensity/now/all`** (PROD-API-2) : la dernière intensité de
  **chaque** région en un appel — national puis les 12 régions dans l'ordre de
  `/v1/regions`, une région sans donnée omise, `count` et méthodologie en
  racine, liste vide (200) si aucune donnée. `rte-direct` (défaut) n'existe
  qu'au national : passer `methodology=acv-ademe` pour les 13 entrées ;
  `version=2` (consommation) → 400 (national seulement, via
  `/v1/intensity/now`). Une seule requête SQL (`unnest … CROSS JOIN LATERAL`,
  13 recherches indexées, mesurée ~900× plus rapide qu'un `DISTINCT ON` sur
  la table réelle). La carte `/hydrogene` n'émet plus qu'un appel au lieu de
  12 (le produit est son propre premier client). `Cache-Control` 60 s.
- **`/v1/mix` : parts de production `shares`** (PROD-API-4) — tableau racine
  additif `[{filiere, label, share, output_mw}]`, `share` dans `[0, 1]`
  (somme = 1), filières à production nulle omises, `pompage`/`echanges`
  exclus, `thermique` (agrégat fossile) au régional ; **même calcul** que le
  contexte de `/v1/price` (`mix_shares`, désormais public dans le `core`). Le
  bloc `mix` (MW bruts) est inchangé — pas de champs `share`/`label` insérés
  dans `MixBody`, contrairement à la formulation initiale du plan.
- **`GET /v1/regions`** (PROD-API-5) : catalogue statique des 13 régions
  servies (`slug`, `label`, `insee_code` — `null` au national —, `national`),
  national d'abord ; `Cache-Control` 60 s.
- **OpenAPI** : le paramètre `region` est un **enum** (13 slugs dérivés de
  `Region`, jamais une liste figée) sur les 12 opérations qui l'acceptent,
  avec la description propre à chaque contexte (défaut national ; filtre du
  flux SSE ; `national` seul sur `/v1/price` et `/v1/price/date`). Nouveau tag
  `régions`. Snapshot régénéré.
- **SDK TypeScript `@carbon-fr/sdk` 0.3.0** (tag `sdk-v0.3.0`, publié sur npm
  le 2026-09-27) : `intensityNowAll()`, `regions()`,
  `MixResponse.shares?` (optionnel : absent face à un serveur plus ancien),
  types `IntensityAllResponse`, `MixShare`, `RegionInfo`, `RegionsResponse`.
- **SDK Rust `carbonfr-sdk` 0.2.0** (tag `rust-sdk-v0.2.0`, publié sur
  crates.io le 2026-09-27) : `intensity_now_all(IntensityNowAllOptions)`,
  `regions()`, `MixResponse.shares: Vec<MixShareBody>` (`#[serde(default)]`,
  vide face à un serveur plus ancien) — champ public ajouté à un DTO = *minor*
  de la crate (ADR-0030 §3, imposé par `cargo-semver-checks`) ; DTO
  `IntensityAllResponse`, `MixShareBody`, `RegionInfo`, `RegionsResponse` ;
  parité 28/28 opérations.
- Collection Bruno : `intensity-now-all`, `regions`, parts dans `mix-national`.

### Modifié

- **Dépendances mises à jour** (groupe mineur Dependabot : #142 du
  2026-10-07, #144 du 2026-10-16) : `hyper` 1.10.1 → **1.12.0** et
  `hyper-util` 0.1.20 → **0.1.21** (boucle d'accept `serve_http`, cf.
  Sécurité), `tokio` 1.53.2, `tokio-util` 0.7.20, `serde_json` 1.0.154,
  `thiserror` 2.0.21, `rustls-platform-verifier` 0.7.1 ; CI :
  `actions/setup-node` 7.1.0 (#143).

### Sécurité

- **`rustls` mis à jour sur advisories RustSec** (porte `cargo-deny` de la CI,
  rouge depuis le 2026-10-14 sur les PR Dependabot #143/#144, puis sur le scan
  quotidien à partir du 2026-10-15 — issue #145) : `rustls` 0.23.45 →
  **0.23.46** (publiée le 2026-10-14), qui corrige quatre advisories :
  RUSTSEC-2026-0346 (`Debug` dérivé de `Tls12ClientSessionValue`/
  `Tls13ClientSessionValue`, dont la sortie incluait le secret maître TLS 1.2
  ou la PSK de reprise TLS 1.3 — exposés par un `ClientSessionStore` maison
  qui la journaliserait), RUSTSEC-2026-0347 (données applicatives tamponnées
  avant la fin du handshake envoyées au serveur frontal `public_name` après
  rejet de l'ECH — clients `EchMode::Enable` seulement), RUSTSEC-2026-0348
  (décompression Brotli des certificats, feature `brotli` non activée par
  défaut : jusqu'à 1 Gio alloué avant authentification) et RUSTSEC-2026-0349
  (un `ServerHello` non authentifié empoisonne le groupe d'échange de clés
  mémorisé par nom de serveur → les connexions suivantes n'offrent plus
  qu'une part X25519 classique au lieu de l'hybride `X25519MLKEM768`, si le
  serveur l'accepte sans HelloRetryRequest : perte de la confidentialité
  post-quantique, sans compromission de clé ni contournement
  d'authentification). **Exposition réelle de carbon-fr : aucune** —
  features résolues `ring`/`std`/`tls12` (pas de `brotli`), ni ECH ni
  `ClientSessionStore` maison, et `ring` seul provider (ADR-0031), qui
  n'offre que X25519/P-256/P-384 : le chemin du 0349 est atteint (reprise de
  session active par défaut dans le `reqwest` des adapters
  ODRÉ/ENTSO-E/météo/webhook et du SDK Rust), mais sans
  groupe post-quantique à rétrograder. Montée imposée par la porte CI. Borne
  basse du workspace relevée à `rustls = "0.23.46"` (`Cargo.toml` racine,
  dépendance directe depuis la montée `reqwest` 0.13) : plancher de sécurité
  hérité par la prochaine version publiée de `carbonfr-sdk` (la 0.2.0 sur
  crates.io exige encore `^0.23.45`). Aucun changement d'API ; seule entrée
  du lockfile modifiée.
- **Plafond global de connexions SSE** sur `GET /v1/intensity/stream` : un
  `tokio::sync::Semaphore` (type public `SseLimiter`) limite les abonnements
  simultanés, défaut **300** (`CARBONFR_SSE_MAX_CONNECTIONS`). Au-delà, `503`
  `application/problem+json` (code `unavailable`, réutilisé) avec en-tête
  `Retry-After: 30`, documenté dans l'OpenAPI (réponse et en-tête, snapshot
  régénéré). Le permis est tenu par le flux lui-même et libéré à la fermeture
  par le client, à l'arrêt gracieux, ou — si le client a disparu **sans**
  fermer (coupure réseau, veille) — à l'échec d'écriture constaté par TCP :
  ≈ 15 min avec les réglages Linux par défaut (`tcp_retries2`), aucune option
  `TCP_USER_TIMEOUT` n'étant posée ; dimensionner le plafond en conséquence
  (les « permis fantômes » se voient dans `carbonfr_sse_connections_active`).
  Plafond **global au processus**, pas par IP ni par
  clé — un seuil généreux par défaut, à resserrer seulement métriques à
  l'appui. Nouvelles métriques Prometheus : `carbonfr_sse_connections_active`
  (gauge), `carbonfr_sse_connections_max` (gauge), et
  `carbonfr_sse_connections_rejected_total` (counter) ; deux alertes,
  `CarbonfrSseNearCap` (> 80 % du plafond pendant 10 min) et
  `CarbonfrSseRejected` (au moins un refus en 15 min). Comportements clients
  documentés : un `EventSource` navigateur natif ne reconnecte jamais sur un
  503 à la connexion (fin définitive du flux, spec WHATWG) ; le **SDK Rust**
  absorbe silencieusement un 503 dans son backoff tant que la reconnexion
  est active (immédiat en `CarbonFrError::Api` avec `Reconnect::Disabled`) ;
  le **SDK TypeScript** jette une `CarbonFrError` (503, `unavailable`) et ne
  reconnecte pas (item DX-2 d'I9). Aucune durée de vie maximale n'est
  imposée à un flux SSE ouvert (couperait le SDK TS en silence) : seule la
  *concurrence* est plafonnée. Ferme la question ouverte « limites SSE » de
  l'ADR-0014 (addendum daté).
- **Timeout de traitement de requête** : middleware maison posé sous CORS et
  au-dessus de l'authentification/quota, défaut **60 s**
  (`CARBONFR_REQUEST_TIMEOUT_SECS`) = 2 × `CARBONFR_DB_STATEMENT_TIMEOUT_MS`
  (30 000 ms par défaut), pour que Postgres tranche d'abord une requête
  lente. Au dépassement, sur **toute route de l'API** (hors `/metrics`) :
  `503` `unavailable` (sans `Retry-After`), journalisé en `error` par le
  middleware lui-même (la couche
  de trace, plus interne, ne voit pas ce 503). ⚠️ Relever `CARBONFR_DB_STATEMENT_TIMEOUT_MS` sans
  relever ce timeout en proportion réintroduit une course. Ne coupe **jamais**
  un flux SSE déjà ouvert (le futur borné se résout à la construction de la
  réponse, pas à la fin du corps) — propriété couverte par un test.
  `tower_http::timeout::TimeoutLayer` écarté (corps vide, 408 : contraire au
  contrat Problem Details du projet).
- **Timeout de lecture des en-têtes HTTP/1.1** : `axum::serve` (axum 0.8.9)
  ne posait **aucun timer** hyper, donc le défaut de 30 s de hyper était
  inactif — aucune borne en prod jusqu'ici. Remplacé par une boucle d'accept
  maison (`serve_http`) sur `hyper::server::conn::http1::Builder`
  (`hyper` 1.12.0, `hyper-util` 0.1.21, feature `server-graceful`), défaut
  **30 s** (`CARBONFR_HEADER_READ_TIMEOUT_SECS`), même filet d'arrêt gracieux
  de 8 s qu'avant. ⚠️ Ce délai agit aussi comme **timeout d'inactivité
  keep-alive** entre deux requêtes d'une même connexion (réarmé à chaque
  requête, ne coupe jamais un flux SSE en cours). Derrière un reverse proxy
  qui met les connexions amont en pool (Traefik : `idleConnTimeout` 90 s par
  défaut), choisir une valeur **supérieure** à ce délai (ex. **120 s** en
  prod Kovelt) pour que ce soit le proxy qui ferme les connexions inactives,
  jamais le serveur.
- **Plafond brut de connexions** : la même boucle d'accept prend un créneau
  par connexion servie (`CARBONFR_MAX_CONNECTIONS`, défaut **10 000**) ; au
  plafond, l'accept **attend** qu'une connexion se termine (le backlog du
  noyau absorbe, rien n'est refusé) — borne le nombre de tâches, de
  descripteurs et la mémoire par connexion, là où le délai d'en-têtes ne
  borne que la durée d'une connexion muette. Pas de métrique dédiée pour
  l'instant.

### Documentation

- Plan I8 à jour après la v0.9.6 : quota ODRÉ, comblement régional (run en
  prod le 2026-09-26) et resynchronisation des alertes cochés ; mesure du
  backfill régional ajoutée à `deploy/README.md` §5.
- **Rattrapage de la gouvernance** (DOCS-1, DOCS-2) : `GOUVERNANCE.md` décrit
  désormais les **8** status checks requis (les 5 d'origine + MSRV, semver,
  rustdoc + package depuis le 2026-09-24) et l'alerte du scan quotidien, la
  publication sur crates.io (`release-crates.yml`, `release-rust-sdk.yml`) et
  npm au tag, et les **cinq** axes de version (addendum ADR-0019 : crates
  couplées à la version applicative, `carbonfr-sdk` sur son axe) — il
  affirmait encore « pas crates.io », « quatre axes » et « 5 jobs ».
  `CONTRIBUTING.md` : `carbonfr-sdk` publiée (0.1.0 → 0.2.0) et couverte par
  `cargo-semver-checks`, règle du bump *minor* pour un champ public de DTO.
  `SECURITY.md` : les deux SDK et les crates publiées entrent dans le
  périmètre et les versions supportées. `CLAUDE.md` du dépôt aligné (8 jobs).
- Release 0.10.0 : gabarit de PR (« CI verte (5/5) » → les 8 status checks
  requis du ruleset, dérive depuis le 2026-09-24), `docs/ARCHITECTURE.md`
  (28 opérations `/v1` pour le SDK Rust), `deploy/README.md` §3 (référent
  des règles de quota), plan I8 resynchronisé (PR mergées, PERF-3 cochée,
  PROD-4 à rejouer pour les deux règles SSE).

## [0.9.6] - 2026-09-26

Premières livraisons de l'itération I8 du [plan](docs/plan-iterations.md) :
**historique régional `acv-ademe` comblable par export de masse** (périmètre
`regional` de la sous-commande `backfill`, auto-réparation régionale livrée
désactivée), **quota ODRÉ réel** visible dans `/metrics` avec ses alertes,
`/v1/factors` cohérent avec le reste de l'API, champ `servers` de l'OpenAPI.
Version *patch* : `carbonfr-core` ne gagne que des ajouts compatibles
(`Eco2mixArchive::export_regional` à corps par défaut, `Region::from_insee_code`),
vérifiés par `cargo-semver-checks` en CI ; elle est republiée en 0.9.6 avec
`carbonfr-eligibility`. Aucune migration, aucun changement de `/v1` hors le
défaut de `/v1/factors` (cf. Corrigé).

### Corrigé

- **`/v1/factors` : défaut `version=1`** — le paramètre `version` absent vaut
  désormais `1` comme partout ailleurs dans l'API (auparavant `2`,
  incohérent avec `/v1/intensity/now?methodology=acv-ademe` qui sert la v1 :
  la table auditée ne correspondait pas au calcul servi). `?version=2` reste
  disponible. Tests ajoutés (aucun n'existait sur cette route).

### Documentation

- Plan à jour : alertes e-mail Uptime Kuma actives (canal par défaut sur les
  sondes `/health` et fraîcheur), Trusted Publishing validé sur les trois
  crates, suppression automatique des branches active, issues de veille #76
  et #81 fermées.
- Section `[0.9.5]` ci-dessous : ses notes étaient restées sous
  « Non publié » au moment du tag `v0.9.5` (rectifié ici).

### Ajouté

- **OpenAPI : champ `servers`** — `/v1/openapi.json` déclare l'instance
  hébergée (`https://carbon-fr-api.kovelt.fr`) et une instance locale ;
  Swagger UI (`/docs`) et les générateurs de clients ont désormais une URL de
  base (promis à l'itération I2, livré ici).
- **Backfill régional** (item PROD-1) — port `Eco2mixArchive::export_regional`
  (méthode additive à corps par défaut, sans rupture SemVer, ADR-0030),
  implémenté dans `carbonfr-adapter-odre` : un seul export de masse couvre les
  12 régions métropolitaines (`code_insee_region` → `Region::from_insee_code`,
  nouvelle réciproque de `insee_code()`), `select` borné, timeout dédié plus
  large sur les exports (180 s). `BackfillHistory::execute_regional` réutilise
  le découpage en tranches du national, sans dérivation cycle de vie (l'export
  rend déjà des mesures `acv-ademe`). Décodage numérique de `RegionalRecord`
  désormais tolérant (nombre ou chaîne numérique, `null`/absent → `None` sans
  erreur — constat prod : `eolien` publié en chaîne dans le consolidé
  régional). Sous-commande `backfill` : nouvelle variable
  `CARBONFR_BACKFILL_SCOPE` (`national` défaut, `regional`, `all`). ADR-0003,
  addendum 2026-09-26 ; `deploy/README.md` §5.
- **Auto-réparation régionale (désactivée par défaut)** (item PERF-3) —
  `CARBONFR_SELF_HEAL_REGIONAL` (défaut `0`) étend l'auto-réparation
  quotidienne à une tranche régionale sur la même fenêtre (+1 export/jour sur
  `eco2mix-regional-tr` une fois activée). Livrée désactivée : à n'activer en
  production qu'une fois le quota ODRÉ réel visible sur `/metrics`
  (item PROD-3).

### Supervision

- **Quota ODRÉ réel sur `/metrics`** — jauges
  `carbonfr_odre_quota_{limit,remaining,reset_timestamp_seconds,observed_timestamp_seconds}{dataset}`,
  lues directement sur les en-têtes de quota renvoyés par ODRÉ
  (`x-ratelimit-dataset-*`, par jeu de données et par client) : 0 appel ODRÉ
  supplémentaire, observation opportuniste dans `carbonfr-adapter-odre`
  (`OdreClient::fetch`/`fetch_export`), rendu dans la composition root. Le
  proxy existant (`carbonfr_upstream_requests_total`) reste seul pour
  Open-Meteo/ENTSO-E. Deux règles d'alerte ajoutées à
  `deploy/prometheus/alerts.yml` : `CarbonfrOdreQuotaLow` (< 10 % restant,
  30 min) et `CarbonfrOdreQuotaExhausted` (0 restant, 15 min). ADR-0022,
  addendum 2026-09-26. **Prérequis** du comblement régional (PROD-1/PERF-3,
  plan I8) : visibilité sur le quota réel avant toute densification du poll
  sur le jeu régional.

## [0.9.5] - 2026-09-25

Collecte fiabilisée après le diagnostic de la panne ODRÉ d'août : fenêtre
glissante de 3 h à chaque cycle et auto-réparation quotidienne sur 7 jours.
Aucune migration, aucun changement de `/v1` ; `carbonfr-core` gagne un cas
d'usage (`IngestRecent`, ajout compatible) et est republiée en 0.9.5.

### Corrigé

- **Fenêtre glissante d'ingestion (`IngestRecent`)** : le poller n'ingérait
  que le dernier point par cycle (`IngestLatest`), perdu définitivement quand
  ODRÉ le publiait en retard (jeu temps réel, ~30 min, lignes futures
  pré-remplies à valeurs nulles) — ~2 points nationaux perdus par jour en
  moyenne, jamais rattrapés (et des trous de plusieurs jours en cas de panne
  amont prolongée). Le poller relit désormais, à chaque cycle, les `N`
  dernières heures (`CARBONFR_POLL_WINDOW_HOURS`, défaut 3 h) via le port
  `Eco2mixSource::range` déjà existant, upsertées conditionnellement au
  millésime (ADR-0006) : même nombre d'appels ODRÉ par cycle (un par zone),
  quota inchangé. `IngestLatest` reste disponible pour compatibilité SemVer
  (ADR-0030 §3) mais n'est plus appelé par le poller. Fenêtre plafonnée à
  24 h (au-delà, la lecture paginerait). Une ligne ODRÉ invalide est ignorée
  et journalisée au lieu de faire échouer toute la fenêtre. ADR-0003,
  addendum 2026-09-25.
- **Auto-réparation quotidienne de la collecte** : une fois par jour (10 min
  après le démarrage, puis toutes les 24 h), réimport des 7 derniers jours
  nationaux par un export de masse du jeu temps réel
  (`CARBONFR_SELF_HEAL_DAYS`, 0 = désactivée, max 7), puis recalcul des
  rollups. Une panne de la source de quelques jours se comble d'elle-même à
  son retour. Cause de la panne du 25 août au 3 septembre établie par
  Prometheus : 100 % des appels ODRÉ en échec pendant 8 jours, retour sans
  intervention (cause externe). Coût : +1 appel ODRÉ par jour.

### Supervision

- Nouvelle alerte Prometheus **`CarbonfrDataStale`** (dernière mesure
  nationale de plus de 2 h) dans `deploy/prometheus/alerts.yml`, appliquée en
  production le 2026-09-25 : les alertes existantes ne voient pas une donnée
  figée si le poller réécrit sans cesse le même point.

## [0.9.4] - 2026-09-25

Rattrapage des trous de l'historique national. Aucune migration, aucun
changement de `/v1` ; `carbonfr-core`/`carbonfr-eligibility` inchangées
(republiées en 0.9.4 par le workflow).

### Ajouté

- **`CARBONFR_BACKFILL_SOURCE`** (`consolidated` par défaut, ou `realtime`) :
  la sous-commande `backfill` peut exporter le jeu **temps réel** d'ODRÉ
  (`eco2mix-national-tr`) pour combler un trou récent que RTE n'a pas encore
  consolidé (~3 mois de retard). Même export de masse, même upsert
  conditionnel au millésime : les valeurs `tr` seront remplacées par les
  consolidées lors d'un rattrapage ultérieur. Client ODRÉ :
  `OdreClient::with_archive_source(ArchiveSource)`.

### Données

- **Trou du 1er février au 15 juin 2026 comblé en production** (2026-09-25)
  depuis le jeu consolidé : 150 jours, 7 196 mesures consolidées (+ leur
  `acv-ademe` dérivé), conso et météo archivée de la période, séries agrégées
  reconstruites. Reste le trou du 25 août au 1er septembre, comblé par cette
  version via `CARBONFR_BACKFILL_SOURCE=realtime`.

### CI

- Job « semver (crates publiables) » : la copie de référence laissée par la
  vérification de `core`/`eligibility` est supprimée avant celle du SDK
  (depuis v0.9.3, elle contient `crates/sdk`, trouvé en double → échec).

### Documentation

- `deploy/README.md` §5 : procédure de rattrapage d'un trou de données.

## [0.9.3] - 2026-09-25

Clôture des itérations I6 et I7 du [plan](docs/plan-iterations.md) : **SDK
Rust `carbonfr-sdk`** publié sur crates.io (axe de version propre, 0.1.1),
**`sqlx` 0.9** (dernière montée majeure prévue) et **décisions de
méthodologie** actées (partitionnement non retenu sur mesures de prod,
`acv-ademe@3`, vue consommation régionale, revue LCOE, ADR-0032). Version
*patch* : l'API de `carbonfr-core` et `carbonfr-eligibility` est inchangée
depuis 0.9.2 (vérifié par `cargo-semver-checks`), elles sont republiées en
0.9.3 par le workflow. Aucune migration, aucun changement de `/v1`.

### Ajouté

- **SDK Rust `carbonfr-sdk` 0.1.0** (`crates/sdk`, itération I6,
  [ADR-0031](docs/adr/0031-conception-sdk-rust.md)) — client asynchrone de
  l'API, en **parité avec les 26 opérations** du SDK TypeScript 0.2.0 :
  25 méthodes REST et le flux temps réel `intensity_stream` (feature `stream`,
  type `IntensityStream`, reconnexion automatique, délai de lecture de 45 s
  calé sur le keep-alive serveur, sans reprise d'événements perdus). Timeout
  REST de 30 s par défaut, erreurs typées RFC 9457 (`CarbonFrError`,
  `#[non_exhaustive]`), crypto `ring` passée explicitement sans toucher au
  provider par défaut du process de l'application, clé API jamais affichée
  (`Debug` masqué, test dédié). Écrit à la main ; chaque méthode est testée
  contre un serveur local avec des réponses réelles capturées sur la prod, et
  un test de parité échoue si une opération de l'OpenAPI n'est pas couverte.
  4 exemples exécutables. **Publié sur crates.io** le 2026-09-25 (0.1.0,
  première publication manuelle, tag `rust-sdk-v0.1.0`) ; **0.1.1** : README
  corrigé (la 0.1.0 affichait encore « first crates.io publication » à venir),
  publiée par `release-rust-sdk.yml`.

### Modifié

- **`sqlx` 0.8 → 0.9** (itération I7, montée isolée) : les 4 requêtes SQL
  construites dynamiquement passent par `AssertSqlSafe`, chacune justifiée en
  commentaire (seules des constantes internes sont interpolées ; toute valeur
  passe par `bind`) ; `QueryBuilder` et `migrate!` inchangés ; SQL et
  comportement identiques. Suite d'intégration PostgreSQL 17 complète verte
  (23 tests) ; démarrage réel du serveur (migrations, ingestion, `/health`,
  `/v1/intensity/now`). Doublons `rand`/`getrandom` résorbés (hors `gbdt`,
  non servi) ; nouveau groupe `sha2`/`digest` 0.11 (authentification SCRAM de
  sqlx) documenté dans `deny.toml`. Aucune migration, aucun changement de `/v1`.

### CI

- Le job « semver (crates publiables) » vérifie aussi `carbonfr-sdk`, contre
  le dernier tag `rust-sdk-v*`, toutes features comprises.
- Les checks MSRV et « rustdoc + package » couvrent aussi `carbonfr-sdk`
  (noms de jobs inchangés) ; compilation des exemples ; `cargo-deny` vérifie
  désormais toutes les features. Nouveau workflow `release-rust-sdk.yml`
  (tags `rust-sdk-v*`, Trusted Publishing une fois la première publication
  faite).

### Documentation

- **Décisions de l'itération I7** (sans code) : **partitionnement** de
  `measurement` mesuré en prod (148 Mo, `/date` ≤ 8,5 ms, `/stats` sur 10 ans
  45 ms) et **non retenu**, avec des seuils de déclenchement (addendum
  ADR-0004, renvoi ADR-0006) ; nom **`acv-ademe@3`** acté pour de futurs
  facteurs Base Empreinte (addendum ADR-0008) ; critère pour rouvrir une vue
  consommation **régionale** (addendum ADR-0010) ; **cadence de revue LCOE**,
  prochaine le 2026-12-15 (addendum ADR-0024) ; nouvel
  [ADR-0032](docs/adr/0032-generation-types-sdk-et-doc.md) : pas de génération
  des types du SDK TS (test de parité recommandé), pas de publication de la doc
  des crates internes pour l'instant.

## [0.9.2] - 2026-09-24

Montée **`reqwest` 0.12 → 0.13** (itération I5, dernier item) et premier essai
de la publication crates.io automatique (*Trusted Publishing*). Aucun
changement de l'API `/v1`, aucune migration ; les crates publiées
`carbonfr-core` / `carbonfr-eligibility` sont inchangées (republiées en 0.9.2
par le workflow, versions couplées au workspace, ADR-0030).

### Modifié

- **`reqwest` 0.13.5** en `rustls-no-provider` + feature `query` : un seul
  provider crypto dans tout le workspace, **`ring`** (déjà celui de `sqlx`),
  installé au démarrage du serveur et, de façon idempotente, par chaque
  adapter qui construit un client — reqwest 0.13 panique sinon.
  `aws-lc-rs`/`aws-lc-sys` absents du graphe (ADR-0031 décision 3). La
  vérification des certificats passe désormais par le **magasin système**
  (`rustls-platform-verifier`) : le paquet `ca-certificates` de l'image
  devient indispensable (commentaire du `Dockerfile` corrigé).
- **Plus aucun repli silencieux** sur un client HTTP par défaut : si le client
  des webhooks ou d'ENTSO-E ne peut pas être construit, le serveur refuse de
  démarrer au lieu de continuer sans ses garde-fous (anti-SSRF, refus des
  redirections et `no_proxy` pour les webhooks — ADR-0016 ; timeouts pour
  ENTSO-E). Défaut préexistant, que la dépendance au magasin système rendait
  plus probable ; relevé par la relecture de sécurité.
- Rejeu live **ENTSO-E** (A11/A44), **ODRÉ** et **Open-Meteo** vert après la
  montée ; démarrage réel du binaire contre un PostgreSQL 17 jetable (TLS
  réel, `/health` 200, aucun panic). `deny.toml` : origine des doublons
  mise à jour (`tower-http` 0.6/0.7 persiste — épinglé par reqwest lui-même —,
  nouveau `base64` 0.22/0.23).

### Ajouté

- **`carbonfr-core` et `carbonfr-eligibility` publiées sur crates.io**
  (0.9.1, 2026-09-24) — première publication, manuelle, depuis le tag
  `v0.9.1` ; documentation sur docs.rs. Section « En Rust » dans le README.

### CI

- **Workflow `release-crates.yml`** : sur un tag `vX.Y.Z`, publie les deux
  crates par *Trusted Publishing* (OIDC via `rust-lang/crates-io-auth-action`,
  aucun jeton stocké), après le garde-fou tag = version du workspace et une
  répétition `cargo publish --dry-run`. Prérequis : déclarer le trusted
  publisher sur crates.io pour chaque crate (en tête du workflow).

## [0.9.1] - 2026-09-24

Version de la **première publication crates.io** de `carbonfr-core` et
`carbonfr-eligibility` (itération I5,
[ADR-0030](docs/adr/0030-politique-publication-crates-io.md)). Une version
publiée est immuable : la 0.9.0 embarquait dans ses README la mention « Not yet
published to crates.io », qui se serait affichée pour toujours sur crates.io.
Aucun changement de code ni de l'API `/v1`.

### Documentation

- README des deux crates : mention « non publiée » remplacée par les badges
  crates.io, docs.rs et MSRV.
- ADR-0030 : propriétaire des crates tranché — l'organisation `Kovelt`.

## [0.9.0] - 2026-09-24

Préparation de la publication crates.io (itérations I3 et I4 du
[plan](docs/plan-iterations.md)) : décisions actées (ADR-0030 publication,
ADR-0031 SDK Rust), puis `carbonfr-core` et `carbonfr-eligibility` rendues
publiables — **rupture d'API de ces deux crates** (`#[non_exhaustive]` sur 18
enums, d'où la version *minor*), sans publication à ce stade. Trois nouveaux
contrôles de CI, requis sur `main`. Aussi : `@carbon-fr/sdk` 0.2.0 publié sur
npm, revue complète de la doc. **Aucun changement de comportement de l'API
`/v1`**, aucune migration.

### Modifié

- **Préparation de la publication crates.io** de `carbonfr-core` et
  `carbonfr-eligibility` (itération I4,
  [ADR-0030](docs/adr/0030-politique-publication-crates-io.md)) — **sans
  publier** :
  - **Rupture d'API des deux crates (d'où la version 0.9.0)** :
    `#[non_exhaustive]` sur les 18 enums « catalogues extensibles » retenus
    par l'ADR (les 5 enums d'erreur, `ApiTier`, `Filiere`, `Neighbor`,
    `PriceComponentKind`, les enums de coût, `IndeterminateReason`, `Pillar`,
    `EligibilityFramework`, `RulesetStatus`, `EligibilitySignal`) ; les 7
    ensembles finis par construction restent exhaustifs. Les 6 `match` du
    workspace touchés reçoivent un repli sûr et commenté (palier d'API
    inconnu → quota le plus restrictif, frontière inconnue → code EIC
    invalide plutôt que celui d'un autre pays, erreur inconnue → 500).
  - Métadonnées crates.io (description, `readme`, `documentation`,
    `keywords`, `categories`), README de chaque crate (types tiers exposés,
    périmètre, SemVer), `rust-version = "1.88.0"` (plancher imposé par
    `time`), dépendance interne versionnée, 10 liens rustdoc cassés corrigés.
    Les 9 autres membres restent `publish = false`.
  - Aucun changement de comportement de l'API `/v1`.

### CI

- **Trois nouveaux jobs pour les crates publiables** : « MSRV (Rust 1.88) »
  (toolchain épinglée), « semver (crates publiables) » (`cargo-semver-checks`
  contre le dernier tag `v*` : une rupture sans relèvement de la version
  *minor* du workspace fait échouer la PR) et « rustdoc + package »
  (`cargo doc -D warnings` et empaquetage croisé des deux crates, sans
  upload). Déclarés dans `.github/ruleset-main-phaseA.json` ; ils ne
  deviennent bloquants qu'une fois le ruleset GitHub mis à jour. L'alerte du
  scan planifié les surveille aussi.

### SDK TypeScript

- **`@carbon-fr/sdk` 0.2.0 publié sur npm** (tag `sdk-v0.2.0`, 2026-09-23) —
  première publication par *trusted publishing* OIDC, sans jeton, avec
  provenance signée. Prérequis ajouté en tête de `release-sdk.yml` : la
  permission « publish » du trusted publisher doit être cochée côté npmjs.com
  (sinon `E403 … OIDC permission denied for this action`).

### Documentation

- **Décisions de l'itération I3** : [ADR-0030](docs/adr/0030-politique-publication-crates-io.md)
  (politique de publication crates.io de `carbonfr-core` et
  `carbonfr-eligibility` : versions couplées au workspace, `#[non_exhaustive]`
  décidé enum par enum, MSRV 1.88 fixée par `time`, `cargo-semver-checks`,
  première publication manuelle puis Trusted Publishing, politique de `yank`),
  addendum à l'ADR-0019 (5ᵉ axe de versionnement) et
  [ADR-0031](docs/adr/0031-conception-sdk-rust.md) (SDK Rust `carbonfr-sdk` :
  écriture manuelle avec test de parité contre l'OpenAPI, `reqwest` 0.13 avec
  provider `ring` explicite, SSE sur `eventsource-stream`, axe `rust-sdk-v*`).
  Aucune ligne de code.
- **Plan** : Dependabot diagnostiqué (`reqwest` 0.13 non résoluble sans
  changement de features, `sqlx` 0.9 ignorée depuis #25 — montées manuelles
  en I5/I7) ; IP et empreinte SSH du serveur retirées du plan (dépôt public).
- **Revue complète de la doc contre le code** (chaque correction prouvée par le
  code ou git) : `ARCHITECTURE` (watcher et purge des webhooks, six phases
  livrées), README (purge des webhooks), index des ADR (revue de neutralité
  0026 manquante), statuts et addenda d'ADR périmés (0004/0006 : index BRIN
  livré en 0012 ; 0016 : purge livrée ; 0018 : prévision météo-pilotée
  écartée ; 0021 : code `not_found` ; 0022 : métrique
  `carbonfr_poller_last_flows_timestamp_seconds` ; 0028 : GATE de neutralité
  re-joué GREEN), README du SDK (versions 0.1.0/0.2.0).
- **Collection Bruno** : assertions d'erreur alignées sur RFC 9457 (`code`, et
  non plus `error`), fenêtres maximales corrigées (92 jours pour `/exchanges`
  et `/weather`), numéros de séquence dédoublonnés, requêtes d'éligibilité et
  statut des webhooks documentés.
- **Retrait de deux documents de travail exécutés** : le plan et le brief
  d'implémentation de la couche A électrolyseur (livrée en v0.4.0), dont le
  contenu vit dans les ADR-0025/0026, le CHANGELOG et l'historique git.

## [0.8.2] - 2026-09-23

Hygiène DX et dépendances légères (itération I2 du [plan](docs/plan-iterations.md)) :
les abonnements webhook désactivés sont **purgés après 30 jours**, la livraison
des webhooks est testée de bout en bout, `utoipa` passe en 6.0, la CI quitte
Node 20 (fin de vie) et le SDK TypeScript rattrape l'API en **0.2.0** (publié
à part, tag `sdk-v0.2.0`). Aucune migration ; aucun changement de schéma `/v1`
hors l'ordre, sans effet, de 3 `oneOf`.

### Ajouté

- **Purge des abonnements webhook désactivés**
  ([addendum ADR-0016](docs/adr/0016-webhooks.md)) — un abonnement désactivé
  automatiquement (N échecs consécutifs) est supprimé après
  `CARBONFR_WEBHOOK_PURGE_DAYS` jours (défaut **30**, laissant au
  propriétaire le temps de constater la désactivation via `GET /v1/webhooks`) ;
  il cessait sinon de compter dans le quota de 50 abonnements par clé
  seulement à sa suppression manuelle. Tâche de fond au démarrage puis toutes
  les 6 h, supervisée comme le poller et le watcher. Port
  `SubscriptionRepository::purge_disabled` ; aucune migration.

### Modifié

- **`utoipa` 5 → 6.0** (génération de l'OpenAPI) — montée isolée, sans
  modification de code : la feature `axum_extras` et les macros restent
  compatibles. Seul effet sur le contrat publié : l'ordre des deux membres de
  3 `oneOf` nullables (`best_eligible`, `eligibility`,
  `marginal_technology`) s'inverse — sans effet pour un client (un `oneOf`
  n'est pas ordonné). `openapi` reste `3.1.0`.

### SDK TypeScript

- **`@carbon-fr/sdk` 0.2.0** (publication npm par le tag `sdk-v0.2.0`) —
  rattrape les 6 fonctionnalités de l'API livrées depuis 0.1.0 et le statut des
  webhooks ; audit de parité exhaustif contre l'OpenAPI (26 opérations,
  51 schémas) : paramètres de requête manquants (`version` sur `mix`,
  `schedule`, `scheduleSlots`, `below`, `greenestWindow`…), champs et
  nullabilités alignés sur la réponse réelle. Toujours zéro dépendance runtime.

### CI

- **Node.js hors fin de vie** (Node 20 : fin de vie le 2026-04-30) — le job
  SDK de la CI compile sur **Node 22**, plancher désormais déclaré par le SDK
  (`engines.node` : `>=18` → `>=22`, plus ancienne LTS maintenue) ; la
  publication npm (`release-sdk.yml`) passe sur **Node 24** (LTS active). Le
  code du SDK n'utilise toujours que `fetch` natif.
- **`deny.toml`** : règle `unmaintained = "all"` rendue explicite (c'était déjà
  le comportement par défaut de cargo-deny) ; origine documentée de chacun des
  doublons de versions connus et migration qui le résorbera (`reqwest` 0.13,
  `sqlx` 0.9), pour qu'un **nouveau** doublon se remarque.

### Tests

- **Livraison des webhooks testée de bout en bout** (`adapter-webhook`, de
  2 à 8 tests, < 1 s) contre un vrai serveur HTTP local : succès avec
  signature HMAC et content-type, relance après un 5xx, échec après
  `MAX_ATTEMPTS` tentatives, timeout, redirection **non suivie** (cible
  joignable et observable, jamais contactée — vérifié par mutation). Seul le
  constructeur de test (`#[cfg(test)]`) autorise le loopback en clair et des
  délais courts ; le chemin de production garde exactement ses garde-fous
  (test dédié).

## [0.8.1] - 2026-09-23

Donnée publiée et exploitation (itération I1 du [plan](docs/plan-iterations.md)) :
`/v1/price` applique enfin le **millésime TRV en vigueur** (2026-H2 depuis le
1/8/2026), les échéances réglementaires servies par les rulesets d'éligibilité
sont à jour, la CI teste sur PostgreSQL 17 comme la prod, et la supervision
ainsi que la restauration (testée) sont documentées. Aucun changement de
schéma `/v1`.

### Modifié

- **Dépendances** : `rand` 0.10.2 → 0.10.3 (groupe mineur Dependabot, #104).
- **`/v1/price` : millésime TRV `2026-H2` à partir du 1/8/2026**
  ([addendum ADR-0023](docs/adr/0023-affichage-prix-electricite.md)) — la
  construction du 1er semestre était appliquée à tout horodatage, alors qu'au
  1/8/2026 le TURPE a été revalorisé (+3,04 %, CRE délib. n°2026-105) et
  l'accise a baissé (30,85 → **30,62 €/MWh**, délib. n°2026-147). Nouveau
  millésime (TURPE **79,43 €/MWh** recalculé sur la grille officielle,
  commercialisation 18,11 maintenue faute de total republié, TVA 20 %) et
  **sélection par horodatage** : chaque point, y compris dans
  `/v1/price/date`, reçoit la construction de sa période de validité (bascule
  à minuit, heure de Paris). Le champ `vintage` vaut `2026-H2` après la
  bascule ; le millésime `2026` n'est pas modifié. Schéma inchangé.
- **Rulesets d'éligibilité : échéances réglementaires mises à jour** (texte
  `legal_basis` servi par `/v1/eligibility/rulesets`) — consultation nucléaire
  du considérant 7 du 2025/2359 **non lancée au 2026-09-23** (échéance non
  contraignante du 30/06/2026 dépassée) ; révision ciblée RFNBO **annoncée
  pour l'automne 2026** (déclaration orale de la DG ENER en audition ITRE du
  14/07/2026, rapportée par la presse, sans texte officiel), aucun projet
  publié. Dates et états seulement, cadrage inchangé ; seuils et verdicts
  inchangés.

### CI

- **Tests d'intégration sur PostgreSQL 17** (`postgres:16-alpine` →
  `postgres:17-alpine`), la version majeure de la production (17.11) : un
  comportement propre à la 17 casse désormais en CI, pas en prod. Suite
  complète (migrations 0001 → 0014 comprises) validée localement sur 17.10.

### Documentation

- **Exploitation : supervision et sauvegarde/restauration** (`deploy/README.md`
  §3-4) — règles d'alerte Prometheus de l'ADR-0022 désormais **versionnées**
  (`deploy/prometheus/alerts.yml` : ingestion gelée, scrape en échec, erreurs
  d'ingestion) avec l'extrait de configuration, sonde externe de fraîcheur
  (JSONata), et rappel qu'une règle sans canal de notification ne prévient
  personne. Procédure de **restauration testée** le 2026-09-23 (archive
  distante → PostgreSQL 17 vierge : 5 s, sans erreur, comptages conformes ;
  RPO 24 h, RTO ≈ 5 min), à rejouer chaque trimestre.

## [0.8.0] - 2026-09-23

Exploitation du tier hébergé : **révocation de clé API** (`list-keys`,
`revoke-key`) et **désactivation automatique des webhooks** après N livraisons
échouées consécutives. Deux migrations appliquées au démarrage : `0013` (clé
étrangère abonnement → clé, `ON DELETE CASCADE`, purge préalable d'éventuels
orphelins) et `0014` (`consecutive_failures`, `disabled_at`). Contrat `/v1`
**additif** uniquement : `GET /v1/webhooks` expose `status` et `disabled_at`.
Nouvelle variable `CARBONFR_WEBHOOK_MAX_FAILURES` (défaut 10).

### Ajouté

- **Révocation de clé API** ([addendum ADR-0015](docs/adr/0015-tier-heberge-cles-api.md)) —
  jusqu'ici `mint-key` ne faisait qu'upserter : une clé compromise ne pouvait
  être invalidée qu'en SQL à la main. Deux sous-commandes d'exploitation :
  **`list-keys`** (empreinte, tier, création, nombre d'abonnements webhook,
  libellé — jamais la clé en clair) et **`revoke-key`**
  (`CARBONFR_REVOKE_KEY` = clé `cfr_…` ou son empreinte) qui supprime la clé
  **et ses abonnements webhook dans la même transaction** (un abonnement
  orphelin resterait livré sans plus pouvoir être géré). Empreinte inconnue →
  échec explicite, rien n'est touché. Propagation ≤ 60 s aux instances en cours
  (cache positif). Port `ApiKeyRepository` : `list_keys` + `revoke_key`.
  **Migration `0013`** : clé étrangère `webhook_subscription.owner_key_hash →
  api_key.key_hash` (`ON DELETE CASCADE`) — l'absence d'abonnement orphelin est
  garantie par la base, y compris quand un `POST /v1/webhooks` court pendant
  une révocation (course relevée en revue adversariale, test de régression à
  deux connexions) ; les orphelins éventuels hérités sont purgés par la
  migration. Aucun changement de contrat `/v1`.
- **Désactivation automatique des webhooks après N échecs consécutifs**
  ([addendum ADR-0016](docs/adr/0016-webhooks.md)) — un endpoint mort était
  martelé à chaque franchissement de seuil, indéfiniment. Chaque livraison
  (après ses retries) est désormais comptée : un succès remet le compteur à
  zéro, `CARBONFR_WEBHOOK_MAX_FAILURES` échecs d'affilée (défaut **10**)
  désactivent l'abonnement, qui n'est plus évalué par le watcher mais reste
  listé. **Contrat (additif)** : `GET /v1/webhooks` expose `status`
  (`active` | `disabled`) et `disabled_at` ; réactivation = supprimer puis
  recréer. Migration `0014` (`consecutive_failures`, `disabled_at`) ; SDK
  TypeScript : `WebhookSummary` porte les deux champs (prochaine version du
  SDK).

## [0.7.2] - 2026-09-23

Release de maintenance et de sécurité : correctif RustSec `rustls`
(RUSTSEC-2026-0285), CI durcie (moindre privilège, actions épinglées, alerte
sur échec du scan planifié), documentation réalignée sur le code et plan de la
suite ([`docs/plan-iterations.md`](docs/plan-iterations.md)). Aucun changement
de contrat `/v1`.

### Modifié

- **Dépendances mises à jour** (PR Dependabot des 2026-09-08/09, sans entrée
  jusqu'ici) : `rand` 0.9 → **0.10** (API `RngExt` adaptée dans l'auth et le
  binaire), `quick-xml` 0.41 → **0.42** (parseur ENTSO-E), groupe mineur
  (`tokio` 1.53, `serde`, `time`, `thiserror`, `anyhow`, `async-trait`,
  `futures-util`, `tower-http` 0.7.1…), `quinn-proto` 0.11.16 ; SDK
  TypeScript : `typescript` 7 (développement) ; CI : `actions/checkout` et
  `actions/setup-node` v7.
- **Positionnement vis-à-vis des méthodes horaires du Règl. (UE) 2025/2359**
  (chantier O1 de la roadmap hydrogène) : l'[addendum O1 de l'ADR-0026](docs/adr/0026-methodologie-overlays-eligibilite.md)
  documente, méthode par méthode, l'alignement **et les écarts** entre la donnée
  carbon-fr et les quatre méthodes de comptabilisation de l'électricité réseau
  de l'annexe (partie A, pt 6). Répercuté dans le README, les descriptions
  OpenAPI (`/v1/intensity/forecast` et `/v1/intensity/greenest-window` : « pas
  la prévision day-ahead du GRT » ; technologie marginale de `/v1/price` :
  renvoi méthode (d)) et le `legal_basis` du ruleset `low-carbon:2025-2359`
  (mention des quatre méthodes ; seuil ~64 = proxy hors annexe). Aucun nouveau
  champ, aucun seuil modifié ; passe de neutralité re-jouée sur le wording
  (revue ADR-0026, §7).

### Sécurité

- **`rustls` mis à jour sur advisory RustSec** (porte `cargo-deny` de la CI,
  rouge sur le scan quotidien depuis le 2026-09-15) : `rustls` 0.23.40 →
  **0.23.45** (RUSTSEC-2026-0285 : messages de handshake TLS 1.3 acceptés
  au-delà d'un changement de clé, en violation de la RFC 8446 §5.1 — le
  transcript reste authentifié, pas d'altération possible du handshake), et
  `rustls-webpki` 0.103.13 → 0.103.15 entraîné par la même mise à jour.
  Dépendance transitive (`reqwest` des adapters ODRÉ/ENTSO-E/météo/webhook,
  `sqlx`) : *lock only*, aucune contrainte de `Cargo.toml` touchée, aucun
  changement d'API.

### CI

- **Durcissement des workflows (état des lieux 2026-09)** — `ci.yml` passe en
  **moindre privilège** (`permissions: contents: read`, comme `release*.yml`) ;
  les **21 références d'actions** des trois workflows sont **épinglées par SHA
  de commit** (un tag est réécrivable par le mainteneur de l'action),
  commentaire de version conservé pour Dependabot. **Alerte sur le scan
  planifié** : un échec du run quotidien ouvre une issue « CI planifiée en échec
  sur main » (ou la commente si elle est ouverte) — l'échec `cargo-deny` sur
  RUSTSEC-2026-0285 était passé inaperçu 8 jours. Vérifié par `actionlint`.

### Documentation

- **Résorption de la dérive doc ↔ code (état des lieux 2026-09)** — README :
  la promesse « moins de 8 % du quota » (valable avant l'ingestion régionale)
  devient le budget réel (~1 350 appels ODRÉ/jour, ≈ 80 % du plafond mensuel,
  tracé par un addendum à l'ADR-0003) ; `/v1/stats` ajouté au tableau des
  fonctionnalités ; refus de `acv-ademe&version=2` par `/v1/mix` précisé ;
  couverture de la collection Bruno bornée (hors SSE). Doc de crate de
  `carbonfr-adapter-http` : les 34 routes par famille (elle n'en listait que le
  socle initial). ARCHITECTURE §4 : `FindGreenestWindow` n'est plus appelé par
  `/greenest-window` (ADR-0026 D16). `CLAUDE.md` : alerte périmée sur
  `TD_LOSS_FACTOR_V1` retirée (sourcé, ADR-0010 §3), rejeu live ENTSO-E
  requalifié (validé en juin, à rejouer après le correctif A03 de 0.7.0),
  compose de prod hors dépôt. CHANGELOG : l'entrée O1 (#72, mergée après
  0.7.1), rangée par erreur sous `[0.6.1]` lors d'un rebase, replacée ici.
  Aucun changement de code ni de contrat.

## [0.7.1] - 2026-08-16

Solde des mineures de l'audit 2026-08 (vérifiées adversarialement) : cohérence
du dédup d'ingestion, cache positif des clés API, borne de fraîcheur prix
factorisée. Aucun changement de contrat `/v1`.

### Modifié

- **Cache positif de résolution des clés API** (audit 2026-08) — symétrique du
  cache négatif existant : une clé valide rejouée ne coûte plus un SELECT
  Postgres par requête (TTL 60 s, borné à 10 000 empreintes). Effet observable
  assumé : la latence de propagation d'une future révocation ou d'un changement
  de tier est bornée à ≤ 60 s — sans risque aujourd'hui, aucun chemin de
  révocation n'existe (`mint-key` ne fait qu'upserter). Quota par clé,
  en-têtes `RateLimit-*` et chemin anonyme inchangés.
- **Borne de fraîcheur du prix spot factorisée** (`MAX_PRICE_AGE`, audit
  2026-08) — le littéral `Duration::hours(1)` dupliqué entre `spot_price_at`
  et `freshest_price` devient une constante nommée unique (« pas de prix
  au-delà du day-ahead », ADR-0026 PIÈGE 2). Refactor interne, aucun
  changement de comportement.

### Corrigé

- **`dedup_by_key` : à égalité de millésime, la dernière occurrence du lot
  l'emporte** (audit 2026-08) — la dédup pré-INSERT gardait la *première*
  occurrence alors que l'upsert SQL (`vintage_rank >=`) et les dédups sœurs
  (`upsert_flows`/`upsert_weather`) font gagner la *dernière* : un lot portant
  deux valeurs de même clé et même millésime pouvait écrire l'ancienne. Garde
  passée de `>=` à `>` strict ; ordre des survivants inchangé.

## [0.7.0] - 2026-08-15

Release d'audit : revue multi-agents complète du workspace — 19 défauts
confirmés corrigés (dont le parseur ENTSO-E A03, qui pouvait inverser le signe
des flux transfrontaliers) plus une série de mineures, performance de l'API
(index BRIN, cache de prévision, requêtes bornées) et robustesse
d'exploitation (fraîcheur des données, arrêt gracieux, quotas). Inclut
l'expérience `share-meteo@2` (non servie). En 0.x : les resserrements de
contrat sont listés en « Modifié ».

### Ajouté

- **Expérience `share-meteo@2`** (addendum de l'[ADR-0028](docs/adr/0028-prevision-part-renouvelable-eligibilite.md)) —
  variante **météo-pilotée** de la part renouvelable prévue : dérivation par
  canal (éolien/solaire via le `RenewableModel` d'ADR-0018 calibré par origine,
  anti-fuite ; autres canaux en climatologie + anomalie d'ancre), **repli exact
  sur `share-clim@1`** hors couverture météo. Nouvelle sous-commande **dédiée**
  `backtest-share-meteo` : **comparaison à trois** (météo vs climatologie vs
  persistance, mêmes origines/cibles) — `backtest-share` reste le GATE de
  production de `share-clim@1`, inchangé. GO formel du gate météo sur les deux
  fenêtres de l'ADR-0028 (bat `share-clim@1` en RMSE global, 0 faux verdict),
  gain concentré à h+1/h+6 (−7,7 %/−6,6 % à h+1 ; parité par construction
  au-delà de la couverture d'archive 24 h). **Non servi** (décision du
  2026-07-04, documentée dans l'addendum) : `share-clim@1` reste le modèle en
  production ; à re-mesurer quand la couverture météo de service dépassera le
  cadre du backtest.

- **`Cache-Control: public, max-age=60` sur les lectures stables** (audit perf
  2026-08) — les `GET` dont la donnée ne change qu'au cycle du poller (~15 min)
  ou au démarrage (`/now`, `/mix`, `/forecast`, `/greenest-window`, `/price`,
  `/cost-reference`, catalogues…) n'annonçaient aucune politique de cache : un
  navigateur, un proxy ou le CDN d'une instance self-hostée re-frappait l'API à
  chaque polling. En-tête posé sur les seules réponses `200` de ces chemins —
  jamais sur le SSE (`no-cache` d'axum conservé), les endpoints à clé, le
  compteur de visiteurs ni les erreurs. Pas d'`ETag` (corps petits, la
  revalidation n'apporterait rien).

### Modifié

- **`/v1/intensity/date` et `/v1/intensity/stats` en `acv-ademe@2` : fenêtre
  plafonnée à 92 jours** (audit perf 2026-08) — la série `@2` est dérivée à la
  lecture (mix × flux transfrontaliers rechargés et joints en mémoire, sans
  rollup — ADR-0010 §6) : la garde générique de 366 j autorisait ~175 k lignes
  de flux lues + jointure + sérialisation par requête anonyme. Le plafond des
  **séries denses** (92 j, celui de `/exchanges/date`, `/weather/date` et
  `/price/date`) s'applique désormais à ces deux chemins : 400 explicite
  au-delà (OpenAPI mise à jour). Les autres méthodologies conservent 366 j.

### Corrigé

- **Rollups : fin des parcours séquentiels complets à chaque cycle de poll**
  (audit perf 2026-08) — le rafraîchissement incrémental filtre par `at >= $1`
  seul, prédicat qu'aucun index ne servait (PK `(region, at, …)`, index
  `(region, methodology_id, at DESC)`) : chaque cycle faisait 2 seq scans de
  toute la table `measurement` (~600 k lignes, en croissance), contredisant le
  « coût O(7 j) » visé par la migration 0010. Nouvelle migration `0012` : index
  **BRIN** sur `measurement (at)` (table écrite en ordre chronologique — index
  de quelques pages, scan borné aux blocs récents).
- **`weather_latest` : plus de lecture de tous les runs de la fenêtre** (audit
  perf 2026-08) — le `DISTINCT ON` lisait (et heap-fetchait) chaque run de
  chaque échéance avant de n'en garder qu'un, or la table anti-fuite (ADR-0012)
  les conserve tous (~192 par échéance en régime établi) : ~420 k tuples lus
  pour ~2 200 rendus sur `GET /v1/weather/date` à 92 j. Remplacé par une
  descente d'index par échéance (`DISTINCT valid_at` index-only + `LATERAL …
  LIMIT 1`) — un tuple rapatrié par échéance, réponse inchangée.
- **`upsert_weather` : doublon de clé toléré dans un même lot** (audit
  2026-08) — un couple `(valid_at, run_at)` dupliqué dans le même lot faisait
  échouer tout l'INSERT multi-lignes (« ON CONFLICT ne peut affecter deux fois
  la même ligne ») : dédup avant l'upsert (dernière occurrence conservée, même
  sémantique que l'upsert), sur le patron de `upsert_flows`/`dedup_by_key`.
- **ENTSO-E : courbes `A03` développées en série complète** (audit 2026-08) —
  le parseur IEC 62325 ignorait `curveType` et `timeInterval.end` : les
  positions omises d'une courbe A03 (valeur reconduite jusqu'au point suivant)
  étaient traitées comme absentes. Un flux A11 stable (une seule position
  émise) se réduisait à son premier pas — net transfrontalier faussé jusqu'à
  l'inversion de signe dans `acv-ademe@2` et `/v1/exchanges` — et un prix A44
  constant laissait des trous dans `spot_price` (pilier prix rfnbo indéterminé
  à tort). Chaque point est désormais reconduit jusqu'à la position du point
  suivant ou la fin de période (comblement inconditionnel, sans effet sur une
  courbe A01 complète), dans les trois développements (flux, génération, prix),
  avec garde contre les périodes démesurées (esprit F14) ; complétude testée
  sur la fixture officielle A11 (24 pas) + prix PT15M à positions omises.
- **`acv-ademe@2` : contexte d'import borné en fraîcheur** (audit 2026-08) — la
  jointure « au plus proche ≤ » reconduisait le dernier snapshot d'échanges sans
  limite d'ancienneté : en cas de panne ENTSO-E, `/v1/intensity/now`, `/date` et
  `/stats` en `?methodology=acv-ademe&version=2` servaient un contexte figé
  (heures, voire jours) sous l'horodatage frais du mix. Nouvelle constante de
  domaine `MAX_FLOW_CONTEXT_AGE` (1 h, cadence des flux A11) appliquée à la
  jointure de série (créneau omis), au chemin courant (`404` plutôt qu'une
  valeur périmée) et à `flows_at` côté SQL — `/v1/exchanges` cesse de même de
  servir un snapshot périmé comme courant.
- **`/v1/price/date` : prix spot borné en fraîcheur** (audit 2026-08) — la série
  reportait le dernier prix spot connu sur tous les créneaux suivants, sans
  limite : après un trou d'ingestion ENTSO-E, une semaine entière pouvait
  recevoir le prix d'avant la panne, présenté comme factuel. La jointure de
  `price_series` omet désormais les créneaux dont le prix a plus de 6 h
  (`MAX_SPOT_STALENESS`, promue constante de domaine partagée avec la garde du
  chemin courant `/v1/price`).
- **Fraîcheur de l'ingestion des flux transfrontaliers observable** (audit
  2026-08) — nouvelle jauge Prometheus
  `carbonfr_poller_last_flows_timestamp_seconds` (sur le modèle de
  `last_price`) : une panne ENTSO-E côté flux n'était visible que dans les
  logs, contrairement à l'esprit de l'ADR-0022 (« alerte phare = fraîcheur »).
- **Éligibilité : part « observée » du nowcast bornée à un pas** (audit
  2026-08) — avec un `?from=` passé sur
  `greenest-window?eligibility=rfnbo`, tous les créneaux passés recevaient la
  part renouvelable de la DERNIÈRE mesure, servie `observed` avec verdict
  ferme, alors que le pilier prix du même verdict était, lui, évalué à
  l'horodatage du créneau. La branche nowcast est désormais restreinte aux
  créneaux à ≤ 15 min de la dernière mesure ; un créneau passé plus ancien
  relit sa **propre** part observée dans le batch d'historique (second batch
  borné à l'étendue des créneaux si `from` précède la fenêtre climatologique),
  sinon `Indeterminate` (donnée manquante) — jamais la part courante.
- **Éligibilité : fraîcheur du prix day-ahead stricte** (audit 2026-08) — la
  garde « ≤ 1 h » inclusive appliquait le prix de l'heure de livraison
  précédente à un créneau situé exactement 1 h après (un prix horaire couvre
  `[t, t + 1 h)`) : borne désormais stricte (`< 1 h`) dans `freshest_price`
  et `spot_price_at` — à défaut de prix propre au créneau, le pilier prix est
  indéterminé, jamais reconduit.
- **`share-meteo@2` : mix dégénérés écartés de l'apprentissage** (audit
  2026-08) — un mix présent mais de total ≤ 0 (trou de donnée) alimentait les
  climatologies de canal (zéros dans les moyennes de créneau) et la
  calibration éolien/solaire (0 MW face à une vraie météo) ; ces mesures sont
  désormais ignorées entièrement (l'ancre, déjà protégée, ne change pas).
  Expérience non servie — aucun impact sur le contrat `/v1`.
- **`/v1/intensity/forecast` : 400 (et non 500) pour `acv-ademe@2` hors
  national** (audit 2026-08) — le handler était le seul chemin `@2` sans garde
  de région : l'erreur client finissait en `ForecastError::Unavailable` → 500
  `internal`, en contradiction avec `/now`, `/date` et `/stats` (400 explicite,
  ADR-0010 §8). La garde 400 est posée avant l'état de câblage du modèle (la
  faute client prime sur le 404 « non câblé »).
- **`POST /v1/webhooks` : rejets du corps JSON en Problem Details** (audit
  2026-08, ADR-0021) — l'extracteur `axum::Json` brut renvoyait ses rejets en
  `text/plain` (JSON malformé, champ manquant, Content-Type absent, corps trop
  grand) sans `type`/`title`/`code`. Nouvel extracteur `ValidatedJson`
  (symétrique de `ValidatedQuery`, audit F15) : corps `application/problem+json`
  au code stable `bad_request`, statut de la réjection conservé
  (400/413/415/422) ; le 422 (champ manquant/mal typé) est désormais documenté
  dans l'OpenAPI.
- **`version` validée sur `greenest-window`, `/schedule`, `/schedule/slots` et
  `/intensity/below`** (audit 2026-08) — le paramètre y était silencieusement
  ignoré : `?methodology=acv-ademe&version=2` servait la prévision `@1` en
  laissant croire à du `@2`. Comme `/v1/mix` (audit F12) : version inconnue →
  400, et `acv-ademe&version=2` (servie uniquement par
  `/v1/intensity/forecast`) → 400 explicite. Paramètre ajouté à l'OpenAPI.
- **NaN/infini rejetés pour `energy_kwh` (`/v1/schedule`) et `below`
  (`/v1/intensity/stream`)** (audit 2026-08) — `energy_kwh=NaN` passait la
  validation `< 0` et infectait toute l'économie calculée ; `below=NaN`
  désactivait silencieusement le filtre SSE (toute comparaison avec NaN est
  fausse). Rejet 400 « nombre fini » exigé, comme `threshold` sur `/below`.
- **CORS redevenue la couche la plus externe** (audit 2026-08) — le middleware
  d'auth/quota (`enforce`, tier hébergé opt-in) était posé par la composition
  root **au-dessus** de la `CorsLayer` : les préflights `OPTIONS` étaient
  décomptés du seau anonyme (jusqu'à bloquer une appli navigateur à clé dont le
  quota propre était intact) et les 401/429/503 partaient sans
  `Access-Control-Allow-Origin` — réponses opaques en navigateur, `RateLimit-*`/
  `Retry-After` illisibles malgré `expose_headers`. Le layer d'auth est
  désormais appliqué par `router()` **sous** la couche CORS, les `OPTIONS` sont
  exemptés de quota dans `enforce` (défense en profondeur) et le préflight est
  mis en cache côté navigateur (`Access-Control-Max-Age: 3600`).
- **RateLimiter : purge au changement de minute + plafond dur** (audit
  2026-08) — la « purge légère » (`len` > 10 000 → `retain` de la minute
  courante) ne retirait rien pendant une inondation d'identifiants distincts
  (tous de la minute courante) et re-scannait toute la carte **sous le mutex
  partagé à chaque requête** `/v1` (sérialisation de tout le trafic). La purge
  ne tourne plus qu'une fois par changement de minute, et au-delà de 10 000
  identifiants suivis, les identifiants inédits partagent un seau de
  débordement unique — mémoire et CPU bornés même sous rotation d'adresses.
- **Prévision : fin de la relecture de ~10 semaines d'historique à chaque
  requête** (audit perf 2026-08) — les 5 endpoints de prévision (`/forecast`,
  `/greenest-window`, `/schedule`, `/schedule/slots`, `/below`) relisaient
  ~70 j de mesures en base et rebâtissaient la climatologie **par requête**
  (jusqu'à ~13 500 lignes avec `?eligibility=rfnbo`), pour une donnée qui ne
  change qu'au cycle du poller. Nouveau décorateur `CachedForecaster`
  (adapter, port `ForecastModel` inchangé) : série mémorisée par clé
  `(region, methodology, from aligné sur le pas, horizon)`, TTL = intervalle
  de poll (`CARBONFR_POLL_SECS`), taille bornée — seul le trafic
  `from ≈ maintenant` est mis en cache (un `from` explicite passé/futur garde
  exactement le comportement d'avant), appliqué à `climatology@1` **et**
  `acv-ademe@2`. La fenêtre climatologique de part renouvelable de l'overlay
  `rfnbo` (`share-clim@1`) est de même mise en cache (clé = ancre nowcast +
  TTL) — la sémantique mono-forecast (ADR-0026 D16) est préservée : fenêtre
  verte et overlay partagent toujours la même série. ADR-0009 intact : la
  prévision reste calculée à la lecture, jamais persistée.
- **Arrêt gracieux : les flux SSE se ferment à l'arrêt, sortie bornée** (audit
  2026-08) — `with_graceful_shutdown` attendait la fin de **toutes** les
  connexions en vol, or `/v1/intensity/stream` est un flux infini par
  construction (le `Sender` broadcast vit dans l'app) : un seul client SSE
  connecté (ou un onglet `/hydrogene` ouvert) suffisait à ce que chaque arrêt
  orchestré finisse en SIGKILL du superviseur (Docker 10 s, systemd 30 s),
  coupant net les requêtes et écritures en vol. Un `CancellationToken`
  partagé, annulé au signal, déclenche désormais l'arrêt, **clôt les flux
  SSE** (`take_until` propagé via `StreamState`) et arme un délai de grâce
  (8 s) qui force la sortie si le drain traîne malgré tout.
- **Démarrage : les quatre calibrations s'exécutent en parallèle** (audit
  2026-08) — empilées en séquence avant le bind (`climatology@1`,
  `acv-ademe@2`, `share-clim@1`, modèle renouvelable), leurs timeouts
  individuels de 120 s se cumulaient : jusqu'à ~8 min sans écoute HTTP
  (`/health` compris, 502 côté proxy) sur base dégradée, trahissant l'intention
  de `CALIBRATION_TIMEOUT` de borner le boot. `tokio::join!` ramène le pire
  cas au timeout unitaire (calibrations indépendantes, seul le pool sqlx est
  partagé).
- **Poller : plus de rattrapage en rafale des ticks manqués** (audit 2026-08) —
  le comportement tokio par défaut (`Burst`) rejouait d'affilée tous les ticks
  manqués (machine suspendue, cycle plus long que l'intervalle) : autant
  d'appels ODRÉ/ENTSO-E consécutifs pour ré-ingérer la même donnée. Passage à
  `MissedTickBehavior::Delay` — on repart du tick courant en respectant
  l'espacement.
- **`CARBONFR_POLL_SECS=0` refusé à la configuration** (audit 2026-08) — la
  valeur était acceptée puis faisait paniquer le poller à l'exécution
  (`tokio::time::interval` refuse une période nulle) : validation au parse,
  message d'erreur explicite au démarrage.
- **Poller : erreur de lecture de la dernière mesure tracée** (audit 2026-08) —
  une erreur de `latest()` après ingestion était avalée : le SSE et la jauge
  `carbonfr_poller_last_measurement_timestamp_seconds` gelaient sans aucune
  trace au journal. Un `warn` explicite est désormais émis.
- **`share-clim@1` : env de calibration invalide tracée** (audit 2026-08) —
  `CARBONFR_SHARE_CALIBRATE_WEEKS` invalide coupait la feature et
  `CARBONFR_SHARE_CALIBRATE_TO` invalide était remplacée par « maintenant »,
  en silence dans les deux cas (indiscernable d'un opt-out volontaire au
  journal) : un `warn` explicite est désormais émis, comportement de repli
  inchangé.
- **Open-Meteo : plus de zéros fabriqués sur les créneaux sans donnée** (audit
  2026-08) — un créneau dont tous les points de mesure répondaient `null`
  était enregistré `{ wind: 0,0, irradiance: 0,0 }`, indistinguable d'un calme
  plat mesuré. Le bord touché est le **début** de l'archive : les variables
  utilisées (`wind_speed_100m`, `shortwave_radiation`) sont tout-`null` sur
  toute 2016 (données réelles ~2017→, vérifié live), et le plancher
  `weather_min = 2016-01-01` du backfill fabriquait ~8 784 lignes à 0,0
  servies ensuite par `/v1/weather/date`. L'agrégation nationale **saute**
  désormais ces créneaux (série creuse, tolérée par tous les consommateurs) et
  le plancher du backfill est remonté à **2017-01-01** (~12 tranches d'appels
  API voués au tout-`null` économisées ; commentaire de couverture corrigé).

### Sécurité

- **Les clés API invalides ne contournent plus le quota** (audit 2026-08) —
  une requête à Bearer inconnu sortait en 401 **avant** le contrôle de quota :
  le chemin non authentifié le plus coûteux (SHA-256 + un SELECT Postgres par
  requête, pool partagé avec le poller) était le seul jamais throttlé. Les
  échecs de résolution (clé inconnue, base injoignable) sont désormais
  décomptés du **seau anonyme de l'IP** (429 au-delà de la limite), un seau
  déjà épuisé coupe court **avant** l'aller-retour base, et un cache négatif
  borné (empreinte → inconnue, TTL 60 s) évite de re-résoudre la même clé
  invalide rejouée en boucle.
- **`X-Real-Ip` n'est plus lu par défaut, IP toujours validée** (audit
  2026-08) — sous `CARBONFR_TRUST_PROXY=1`, l'en-tête `X-Real-Ip` **cru**
  primait sur le dernier segment de `X-Forwarded-For` : derrière un proxy qui
  ne l'écrase pas (dont l'exemple `deploy/Caddyfile` du dépôt tel quel), le
  quota anonyme était contournable à volonté et le compteur de visiteurs
  gonflable par valeurs forgées. Défaut désormais : **dernier segment de
  `X-Forwarded-For`** (sûr par construction avec tout proxy qui appende),
  valeur toujours parsée comme adresse IP — sinon seau `unknown` ; en-tête
  dédié en **opt-in** explicite via `CARBONFR_REAL_IP_HEADER` (le proxy doit
  l'écraser — `header_up X-Real-IP {remote_host}` ajouté au Caddyfile,
  `deploy/README.md` corrigé).
- **Swagger UI (`/docs`) : version épinglée + Subresource Integrity** (audit
  2026-08) — les assets jsDelivr étaient chargés en version flottante `@5`
  sans SRI : toute release future (ou compromission CDN) exécutait du script
  arbitraire dans la page. Épinglage exact `swagger-ui-dist@5.32.13` +
  attributs `integrity` (SHA-384, vérifiés croisés jsDelivr/unpkg) et
  `crossorigin="anonymous"` sur la feuille de style et le bundle.

## [0.6.1] - 2026-07-04

La page carte `GET /hydrogene` devient embarquable par le site vitrine
(CSP `frame-ancestors`). Hors contrat `/v1`, aucun changement d'API.

### Modifié

- **`GET /hydrogene` embarquable par le site vitrine** : la page carte porte
  désormais `Content-Security-Policy: frame-ancestors 'self'
  https://carbon-fr.kovelt.fr`, ce qui autorise son iframe sur
  `carbon-fr.kovelt.fr` (vignette de la page Hydrogène) tout en primant sur le
  `X-Frame-Options: SAMEORIGIN` posé globalement par le reverse proxy — qui
  reste effectif sur `/docs` et le reste. Uniquement la page : les datasets
  `/hydrogene/*.json|geojson` sont inchangés.

## [0.6.0] - 2026-07-03

La couche **B-light** d'ADR-0025 : `GET /hydrogene`, carte auto-contenue
« électrolyseurs × carbone live » — le croisement infra hydrogène × carbone
temps réel qui n'existe nulle part ailleurs. Hors contrat `/v1`, aucun
changement d'API.

### Ajouté

- **Carte « électrolyseurs × carbone live »** (`GET /hydrogene`, couche B-light —
  [ADR-0029](docs/adr/0029-carte-electrolyseurs-carbone-live.md), chantier H6 de
  la roadmap hydrogène) : page **auto-contenue** (zéro CDN, zéro tuile, zéro
  bibliothèque — SVG maison, thème clair/sombre, palettes validées) croisant les
  **233 électrolyseurs européens géolocalisés** de l'European Hydrogen
  Observatory (© Clean Hydrogen JU, instantané semestriel Dec2025, filtre
  `Water electrolysis`) avec la donnée live de l'API : choropleth des 12 régions
  (`acv-ademe`), bandeau national temps réel (SSE), fenêtres d'éligibilité
  `rfnbo`/`low-carbon`. Fond de carte : IGN Admin Express (Licence Ouverte 2.0)
  + Natural Earth (domaine public) — GISCO/Eurostat écarté (clause commerciale
  EuroGeographics), Vig'Hy écarté (pas de licence publiée). **Hors contrat
  `/v1`** (comme `/docs`) + trois jeux de données embarqués avec provenance
  (`/hydrogene/{sites.json,regions.geojson,pays.geojson}`). Neutralité : la
  page n'affiche jamais une éligibilité **par site** (donnée niveau site
  absente) — la couleur carbone est celle du réseau. Gardé par tests
  (auto-contenance, provenance, contrat du dataset, routes).

## [0.5.0] - 2026-07-03

Le pilier renouvelable du cadre `rfnbo` devient **prévisionnel** : `share-clim@1`
(ADR-0028), gardé par un double GATE (backtest walk-forward + re-jeu de la revue
de neutralité, GREEN). Contrat `/v1` enrichi de façon **purement additive**
(`provenance`, `value_lower`/`value_upper`, `reason`, `share_model`) — aucun
changement cassant.

### Ajouté

- **Part renouvelable prévue pour l'éligibilité rfnbo** (`share-clim@1`,
  [ADR-0028](docs/adr/0028-prevision-part-renouvelable-eligibilite.md), chantier
  H4 de la roadmap hydrogène) — le pilier `renewable-share` de
  `greenest-window?eligibility=rfnbo` était indéterminé sur 100 % des créneaux
  futurs (constat C4 de la revue de neutralité) ; il est désormais servi par une
  climatologie horaire-de-semaine de la part renouvelable, corrigée d'anomalie
  ancrée sur le nowcast, avec **intervalle calibré par quantiles de résidus par
  horizon** : verdict ferme seulement hors recouvrement du seuil 0,90 (règle
  symétrique de l'intervalle bas-carbone), `Indeterminate` sinon, **jamais** de
  prévision au-delà de l'horizon calibré (72 h) ni sans bandes calibrées.
  - **GATE de backtest franchi** (sous-commande `backtest-share`, walk-forward,
    vérité dérivée du mix) sur deux fenêtres indépendantes : RMSE 0,0410 vs
    0,0435 (persistance) sur mars-avril 2026 et 0,0595 vs 0,0640 sur
    oct.-nov. 2025, **0 faux verdict ferme sur 450**.
  - Champs **additifs** : `provenance` (`observed`/`forecast`) servi sur **tous**
    les piliers tranchés (parité de divulgation — l'intensité de l'overlay est
    toujours une prévision, le prix day-ahead une donnée publiée),
    `value_lower`/`value_upper` sur le signal de part prévue, `reason` sur tout
    signal indéterminé (`missing-data`/`beyond-calibrated-horizon`/
    `threshold-within-interval`/`surplus-not-established`), `share_model` sur
    l'overlay ; disclaimer réécrit (provenance de chaque pilier explicitée, sans
    sur-promesse d'horizon). SDK TypeScript et OpenAPI à jour.
  - **GATE de neutralité re-joué** (engagement de la revue) : RED étroit
    (4 constats F1/F3/F6/F12) → 4 correctifs → **GREEN** — revue §6 de
    [`docs/adr/0026-revue-neutralite.md`](docs/adr/0026-revue-neutralite.md).
  - Calibration au démarrage : `CARBONFR_SHARE_CALIBRATE_WEEKS` (défaut 8,
    `0` = off → comportement précédent) et `CARBONFR_SHARE_CALIBRATE_TO`
    (reproductibilité). +1 requête SQL batch par appel `?eligibility=rfnbo`
    (motif F05, garanti par test anti-N+1).

## [0.4.5] - 2026-07-03

GATE de neutralité de la couche « éligibilité électrolyseur » (ADR-0026) :
verdict **GREEN** après 3 correctifs additifs, plus la roadmap hydrogène et
l'addendum de vérification réglementaire sur sources primaires. Aucun
changement cassant.

### Ajouté

- **Roadmap hydrogène** ([`docs/roadmap-hydrogene.md`](docs/roadmap-hydrogene.md)) —
  séquencée par déclencheurs réglementaires (activation de `rfnbo:2026-revision`
  sur texte adopté uniquement, `MixForecast`, couche B-light, signaux de
  veille) ; **addendum ADR-0026** de vérification sur sources primaires
  (2026-07-03) : l'annexe du Règl. (UE) 2025/2359 ne fixe aucun seuil
  électrique (proxy `indicative` confirmé), la révision RFNBO n'est pas
  adoptée ; doc de l'overlay `?eligibility=` ajoutée aux README (racine + SDK).

### Modifié

- **GATE de neutralité de la couche « éligibilité électrolyseur » franchi**
  (ADR-0026 ; revue datée
  [`docs/adr/0026-revue-neutralite.md`](docs/adr/0026-revue-neutralite.md)) —
  évaluation adversariale multi-agents (critiques pro et anti-nucléaire +
  auditeurs symétrie/provenance/mélecture/usage, contre-instruction à 3
  réfutateurs par constat) rejouée sur la **sortie réellement servie**. Verdict
  RED (3 constats majeurs) → 3 correctifs → GREEN au re-test. Correctifs, tous
  **additifs** (aucune rupture de contrat) :
  - le signal d'un pilier dont le seuil a été **surchargé par l'appelant**
    (`?surplus_price_eur_mwh=`, `?low_carbon_threshold_g_per_kwh=`,
    `?electrolyzer_kwh_per_kg=`) est désormais étiqueté `basis: "user-override"`
    au lieu de conserver `regulatory`/`indicative-non-regulatory` (constat C14 —
    un seuil écrasé ne dérive plus du texte canonique) ; suivi granulaire par
    pilier dans `EligibilityRuleset` (`surplus_price_overridden`,
    `low_carbon_threshold_overridden`, méthode `basis_for`) ;
  - le champ `score` des créneaux d'éligibilité est documenté dans le contrat
    OpenAPI comme **interne au cadre** (jamais comparable entre `framework`s :
    `low-carbon` = intensité brute, `rfnbo` = heuristique composite ; comparer
    via `intensity`) (constat C8) ;
  - le `legal_basis` servi pour `low-carbon:2025-2359` attribue correctement le
    comparateur 94 gCO₂eq/MJ au renvoi vers le Règl. (UE) 2023/1185 et
    requalifie l'échéance de consultation nucléaire en **considérant non
    contraignant** (échéance 30/06/2026, lancement non constaté au 2026-07-03 ;
    évaluation contraignante d'ici 07/2028, art. 3) (constat C9 — aligné sur
    l'addendum de vérification sources primaires de l'ADR-0026).

## [0.4.4] - 2026-07-03

Remédiation des **24 constats restants** de l'audit du 2026-07-02 (moyens F07–F19,
bas F20–F31 ; le critique F01 et les hauts F03–F06 sont sortis en `v0.4.3`).
Aucun changement d'API cassant ; le contrat OpenAPI est enrichi (media-types
d'erreur, paramètres requis).

### Sécurité

- **Quota d'abonnements webhook rendu atomique** (audit F22). Le contrôle
  « ≤ 50 abonnements par clé » était un check-then-act (lecture puis insertion
  séparées) contournable par des créations concurrentes. Le comptage et
  l'insertion se font désormais dans une transaction avec verrou consultatif
  Postgres scindé par propriétaire (`pg_advisory_xact_lock`) — plus de fenêtre
  TOCTOU. Le port `SubscriptionRepository::create` porte le plafond et renvoie un
  booléen (inséré / quota atteint).
- **Fuite temporelle à l'entraînement GBDT corrigée** (audit F11). La sélection
  de la météo pour l'entraînement gardait le `run_at` le plus récent sur toute la
  fenêtre, sans le borner par l'origine de chaque exemple — une prévision publiée
  *après* l'origine pouvait fuiter dans les features. La sélection se fait
  désormais **par origine** (`run_at ≤ origine`), comme à l'inférence. Sans effet
  sur les modèles servis (`gbdt@1` ne battait pas `climatology@1`), mais assainit
  toute itération ML future.

### Robustesse

- **XML ENTSO-E malformé ne fait plus paniquer le poller** (audit F14). Un
  `<position>` anormalement grand ou un horodatage tronqué provoquait un panic
  (dépassement `OffsetDateTime + Duration`, slice non-UTF-8) qui tuait le
  processus — contraire au principe « échec par source non bloquant ». Le calcul
  passe par `checked_add`/`checked_mul` → `EntsoeError::Parse`, et le slicing par
  `str::get`. Motif corrigé sur les deux chemins (génération **et** prix).
- **`statement_timeout` Postgres** (audit F09). Le pool ne bornait pas la durée
  d'exécution côté serveur : une requête lente ou une session
  idle-in-transaction pouvait monopoliser une connexion indéfiniment. Ajout de
  `statement_timeout` + `idle_in_transaction_session_timeout` (défaut 30 s,
  `CARBONFR_DB_STATEMENT_TIMEOUT_MS`).
- **Le quota (opt-in) n'engloutit plus `/metrics`, `/health`, `/health/ready`**
  (audit F07). Quand `CARBONFR_RATELIMIT_ENABLED=1`, le middleware s'appliquait à
  toutes les routes, dont les sondes et le scrape Prometheus (429 possible → panne
  auto-infligée). Le middleware ne s'applique plus qu'au contrat `/v1`.

### Corrigé

- **`greenest_window_before` : un créneau unique avant l'échéance est renvoyé**
  (audit F10). Une échéance très proche ne laissant qu'un créneau candidat rendait
  `404 « série insuffisante »` au lieu de ce créneau — le cas d'usage le plus
  critique de `/v1/schedule`.
- **Webhooks : région non-nationale refusée explicitement** (audit F08). Le
  watcher ne surveille que le national ; un abonnement régional était accepté mais
  ne se déclenchait jamais silencieusement. `POST /v1/webhooks` renvoie désormais
  400 pour toute région ≠ nationale.
- **`/v1/mix` valide `version`** (audit F12). Le paramètre `version` documenté
  était ignoré : `version=999` renvoyait 200, `acv-ademe&version=2` servait
  silencieusement le mix `@1`. Les deux renvoient désormais 400 (`/v1/mix` ne sert
  que le mix de production).
- **Méthodologie inconnue → 400** (audit F30). `?methodology=rte-driect` (faute de
  frappe) produisait un `404 no_data` trompeur ; c'est désormais un 400
  « méthodologie inconnue », symétrique au traitement des régions.
- **Intensité consommation indéfinie → `None`** (audit F25). Un cas de transit net
  négatif était clampé à `0 gCO₂eq/kWh` (trompeur) au lieu d'être rapporté absent,
  contrairement à la méthode production-based.
- **`solar_capacity_factor` borné à [0, 1]** (audit F28). Une irradiance > 1000
  W/m² (réflexion de bord de nuage) pouvait dépasser l'invariant documenté.
- **Fusion champ-à-champ dans `upsert_loads`** (audit F24). Deux `LoadRecord`
  complémentaires (réalisée seule + prévue seule) du même lot s'écrasaient au lieu
  de fusionner ; défense contre une future source livrant des lots mixtes.

### Contrat & API

- **Toutes les erreurs de l'OpenAPI en `application/problem+json`** (audit F13).
  Les 34 réponses d'erreur documentaient `application/json` alors que le serveur
  émet bien `application/problem+json` (RFC 9457).
- **Erreurs de désérialisation de paramètres en Problem Details** (audit F15). Une
  valeur non coercible (`?horizon_hours=abc`) renvoyait un `400 text/plain` brut ;
  un extracteur `ValidatedQuery` produit désormais un Problem Details `bad_request`.
- **404 route inconnue en Problem Details** (audit F16). Un chemin inexistant
  recevait le 404 vide d'axum (sans `Content-Type`) ; un fallback renvoie un
  Problem Details `not_found`.
- **`WWW-Authenticate` sur les 401** (audit F21, RFC 6750).
- **`from`/`to` marqués requis dans l'OpenAPI** (audit F26) : ils étaient
  documentés optionnels alors que leur absence donne un 400.
- **Description de `count` clarifiée** sur `/v1/schedule/slots` (audit F27) : le
  plafonnement silencieux au nombre de créneaux disponibles est désormais
  documenté.

### Performance

- **`/v1/intensity/stats` (acv-ademe@2) : dérivation calculée une seule fois**
  (audit F18). Le résumé et la série agrégée refaisaient chacun toute la lecture +
  dérivation ; l'historique est désormais dérivé une fois puis réutilisé
  (`summarize`/`bucketize`).
- **`/v1/weather*` : déduplication déléguée à Postgres** (audit F19). La lecture
  ramenait tout l'historique des runs par échéance avant de le dédupliquer en
  Rust ; une nouvelle méthode `weather_latest` (`DISTINCT ON (valid_at)`) ne
  transfère qu'une ligne par échéance. `weather_range` (historique brut) reste
  intact pour l'anti-fuite GBDT.
- **`record_visit` ne recalcule plus un `COUNT(DISTINCT)` complet** à chaque visite
  déjà comptée (audit F31) : cache mémoire par processus, recalcul seulement à
  l'insertion effective.

### Durcissement

- **Génération de secrets via CSPRNG userspace** (audit F29) : `random_hex`
  (secrets webhook) **et** `generate_api_key` (sous-commande `mint-key`) n'ouvrent
  plus `/dev/urandom` en I/O synchrone sur le runtime Tokio (`rand::rng()`).

### Documentation

- **Invariant de version du port `IntensityRepository`** (audit F17) : les lectures
  ne filtrent que sur `methodology_id` ; l'invariant « au plus une version
  persistée par id » (vrai aujourd'hui) est désormais explicite dans le trait.
- **Compromis fenêtre-fixe du rate-limit documenté** (audit F20) : garde de
  dégradation anti-abus, pas un SLA strict (comptage exact = futur `UsageMeter`).

## [0.4.3] - 2026-07-03

Release patch de sécurité : corrige le contournement SSRF critique du filtre
d'IP des webhooks (F01) et trois autres constats hauts de l'audit du 2026-07-02
(F03–F06). Aucun changement d'API.

### Sécurité

- **SSRF webhooks — contournement du filtre d'IP par encodage alternatif corrigé**
  (audit F01/F23). `validate_webhook_url` détectait un hôte « littéral IP » avec
  `str::parse::<IpAddr>()`, qui ne reconnaît que la forme décimale pointée. Les
  formes décimale entière (`2130706433`), octale, hexadécimale et courte (`127.1`)
  étaient traitées comme des noms de domaine, mais reqwest les normalise en IP et
  s'y connecte **sans** passer par le resolver anti-SSRF — un porteur de clé API
  pouvait ainsi faire joindre par le serveur des services internes (loopback,
  `169.254.169.254`, autres conteneurs). L'analyse passe désormais par `url::Url`
  (le même analyseur WHATWG que reqwest), de sorte que l'hôte validé est
  exactement celui qui sera contacté. Corrige aussi la plage IETF `192.0.0.0/24`
  (seule l'adresse `.0` était filtrée). Aucun changement d'API.
- **Fuite du token ENTSO-E dans les logs corrigée** (audit F06). À chaque erreur
  réseau vers la Transparency Platform, `e.to_string()` propageait l'URL complète
  de la requête — qui porte le `securityToken` en query-string — dans un `warn!`
  du poller, donc dans les logs (surtout `CARBONFR_LOG_FORMAT=json` agrégé). Seule
  la **nature** de l'erreur est désormais journalisée, jamais l'URL (même blindage
  que le DSN Postgres).
- **DoS de l'overlay d'éligibilité corrigé** (audit F05). `GET /v1/intensity/greenest-window?eligibility=…`
  (anonyme, sans rate-limit par défaut) faisait jusqu'à **288 requêtes prix
  séquentielles** (une par créneau) vers le pool Postgres partagé, permettant
  d'affamer le poller et les autres routes. Un **seul** aller-retour couvre
  désormais tous les créneaux, et **aucun** prix n'est requêté pour un cadre sans
  pilier prix (`low-carbon`).

### Corrigé

- **Éligibilité électrolyseur — seuil bas-carbone dérivé borné** (audit F03). Un
  `electrolyzer_kwh_per_kg` absurde (ex. `0.53`, erreur d'unité) dérivait un seuil
  d'intensité gigantesque (~6385 gCO₂eq/kWh) qui échappait à la borne `]0, 1000]`
  du seuil direct et rendait le pilier `low-carbon` trivialement toujours vrai. La
  validation HTTP est resserrée à `[10, 200]` (borne physique) et le seuil dérivé
  est plafonné dans le crate de domaine (défense en profondeur).
- **`GET /v1/weather/date` & `/v1/exchanges/date` — paramètres sans effet retirés**
  (audit F04). Ces deux endpoints documentaient et acceptaient `region`,
  `methodology` et `version` alors qu'ils les **ignorent** (la météo est nationale,
  les échanges n'ont pas de méthodologie). `region=bretagne` renvoyait 200 avec les
  données nationales au lieu du 400 « région inconnue » de `/v1/intensity/date`. Ils
  utilisent désormais une struct dédiée `from`/`to` uniquement (OpenAPI mis à jour).

## [0.4.2] - 2026-07-02

Release patch de sécurité : mise à jour de dépendances sur advisories RustSec
(aucun changement fonctionnel ni d'API).

### Sécurité

- **Dépendances mises à jour sur advisories RustSec** (porte `cargo-deny` de la CI) :
  `quick-xml` 0.40.1 → **0.41.0** (RUSTSEC-2026-0194 : vérification des attributs
  dupliqués en temps quadratique ; RUSTSEC-2026-0195 : allocation non bornée des
  déclarations d'espaces de noms dans `NsReader` — deux DoS sur XML non fiable,
  `adapter-entsoe` parse les réponses ENTSO-E) et `anyhow` 1.0.102 → **1.0.103**
  (RUSTSEC-2026-0190 : *unsoundness* de `Error::downcast_mut()` après `context()`).
  Aucun changement d'API : compilation, tests et parsing des fixtures ENTSO-E inchangés.

## [0.4.1] - 2026-06-22

Correctif d'ergonomie de l'API : la racine de version ne renvoie plus un 404.

### Modifié

- **`GET /v1` redirige (307) vers `/docs`** au lieu de renvoyer un `404`. `/v1` est un
  préfixe de version, pas un endpoint de données — aucune route n'y était montée. La
  redirection oriente l'utilisateur qui tape l'URL de base vers la documentation
  interactive (catalogue des routes). Redirection *temporaire* : `/docs` reste un détail
  d'implémentation, non gravé en cache navigateur.

## [0.4.0] - 2026-06-21

Nouvelle fonctionnalité **couche A « électrolyseur »** (éligibilité carbon-aware
RFNBO / bas-carbone) ; **gouvernance** du dépôt durcie (verrouillage de `main`,
ADR-0027) ; documentation alignée sur l'état réel de l'API.

### Ajouté

- **Couche A « électrolyseur » — éligibilité carbon-aware** (ADR-0025/0026) : overlay
  d'**éligibilité au niveau réseau** par créneau, sous deux cadres neutres et versionnés —
  `rfnbo` (renouvelable, Règl. délégués UE 2023/1184-1185) et `low-carbon` (bas-carbone
  inclusif nucléaire/CCS, acte délégué 2025/2359) — exposé en **extension rétro-compatible**
  de `GET /v1/intensity/greenest-window` (`?eligibility=rfnbo|low-carbon`, axe **orthogonal**
  à `methodology`) + catalogue `GET /v1/eligibility/rulesets`. Nouveau crate domaine **pur**
  `carbonfr-eligibility` (zéro IO). `rfnbo` = *disjonction* (part renouvelable instantanée
  ≥ 0,90 **OU** prix day-ahead ≤ 20 €/MWh — proxies explicitement étiquetés) ; `low-carbon` =
  intensité ≤ seuil **dérivé** `round(3384/53) ≈ 64 gCO₂eq/kWh` (proxy `indicative`,
  `indeterminate` si le seuil tombe dans l'intervalle de prévision). Zone de dépôt toujours
  `FR` ; prix jamais extrapolé au-delà du day-ahead. **SDK TypeScript** + Bruno mis à jour.
  Hors périmètre (disclaimer de neutralité) : gCO₂eq/kgH₂, certification, additionnalité PPA.

### Documentation

- **ADR-0025 — extension hydrogène carbon-aware** (couche A « électrolyseur ») : ADR de
  cadrage + brief d'implémentation intégrés (renumérotés depuis « 0015 », déjà pris ;
  cross-refs réalignées). *Documentation seule* — l'implémentation est livrée à part (cf.
  *Ajouté* ci-dessus).
- **Audit & mise à jour exhaustive de la documentation** vers l'état réel de l'API (v0.3.2,
  contrat `/v1`) : `ARCHITECTURE.md` (5 → 9 crates + `bin/server`, 11 ports réels, roadmap =
  5 phases livrées, déploiement Traefik/GHCR, rollups incrémentaux, §Sources complétée) ;
  `README.md` (corrige l'affirmation « tous les endpoints acceptent `?region=`/`?methodology=` »,
  ajoute tier hébergé/clés API, états 503/404, sous-commandes) ; addenda datés sur plusieurs
  ADR ; `CLAUDE.md`, `GOUVERNANCE.md`, READMEs `deploy`/`bruno`/`sdk`, `.env.example`.
- **ADR-0024 — contre-source France (renouvelables) recherchée puis écartée** : une 2ᵉ source
  française (Cour des comptes EnR mars 2026 + appels d'offres CRE) a été recherchée et vérifiée
  pour réduire l'asymétrie géographique, mais le **GATE de neutralité (re-jeu n°4) est revenu
  ROUGE** (non-commensurabilité grande/petite hydro ; test aveugle : enrichir les seuls
  renouvelables rend la famille devinable, le rééquilibrage nucléaire étant bloqué par les
  licences NC). Au titre du **Principe 0** d'ADR-0024 (« si la neutralité n'est pas garantie,
  ne pas livrer »), le changement est **annulé** ; l'état GREEN (v0.3.2) est conservé.
  `cost.rs` inchangé. Trace : ADR-0024 §1 + addendum re-jeu n°4.

### Gouvernance

- **Politique de contribution & verrouillage de `main`** (ADR-0027) : `main` est
  désormais protégée par un **ruleset GitHub** appliqué (Phase A — solo) — PR
  obligatoire (zéro push direct), **5 status checks stricts** requis (`fmt + clippy`,
  `cargo-deny (licences + advisories)`, `tests (avec PostgreSQL)`, `build release`,
  `SDK TypeScript`), conversations résolues, historique linéaire (squash/rebase),
  force-push & suppression de `main` interdits, `bypass_actors` **vide** (zéro
  exception, mainteneur admin compris). État déclaratif versionné dans
  [`.github/ruleset-main-phaseA.json`](.github/ruleset-main-phaseA.json). Ajout de
  `.github/CODEOWNERS` (inerte en Phase A, prêt pour la Phase B) et des gabarits
  **PR / issue** ; `GOUVERNANCE.md`, `CONTRIBUTING.md` et `README.md` alignés. La
  **Phase B** (1 approbation + revue Code Owners) s'activera à la première
  contribution externe (checklist dans l'ADR).

## [0.3.2] - 2026-06-20

### Ajouté

- **`/v1/cost-reference` — dispersion inter-sources (multi-sources)**. 2e source par
  filière : **IRENA** (LCOE mondiaux 2024) pour les 5 renouvelables, **CRE** pour le
  nucléaire existant — la fourchette mêle désormais dispersion intra-source ET
  inter-sources. Le **nucléaire nouveau reste mono-source** (RTE) faute de 2e source
  primaire licence-compatible (IPCC/NEA/IEA écartés pour clause NC). Deux nouveaux
  champs par entrée : `geography` (`france`/`monde` — IRENA est mondial, souvent plus
  bas que la France) et `technology_source_count` (≥ 2 = multi-sources). **GATE de
  neutralité re-joué (n°3) : GREEN** (asymétrie du neuf jugée *content-blind* —
  IRENA, la source la plus pro-EnR, est incluse ; IEA/NEA pro-pilotable exclues).

### Modifié

- **`/v1/cost-reference` — licences confirmées** (recherche 2026-06-20, sources
  primaires). Pré-condition « licences CdC/RTE » de l'ADR-0024 **levée sous
  conditions**. L'attribution servie (`source_attribution`) est corrigée pour
  refléter le vrai fondement de réutilisation : ADEME = Licence Ouverte / Etalab 2.0 ;
  Cour des comptes = CRPA art. L321-1 + absence de clause non commerciale ; **RTE =
  non-protection des faits (CPI L112-1) + extraction non substantielle** — la mention
  antérieure « données RTE largement en Licence Ouverte » était **inexacte** (la
  valeur vient du rapport, aux mentions légales restrictives). Conditions : chiffres-
  faits uniquement, attribution nominative, lien externe ; **confirmation écrite RTE
  recommandée avant un palier payant** sur sa donnée. ADR-0024 (§5, §risques, statut)
  et revue de neutralité (§licences) mis à jour. *Best-effort, pas un avis juridique.*

## [0.3.1] - 2026-06-20

### Modifié

- **`/v1/price` — valeurs réglementaires 2026 sourcées** (remplacent les
  placeholders best-effort de la 0.3.0). `TrvReference::trv_2026` :
  accise **30,85 €/MWh** (CRE délib. TRVE 2026 n°2026-06 + BOFiP `BOI-RES-EAT-000240`),
  TVA **20 %** unique (BOFiP `ACTU-2025-00057` ; le taux réduit 5,5 % a été supprimé),
  commercialisation **18,11 €/MWh HT** (CRE délib. n°2026-06), acheminement **≈ 78 €/MWh**
  dérivé du **TURPE 7** (CRE délib. n°2025-78) pour un profil 6 kVA / ~2 400 kWh/an.
  L'acheminement en €/MWh reste une conversion profil-dépendante (plage 53–116) ;
  TURPE +3,04 % au 1/8/2026 et accise possiblement réindexée au 2e semestre → à re-millésimer.

## [0.3.0] - 2026-06-20

### Ajouté

- **Prix de l'électricité** (ADR-0023) : `GET /v1/price` et `GET /v1/price/date` —
  décomposition complète du prix payé ancrée sur le **TRV**. Composante énergie =
  **prix spot day-ahead ENTSO-E** (`documentType=A44`) ; + acheminement (TURPE) +
  accise + TVA + résidu commercialisation (constantes de domaine versionnées,
  best-effort 2026 *à sourcer*) ; contexte : mix par filière + technologie
  marginale **estimée**. National. Table `spot_price` (migration `0011`), ingérée
  par le poller si `CARBONFR_ENTSOE_TOKEN`. SDK : `price()` / `priceHistory()`.
- **Couche comparative LCOE** (ADR-0024) : `GET /v1/cost-reference` — coût de
  production par filière en **fourchette** (estimation), nucléaire scindé
  existant/nouveau, **jamais** mis en différence avec le prix de marché. *GATE de
  neutralité* franchi par évaluation adversariale (revue datée
  `docs/adr/0024-revue-neutralite.md`). SDK : `costReference()`. Reste, avant
  publication ferme : confirmer les licences CdC/RTE, multi-source par filière.

## [0.2.1] - 2026-06-17

Aucun changement fonctionnel du service (image identique à 0.2.0 côté binaire).

### CI

- **Release automatisée** : `release.yml` crée désormais la **GitHub Release** au
  push du tag (notes extraites de la section CHANGELOG correspondante), en plus de
  publier l'image GHCR — tag, image et Release restent alignés en une opération.

## [0.2.0] - 2026-06-17

Durcissement de maintenabilité d'API publique : contrat verrouillé, erreurs
standardisées, observabilité et gouvernance de sécurité.

### Ajouté

- **Garde-fou de contrat OpenAPI** : un instantané commité (`openapi.snapshot.json`)
  est comparé en CI au document généré ; toute évolution du contrat `/v1` devient un
  acte volontaire visible dans le diff (ADR-0019).
- **`SECURITY.md`** : politique de signalement de faille (privé via GitHub).
- **Politique de dépréciation** (ADR-0020) : cycle de vie public Actif → Déprécié →
  Retiré, annonce via en-têtes `Deprecation` (RFC 9745) + `Sunset` (RFC 8594), fenêtre
  de retrait ≥ 6 mois (post-1.0) / ≥ 30 j (pré-1.0).
- **`.github/dependabot.yml`** : mises à jour de dépendances (cargo, npm SDK, actions).
- **Observabilité** (ADR-0022) : endpoint `GET /metrics` (format Prometheus, hors `/v1`) —
  fraîcheur du poller, volume/erreurs d'ingestion, appels amont par source (proxy de
  quota), `build_info`. Registre maison, zéro dépendance.

### Modifié

- **Format d'erreur → Problem Details (RFC 9457)** (ADR-0021) : les réponses d'erreur
  passent de `{error, message}` (`application/json`) à `application/problem+json`
  (`type`/`title`/`status`/`detail` + extension **`code`** stable). **Rupture** de
  contrat assumée pré-1.0. Le **SDK** (`@carbon-fr/sdk`) est mis à jour en conséquence
  (`CarbonFrError.code`/`.message`, `ProblemDetails`).

## [0.1.0] - 2026-06-17

Première release publique. Image de production sur GHCR
(`ghcr.io/kovelt/carbon-fr:0.1.0`), déployée sur VPS FR/EU.

### Performance & infra (audit, lot 5)

- **Rollups incrémentaux** (migration `0010`) : les vues matérialisées (rafraîchies
  en entier à chaque cycle — coût O(table) croissant) deviennent de **vraies tables**
  upsertées **par seau touché**. Le poller (`refresh_rollups`) ne réagrège que la
  **fenêtre récente** (7 j) ; le backfill (`rebuild_rollups`) reconstruit tout. Lecture
  `rollup()` inchangée. **Validé sur Postgres réel** (17 tests d'intégration, dont le
  chemin incrémental). Supprime le coût croissant du « partitionnement reporté ».
- **Dockerfile** : cache de build (cache mounts BuildKit pour le registre Cargo et
  `target/`) → recompilations rapides ; note sur l'épinglage par digest.
- **`deploy/README.md`** : clarifie les deux voies (self-hosting Caddy/systemd vs
  prod Traefik d'org), avec les labels Traefik et le rappel `CARBONFR_TRUST_PROXY=1`.

### Contrat & documentation (audit, lot 4)

- **OpenAPI** : ajout du schéma `StreamEventBody` (charge utile du flux SSE,
  jusque-là absent de la spec) + test des schémas étendu (anti-régression).
- **Bruno** : ajout des requêtes manquantes (`/v1/stats`, `/stats/visit`,
  `GET`/`DELETE /v1/webhooks`, `/health/ready`, cas `?version=` invalide).
- **Doc à jour** : CLAUDE.md « État d'avancement » (Phase 5 : échanges, météo,
  renouvelable, déploiement, SDK, audit) + liste des ADR (0017/0018) ; index ADR ;
  ADR-0010 §6 corrigé (acv-ademe@2 dérivé en mémoire, pas de rollup matérialisé) ;
  README roadmap ; `.env.example` (vars ENTSO-E/calibration manquantes) ; tableau
  des variables d'env (`CARBONFR_LOG_FORMAT`) ; message CLI des sous-commandes.

### Sécurité (audit, lot 3)

- **IP client non spoofable derrière proxy** : on lit désormais `X-Real-Ip` (posé
  par le reverse proxy de confiance), sinon le **dernier** segment de
  `X-Forwarded-For` (le proxy ajoute l'IP réelle à droite ; les segments de gauche
  sont fournis par le client). Corrige le contournement du quota anonyme et la
  pollution du compteur de visiteurs via un XFF forgé.
- **Sel visiteur obligatoire en production** : le serveur **refuse de démarrer**
  si `CARBONFR_VISIT_SALT` est absent **et** `CARBONFR_TRUST_PROXY=1` (= derrière
  un proxy = prod) — un sel public rendrait les empreintes d'IP réversibles. En
  dev/self-hosting direct, simple avertissement (parité préservée).
- **Quota d'abonnements webhook par clé** (max 50) : borne le stockage et
  l'amplification de livraisons sortantes.

### Robustesse runtime & données (audit, lot 2)

- **Démarrage borné en temps** : les 3 calibrations au démarrage (prévision,
  acv-ademe@2, renouvelable) sont désormais sous **timeout** (120 s) → repli sur
  non-calibré plutôt que de pendre si la base est lente (gros historique, REFRESH
  concurrent, pool saturé).
- **Séries denses bornées** : `/v1/exchanges/date` et `/v1/weather/date` plafonnés
  à **92 jours** (au lieu de 366) — ~576 lignes/jour (échanges) ou multi-runs
  horaires (météo) gonflaient une réponse non paginée.
- **Migration `0002` idempotente** (`CREATE MATERIALIZED VIEW/INDEX IF NOT EXISTS`).
- **Pool PostgreSQL** : défaut 10 → **20** (partagé API + poller + watcher ; un
  `REFRESH … CONCURRENTLY` monopolise une connexion).

### Ajouté — SDK TypeScript (`@carbon-fr/sdk`)

- Client **TypeScript** ([`sdk/typescript/`](sdk/typescript/)) couvrant tous les
  endpoints `/v1` : typé de bout en bout (une méthode + un type par endpoint),
  **zéro dépendance runtime** (`fetch` natif — navigateur, Node ≥ 18, Deno, Bun),
  flux **SSE** exposé en `AsyncGenerator`, erreurs `CarbonFrError` (`status`/`code`).
  Job CI `sdk-typescript` (typecheck + build) ajouté.

### Mesuré & écarté — prévision météo-pilotée (ADR-0018 étape A)

- **`AnalyzeRenewableSignal`** + sous-commande **`analyze-renewable-signal`** :
  mesure (borne supérieure, renouvelable réel, hors échantillon) si l'anomalie de
  renouvelable améliore la climatologie d'intensité. **Mesuré (2024, national)** :
  gain **0,48 gCO₂eq/kWh (~4 %)**, β ≈ 0. L'outil est validé par tests (détecte un
  signal synthétique, donne β≈0 sans lien). **Conclusion** : le réseau FR
  (nucléaire-dominé, déjà bas carbone) ne tire **pas** de gain notable d'une
  prévision d'intensité météo-pilotée → `forecast@N` **non construit** (même
  discipline que l'ajustement de charge ADR-0011 §4 et le GBDT ADR-0012). La
  dérivation reste précieuse comme **produit** (`/v1/renewable`), pas comme levier
  de précision de prévision.

### Ajouté — exposition de la dérivation renouvelable (ADR-0018)

- **`GET /v1/renewable`** : production renouvelable **estimée** depuis la météo
  courante (éolien/solaire en MW) + **facteur de charge** (0–1, part de la
  capacité installée réalisée), avec les capacités effectives calibrées
  (transparence). Le *moat* rendu visible : « given le vent/soleil actuels, voici
  la production attendue ». Modèle **auto-calibré au démarrage** sur l'historique
  récent (`CARBONFR_RENEWABLE_CALIBRATE_WEEKS`, défaut 52) ; `503` si non calibré.
  Valeurs **modélisées, non mesurées** (champ `source`, attribution Open-Meteo
  CC-BY 4.0). Cas d'usage pur `CalibrateRenewable`. OpenAPI + Bruno.

### Ajouté — météo nationale (ADR-0012/0018)

- **`GET /v1/weather`** (courante) et **`GET /v1/weather/date?from=&to=`**
  (historique depuis 2016) : vent à 100 m (km/h) + irradiance (W/m²), moyenne
  nationale 7 points. Donnée déjà ingérée (substrat de la dérivation
  renouvelable), exposée telle quelle. **Attribution Open-Meteo (CC-BY 4.0)**
  portée dans le champ `source` (crédit + lien + mention de transformation),
  comme l'exige la licence. OpenAPI + Bruno. *(Note gouvernance : l'API gratuite
  Open-Meteo est non-commerciale ; un tier hébergé payant nécessitera un
  abonnement Open-Meteo pour l'ingestion.)*

### Ajouté — dérivation renouvelable, fondation (ADR-0018)

- **Calculateur de domaine pur `RenewableModel`** : météo (vent à 100 m,
  irradiance) → production **éolien/solaire estimée** (MW). Courbe de puissance
  éolienne agrégée (sigmoïde) + modèle PV linéaire ; capacités effectives
  **calibrées par moindres carrés** sur l'historique (`calibrate_renewable`).
- **Backtest `BacktestRenewable`** + sous-commande **`backtest-renewable`** :
  calibration 70 % / test 30 % hors échantillon, vs baseline « moyenne ».
  **Mesuré (2024 S1, national)** : la météo bat le baseline **×2,4 (éolien)** et
  **×3,4 (solaire)** au RMSE ; les capacités calibrées (~22 GW éolien, ~18 GW
  solaire) **retrouvent le parc réellement installé** — dérivation physiquement
  juste. Fondation du *moat* ; exposition (prévision, attribution carbone) à venir.

### Ajouté — échanges transfrontaliers (ADR-0017)

- **`GET /v1/exchanges`** : expose les échanges transfrontaliers par frontière
  (flux net signé FR↔voisin, `> 0` = import vers la France) et l'**intensité
  carbone de chaque voisin** (cycle de vie ADEME), au pas quart d'heure. La
  donnée ENTSO-E était déjà ingérée pour `acv-ademe@2` ; l'endpoint la **sert**
  sans nouvelle ingestion (cas d'usage pur `GetCrossBorderExchanges`, projection
  de lecture). Solde net + totaux import/export + détail par pays. `gb`
  indisponible côté ENTSO-E (Brexit) → absent. OpenAPI + collection Bruno.
- **`GET /v1/exchanges/date?from=&to=`** : série historique des échanges
  (fenêtre ≤ 366 j, pas quart d'heure), même DTO par snapshot.

### Sécurité & robustesse (durcissement pré-déploiement, audit)

- **SSRF webhooks — faille TOCTOU corrigée** : la livraison utilise désormais un
  **resolver DNS custom** interne à reqwest (`PublicOnlyResolver`) qui filtre les
  IP non publiques *au moment où reqwest résout l'hôte* — l'IP contactée est
  exactement celle validée, éliminant le DNS rebinding (l'ancienne « valider puis
  laisser reqwest re-résoudre » était contournable). Redirections refusées,
  `no_proxy`, `connect_timeout`. **Deny-list SSRF complétée** : `0.0.0.0/8`,
  `240/4`, 6to4 `2002::/16`, Teredo `2001::/32`, NAT64 `64:ff9b::/96`.
- **Timeouts sur les clients amont** (ODRÉ, Open-Meteo, ENTSO-E) : sans eux, une
  source qui *pend* gelait l'ingestion indéfiniment. `connect_timeout`/`timeout`.
- **`X-Forwarded-For` non cru par défaut** (`CARBONFR_TRUST_PROXY`, défaut off) :
  sans proxy de confiance l'en-tête est spoofable (contournement du quota anonyme,
  pollution du compteur visiteurs) → ignoré par défaut. À activer derrière le
  reverse proxy de prod.
- **Sel visiteur** : avertissement au démarrage si `CARBONFR_VISIT_SALT` absent
  (le défaut public rendrait les empreintes d'IP réversibles).
- **Supervision des tâches de fond** : le poller/watcher étaient des `spawn` non
  surveillés (panique = mort silencieuse). Supervision **fail-fast** (`select!`)
  → le process s'arrête en erreur si une tâche critique meurt (relance superviseur).
- **Arrêt gracieux sur SIGTERM** (en plus de SIGINT) — signal d'arrêt orchestré.
- **Pool PostgreSQL** : `max_connections` configurable (défaut 10, était 5),
  `acquire_timeout` (échec rapide sous saturation au lieu de pendre), recyclage
  (`idle`/`max_lifetime`).
- **Readiness** : `GET /health/ready` vérifie l'accès à la base (`503` si
  injoignable), distinct de `/health` (liveness). **Retry de connexion DB au boot**.

### Exploitation & contrat d'API (durcissement pré-déploiement, suite)

- **Packaging de production** : `Dockerfile` multi-stage (build `--release
  --locked`, runtime Debian slim, utilisateur **non-root** uid 10001), unité
  **systemd** (`deploy/carbonfr.service`, `Restart=on-failure`, durcissement),
  **Caddyfile** (reverse proxy TLS + en-têtes de sécurité, sonde `/health/ready`),
  `.env.example` documenté. `Cargo.lock` désormais **versionné** (binaire reproductible).
- **Profil release optimisé** (`lto = "thin"`, `codegen-units = 1`,
  `strip = "debuginfo"`) — binaire plus petit et plus rapide.
- **CI** : job **`build-release`** (garantit que le binaire de prod compile et que
  le lockfile est cohérent, `--locked`) + **scan d'advisories quotidien** (cron) —
  une CVE publiée hors fenêtre de PR serait sinon invisible.
- **Observabilité** : `TraceLayer` (tracing par requête) + **logs JSON** optionnels
  (`CARBONFR_LOG_FORMAT=json`) pour l'agrégation en prod.
- **Contrat d'API durci** : `?version=` **inconnue rejetée en 400** (au lieu d'être
  silencieusement ignorée) ; seuil `NaN`/infini rejeté sur `/v1/intensity/below` ;
  **limite de taille du corps** (16 Kio) ; `callback_url` de webhook plafonnée (2048).
- **Robustesse webhooks** : payload JSON centralisé et **échappé**
  (`render_webhook_payload`), **concurrence de livraison bornée** (sémaphore), état
  « précédent » mémorisé **après** lecture réussie de la base (pas de transition ratée).
- **Fuite de DSN évitée** : l'erreur de connexion PostgreSQL ne ré-expose plus la
  chaîne de connexion (mot de passe) dans le message remonté.

### Ajouté

- **Socle hexagonal** : crate `core` (domaine, cas d'usage, ports, sans IO),
  adapters `odre` (ODRÉ/éCO2mix), `postgres` (PostgreSQL natif) et `http`
  (axum), et binaire `carbonfr-server` (composition root + poller unique).
- **API `/v1`** (couverture nationale) :
  - `GET /v1/intensity/now` — dernière intensité carbone (gCO₂eq/kWh) ;
  - `GET /v1/mix` — mix de production par filière (MW) ;
  - `GET /v1/intensity/date?from=&to=` — série historique sur un intervalle ;
  - `GET /v1/intensity/stats?from=&to=[&interval=hour|day]` — résumé
    (moyenne/min/max) et série agrégée depuis les rollups ;
  - `GET /health` — sonde de disponibilité.
- **Backfill historique** national par export de masse ODRÉ
  (`carbonfr-server backfill`), upsert conditionnel au millésime.
- **Rollups** : vues matérialisées horaires et journalières, rafraîchies par le
  poller et le backfill.
- **Méthodologie `acv-ademe@1`** (cycle de vie ADEME, basée production, ADR-0008)
  coexistant avec `rte-direct` : dérivée et stockée à l'ingestion, sélectionnable
  via `?methodology=` sur les endpoints `/v1`.
- **Couverture régionale** (12 régions métropolitaines) : le poller ingère le
  mix régional (éCO2mix régional, `thermique` agrégé) et en dérive l'intensité
  `acv-ademe`. `rte-direct` reste national (taux_co2 publié par RTE).
- **OpenAPI 3.1** dérivée du code (`utoipa`) sous `GET /v1/openapi.json` +
  **Swagger UI** sous `GET /docs`.
- **Collection Bruno** versionnée (`bruno/`) couvrant tous les endpoints
  (cas nominaux national/régional × `rte-direct`/`acv-ademe`, et erreurs 400/404).
- **Prévision d'intensité** (phase 3, ADR-0009) : modèle `climatology@1`
  (climatologie horaire-de-semaine glissante + correction de persistance
  décroissante), fonction de domaine pure + adapter `ClimatologyForecaster`
  (alimenté par l'historique stocké). Exposée sous
  `GET /v1/intensity/forecast?from=&horizon_hours=` (série prévue) et
  `GET /v1/intensity/greenest-window?from=&horizon_hours=&window_minutes=`
  (créneau le plus bas-carbone). Prévisions **non persistées** (calculées à la
  lecture) ; l'identité du modèle est exposée dans chaque réponse.
- **Contrat de prévision `ForecastPoint`** (ADR-0011) : type domaine dédié avec
  **intervalle d'incertitude** (`expected`/`lower`/`upper`), `ModelVersion` et
  **sans `vintage`** — remplace le `Vec<Measurement>` du port `ForecastModel`.
  `GET /v1/intensity/forecast` expose l'intervalle ; `greenest-window` gagne un
  sélecteur `?estimator=central|prudent`.
- **Intervalles par quantiles de résidus par horizon** (ADR-0011 §5) : type
  `HorizonBands` calibré par backtest *walk-forward* (`backtest-bands`) ; les
  bornes **s'élargissent avec l'horizon**. Le serveur auto-calibre au démarrage
  (`CARBONFR_FORECAST_CALIBRATE_WEEKS`), avec repli sur la dispersion par créneau.
- **Framework de prévision ML GBDT** (ADR-0012, tranche 2a) : crate
  `carbonfr-adapter-gbdt` (`gbdt` pur Rust) — *feature engineering* partagé
  train/inférence (anti-fuite), `train_model`, `GbdtForecaster` (artefact
  versionné chargé par chemin), sous-commande `carbonfr-server train`
  (entraîne → sauve → compare `gbdt@1` vs `climatology@1` au backtest).
  *Mesuré* : sans features météo, le GBDT **ne bat pas** la climatologie calibrée
  (attendu — la météo est le levier) ; `climatology@1` **reste servi**.
- **Backfill météo historique + features météo/climatologie** (ADR-0012,
  tranche 2b) : archive des prévisions Open-Meteo (anti-fuite `run_at`), features
  vent/irradiance *as-of* + climatologie de créneau (apprentissage résiduel),
  calcul identique train/inférence. *Mesuré* : `gbdt@1` ne bat **toujours pas**
  `climatology@1` (~2× pire), même entraîné sur l'année entière → baseline
  calibrée difficile ; `@1` reste servi. Correctif : dédup `(region, at)` dans
  l'upsert de charge.
- **Store de prévision météo** (ADR-0012, tranche 1 du modèle ML) : port
  `WeatherForecastSource` + adapter `carbonfr-adapter-meteo` (Open-Meteo, vent à
  100 m + irradiance, agrégés sur 7 points de métropole), store
  `WeatherRepository` (table `weather_forecast`) **daté `(run_at, valid_at)`**
  pour l'anti-fuite, ingéré par le poller. Entrée du futur `GbdtForecaster`.
- **Store de charge** (consommation réalisée + prévue RTE) : table `consumption`,
  ports `ConsumptionRepository`/`ConsumptionSource`, ingestion par le poller
  (conso récente + prévisions J-1/J) et backfill de la réalisée. Entrée
  réutilisable pour le futur modèle ML (ADR-0012). *Note* : l'ajustement
  **linéaire** de la prévision par la charge (ADR-0011 §4) a été essayé puis
  **écarté** — mesuré moins bon que la climatologie seule (cf. ADR-0011).
- **Backtest** du modèle de prévision (`carbonfr-server backtest`, ADR-0009) :
  évaluation *walk-forward* sur l'historique, MAE/RMSE global et par horizon
  (h+1/h+6/h+24), comparés à une référence de persistance — pour mesurer la
  précision plutôt que la supposer. Mode `backtest-sweep` (balayage N × τ).
- **Calibration de `climatology@1`** (addendum ADR-0009) : défauts révisés
  `N = 10 semaines`, `τ = 2 semaines`, calés par backtest sur la donnée réelle
  2024 — le modèle bat désormais la persistance à tous les horizons (l'ancien
  `τ = 6 h` la sous-performait). Formule et contrat d'API inchangés.
- **Méthodologie `acv-ademe@2` consumption-based — domaine pur + vérifiabilité**
  (ADR-0010, tranche A) : trait de domaine `MethodologyCalculator`
  (`RteDirect` / `AcvAdemeProduction` / `AcvAdemeConsumption`), value object
  `CrossBorderFlows` (flux signés par voisin + intensité du voisin, enum
  `Neighbor`), calcul pur *consumption-based* (imports valorisés à l'intensité
  du voisin − exports + **pertes T&D**) — **sans IO**. `acv-ademe@2` est une
  version **distincte** de `@1` (production), qui reste publié (gouvernance
  ADR-0005). Deux endpoints de **vérifiabilité**, sans dépendance externe :
  `GET /v1/methodologies` (catalogue + versions) et `GET /v1/factors` (table des
  facteurs par filière + facteur de pertes T&D). *Le calcul de `@2` sera **servi**
  une fois la source d'import ENTSO-E branchée (tranche B) ; il apparaît `planned`
  dans `/v1/methodologies`.* Défaut de l'API inchangé : `rte-direct`.
- **Adapter ENTSO-E — contexte d'import transfrontalier** (ADR-0010, tranche B
  1/2) : port `CrossBorderSource` + value object horodaté `CrossBorderSnapshot`
  (domaine) et crate `carbonfr-adapter-entsoe`. Pour chaque frontière de la
  France métropolitaine : **flux physique net signé** (`documentType=A11`, import
  − export) et **intensité carbone du voisin** dérivée de sa génération par type
  (`documentType=A75`/`processType=A16`) via les **mêmes facteurs ADEME** que le
  domaine (mapping `PsrType` B01–B25 → filières, zones EIC). Token
  `CARBONFR_ENTSOE_TOKEN` ; jamais appelé par requête utilisateur. Parsing XML
  testé sur fixtures ; *chemins XML/codes calés sur le guide RESTful API ENTSO-E,
  **à valider contre l'API live** (`tests/live.rs`, `--ignored`).*
- **`acv-ademe@2` servie : store + ingestion + lecture** (ADR-0010, tranche B
  2/2) : port + store Postgres `CrossBorderRepository` (table `cross_border_flow`,
  migration `0007`, testé sur Postgres réel) ; le poller ingère le contexte
  d'import à chaque cycle **si `CARBONFR_ENTSOE_TOKEN` est défini** (source
  optionnelle, non bloquante) ; cas d'usage `GetConsumptionIntensity` (calcul
  **à la lecture**, sans stockage de ligne `@2`) exposé via
  **`GET /v1/intensity/now?methodology=acv-ademe&version=2`** (national).
  `acv-ademe@2` passe `served` dans `/v1/methodologies`. Défaut de l'API inchangé
  (`rte-direct`) ; sans token, le calcul renvoie `404` faute de contexte d'import.
- **`acv-ademe@2` sur l'historique et les stats** (ADR-0010 §6) : la méthode
  consommation est servie **à la lecture** au-delà de `/now`, via
  `GET /v1/intensity/date` et `GET /v1/intensity/stats`
  (`?methodology=acv-ademe&version=2`, national). Port
  `CrossBorderRepository::flows_range`, fonction pure `derive_consumption_series`
  (jointure mix × contexte d'import le plus proche), agrégats `summarize`/
  `bucketize` calculés dans le domaine (la série `@2` n'est pas matérialisée).
  `@2` n'existe que là où le contexte d'import a été ingéré.
- **Webhooks — fondation de sécurité** (ADR-0016, tranche A) : tout le code
  **dangereux** posé d'abord, **pur et testé à froid** dans `core` — déclenchement
  **edge-triggered** (`should_fire` : notifie au *franchissement* de seuil, pas à
  chaque cycle), validation **anti-SSRF** de l'URL de rappel (`validate_webhook_url`
  : HTTPS only + deny-list des IP privées/loopback/link-local/réservées, IPv4 et
  IPv6), **signature HMAC-SHA256** tout-Rust (`hmac_sha256_hex`, sans nouvelle
  dépendance, **validée contre les vecteurs RFC 4231**), modèle `Subscription`.
  Ports `SubscriptionRepository` et `Notifier`. Débloqué par l'*ownership* des
  clés API.
- **Webhooks — store, livraison, watcher, endpoints** (ADR-0016, tranche B) :
  table `webhook_subscription` (CRUD **scopé au propriétaire**) ; crate
  `carbonfr-adapter-webhook` (`HttpNotifier`) qui **re-valide l'IP à la résolution
  DNS** (parade TOCTOU), **refuse les redirections** et **réessaie** à *backoff*
  borné ; **watcher** de fond branché sur le flux `IntensityUpdate` (détecte les
  franchissements, signe en HMAC, délègue la livraison) ; endpoints
  `POST`/`GET /v1/webhooks` et `DELETE /v1/webhooks/{id}` (**clé API requise**, le
  secret de signature n'est affiché qu'à la création).
- **Tier hébergé — clés API + quota au bord** (ADR-0015, tranche A) : middleware
  d'authentification (`Authorization: Bearer …`) et de **quota par minute**
  (`401` clé inconnue, `429` quota dépassé + en-têtes `RateLimit-*`/`Retry-After`),
  **opt-in** (`CARBONFR_RATELIMIT_ENABLED`, désactivé par défaut → l'API reste
  anonyme et sans limite, parité self-hosting). Port `ApiKeyRepository` + table
  `api_key` (empreinte SHA-256, **jamais la clé en clair**) ; sous-commande
  `carbonfr-server mint-key`. **`core` strictement intact** : aucun cas d'usage ne
  voit le principal — l'identité reste une préoccupation de bord. *(Métering
  persistant `UsageMeter` et webhooks à venir.)*
- **Prévision `acv-ademe@2` (consumption-based)** (ADR-0013, tranche A) : on
  prévoit les **entrées** (mix par filière + contexte d'import : flux et intensité
  de chaque voisin) par climatologie horaire-de-semaine + correction de
  persistance (formule `climatology@1`, par canal), puis on applique le **même**
  calculateur pur `AcvAdeme` (ADR-0010) — la prévision hérite de la version de
  méthode, reste **auditable** et **converge vers le nowcast** quand l'horizon → 0
  (invariant testé). Fonction domaine `acv_ademe_forecast`, adapter
  `AcvAdemeForecaster<R, C>`, **routage par méthode** au composition root, servi
  via `GET /v1/intensity/forecast?methodology=acv-ademe&version=2` (national).
  *Modèle `acv-clim@1`* ; baseline que le futur `MixForecaster` GBDT + ENTSO-E
  day-ahead devront battre (garde de promotion).
- **Backtest & calibration `acv-ademe@2`** (ADR-0013 §6-7) : cas d'usage
  `BacktestConsumptionForecast` — la vérité `@2` n'étant pas stockée, elle est
  **dérivée** de l'observé (mix + contexte d'import) puis comparée à la prévision
  en *walk-forward* (anti-fuite, vs persistance). Sous-commande
  `carbonfr-server backtest-acv` (MAE/RMSE global + par horizon). Intervalles
  `@2` **calibrés par quantiles de résidus par horizon** et **auto-calibrés au
  démarrage** du serveur (repli sur la dispersion par créneau).
- **Primitives de scheduling carbon-aware** (ADR-0014, tranche A) : fonctions
  **pures** du domaine (zéro nouveau port) sur la prévision, réutilisant le
  sélecteur `central`/`prudent` — créneau contigu le plus bas-carbone **avant une
  échéance**, **lowest-k** créneaux (job divisible), créneaux **sous un seuil**, et
  **annotation d'économie** vs « maintenant » (delta + %, et gCO₂eq absolus si
  l'énergie du job est fournie). Cas d'usage `CarbonAwareScheduler` + endpoints
  `GET /v1/schedule`, `GET /v1/schedule/slots`, `GET /v1/intensity/below`. Posture
  **anonyme/sans état** préservée ; ce sont des conseils sur prévision, **pas du
  pilotage**.
- **Flux live SSE** (ADR-0014, tranche B) : `GET /v1/intensity/stream`
  (`text/event-stream`) pousse un événement `intensity` à chaque mise à jour
  nationale du read-model (cadence du poller), avec filtres optionnels `region`
  et `below=X` et heartbeat keep-alive. Type domaine léger `IntensityUpdate`,
  diffusion par **canal mémoire `tokio::broadcast`** (poller intégré ; migration
  `LISTEN`/`NOTIFY` documentée pour un futur `bin/poller`). **Sans état
  par-client**, anonyme, auto-hébergeable.
- **Compteur de consultation** : `GET /v1/stats` + `POST /v1/stats/visit`
  (port `VisitCounter`). IP **jamais stockée** — empreinte SHA-256 salée
  (`CARBONFR_VISIT_SALT`), déduplication unique par IP/jour ; IP lue via
  `X-Forwarded-For`/`X-Real-IP`.
- **Documentation & gouvernance** : ADR 0001–0009 acceptés (+ addendum ADR-0003),
  ADR 0010–0015 **proposés** (vision forward : `acv-ademe` consumption-based,
  contrat `ForecastPoint`, modèle ML, prévision `acv-ademe`, usage/streaming,
  tier hébergé),
  `ARCHITECTURE.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `GOUVERNANCE.md`,
  et intégration continue GitHub Actions (fmt, clippy, tests + PostgreSQL).
- **Chaîne d'approvisionnement** : politique `cargo-deny` (`deny.toml`) vérifiée
  en CI — licences permissives en liste blanche (compatibles MIT/Apache-2.0),
  avis de sécurité RustSec, et sources de confiance.

### Notes

- `acv-ademe@1` est **basée production** : pour une région importatrice,
  l'intensité reflète la production locale, pas la consommation (imports =
  version consommation, `acv-ademe@2`).
- La prévision (`/forecast`, `/greenest-window`) relève de la phase 3.
