# Rituel — tableau de bord personnel

Un tableau de bord qui rassemble en un seul endroit les liens que vous ouvrez chaque jour, vos activités récurrentes et vos tâches de la semaine. Il tient dans **un seul fichier HTML**, sans build, sans compte, sans serveur : vos données restent dans votre navigateur.

👉 **[Ouvrir Rituel](https://flo-programmation.github.io/rituel-dashboard/)**

![Aperçu en thème clair](docs/apercu-clair.png)

---

## Ce que fait Rituel

**Un parcours tiré au sort chaque jour.** Vous déclarez vos activités une fois (lecture, code, sport, veille…). Chaque matin, Rituel en tire un parcours au hasard. Vous validez au fil de la journée, l'anneau se remplit.

**Une série à ne pas casser.** Un jour avec au moins une activité validée prolonge la série. Le record est affiché à côté. Un bouton « jour de repos » protège la série quand vous coupez volontairement.

**Des niveaux.** Sept paliers, tous les 10 heures cumulées, de *Premier pas* à *Maître du rituel*. Contrairement à la série, cette progression ne repart jamais de zéro.

**Vos liens en un clic.** Vos raccourcis du quotidien, avec une recherche instantanée.

**Une semaine en grille horaire.** Chaque tâche ajoutée avec une heure se place dans le calendrier de la semaine, à sa place, avec sa durée. Les tâches qui se chevauchent s'affichent côte à côte.

**Un minuteur.** Lancez-le sur une activité, il compte dans la barre du haut et enregistre les minutes réelles à l'arrêt. Il survit au rechargement de la page.

**Vos flux RSS.** Les derniers articles de vos sources, fusionnés et triés par date.

---

## Démarrer

### En ligne

Rien à installer : [flo-programmation.github.io/rituel-dashboard](https://flo-programmation.github.io/rituel-dashboard/)

### Chez vous

Téléchargez `index.html` et ouvrez-le dans votre navigateur. Tout fonctionne, **sauf les flux RSS** : ouvert depuis un fichier local, le navigateur bloque une partie des requêtes réseau. Pour les flux, passez par une URL `http(s)` — la version en ligne, ou un petit serveur local :

```bash
python3 -m http.server 8000
# puis http://localhost:8000
```

### Votre propre copie

```bash
git clone https://github.com/Flo-Programmation/rituel-dashboard.git
```

Déposez `index.html` sur n'importe quel hébergement statique, ou activez GitHub Pages sur votre fork : *Settings → Pages → Branch: main → /(root)*.

---

## Premiers pas

À la première ouverture, un encart propose les trois actions utiles. Dans l'ordre conseillé :

1. **Créez 4 à 8 activités.** Donnez un nom, une durée prévue, et un lien si l'activité se passe sur un site. Elles alimentent le tirage quotidien.
2. **Réglez vos objectifs.** Cliquez sur *Objectif du jour*, dans la colonne de gauche : nombre d'activités tirées chaque jour (5 par défaut) et objectif d'heures hebdomadaire.
3. **Ajoutez vos liens favoris.**
4. **Cliquez sur « Bonjour »** pour renseigner votre prénom.

Ensuite, l'usage quotidien tient en deux gestes : ouvrir la page, cliquer sur les activités faites.

---

## Les pages

| Page | Contenu |
|---|---|
| **Vue d'ensemble** | Le parcours du jour, les statistiques de la semaine, les liens, la liste et les flux |
| **Activités** | Record, jours actifs, temps total, régularité sur 26 semaines, et la liste complète (modifier, supprimer, minuteur) |
| **Liens** | Tous les liens enregistrés, modifiables |
| **Calendrier** | La semaine en grille horaire, navigable |
| **Ma liste** | Les tâches du jour |

Un clic sur un jour du mini-calendrier ouvre la semaine correspondante.

---

## Flux RSS

Collez l'adresse d'un flux (`.../rss`, `.../feed`, un fichier `.xml`) — **ou simplement l'adresse du site**. Dans ce cas Rituel lit la page, cherche le flux qu'elle déclare, et à défaut essaie les adresses habituelles (`/rss`, `/feed`, `/rss.xml`, `/feed.xml`, `/atom.xml`, `/index.xml`). Quand il trouve, il mémorise la vraie adresse.

Sous la carte, **chaque flux affiche son état** : pastille verte avec le nombre d'articles, ou pastille rouge avec la raison exacte de l'échec.

Trois chemins sont tentés dans l'ordre :

1. **Lecture directe** du XML — aucun service tiers, mais elle ne marche que si le site autorise les requêtes externes (en-tête CORS), ce que la plupart des sites de presse ne font pas.
2. **[rss2json](https://rss2json.com)** — gratuit et sans clé, mais limité en nombre de requêtes par minute et par jour. Au-delà, le message « limite du service atteinte » s'affiche : attendez une minute.
3. **[AllOrigins](https://allorigins.win)** en dernier recours.

Un site qui ne publie aucun flux ne peut pas être suivi : c'est une limite du web, pas du tableau de bord.

---

## Vos données

Tout est stocké dans le `localStorage` de votre navigateur. **Rien n'est envoyé nulle part**, il n'y a ni compte ni serveur. En conséquence :

- Les données sont propres à **un navigateur sur un appareil**. Chaque visiteur du site a les siennes.
- Vider les données de navigation les efface.
- Pour changer d'appareil, utilisez **Export** puis **Import** (icônes en bas de la colonne de gauche) : un fichier `rituel-sauvegarde.json`.

L'import accepte aussi une sauvegarde **SkillForge** : plateformes, historique et liens sont convertis automatiquement.

L'icône corbeille efface tout, après confirmation.

---

## Raccourcis clavier

| Touche | Action |
|---|---|
| `/` | Rechercher un lien |
| `n` | Ajouter (selon la page affichée) |
| `Échap` | Fermer la fenêtre ouverte |

---

## Sous le capot

Un fichier HTML autonome : CSS et JavaScript inclus, icônes en SVG intégré, aucune dépendance à installer, aucune police externe. Les deux seuls appels réseau sont les services de lecture de flux listés plus haut, et uniquement si vous ajoutez un flux.

- Thèmes clair et sombre, suivant le réglage du système par défaut, commutables à la main.
- Mise en page adaptée au mobile, avec barre d'onglets en bas.
- Animations désactivées si votre système demande des animations réduites.

![Aperçu en thème sombre](docs/apercu-sombre.png)

---

## Licence

Aucune licence n'est encore définie. En l'état, le code reste sous droit d'auteur : les autres peuvent le consulter, mais pas le réutiliser librement. Pour autoriser la réutilisation, ajoutez un fichier `LICENSE` (MIT est le choix habituel pour ce type de projet).
