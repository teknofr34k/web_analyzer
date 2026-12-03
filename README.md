# WebTrust — addon 100 % autonome (Firefox)

Extension Firefox (Manifest V3) qui analyse **entièrement dans le navigateur**
le niveau de risque des sites consultés et affiche un verdict **SAFE / UNCERTAIN / RISKY**.

**Aucun serveur, aucun Python, aucune clé API, aucune IA, aucun abonnement.**
Il suffit de charger le dossier `extension/dist/` dans `about:debugging` →
« Ce Firefox » → « Charger un module complémentaire temporaire » (ou d'installer
le `.xpi` généré par `npm run pack:xpi`), puis de recharger l'extension après chaque build.

## Fonctionnement

- Page d'événement MV3 (`background.scripts` + `type: module`, plus fiable que le
  service worker dans Firefox) : détecte chaque navigation (`webNavigation`), normalise
  le domaine, lance l'analyse en parallèle (timeout global 10 s), pose le badge
  vert/orange/rouge, et redirige vers une page d'avertissement **non bloquante**
  si le verdict est RISKY (boutons « Retourner en sécurité » / « Continuer malgré le risque »).
- API `browser.*` (promesses natives Firefox) dans tout le code.
- Modules d'analyse embarqués (`src/engine/`) :
  - **réputation** : listes téléchargées (OpenPhish, Phishing.army, Feodo Tracker —
    gratuites, sans clé) stockées localement, rechargées toutes les 6 h ;
  - **DNS / IP / ASN** : DoH (`dns.google`) + Team Cymru via DoH TXT ;
  - **RDAP** : bootstrap IANA puis registre public (sans clé) ;
  - **TLS** : test HTTPS + certificats CT via CertSpotter (gratuit, sans clé) ;
  - **HTTP / redirections** : fetch manuel, re-vérification anti-SSRF à chaque saut ;
  - **typosquatting** : Levenshtein + homographes + sous-domaines trompeurs ;
  - **URL** : IP littérale, domaine long, punycode, sous-domaines excessifs.
- Scoring : risque **0–100** (0 = légitime). SAFE 0–19 (uniquement si couverture
  ≥ 70 % et aucun indicateur critique), UNCERTAIN 20–59, RISKY 60–100.
  Un domaine listé phishing/malware force **RISKY 100**.
- Stockage : `browser.storage.local` (cache 6 h, historique, liste blanche,
  paramètres, flux). Mode hors ligne : cache local, jamais SAFE si couverture faible.
- Confidentialité : jamais de mots de passe, cookies, formulaires ni URL complètes ;
  seul le domaine normalisé est comparé aux listes.

## Dev

```bash
cd extension
npm install
npm test          # tests du moteur (pur + réseau live + e2e complet)
npm run build     # -> extension/dist/ (chargeable tel quel dans Firefox via about:debugging)
npm run pack:xpi  # -> webtrust/webtrust-extension-1.0.0.xpi
```

## Arborescence

```
extension/
  public/manifest.json       # MV3 Firefox, browser_specific_settings.gecko, host_permissions <all_urls>
  src/engine/                # moteur embarqué (scoring, modules, feeds, store)
  src/background/index.ts    # page d'événement (background.scripts, type module)
  src/popup/  src/warning/  src/dashboard/
  tests/                     # vitest
  scripts/pack-xpi.mjs       # empaquetage .xpi
backend/                     # (optionnel, non requis) moteur Python/FastAPI historique
docs/                        # architecture, sécurité, confidentialité, API locale
```
