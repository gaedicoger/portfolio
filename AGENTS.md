# Contexte du projet — Portfolio de Gaédic Oger

## Le projet
Portfolio personnel multi-profil (dev, et à venir : ingénieure pédagogique, artiste).
Site statique en **HTML / CSS / JavaScript vanilla, sans framework ni build**.
En ligne : https://gaedicoger.github.io/portfolio/

## Structure
- `index.html` : structure principale
- `css/` : un fichier par section (`base`, `nav`, `sections`, `presentation`, `skills`, `projets`, `formations`, `parcours`, `footer`)
- `js/` : un fichier par fonctionnalité (`main`, `projets`, `modal_projets`, `formations`, `parcours`, `skills`, `envelop`)
- `data/data-dev.json` : contenu du profil dev (projets, formations, compétences), chargé avec `fetch()`
- `images/`, `fonts/`, `svg/` : ressources
- `.github/workflows/static.yml` : déploiement GitHub Pages à chaque push sur `master`

## Lancer en local
`fetch()` impose un serveur local : Live Server (VS Code) ou `npx serve .`

## Conventions
- Langue : **français** pour les textes du site, les commentaires et les messages de commit.
- Commits : préfixes courts `feat:` / `fix:` / `docs:` / `style:` / `refactor:` + description en minuscules.
- Branches : on travaille sur `dev`, on fusionne dans `master` pour déployer.
- Pas de framework, pas de dépendance npm : garder le site 100 % statique.
- Contenu des projets : se modifie dans `data/data-dev.json`, pas en dur dans le HTML.
- Accessibilité : HTML sémantique, attributs `alt`, contrastes suffisants, navigation clavier.

## Règles pour l'IA dans ce dépôt
- Gaédic est en formation (titre CDA) : c'est **son** code. Explique avant de proposer,
  propose des modifications ciblées plutôt que de réécrire des fichiers entiers.
- Ne jamais lancer `git commit`, `git push` ou un déploiement : c'est Gaédic qui le fait.
- Ne jamais ajouter de secret (clé d'API, mot de passe) dans le dépôt : tout est public.
