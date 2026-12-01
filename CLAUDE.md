# COALA-WEAR : site international coalawear.com

Ce repo sert **uniquement le site international** https://coalawear.com : 14 langues (en, de, es, it, nl, pt, pl, da, fi, no, sv, hu, ro, el). **Aucune page en français ici** : le site FR est https://blousecoala.fr, repo `Francois44200/coala-blouse`. Toute modification de contenu FR se fait dans ce repo-là, jamais ici. `/fr/*` est redirigé en 301 vers blousecoala.fr.

Produit : COALA, *transfer garment* édité par Connect Link (Loos, Eurasanté). Boutique : https://shop.connectlink.fr (Shopify, séparée de ce repo).

Builder.io est **abandonné** (déc. 2026) : tout le travail se fait ici, avec Claude Code. Ses fichiers (`AGENTS.md`, `.builder/`) et le serveur Express du template ont été supprimés ; les images sont hébergées dans `public/images/`, plus sur le CDN Builder.

## Règles de travail (obligatoires)

- **Jamais de push direct sur `main`.** Une branche par sujet, une PR. Fred vérifie sur la deploy preview Netlify, puis **merge lui-même**. Pas de merge sans demande explicite.
- Une étape à la fois, avec un **récapitulatif fichier par fichier avant chaque commit**.
- **N'invente aucun contenu** : chiffre, témoignage, résultat, certification, partenaire, prix, délai. En cas de doute, signale-le en commentaire `// TODO` (ou `{/* TODO */}` en JSX) et dans la PR.
- Les CTA d'achat pointent **uniquement** vers `https://shop.connectlink.fr`, avec `target="_blank" rel="noopener noreferrer"`. Jamais `coala-9533.myshopify.com`, jamais d'iframe.
- Ne réécris jamais l'historique git (rebase de `main`, force-push, reset) sans le demander.
- N'affiche jamais la valeur d'une variable d'environnement (ni dans une réponse, ni dans un commit, ni dans un log).
- Vérifie toujours sur un build réel (`npm run build:client`) et, après la PR, sur la deploy preview, avant de dire que c'est fait.

## Stack et commandes

React 18 + TypeScript, Vite 8, React Router 6 (SPA), Tailwind CSS 3, React Helmet Async, Lucide React. Gestionnaire de paquets : **pnpm** (`pnpm-lock.yaml`, champ `packageManager`). Node ≥ 20.19 (Netlify : Node 22).

```bash
pnpm install --frozen-lockfile
npm run dev            # serveur de dev Vite (port 8080)
npm run build:client   # ce que Netlify lance : build Vite + pré-rendu SEO
npm run typecheck      # tsc
npm test               # vitest
```

`npm run build:client` produit `dist/spa` : `vite build`, puis `build:seo`, qui pré-rend le `<head>` de chaque page (168 fichiers HTML), génère `sitemap.xml` et `_redirects`. Le `<body>` reste rendu côté client.

## Structure

- `client/App.tsx` : routes = locales × pages (`HOSTED_LOCALES` × `PAGE_KEYS`).
- `client/i18n/locales.ts` : liste des langues, détection (`detectLocale`), `FR_SITE_URL`.
- `client/i18n/routes.ts` : **table des slugs par langue** (`SLUGS`), `pathFor`, `urlFor`, `alternatesFor` (hreflang). Les slugs `fr` pointent vers blousecoala.fr.
- `client/i18n/content/<page>.tsx` : textes EN (référence) ; `client/i18n/content/<lang>/<page>.tsx` : traductions. `useCopy` retombe sur l'anglais si une traduction manque. Une modification de texte EN doit être répercutée dans les 13 autres langues, ou signalée en `TODO` dans la PR.
- `client/pages/*.tsx` : composants de page (noms historiques en français : `LaBlouseCoala`, `Devis`…).
- `client/seo/pages.ts` : titles, descriptions, JSON-LD ; `client/components/coala/Seo.tsx` : balises Helmet.
- `netlify/edge-functions/lang-redirect.ts` : redirection de `/` selon la langue (voir plus bas).
- `client/components/ui/` : seuls les composants réellement utilisés sont gardés (toasts, tooltip, menu déroulant du sélecteur de langue). Pour en ajouter un, utiliser shadcn (`components.json`) et ajouter le paquet Radix correspondant.
- `public/images/` : photos et logo du site. Un `og:image` doit être une URL absolue.

## Netlify

- Projet `loquacious-daffodil-7e8fbc`, domaine coalawear.com, déploie `main` (publication automatique activée). Deploy previews sur chaque PR.
- `netlify.toml` : `npm run build:client`, publie `dist/spa`, fallback SPA `/* → /app.html` (200).
- `_redirects` est **généré au build** par `scripts/prerender.mjs` (politique de confidentialité de chaque langue → boutique, `/fr/*` → blousecoala.fr). Ne pas le créer dans `public/`.
- Edge function `lang-redirect.ts` sur `/` uniquement : laisse passer tout ce qui n'est pas GET/HEAD (sinon les envois de formulaires sont perdus) ; robots → `/en/` ; puis cookie `coala_lang` > pays IP > langue du navigateur > `en` ; `fr` → blousecoala.fr. Question ouverte : garder, changer l'ordre ou supprimer (le brief EN recommandait aucune redirection automatique). Ne pas modifier sans validation.

### Formulaires (Netlify Forms)

| Formulaire | Champs | Composant |
|---|---|---|
| `contact-intl` | nom, prenom, email, telephone, profil, objet, message, rgpd, langue, page, bot-field | `client/pages/Contact.tsx` |
| `devis-intl` | societe, contact, email, adresse, quantite, date, infos, rgpd, langue, page, bot-field | `client/pages/Devis.tsx` |

- Envoi en `fetch` POST urlencodé sur `/`, honeypot `bot-field`.
- **La version HTML statique cachée de chaque formulaire est dans `index.html`** : c'est elle que Netlify détecte. Tout champ ajouté ou renommé dans un composant doit l'être aussi dans `index.html`, sinon Netlify l'ignore.
- Notifications e-mail configurées dans Netlify (Forms → Submission notifications).

## SEO

- Canonical auto-référent sur coalawear.com, jamais croisé avec blousecoala.fr ; `og:url` = canonical.
- Hreflang : 15 langues + `x-default` (→ `/en/`) sur les pages indexables ; `fr` pointe vers la page équivalente de blousecoala.fr (la réciproque doit exister côté FR).
- JSON-LD : Organization avec `@id` `https://blousecoala.fr/#organization`, partagé par les deux sites (choix voulu), `sameAs` croisés ; WebSite, WebPage ; Product sur la page produit ; FAQPage sur la FAQ.
- Pages légales en `noindex`, sans hreflang.
- `public/robots.txt`, `public/llms.txt` (anglais) ; `sitemap.xml` généré.

## Règles éditoriales

- **Langue de référence : anglais britannique** (en-GB, à confirmer).
- **Glossaire imposé** : *transfer garment* (jamais « blouse » ni « gown »), *family caregiver*, *care professional*, *healthcare assistant*, *musculoskeletal disorders (MSDs)*, *patient hoist*, *mechanical lifting aid*, *care home*, *home care*.
- **CTA** : *I care for a loved one*, *I equip a care team*, *Order COALA*, *Request a quote*, *Talk to us before buying*.
- **Promesse** (FR : « La blouse de transfert qui protège celles et ceux qui aident ») ; **deux parcours** : *family caregivers* (achat sur la boutique) et *care teams* (devis, démo).
- **Ton** : humain, concret, rassurant, **sans surpromesse médicale**. COALA n'est pas un *patient hoist*. Ne jamais promettre une prise en charge financière.
- **Qui porte le vêtement** : le site actuel dit que l'aidant ou le soignant le porte et que la personne aidée tient les poignées. Le sujet est marqué « à trancher » côté client : ne pas modifier ce point sans validation.
- Charte : palette `#FFFFFF`, `#F7FAFC`, `#173B66`, `#1D74D8`, `#DCEEFF`, `#243447`, `#E7EDF3`, `#7FB7E8` ; typo Inter / Manrope / Satoshi ; icônes au trait 1,5 px ; photos terrain réelles, pas de stock médical.
- Coordonnées : Connect Link, 70 rue du Docteur Yersin, Bio-incubateur Eurasanté, 59120 Loos ; contact@connectlink.fr.

## Variables d'environnement

`.env` n'est plus versionné. **Aucune variable d'environnement n'est nécessaire** au build ni au site. Si une variable devient nécessaire, ajouter son nom (sans valeur) dans `.env.example` et la valeur dans Netlify (Project configuration → Environment variables).

