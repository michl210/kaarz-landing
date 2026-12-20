# Kaarz landing

Site vitrine statique (un seul `index.html`, sans build), déployé sur Vercel.

## Modifier la page

- **Variantes par angle publicitaire** : `/organisation`, `/gain-de-temps`, `/clients`, `/suivi`, `/pilotage` (ou `?angle=…`). Les textes du hero sont dans l'objet `ANGLES` de `index.html`. Pour un nouvel angle : une entrée dans `ANGLES` et une ligne dans `vercel.json`.
- **Vidéo de démo** : déposer le MP4 dans `/video/`, puis renseigner `VIDEO = {src, poster}`. Elle remplace alors la démo interactive.
- **Google Analytics 4** : renseigner `GA4_ID` (chargé seulement après « Accepter » ; le bandeau le mentionne alors tout seul).
- **Vraies captures** : chaque écran reconstitué est un bloc HTML commenté, remplaçable par une `<img>`.
- **Avis clients** : emplacement commenté dans la section réassurance, à remplir seulement avec de vrais témoignages.

## Mesure

Chaque CTA porte `data-track` (nom dans la mesure Kaarz) et `data-ev` (`primary`, `secondary`, `pricing`).
Événements : `cta_primary_click`, `cta_secondary_click`, `pricing_click`, `video_play`, `form_start`, `form_submit`
(un `<form data-form="nom">` les déclenche). Envoyés à `dataLayer`, à Meta (événements personnalisés) et à GA4 après consentement.
