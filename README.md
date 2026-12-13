# Site officiel — Aboubacar Sidiki Sanoh / SanohTech

Site en une seule page, publié avec GitHub Pages. **Tout le contenu se modifie sans code** depuis le tableau de bord Pages CMS : https://app.pagescms.org

## Modifier le site sans code (Pages CMS)

1. Va sur https://app.pagescms.org et connecte-toi avec ton compte GitHub.
2. Ouvre le dépôt `mon-portefolio`.
3. Choisis une rubrique dans le menu de gauche : Profil & accueil, À propos, Parcours, Activités, SanohTech, Réalisations, Vision, Objectifs, Réseaux sociaux, Communauté, Contact.
4. Modifie, ajoute, supprime ou réordonne les éléments, puis clique sur **Save** (Enregistrer).
5. Le site en ligne est mis à jour automatiquement en une à deux minutes.

La photo de profil se change dans « Profil & accueil » (bouton d'envoi d'image). Les images envoyées sont rangées dans le dossier `images/`.

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | La mise en page du site (styles, scripts). Le texte vient des fichiers `_data` |
| `_data/*.yml` | Le contenu du site, une rubrique par fichier (modifiés par Pages CMS) |
| `_data/plateformes.yml` | Fichier technique : nom et logo de chaque réseau social |
| `_includes/icone.html` | Fichier technique : affichage des icônes et des drapeaux |
| `_config.yml` | Réglages de GitHub Pages |
| `.pages.yml` | Réglages du tableau de bord Pages CMS (rubriques et champs) |
| `images/logo.png` | Logo complet SanohTech (1024 × 1024), déclaré à Google comme logo de la marque |
| `images/favicon-48.png`, `images/favicon-192.png` | Icône du site (monogramme « ST ») : onglet du navigateur, menu, section SanohTech |
| `images/apple-touch-icon.png` | Icône affichée quand on ajoute le site à l'écran d'accueil d'un iPhone |
| `images/og-image.png` | Image d'aperçu quand le lien est partagé (WhatsApp, Facebook, LinkedIn…) |
| `images/photo.jpg` | Ta photo professionnelle (carré 800 × 800) |
| `favicon.svg` | Ancienne icône (bouclier « S »), plus utilisée |
| `googlea8d63ae3dd60c59b.html` | Fichier de vérification Google Search Console : **ne pas supprimer** |
| `robots.txt`, `sitemap.xml` | Fichiers pour les moteurs de recherche (Google) |

## Adresse du site

Le site est publié à l'adresse https://papasidiki.github.io/mon-portefolio/. Cette adresse est inscrite dans `index.html`, `robots.txt`, `sitemap.xml` et `.pages.yml` (réglage `media.output`). Si tu prends plus tard un nom de domaine (par exemple sanohtech.com), remplace-la partout par la nouvelle.

## Google Search Console

- **Fait (12 déc. 2026)** : propriété « Préfixe de l'URL » `https://papasidiki.github.io/mon-portefolio/` validée par le fichier `googlea8d63ae3dd60c59b.html` (ne pas le supprimer), sitemap `sitemap.xml` envoyé, indexation de la page d'accueil demandée.
- **À suivre** : rapports « Sitemaps », « Pages » et « Performances » dans Search Console.

Le site contient des données structurées Schema.org (`Person`, `Organization` et `WebSite`). Elles relient ton nom, SanohTech et tes réseaux sociaux. Les autres façons d'écrire ton nom (Aboubakar, Sidiki Sanoh, Sanoh Aboubacar…) se gèrent dans Pages CMS, rubrique « Profil & accueil ». Les réseaux ajoutés dans la rubrique « Réseaux sociaux » sont aussi déclarés automatiquement à Google.

Le logo de SanohTech déclaré à Google est `images/logo.png`. Pour le changer, remplace ce fichier par un PNG carré (au moins 512 × 512 px) en gardant le même nom, et remplace aussi les icônes `favicon-48.png`, `favicon-192.png` et `apple-touch-icon.png`.

## Formulaire de contact

Par défaut, le formulaire prépare le message dans WhatsApp, adressé au numéro indiqué dans « Profil & accueil ».

Pour recevoir les messages par email à la place :

1. Crée un formulaire gratuit sur https://formspree.io avec ton adresse email.
2. Dans Pages CMS, rubrique « Profil & accueil », colle l'adresse fournie (par exemple `https://formspree.io/f/abcd1234`) dans le champ « Adresse Formspree ».

## Pour aller plus loin (avec du code)

- **Nouvelle section** : copie une section entière dans `index.html`, de `<section class="band" …>` jusqu'à `</section>`, crée le fichier `_data` correspondant et ajoute la rubrique dans `.pages.yml`.
- **Couleurs** : modifie `--acc` en haut du `<style>` dans `index.html`.
