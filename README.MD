# 👻 amiaghost

**Reduce your surface. Become unfindable.**
An offline, single-file OPSEC hygiene tracker: turn privacy best practices into a scored checklist and watch your exposure gauge slide from *Exposed* to *Ghost*.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Offline](https://img.shields.io/badge/runs-100%25%20offline-35d0ba)
![No tracker](https://img.shields.io/badge/trackers-none-f0663f)
![Single file](https://img.shields.io/badge/build-single%20HTML%20file-4f6bff)

**🌐 Live:** https://weder77.github.io/amiaghost/ · **Languages:** [English](#english) · [Français](#français)

<p align="center">
  <img src="screenshot.png" alt="amiaghost — exposure surface tracker" width="720">
</p>

> Replace `screenshot.png` with a capture of the app (drop the file at the repo root, or update the path).

---

## English

### What it is

`amiaghost` answers one question — *am I a ghost?* — and helps you get there. It's a personal dashboard that turns solid privacy/OPSEC practices into a weighted, gamified checklist. Tick a setting, score points, and a semicircular gauge glides across six tiers: **Exposed → Traceable → Careful → Discreet → Stealth → Ghost**.

It's built for people who want to shrink their **automatable exposure** — the kind any OSINT tool scoops up in a single lookup — without pretending anonymity is achievable.

### Privacy first — and it means it

A privacy tool has no business phoning home. So it doesn't:

- **100% offline.** No network requests, no analytics, no remote fonts, no CDN.
- **No tracker, no account, no backend.** Everything runs in your browser.
- **Your data stays yours.** Progress is saved in your browser's local storage; export/import a `.json` backup whenever you want.
- **One file.** The whole app — checklist, gauge, and guide — is a single `index.html`. Read it, audit it, host it anywhere.

### Features

- **Weighted scoring** that teaches priority: the *non-crossing rule* is worth the most (20 pts), broker cleanup the least. You can't score high by only doing the easy stuff.
- **Exposure gauge** shifting from warm (exposed) to cool (ghost) as coverage rises.
- **Recurring settings** (self-OSINT, breach checks, quarterly audit) resurface as *due again* 90 days after they were last ticked — because a footprint decays on its own.
- **Built-in guide:** an 18-term glossary, 9 deep-dive best practices, 8 debunked myths, a threat-model framework, and a self-audit toolkit.
- **FR / EN toggle** with automatic browser-language detection.

### Usage

- **Just try it:** open the [live site](https://weder77.github.io/amiaghost/).
- **Run it locally (recommended for saved progress):** download `index.html` and double-click it. Local storage persists across sessions on your machine.
- **Self-host:** drop `index.html` on any static host (GitHub Pages, Netlify, your own server).

### Extending it

All content lives in plain data structures at the top of the `<script>` in `index.html`:

- Add a checklist item → append an entry to `DATA` (`id`, `pts`, `label`, optional `why`, `priority`, `recurring`). The scoring and gauge recompute themselves.
- Add a glossary term or best practice → append to `GLOSSARY` / `BP`.
- Every string is a `{ fr, en }` pair, so new content stays bilingual by design.

### Deploy on GitHub Pages

1. Put `index.html` at the repo root.
2. **Settings → Pages → Deploy from a branch → `main` / `(root)`**.
3. Wait ~1–2 min for the first build. Your site: `https://<user>.github.io/amiaghost/`.

### Disclaimer

This is a personal hygiene aid, not a guarantee of anonymity. It reduces **future** exposure; it can't scrub what's already indexed, cached, or leaked. Adapt the checklist to your own threat model.

---

## Français

### C'est quoi

`amiaghost` répond à une seule question — *suis-je un fantôme ?* — et t'aide à le devenir. C'est un tableau de bord personnel qui transforme les bonnes pratiques de privacy/OPSEC en une checklist pondérée et gamifiée. Tu coches un réglage, tu gagnes des points, et une jauge semi-circulaire glisse entre six paliers : **Exposé → Repérable → Prudent → Discret → Furtif → Fantôme**.

Pensé pour qui veut réduire son **exposition automatisable** — celle que n'importe quel outil OSINT ramasse en un lookup — sans prétendre à un anonymat illusoire.

### Privacy d'abord — et ce n'est pas qu'un mot

Un outil de privacy n'a rien à faire d'appeler l'extérieur. Donc il ne le fait pas :

- **100 % hors-ligne.** Aucune requête réseau, aucune analytics, aucune police distante, aucun CDN.
- **Aucun tracker, aucun compte, aucun backend.** Tout tourne dans ton navigateur.
- **Tes données restent à toi.** La progression est enregistrée dans le stockage local du navigateur ; export/import d'une sauvegarde `.json` quand tu veux.
- **Un seul fichier.** Toute l'app — checklist, jauge, guide — tient dans un unique `index.html`. Lisible, auditable, hébergeable partout.

### Fonctionnalités

- **Barème pondéré** qui enseigne la priorité : la *règle de non-croisement* pèse le plus (20 pts), le curatif (brokers) le moins. Impossible de scorer haut en ne faisant que le facile.
- **Jauge d'exposition** qui passe du chaud (exposé) au froid (fantôme) à mesure que la couverture monte.
- **Réglages récurrents** (self-OSINT, vérif de fuites, audit trimestriel) qui repassent en *à refaire* 90 jours après leur dernière validation — parce qu'un footprint se re-dégrade tout seul.
- **Guide intégré :** glossaire de 18 termes, 9 bonnes pratiques approfondies, 8 idées reçues démontées, un cadre de modèle de menace et une boîte à outils pour t'auditer.
- **Toggle FR / EN** avec détection automatique de la langue du navigateur.

### Utilisation

- **Juste l'essayer :** ouvre le [site en ligne](https://weder77.github.io/amiaghost/).
- **En local (recommandé pour sauvegarder ta progression) :** télécharge `index.html` et double-clique dessus. Le stockage local persiste d'une session à l'autre sur ta machine.
- **Auto-héberger :** dépose `index.html` sur n'importe quel hébergement statique (GitHub Pages, Netlify, ton propre serveur).

### L'étendre

Tout le contenu vit dans des structures de données en clair, en haut du `<script>` de `index.html` :

- Ajouter un item → une entrée dans `DATA` (`id`, `pts`, `label`, `why` optionnel, `priority`, `recurring`). Le barème et la jauge se recalculent seuls.
- Ajouter un terme de glossaire ou une bonne pratique → dans `GLOSSARY` / `BP`.
- Chaque chaîne est une paire `{ fr, en }` : le nouveau contenu reste bilingue par construction.

### Déployer sur GitHub Pages

1. Place `index.html` à la racine du repo.
2. **Settings → Pages → Deploy from a branch → `main` / `(root)`**.
3. Attends ~1–2 min pour le premier build. Ton site : `https://<user>.github.io/amiaghost/`.

### Avertissement

C'est une aide à l'hygiène personnelle, pas une garantie d'anonymat. Ça réduit l'exposition **future** ; ça ne peut pas effacer ce qui est déjà indexé, mis en cache ou fuité. Adapte la checklist à ton propre modèle de menace.

---

## License

[MIT](LICENSE) © Weder77