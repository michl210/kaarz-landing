# Kaarz landing

Site vitrine statique (un seul `index.html`, sans build), déployé sur Vercel.

## Modifier la page

- **Sections**, dans l'ordre : hero, démonstration (`#fonctionnalites`), problèmes, étapes (`#comment`), bénéfices, tarifs (`#tarif`), questions (`#faq`), appel final.
- **Captures** (`img/`) : ce sont de vraies captures de l'appli, avec des données d'exemple. Chaque écran existe en `-1600` et `-960` (ordinateur) et `-tel-640` (téléphone). Ne jamais y mettre de vrai client.
- **Vidéo de démo** (`video/`) : un fichier pour ordinateur et un pour téléphone, chargés seulement au clic (constante `VIDEO`).
- **Police** : Archivo variable, réduite aux caractères français, hébergée dans `fonts/`.
- **Tarifs** : les prix sont dans les attributs `data-m` (mensuel) et `data-y` (annuel), et dans les données structurées en tête de page. Ils doivent rester égaux à ceux de l'appli (`src/lib/plans.ts` du dépôt kaarz).
- **FAQ** : chaque question existe deux fois, dans la page et dans le bloc JSON-LD `FAQPage`. Modifier les deux.
- **Variantes par angle publicitaire** : `/organisation`, `/gain-de-temps`, `/clients`, `/suivi`, `/pilotage` (ou `?angle=…`). Les textes du hero sont dans l'objet `ANGLES`. Pour un nouvel angle : une entrée dans `ANGLES` et une ligne dans `vercel.json`.
- **Google Analytics 4** : renseigner `GA4_ID` (chargé seulement après « Accepter » ; le bandeau le mentionne alors tout seul).

## Mesure

Chaque lien ou bouton suivi porte `data-track` (nom dans la mesure Kaarz) et, pour les CTA, `data-ev` (`primary`, `secondary`, `pricing`).
Dans l'admin, tout nom qui commence par `cta:` compte comme un clic vers l'essai : ne pas utiliser ce préfixe pour autre chose.

| Ce qu'on mesure | Où |
| --- | --- |
| Page vue, temps passé | mesure Kaarz (`view`, `leave`) |
| Défilement 25, 50, 75, 90, 100 % | mesure Kaarz (`scroll`), `scroll_depth` dans `dataLayer` et GA4 |
| CTA principal | `cta:*`, `cta_primary_click` |
| Démonstration | `demo:*`, `cta_secondary_click`, `video_play` au premier lancement |
| Clic par offre | `cta:pricing-solo`, `cta:pricing-atelier`, `cta:pricing-premium` (une fois par visite), `pricing_click` |
| Inscription terminée | dans l'appli (`StartTrial` côté Meta, inscriptions dans l'admin) |

Ne pas compter ses propres visites : ouvrir une fois `https://app.gokaarz.fr/moi` dans chaque navigateur (annuler : `/moi?compter=1`). Le cookie `kz_moi` coupe la mesure et les pixels.
Meta et GA4 ne reçoivent rien avant « Accepter ».
L'API `/api/t` n'accepte que les types `view`, `click`, `scroll`, `leave` et `consent` : tout autre type fait rejeter le lot.
