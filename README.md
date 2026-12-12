# Site officiel — Aboubacar Sidiki Sanoh / SanohTech

Site statique en un seul fichier (`index.html`). Il n'utilise aucune bibliothèque et n'a besoin d'aucune installation.

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | Le site complet : contenu, styles et scripts |
| `favicon.svg` | Icône du site (bouclier « S » SanohTech) |
| `images/apple-touch-icon.png` | Icône affichée quand on ajoute le site à l'écran d'accueil d'un iPhone |
| `images/og-image.png` | Image d'aperçu quand le lien est partagé (WhatsApp, Facebook, LinkedIn…) |
| `images/photo.jpg` | Ta photo professionnelle (carré 800 × 800, recadrée sur le visage) |
| `googlea8d63ae3dd60c59b.html` | Fichier de vérification Google Search Console : **ne pas supprimer** |
| `robots.txt`, `sitemap.xml` | Fichiers pour les moteurs de recherche (Google) |

## Avant la mise en ligne (3 étapes)

1. **Photo.** Ta photo est dans `images/photo.jpg` (carré 800 × 800 px, environ 115 Ko). Pour la changer, remplace ce fichier en gardant le même nom. Si le fichier manque, le site affiche tes initiales « AS ».
2. **Adresse du site.** Le site est publié avec GitHub Pages à l'adresse https://papasidiki.github.io/mon-portefolio/. Cette adresse est déjà inscrite dans `index.html`, `robots.txt` et `sitemap.xml`. Si tu prends plus tard un nom de domaine (par exemple sanohtech.com), remplace-la partout par la nouvelle.
3. **Mises à jour.** Chaque modification envoyée sur la branche `main` du dépôt est mise en ligne automatiquement en une à deux minutes.

## Google Search Console

1. Ajoute ton domaine sur https://search.google.com/search-console
2. Choisis la vérification par « balise HTML ». Dans `index.html`, décommente la ligne `google-site-verification` et colle le code qui t'est donné.
3. Soumets le sitemap : `https://papasidiki.github.io/mon-portefolio/sitemap.xml`. Avec une adresse en sous-dossier, Google ne lit pas le `robots.txt` : la soumission du sitemap dans Search Console est donc l'étape importante.

Le site contient des données structurées Schema.org (`Person`, `Organization` et `WebSite`). Elles relient Aboubacar Sidiki Sanoh, SanohTech et tes profils sociaux, et aident Google à comprendre ces liens. En revanche, rien ne garantit l'apparition d'un Knowledge Panel : Google en décide seul.

## Formulaire de contact

Par défaut, le formulaire vérifie les champs, puis prépare le message dans WhatsApp, adressé au +224 624 704 777. Le visiteur n'a plus qu'à appuyer sur « Envoyer ».

Pour recevoir les messages par email à la place :

1. Crée un formulaire gratuit sur https://formspree.io avec ton adresse email.
2. Dans `index.html`, en bas du fichier, colle l'adresse fournie, par exemple `const FORM_ENDPOINT = "https://formspree.io/f/abcd1234";`

## Faire évoluer le site

- **Nouvelle réalisation** : dans la section « RÉALISATIONS », copie un bloc `<li class="card">…</li>`, puis change le texte et l'icône (`#i-cap`, `#i-trophy`, `#i-code`, `#i-teach`, `#i-globe`, `#i-rocket`, `#i-phone`, `#i-shield`, `#i-video`, `#i-users`, `#i-laptop`).
- **Nouvelle section** (certifications, projets, vidéos, articles…) : copie une section entière, de `<section class="band" …>` jusqu'à `</section>`. Donne-lui un `id` unique et ajoute le lien correspondant dans le menu `<nav class="menu">`.
- **Couleurs** : modifie `--acc` en haut du `<style>`. Il y a une valeur pour le thème clair et une pour le thème sombre.
