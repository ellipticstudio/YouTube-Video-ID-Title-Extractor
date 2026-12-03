# YouTube Video ID & Title Extractor

Petit script JavaScript exécutable dans la console du navigateur pour extraire les identifiants (`url_id`) et les titres (`youtube_title`) des vidéos présentes dans le DOM d'une page **YouTube** ou **YouTube Studio**, puis exporter le tout au format CSV (`;`) avec copie automatique dans le presse-papiers.

## Fonctionnement

1. **Détection des liens et IDs :** Parcourt les balises `<a>` contenant `watch?v=` ou `/video/` et extrait l'identifiant vidéo de 11 caractères.
2. **Déduplication :** Regroupe les résultats par `url_id` via un `Map` afin d'éviter les doublons.
3. **Extraction du titre :**
   - Recherche d'abord un conteneur vidéo (`ytcp-video-row`, `ytd-rich-item-renderer`, `ytd-grid-video-renderer`, `ytd-video-renderer`, ou `a.parentElement`).
   - Cible en priorité `#video-title`, `#video-title-link` ou `.video-title`.
   - À défaut, inspecte les lignes de texte du conteneur (en privilégiant les lignes contenant `Session`, `MXH`, `Mix` ou `Track`, sinon la première ligne non vide), puis les attributs `title`, `aria-label` ou `innerText` du lien.
4. **Nettoyage et filtrage :** Retire une éventuelle durée préfixée (ex. `1:00:01 `) et écarte les titres vides, de 3 caractères ou moins, ou composés uniquement d'un horodatage (`MM:SS` / `HH:MM:SS`).
5. **Export CSV et presse-papiers :** Génère un CSV délimité par `;` avec l'en-tête `url_id;youtube_title`, l'affiche avec `console.log()` et tente de le copier via `navigator.clipboard.writeText()`.

## Utilisation

1. Ouvre la page YouTube ou YouTube Studio contenant les vidéos à extraire.
2. Fais défiler la page si nécessaire pour charger les éléments souhaités dans le DOM.
3. Ouvre les outils de développement du navigateur (`F12` ou `Ctrl+Shift+I` / `Cmd+Option+I`) et va dans l'onglet **Console**.
4. Colle et exécute le script :

```javascript
{
    const allLinks = Array.from(document.querySelectorAll('a[href*="watch?v="], a[href*="/video/"]'));
    const map = new Map();

    allLinks.forEach(a => {
        const href = a.href || '';
        const match = href.match(/(?:v=|\/embed\/|\/v\/|\/vi\/|\/video\/)([a-zA-Z0-9_-]{11})/);
        
        if (match) {
            const urlId = match[1];

            if (!map.has(urlId)) {
                const container = a.closest('ytcp-video-row, ytd-rich-item-renderer, ytd-grid-video-renderer, ytd-video-renderer') || a.parentElement;

                let title = '';

                if (container) {
                    const titleEl = container.querySelector('#video-title, #video-title-link, .video-title');
                    if (titleEl) {
                        title = (titleEl.innerText || titleEl.textContent || titleEl.getAttribute('title') || '').trim();
                    } else {
                        const lines = (container.innerText || '').split('\n').map(l => l.trim()).filter(Boolean);
                        title = lines.find(l => /Session|MXH|Mix|Track/i.test(l)) || lines[0] || '';
                    }
                }

                if (!title) {
                    title = a.getAttribute('title') || a.getAttribute('aria-label') || a.innerText || '';
                }

                // Nettoyage : retire la durée si elle est collée au début (ex: "1:00:01 ")
                title = title.replace(/^\d{1,2}:\d{2}(?::\d{2})?\s*/, '').trim();

                if (title && title.length > 3 && !/^\d{1,2}:\d{2}(?::\d{2})?$/.test(title)) {
                    map.set(urlId, title);
                }
            }
        }
    });

    const results = [];
    map.forEach((title, urlId) => {
        results.push(`${urlId};"${title.replace(/"/g, '""')}"`);
    });

    if (results.length === 0) {
        console.warn("⚠️ Aucun titre trouvé.");
    } else {
        const csvOutput = "url_id;youtube_title\n" + results.join('\n');
        console.log(csvOutput);
        
        navigator.clipboard.writeText(csvOutput).then(() => {
            console.log(`✅ Succès ! ${results.length} vidéos extraites (url_id et youtube_title).`);
        });
    }
}
