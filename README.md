# Sibile

Application d'aide au quotidien pour une personne âgée, pensée pour l'iPad en mode paysage (application web installable / PWA), en français. Gros boutons, gros texte, couleurs franches.

- **Accueil** : « Bonjour Mamie Yo », la date du jour, les rappels du jour à cocher, 4 grands boutons et l'accès au courrier.
- **Mes rappels** : rappels du jour et de la semaine (médicaments, sport, rendez-vous, démarches), ajout et suppression.
- **Appeler** : un contact = une grande carte. FaceTime (vidéo, audio, message) ou WhatsApp.
- **Mon sport** : séance du jour en 5 exercices doux, chacun avec une animation qui montre le mouvement, les étapes, les consignes lues à voix haute, un compteur de mouvements ou un minuteur.
- **Mes repas** : un menu différent chaque jour (matin, midi, soir), adapté au diabète, aperçu des 6 jours suivants et ajout des ingrédients à la liste de courses.
- **Mes progrès** : marches de la semaine, ressenti après la marche, programme tapis en 4 étapes.
- **Mes courses** : liste classée par rayon, produits habituels, ajout des ingrédients des repas du jour.
- **Comprendre un courrier** : photo d'un courrier envoyée à un proche, conseils anti-arnaque lus à voix haute.
- **Réglages** : nom affiché, contacts, étape du programme, export / import de sauvegarde JSON.

Les données restent dans le navigateur de l'iPad (`localStorage`, clé `sibile_v1`). Pensez à exporter régulièrement.

> Le programme de sport et les menus sont des propositions générales : ils sont à valider avec le médecin.

## Installation sur iPad
Ouvrir le lien GitHub Pages dans Safari → Partager → « Sur l'écran d'accueil » → Ajouter.

## Prochaines étapes
- Liste de courses et rappels partagés entre l'iPad et le téléphone d'un proche (base de données en ligne).
- Explication automatique des courriers par une IA (via un petit serveur, pour protéger la clé API).

Technologies : HTML, CSS, JavaScript (sans framework), service worker pour le hors-ligne.
