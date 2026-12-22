# CLAUDE.md — Cours RP Zenkai (Konoha)

## Contexte du projet

Ce dossier contient les cours RP Naruto du serveur **Zenkai**, village de **Konoha**. L'application HTML principale (`gestion_cours_zenkai.html`) est un outil de gestion **multi-sensei** : chaque professeur personnalise son profil et l'interface s'adapte entièrement (nom, nature, personnalité, annonces, citations, skin visuel).

- **Repo GitHub** : https://github.com/zartuf27/zenkai-cours-konoha (public)
- **App en ligne (GitHub Pages)** : https://zartuf27.github.io/zenkai-cours-konoha/gestion_cours_zenkai.html
- **Lore serveur** : dossier frère `C:\Users\ludov\Projets\Zenkai RP\Vault Zenkai-RP` (Vault Obsidian, candidatures, règles)
- **Temporalité** : 1 semaine IRL = 1 an RP / 1 session (18h→4h) = 1 mois IG

## Déploiement & partage

L'app est hébergée via **GitHub Pages**. Pour mettre à jour chez tous les profs :
```bash
git add gestion_cours_zenkai.html
git commit -m "description du changement"
git push
```
Déploiement auto en ~1 min. Chaque prof ouvre le même lien, son profil/progression reste dans **son** localStorage (aucun conflit).

| Partagé (HTML sur GitHub) | Personnel (localStorage du prof) |
|---------------------------|----------------------------------|
| Cours, contenu, techniques, notes | Profil sensei (nom, nature, type, rang...) |
| Citations, annonces, skins | Progression (checkboxes) |
| Design, animations | Historique des cours donnés |
| Références (mudras, armes, natures) | Mode sombre, animations on/off |

## Structure du dossier

```
gestion_cours_zenkai.html  — App principale (~11700 lignes, tout-en-un)
index.html                 — Redirection de la racine du site vers l'app (évite le 404)
tools/verifier.mjs         — Vérificateur (syntaxe, cohérence, HRP, sync, test navigateur)
package.json               — Dépendances des outils uniquement (jsdom) — l'app n'en a aucune
sw.js                      — Service Worker PWA (cache hors-ligne)
manifest.json              — Manifest PWA (installable sur mobile)
icon-192.svg               — Icône PWA (symbole Konoha)
donnees_cours.json         — Données structurées (synchronisé avec le HTML)
img_cycle_natures.png      — Schéma cycle des 5 natures (utilisé dans les cours)
img_kekkei_genkai.png      — Diagramme des Kekkei Genkai (utilisé dans les cours)
CLAUDE.md                  — Ce fichier (instructions pour Claude)
GUIDE-PARTAGE.md           — Guide multi-sensei (déploiement, profil, progression)
.gitignore                 — Exclut images lourdes, .docx sources, .claude/, cache graphify, DEBUG/ (sauvegardes de profs pour diagnostic)
théorique/                 — Cours théoriques (.docx, .md) + images + directive format + propositions
FUTON/                     — Supports Futon (.md/.txt) intégrés dans les 4 techniques Futon
Pratique/                  — 15 cours pratiques (.docx) dont nature pratique et kenjutsu
Cours du sensei renard/    — Cours d'un autre sensei (7 .md + HTML + script)
Hishiba/                   — Assets visuels (images de référence)
graphify-out/              — Graphe contextuel Graphify (graph.json, rapport, converted/)
.claude/skills/            — Skills projet versionnées (zenkai-cours : procédure d'ajout d'un cours)
```

## Les 73 cours (par module)

Regroupement d'affichage : dans `D.cours[]`, il n'y a que **9 modules** (voir Icônes). Les 20 techniques de nature sont toutes dans `Ninjutsu`, le Genjutsu dans `Combat`, et les 4 autres cours en attente dans `Tactique`, Shizen to Sosen no Michi (en attente lui aussi) dans son propre module `Traditions`.

| Module | Cours |
|--------|-------|
| Fondamentaux | Règles d'Or, Nindo, Volonté du Feu, Histoire de Konoha, Chroniques de Konoha — Tomes I à IV, Règlement Intérieur (archivé) |
| Traditions | Shizen to Sosen no Michi |
| Chakra | Décomposition du Chakra, Mudras, Nature de Chakra |
| Combat | L'Arsenal du Shinobi — Tome I, Les Arts Ninja — Tomes I et II, Théorie Taijutsu, Armes Ninja, Kenjutsu — Initiation, Kenjutsu — Lame Simple, Lame Pénétrante, Ruée Acérée, Kenjutsu — Lame Double (Nitōryū), Kenjutsu — Lame Lourde, 4 cours du Kenseikan (en attente) |
| Taijutsu | La Bourrasque Ardente, Pied de l'Aube |
| Ninjutsu | Saut de Chakra, Analyse et Combat par Nature, Permutation |
| Ninjutsu Raiton | Rayon Instantané, Boule Fulgurante, Ruée Foudroyante, Zone Fulgurante |
| Ninjutsu Katon | Boule de Feu, Mur de Feu, Balsamine, Shurikens Pourpres |
| Ninjutsu Futon | Spirale de Vent, Mur de Vent, Spirales Cinglantes, Onde de Choc |
| Ninjutsu Suiton | Crystal Aqueux, Mur Aqueux, Bulles d'Eau, Prison Aqueuse |
| Ninjutsu Doton | Mur de Roche, Expulsion Rocheuse, Terre Mouvante, Prison de Roche |
| Spécialisation | Les Spécialisations du Shinobi — Tome I, Infiltration (théorie), Infiltration (pratique), La Traque, L'Enquête |
| Terrain | Course d'orientation, Pays du Feu — Visite, À la découverte du monde shinobi — Tome I |
| Tactique | Simulation de bataille, L'Art du Commandement, Les Jeux d'Influence, Jeu du Roi, Capture de Drapeau, Simulation de Mission, Simulation d'Escorte |
| 🧪 En attente de validation | L'Éloquence Absurde, Le Cours Inversé, La Chasse au Sensei, Information & Communication en mission, Le Genjutsu — Théorie, Shizen to Sosen no Michi |

### Parcours par grade (cours obligatoires avant examen)

Annonce de la Direction de l'Académie (décembre 2026). La constante `PARCOURS` liste les cours par passage (Genin, Genin Confirmé, Chūnin) et `renderParcours()` les affiche sur le Dashboard ; `passageRequis(c)` ajoute la mention « 🎓 Obligatoire » sur la page d'un cours. Les techniques de nature et de combat du rang visé (Genin = D, Genin Confirmé = C) sont résolues selon la nature et la voie du sensei. Tout (techniques comprises) est obligatoire dès maintenant (confirmé par l'utilisateur le 21/12) ; les mécanismes `dispo:'next'` (« année prochaine ») et `tousStyles` ne servaient plus et ont été retirés du code le 21/12. La page Cours regroupe ces cours dans leur propre catégorie « 🎓 Obligatoire — Passage X » (et le filtre Catégorie « Obligatoire ») ; ils quittent alors leur module. Les supports Mudras, Règles d'Or (hiérarchie), Volonté du Feu et Nindo ont un bloc « Complément » tiré des livres. Mises à jour de l'annonce (21/12 puis 22/12) : les listes Genin Confirmé (Monde shinobi I, Arts Ninja I, Chroniques Tomes I à IV, Simulation de bataille, Arsenal, Saut de Chakra) et Chūnin (Jeux d'Influence, Art du Commandement, Spécialisations, Arts Ninja II, Permutation) sont celles fournies par l'utilisateur le 22/12 ; les techniques de nature et de combat du rang visé restent obligatoires. Le Règlement intérieur est archivé (`archive:true`) : hors des listes, visible seulement dans la catégorie 🗄️ Archive en bas de la page Cours. Les quatre tomes des Chroniques sont obligatoires (précision de l'utilisateur le 21/12).

Les 12 cours tirés des livres viennent de la bibliothèque « La Bibliothèque du Savoir » (https://claude.ai/artifact/SB5qdmyKacHKdHo2teF7Yw, auteur Yaïko Okira) : support condensé, **sans** les épreuves ni leurs réponses. Les Tomes II à IV ont été lus dans le navigateur (le texte de la bibliothèque n'est pas récupérable par requête) ; l'adresse suivie de `#livre-chro1-page-N` (`chro2`, `chro3`, `chroniques4`) ouvre un livre à la page voulue (`-page-0` : la page de titre). Titres des tomes : I, L'Ère des Fondateurs ; II, L'Ère de la Paix Brisée ; III, L'Ère du Sang et de la Reconstruction ; IV, L'Ère des Chapeaux Contestés. Les cinq cours (Tomes I à IV et Histoire de Konoha) ont été relus phrase par phrase contre la bibliothèque le 21/12.

## Architecture du HTML

### Vue d'ensemble des pages (sidebar — 12 vues)

| Page | ID | Fonction |
|------|----|----------|
| 📊 Dashboard | `dashboard` | Carte sensei, stats globales, progression par module, cours en cours |
| 📚 Cours | `cours` | Liste filtrable (texte, catégorie, module, rang, état) |
| 🎓 Cours obligatoires | `obligatoire` | Prérequis par passage de grade (`renderObligatoire()`, liste commune avec le Dashboard : `coursDuPassage()`) |
| *(détail)* | `detail` | Bouton « 📋 Copier pour les élèves » en haut, 2 onglets (🎤 Support oral / 📋 Marqueurs), techniques, checklist, compteur |
| 🤞 Mudras | `mudras` | Référence des 12 mudras |
| 🔥 Natures | `natures` | 5 natures, cycle, kekkei genkai, bannière perso |
| 👑 Hiérarchie | `hierarchie` | 10 rangs ninja |
| 📋 Règlement | `admin` | Directive Yamamoto Jakka |
| 📢 Annonces | `annonces` | Annonces avec sélecteur de lieu puis heure (popup en 2 étapes) + copie par module |
| 📊 Fin de mois | `bilan` | Sélecteur jour, liste des cours avec heure |
| 📜 Historique | `historique` | Stats sensei, graphiques, classement, journal complet |
| 👤 Sensei | `sensei` | Profil complet (10 champs), aperçu en direct, réglages (parchemin, QR, reset) |
| 🧪 En attente | `brouillons` | Cours non validés (`validated:false`) — jouables mais susceptibles d'évoluer |

Navigation : `VIEWS[]` → `buildSidebar()` → `nav(viewId)` → `render()` → `renderXxx()`

### Profil Sensei (10 axes de personnalisation)

| Champ | Stockage | Impact |
|-------|----------|--------|
| Prénom / Nom | `S.sensei.prenom/nom` | Signatures, contenu, annonces, header, onglet, favicon |
| Signe distinctif | `S.sensei.signe` | Annonces ("cheveux brun") |
| Rang | `S.sensei.rang` | Carte sensei, header, bilan Discord (de Genin Confirmé à Hokage) |
| Phrase signature | `S.sensei.signature` | Override toutes les citations si rempli |
| Type de Sensei | `S.sensei.type` | 720 citations, greeting, animation avatar |
| Nature de Chakra | `S.sensei.nature` | Skin couleurs, particules, filtrage cours, closing lines, favicon |
| Spécialisation combat | `S.sensei.specCombat` | `taijutsu` ou `kenjutsu` |
| Type de lame | `S.sensei.typeLame` | Si kenjutsu : `simple`, `double` ou `lourde` |
| Apparence | `S.darkMode` | Mode clair / sombre |
| Animations | `S.noAnim` | On/off particules, pulsations, transitions |

### Les 16 types de sensei

Sage 🍃, Implacable 🗡️, Guerrier 🔥, Bienveillant 🌸, Énigmatique 🌙, Stratège ♟️, Vétéran 🩸, Grand Frère 🤝, Provocateur 😏, Ermite 🐸, Ombre 🦇, Noble 👑, Rebelle 💢, Mentor spirituel 📿, Chasseur 🐺, Manipulateur 🎭

Chaque type : 1 citation par entrée de `SENSEI_QUOTES` (62 entrées : 57 cours + 5 fallbacks `_<nature>`, soit 16 × 62 = 992) + greeting dashboard + animation avatar spécifique.

Les **16 types** personnalisent les **12 onglets** de la sidebar (`SIDEBAR_LABELS`). Chaque type a un vocabulaire complet adapté à sa personnalité (HRP assumé) :
- Sage : "Enseignements", "Méditation du mois", "Chroniques"
- Implacable : "Briefing", "Programme", "Chaîne de commandement"
- Guerrier : "QG", "Entraînement", "Victoires du mois"
- Bienveillant : "Nos cours", "Grandir ensemble", "Nos souvenirs"
- Énigmatique : "Les arcanes", "Murmures", "Échos du passé"
- Stratège : "Modules tactiques", "Variables élémentaires", "Base de données"
- Vétéran : "Ce qu'on m'a pas appris", "Encore un mois debout", "Cicatrices"
- Grand Frère : "La maison", "Hey, venez !", "Nos aventures"
- Provocateur : "Le bazar", "Les trucs avec les mains", "Tout ce bordel"
- Ermite : "Le rocher", "Règles... ouais", "Le vagabond"
- Ombre : "Central", "Dossiers classifiés", "Logs"
- Noble : "Le pavillon", "Arts de l'Académie", "Mon blason"
- Rebelle : "Mon bordel organisé", "La hiérarchie (lol)", "Mon casier"
- Mentor : "Le temple", "Gestes de l'âme", "Le chemin parcouru"
- Chasseur : "Le terrier", "Appel de la meute", "L'alpha"
- Manipulateur : "Échiquier", "Pions et stratégies", "Le marionnettiste"

### Skins par nature de chakra

| Nature | Couleurs | Particules | Animation |
|--------|----------|------------|-----------|
| Katon 🔥 | Rouges/orangés | Braises 🔥✦🔸 | `float-up` |
| Futon 🌬️ | Verts/émeraude | Feuilles 🍃🌿✧ | `float-drift` |
| Raiton ⚡ | Dorés/jaunes | Éclairs ⚡✦ | `lightning-flash` |
| Doton 🌍 | Bruns/terre | Pierres 🪨◆🌑 | `earth-pulse` |
| Suiton 💧 | Bleus | Gouttes 💧〰️✦ | `ripple` |

Affecte : header, SVG, sidebar, progress bars, boutons, badges, stat cards, fond ambiant, favicon, onglet.

### Système de citations (encouragements de fin de cours)

Chaque citation combine **type de personnalité + nature de chakra** :
1. `SENSEI_QUOTES[coursId][type]` — phrase de personnalité (62 entrées × 16 types = 992)
2. `NATURE_CLOSING[nature][module]` — closing line nature (5 × 9 = 45 entrées)
3. Si `S.sensei.signature` est rempli → override tout par cette phrase unique

**Comment elles s'affichent dans un cours** (`applySenseiName()`) :
- **Personnalité** : la phrase de clôture du cours (dans `CONTENU` et/ou `NOTES_PROF`) est remplacée par `SENSEI_QUOTES[id][type]` **seulement si elle est identique au texte de `SENSEI_QUOTES[id].sage`** (apostrophes comprises). Sinon, le texte écrit reste tel quel.
- **Nature** : `NATURE_CLOSING[nature][module]` est ajoutée à la fin du **dernier bloc parchemin** (`bg-parchment`), avant la signature du sensei. Un support sans bloc parchemin n'en reçoit pas. Le texte « Copier pour les élèves » n'en reçoit jamais.

**Règle : personnalisation au cas par cas.** Ne pas généraliser mécaniquement citations et phrases de nature à tous les cours : chaque cours se personnalise à la main, avec ses propres textes (modèle : les 4 techniques Futon). Un cours dont la citation de personnalité ne s'affiche pas n'est pas un bug à « combler » par un patch global.

### Filtrage des cours par nature

```javascript
const COURS_NATURE={rai_rayon:'raiton',rai_boule:'raiton',rai_ruee:'raiton',rai_zone:'raiton',kat_boule:'katon',kat_mur:'katon',kat_balsamine:'katon',kat_shuriken:'katon',fut_spirale:'futon',fut_mur:'futon',fut_cinglantes:'futon',fut_onde:'futon',sui_crystal:'suiton',sui_mur:'suiton',sui_bulles:'suiton',sui_prison:'suiton',dot_mur:'doton',dot_expulsion:'doton',dot_mouvante:'doton',dot_prison:'doton'};
```

Chaque technique de nature est un cours individuel, visible uniquement pour le sensei dont c'est la nature (20 cours, 4 par nature).

**Fallback par nature** : les cours de nature n'ont en principe pas d'entrée propre dans `SENSEI_QUOTES` / `COURS_FLAVOR`. Le code retombe sur une entrée partagée préfixée par `_` :

```javascript
SENSEI_QUOTES[coursId] || (COURS_NATURE[coursId] ? SENSEI_QUOTES['_'+COURS_NATURE[coursId]] : null)
```

Il existe donc `_katon`, `_futon`, `_raiton`, `_doton`, `_suiton` dans `SENSEI_QUOTES` **et** dans `COURS_FLAVOR` : une seule citation et un seul jeu de marqueurs pour les 4 techniques d'une même nature. Pour donner un texte propre à une technique, ajouter une entrée à son `id` — elle prend le pas sur le fallback.

**Exception Futon** : les 4 techniques Futon (`fut_spirale`, `fut_mur`, `fut_cinglantes`, `fut_onde`) ont leurs propres entrées `SENSEI_QUOTES` et `COURS_FLAVOR` (16 types + 5 natures chacune), et un support oral détaillé (Principe, Étapes de réalisation, Points à marteler) issu du dossier `FUTON/`. La citation « sage » de chaque entrée est aussi la phrase de clôture du `CONTENU` et de `NOTES_PROF` : c'est ce qui permet à `applySenseiName()` de la remplacer par celle du type du sensei. `_futon` reste en place comme fallback.

### Filtrage des cours par spécialisation combat

```javascript
const COURS_SPEC={kenjutsu_cours:'kenjutsu',kenjutsu_simple:'kenjutsu',kenj_penetrante:'kenjutsu',kenj_ruee:'kenjutsu',kenjutsu_double:'kenjutsu',kenjutsu_lourde:'kenjutsu',bourrasque:'taijutsu',pied_aube:'taijutsu'};
const COURS_LAME={kenjutsu_simple:'simple',kenj_penetrante:'simple',kenj_ruee:'simple',kenjutsu_double:'double',kenjutsu_lourde:'lourde'};
```

Les cours Kenjutsu ne sont visibles que pour les senseis Kenjutsu. Bourrasque et Pied de l'Aube uniquement pour les senseis Taijutsu. Le filtrage utilise `coursVisibleForSensei()` qui combine nature + spécialisation + voie de la lame.

**Filtrage par voie de la lame** (`COURS_LAME`) : un sensei Kenjutsu qui a renseigné son type de lame ne voit que les cours de sa propre voie. Tant que `typeLame` est vide, il voit toutes les voies. L'Initiation reste visible pour tous les senseis Kenjutsu.

### Interface cours simplifié (2 onglets)

Chaque cours dispose de 2 onglets :
- **🎤 Support oral** — Guide RP à lire à haute voix (constante `CONTENU`) + bouton Mode Présentation
- **📋 Marqueurs** — Phrase personnalité + anecdote nature + anecdote combat (dynamiques via `COURS_FLAVOR` / `SPEC_FLAVOR`) + contenu des notes élèves (`NOTES_PROF`)

Le bouton **📋 Copier pour les élèves** est positionné en haut du cours (après les boutons « Cours donné » / « Proposé »). Il copie `NOTES_PROF[id].copy` dans le presse-papier pour coller directement en jeu.

### Adaptation du contenu par personnalité + nature + spécialisation

Le contenu des cours s'adapte dynamiquement sur 3 axes, injectés après le titre via `applySenseiName()` :

1. **`COURS_FLAVOR[coursId].intro[type]`** — Intro personnalisée par type de sensei (16 variantes × 62 entrées = 992 textes). Ton, vocabulaire, métaphores adaptés à la personnalité.
2. **`COURS_FLAVOR[coursId].nature[nature]`** — Anecdote/métaphore reliant le thème du cours à l'élément du sensei (5 variantes × 62 entrées = 310 textes).
3. **`SPEC_FLAVOR[coursId][spec/lame]`** — Touche combat adaptée à la spécialisation Taijutsu ou Kenjutsu + type de lame (5 variantes × 18 cours = 90 textes).

Logique de sélection `SPEC_FLAVOR` :
- Sensei Taijutsu → variante `taijutsu`
- Sensei Kenjutsu sans type de lame → variante `kenjutsu`
- Sensei Kenjutsu + lame simple/double/lourde → variante `simple`/`double`/`lourde`

Affichage : blocs CSS `.flavor-intro` (bordure skin, italique) et `.flavor-nature` (fond teinté, icône nature/spec).

**Couverture** : les 73 cours ont des marqueurs personnalisés — soit une entrée propre dans `COURS_FLAVOR` (57 entrées, dont les 4 techniques Futon, + 5 fallbacks `_<nature>`), soit le fallback `_<nature>` pour les 16 autres techniques de nature. Tout nouveau cours doit maintenir cette couverture : 16 intros + 5 natures, sans exception.

### Cours Kenjutsu (structure modulaire par type de lame)

Le Kenjutsu est structuré en cours séparés par voie de la lame :
- **Kenjutsu — Initiation** : base commune (Bushidō, Kokyu, Metsuke, Maai, Engagement)
- **Kenjutsu — Lame Simple** : Zanshin (amorce) / Kimi (impact), la lame extension de l'âme, 3 salutations, respect du forgeron, exercices Shintai / Seishin — source Yaïko Okira & Kazuma Sosochi
- **Kenjutsu — Lame Double (Nitōryū)** : gardes spécifiques double lame, origines, démonstration
- **Kenjutsu — Lame Lourde** : prise et appuis, le huit, quatre gardes, distance et estoc, seul contre plusieurs — source Kito Hayashi

Les trois voies intègrent la technique de Kito Hayashi (Kenseikan, PDF `NEWS/` du 21/12) : fusionnée dans les cours Simple et Double (qui gardent leurs sources d'origine), cours propre pour la Lourde. Leur dernier exercice porte une phrase selon la nature (`FILET_NATURE`, marqueur `[[FILET]]`) et une consigne selon le type de sensei (`COPIE_PERSO`, support et texte à copier).

Techniques de combat par voie (cours pratiques séparés, comme les techniques de nature) :

| Cours | Rang | Voie | Prérequis | Structure |
|-------|------|------|-----------|-----------|
| Lame Pénétrante | D (Genin) | simple | `kenjutsu_simple` | Zanshin → Kimi → Zanshin → Kimi |
| Ruée Acérée | C (Genin Confirmé) | simple | `kenj_penetrante` | Zanshin → Kimi / Zanshi → Kimi / … / Zanshi → Kimi |

**Non documenté à ce jour** (aucune source disponible) : les techniques de rang **B** et **A** de la voie simple, et les « enchaînements classiques » cités dans la démonstration finale de l'Initiation. Le cours Lame Simple le signale explicitement au sensei.

**Anti-redite** : les 8 vertus du Bushidō et l'engagement à vie sont traités dans `kenjutsu_cours` uniquement ; `kenjutsu_simple` y renvoie au lieu de les redérouler, et `kenj_ruee` renvoie à `kenj_penetrante` pour l'échauffement commun. Garder cette règle en ajoutant les rangs B/A.

**Pas de prérequis** : l'outil n'en gère plus aucun (ni clé `prereq` dans les données, ni alerte « Prérequis manquants »). L'enchaînement des cours se lit dans les renvois des supports oraux.

### Rangs hors échelle

`nindo` et `shizen_sosen` portent le rang **« Tous grades »**, qui ne figure pas dans `D.rangs`. C'est volontaire : `_getCoursInverse()` l'accepte explicitement et le classe en difficulté « facile ». Le filtre Rang de la page Cours laisse passer ce rang quel que soit le filtre choisi (`c.rang!=='Tous grades'`), sinon le Nindo disparaîtrait de toutes les vues filtrées.

### Shizen to Sosen no Michi (`shizen_sosen`)

Seul cours du module **Traditions** 🌿 (créé pour lui, avec ses 5 phrases dans `NATURE_CLOSING`), en attente de validation (`validated: false`). Écrit par Eraku Morikawa et **donné à l'Académie**. Le support est **neutre** (demande du 21/12), pour que tout sensei puisse le donner : une seule mention, à la fin (« Si ce cours existe, c'est grâce à la Hana Do et à Ory Souta Morikawa. »). Ne pas réintroduire Dokho Miyake, la liste des responsables ni la devise. Il est rédigé pour **n'importe quel sensei** : le support s'écarte volontairement du .docx source, dont les témoignages personnels (chant, chaise vide, séjour au Pays de l'Eau) ont été retirés ou rendus neutres. Ne pas les réintroduire. La citation de personnalité et la phrase de nature s'y placent dans le dernier bloc parchemin (« Nous ne sommes que les gardiens… »), avant le dernier mot (une pensée pour les esprits), écrit hors parchemin pour que le cours se termine dessus.

### Cours en attente de validation (`validated: false`)

Un cours peut porter `validated: false` dans `D.cours[]`. Il reste **jouable** mais :
- il apparaît dans la page 🧪 **En attente de validation** (`renderBrouillons()`), pas seulement dans la liste des cours ;
- il porte un badge ⚠ **Non validé** dans la liste et un bandeau d'avertissement sur sa page détail ;
- il est **exclu du tirage aléatoire** de cours (`D.cours.filter(c=>...&&c.validated!==false)`) ;
- le filtre d'état `non-valide` de la page Cours permet de les isoler.

| Cours | Module | Rang | Source |
|-------|--------|------|--------|
| Le Genjutsu — Théorie et sensibilisation | Combat | Apprenti Genin | propositions Eraku Morikawa |
| L'Éloquence Absurde | Tactique | Apprenti Genin | interne (tirage de sujets intégré) |
| Le Cours Inversé | Tactique | Genin | interne |
| La Chasse au Sensei | Tactique | Apprenti Genin | interne |
| Information & Communication en mission | Tactique | Genin | Yaïko Okira |
| Shizen to Sosen no Michi | Traditions | Tous grades | Eraku Morikawa |
| Kenjutsu — La lame et le chakra | Combat | Genin | Kenseikan |
| Kenjutsu — Les fondamentaux | Combat | Genin | Kenseikan |
| Kenjutsu — L'histoire du Bushidō | Combat | Genin | Kenseikan |
| Kenjutsu — Le Kakurē Bushidō (Voie Radicale) | Combat | Genin | Kenseikan |

Ces 4 cours ont un passage propre à la lame du sensei : `LAME_PERSO[id][simple|double|lourde]` (`oral`, `copie`, `notes`), inséré par `applySenseiName()` aux marqueurs `[[LAME_ORAL]]`, `[[LAME_COPIE]]`, `[[LAME_NOTES]]` ; marqueurs effacés si la lame n'est pas renseignée.

Les 4 cours `kensei_*` (captures `NEWS/` du 18/12) sont réservés aux sensei Kenjutsu quelle que soit leur lame (`COURS_SPEC`, pas de `COURS_LAME`) et ne sont pas obligatoires. Les huit vertus renvoient à l'Initiation. Dans la Voie Radicale, les annotations « hors doctrine » (Règles d'Or prioritaires, vaincu capturé et remis aux autorités) sont voulues : ne pas les retirer.

**`etudeSeule: true`** (aujourd'hui `shizen_sosen` seulement) va plus loin : le cours n'apparaît **que** dans cette page. `COURS_LISTES` (= `D.cours` sans ces cours) alimente la barre latérale, le dashboard, la page Cours, les annonces et l'historique ; le module Traditions, qui n'a pas d'autre cours, n'y figure donc pas pour l'instant. Pour valider ce cours, retirer `validated` **et** `etudeSeule`, dans le HTML et dans `donnees_cours.json`.

Ces cours reçoivent **la personnalisation complète** au même titre que les cours validés : `COURS_FLAVOR` (16 intros + 5 natures), `SENSEI_QUOTES` (16 types), `CONTENU`, `NOTES_PROF`. Pour valider un cours, retirer la clé `validated` (ou la passer à `true`) dans le HTML **et** dans `donnees_cours.json`.

### Compteur "Cours donné"

Sur chaque page de cours détaillé :
- **✅ +1** — enregistre avec date + heure (arrondie au quart d'heure)
- **📭 Proposé (0 élève)** — flag `noEleve: true`
- **−1** — corrige un miss-clic (retire la dernière entrée)
- Historique : `S.n.cours_history` = JSON array `[{id, titre, date, heure, ts, noEleve?}]`

### Onboarding (tuto première visite)

Flow en 2 phases :
1. **Pop-up d'accueil** → redirige vers la page Sensei pour configurer le profil
2. **Guide des onglets** — lancé via le bouton "✅ Profil configuré — Découvrir l'app"
   - 9 étapes (Dashboard, Cours, Notes de cours, Cours obligatoires, Mudras, Natures, Annonces, Bilan, Historique)
   - Descriptions **personnalisées par type** (`TOUR_TIPS_TYPED`) : 8 types ont des textes uniques
   - Mot de fin personnalisé par type + nature + prénom (`ONBOARD_FINAL`)
   - Sons : tick au clic (`playClick`), accord Do-Mi-Sol en fin (`playSuccess`)
   - Animations : slide, pulse, fade

Le flag `zenkai_onboarded` dans localStorage empêche de relancer le tuto. Bouton "🎓 Relancer" dans la page Sensei.

### Graphify — Mémoire structurelle

Le projet utilise **Graphify** comme carte contextuelle et mémoire structurelle. Fichiers dans `graphify-out/` :
- `graph.json` — graphe du projet (587 nœuds, 973 arêtes, 36 communautés nommées, 0 nœud orphelin)
- `graph.html` — visualisation interactive
- `GRAPH_REPORT.md` — rapport d'analyse (hubs, communautés, gaps)
- `converted/*.md` — sources .docx converties (contenu original des cours)
- `manifest.json` — index des fichiers sources avec hash
- `cache/` et `2026-*/` — exclus du repo (.gitignore)
- Mise à jour : `graphify update .` après chaque modification significative — **mais vérifier le nombre de nœuds avant/après** (voir « Piège de la reconstruction code seule » ci-dessous)

**Hubs principaux** (nœuds les plus connectés) :
- Architecture du HTML (23 edges) — cœur technique
- Information & Communication en mission (20) — le cours le plus relié du corpus
- Histoire du Village de Konoha (19) — lore fondamental, relié aux Chroniques et à la Bibliothèque du Savoir
- `const D` (18) — objet de données principal
- `applySenseiName()` (16) et `render()` (15) — cœur de la personnalisation et du rendu
- `CONTENU`, `SENSEI_QUOTES` (15), `COURS_FLAVOR`, `NOTES_PROF` (14) — les données de chaque cours

**Piège de la reconstruction code seule** — `graphify update .` élague les nœuds sémantiques des documents modifiés depuis leur dernière extraction (ex. le 28/09 : 7 nœuds de `.claude/skills/zenkai-cours/SKILL.md` perdus). Une réextraction `--update` complète remplacerait les ~130 nœuds du HTML et ~120 de CLAUDE.md par une extraction neuve d'un fichier de 790 Ko. Méthode sûre, utilisée le 28/09 : restaurer le graphe commité (`git checkout -- graphify-out/`), retirer les nœuds des fichiers supprimés, **ajouter à la main** les nœuds/arêtes des changements (même schéma que les nœuds existants, `_origin: semantic`), puis `graphify cluster-only .`, renommer les communautés et régénérer la signature, enfin tamponner le manifest (`save_manifest`). **Pour un petit ajout, ne pas recluster** : le 04/11, `cluster-only` a transformé 36 communautés en 44 pour 2 nœuds ajoutés. Donner aux nouveaux nœuds une communauté existante, régénérer la signature, corriger les chiffres de `GRAPH_REPORT.md`, puis tamponner le manifest.

**Noms de communautés** — `.graphify_labels.json` porte les noms lisibles, `.graphify_labels.json.sig` un hash des membres de chaque communauté. Au rebuild, graphify **garde** le nom d'une communauté dont le hash n'a pas bougé et **renomme par son hub** celles dont le membership a changé. Après avoir renommé des communautés à la main, régénérer la signature, sinon les noms sont perdus au prochain `graphify update` :

```python
from graphify.cluster import community_member_sigs
sigs = community_member_sigs(communities)   # {cid: hash}
# écrire dans graphify-out/.graphify_labels.json.sig
```

**Doublons de nœuds** — les agents d'extraction normalisent parfois un même id différemment (`graphify_out_converted_volonté_du_feu_x` vs `graphify-out_converted_volonte_du_feu_x`, accents, abréviations). Ces jumeaux restent isolés (degré 0) et gonflent le nombre de communautés. Deux nœuds `*_converted_*` finissant par le même hash de 8 caractères sont le même fichier : les fusionner en gardant le plus connecté. Attention aux faux positifs : `coursNature()` (fonction) et `COURS_NATURE` (constante) ne sont **pas** des doublons.

**Extraction** : le code est extrait sans LLM (AST). Les `.md` / `.html` / `.docx` passent par l'extraction sémantique (skill `graphify --update`, sous-agents) — un `graphify update .` seul ne met à jour que la partie code et l'annonce explicitement.

**Usage en contexte** : consulter `GRAPH_REPORT.md` avant toute modification pour identifier les communautés impactées. Comparer `converted/*.md` (sources) avec le HTML (implémentation) pour vérifier la cohérence.

### Page Fin de mois (📊) — Rapport pour le Parchemin

Le **Parchemin** = le canal Discord de l'Académie où les senseis postent leur rapport.

- 3 stat cards (total global, jours actifs, cours du jour)
- Sélecteur de jour IRL (= mois IG) avec compteur donnés/proposés
- Timeline visuelle du jour (ligne skin, dots vert/orange, cliquable)
- Parchemin Discord — 3 modes (toggle `bilanMode`) :
  - **V1 — Résumé** : `• Titre — HH:MM`, déduplique les heures (+15min si collision)
  - **V2 — Compte rendu** : formulaire par cours avec champs éditables (Organisateur pré-rempli, Intervenant, Nb d'élèves). Numérotation séquentielle globale, type de cours auto (titre + nature/spec/module). Bouton « Copier le compte rendu » génère le format Discord officiel :
    ```
    Cours 13
    Organisateur du cours : NomSensei
    Intervenant : @pseudo1 @pseudo2
    Type de cours : Rayon Instantané - Raiton
    nombre d'élève : 3
    ```
  - **V3 — Formulaire de primes** : ne produit aucun texte. Compte les cours du jour pour remplir le Google Form « Académie Militaire de Konoha — Compte Rendu » (Pôle Professoral). Bouton mis en avant par une pulsation de zoom (`.btn-v3-pulse`, coupée par `data-no-anim`). Rappel en haut : Prénom & Nom RP exacts, orthographe à vérifier deux fois. 3 grandes cartes : **Théorique** (`cat:'theorique'`), **Pratique** (le reste), **Nature** (uniquement les jutsu de `COURS_NATURE`), avec la liste des cours comptés. Les séances « Proposé (0 élève) » sont ignorées sans mention : un cours sans élève ne compte pas dans les quotas. La ligne « Cours de Formation » du formulaire n'est pas encore gérée. Ton personnalisé : `V3_TYPE_LINES` (16 types), `V3_NATURE_LINES` (5 natures).
- Bouton 🗑️ Supprimer ce jour (supprime uniquement le jour sélectionné, pas l'historique global)
- Lien vers la page Historique

**Dates et heures de l'historique** — toujours écrites par `fmtDate()` (`jj/mm/aaaa`) et `fmtHeure()` (`hh:mm`), jamais par `toLocaleDateString` / `toLocaleTimeString` : un navigateur sans données de langue française renvoie « 09:00 PM » et « 10/15/2026 ». Avant le 15/10, deux cours dans la même heure au format « PM » faisaient tourner sans fin la boucle anti-collision de la V1 et figeaient la page Fin de mois. `normalizeHistory()` (appelée par `load()`) répare l'historique existant depuis l'horodatage `ts` ; la boucle est bornée à 96 tours. Ce plafond couvre aussi le second cas rencontré le 15/10 : plus de 96 cours le même jour (sauvegarde d'un sensei avec 134 clics « +1 » en 19 min) épuisaient les 96 créneaux de 15 min et la boucle cherchait sans fin. Au-delà de 96, les heures se répètent dans le résumé V1, sans blocage.

Variables : `bilanDate` (jour sélectionné), `bilanMode` ('v1'/'v2'/'v3'), `bilanV2Data` (champs saisis par ts).
Fonctions : `bilanSetMode()`, `bilanV2Set()`, `buildDiscordV2()`, `copyBilanV2()`, `getCoursCategoryLabel()`, `renderBilanV3()`.

### Page Historique (📜)

- Carte identité sensei
- 4 stat cards (total, jours d'activité, taux de présence, ratio théo/prat)
- Graphe activité par jour (barres horizontales gradient skin)
- Graphe répartition par module (barres + icônes)
- Graphe heures d'enseignement (colonnes 7h→23h)
- Classement des cours (médailles 🥇🥈🥉, cliquable)
- Journal complet (tableau chronologique)

### Page Annonces (📢) — Lieu + heure

Clic sur un cours (ou « Copier le module ») → `showLieuPicker()` ouvre une popup en 2 étapes :
1. **📍 Lieu du cours** — boutons issus de `LIEUX_ANNONCE`
2. **🕒 Heure du cours** — case de texte libre (40 car. max, ex. « 21h30 »), validée par Entrée ou « 📋 Copier l'annonce » ; « ← Lieu » revient à l'étape 1

Format copié : `Titre — Rang — Lieu — Heure — Prénom Nom`. Heure vide → segment omis. En copie unitaire, le cours s'ouvre ensuite (`openCours`, 1,2 s).

### Mode Présentation (🎤)

Overlay plein écran déclenché depuis la page détail d'un cours. Affiche le contenu + notes pour les élèves en grand format pour enseigner en jeu.

L'overlay porte l'id `presentationOverlay` : c'est par cet id que le raccourci Échap le retrouve et le ferme (avant le 15/10, l'id manquait et Échap changeait la page cachée derrière sans fermer l'écran — signalé par les profs comme « le site plante quand on clique »). `openPresentation()` retire un overlay existant avant d'en créer un, donc P pressé deux fois n'empile pas deux écrans. Fermeture aussi par le bouton « ✕ Fermer ».

### Structure des données (inline dans le HTML)

| Constante | Contenu |
|-----------|---------|
| `const D` | Objet principal : meta, rangs, mudras, natures, kekkei, armes, cours[] |
| `const COURS_FLAVOR` | Intros personnalité + anecdotes nature par cours (62 entrées × 21 variantes) |
| `const SPEC_FLAVOR` | Anecdotes spécialisation combat par cours (18 cours × 5 variantes) |
| `const RESUME` | Bullet points "À retenir" par cours théorique (34 entrées) |
| `const CONTENU` | Guides oraux (HTML) par cours ID |
| `const INTERACTIF` | Blocs interactifs (Nindo uniquement) |
| `const NOTES_PROF` | Notes pour les élèves (copy + html) — bouton « Copier pour les élèves » |
| `const SENSEI_QUOTES` | Citations par cours × 16 types (62 entrées × 16 = 992) |
| `const SENSEI_TYPES` | 16 types (icône, nom, description, couleur) |
| `const COPIE_PERSO` | Phrases du texte à copier propres à un cours, par type (16 variantes ; `shizen_sosen` : offrande et purification ; les trois voies de la lame : consigne d'exercices) |
| `const FILET_NATURE` | Phrase du dernier exercice des voies de la lame, par nature (`[[FILET]]`) |
| `const NATURE_CLOSING` | Phrases clôture par nature × module (5 × 9) |
| `const COURS_NATURE` | Mapping cours → nature pour filtrage |
| `const PARCOURS` | Cours obligatoires par passage de grade (`renderParcours()`, `passageRequis()`) |
| `const COURS_LAME` | Mapping cours → voie de la lame (simple/double/lourde) pour filtrage |
| `const NATURE_PARTICLES` | Emojis par nature pour particules |
| `const ONBOARD_FINAL` | Mots de fin du tuto par type (16 entrées) |
| `const TOUR_TIPS_TYPED` | Descriptions d'onglets par type (8 types × 5 onglets) |
| `const SIDEBAR_TIPS` | Descriptions d'onglets génériques (12 entrées) |
| `const SIDEBAR_LABELS` | Labels sidebar personnalisés par type (16 types × 12 onglets) |

### Persistence (localStorage clé `zenkai_v2`)

| Clé | Contenu |
|-----|---------|
| `S.c` | Checkboxes (progression techniques) + états onglets contenu |
| `S.n` | Notes texte + `cours_history` + `given_count_*` + `given_last_*` |
| `S.sensei` | `{prenom, nom, signe, nature, type, rang, signature, specCombat, typeLame}` |
| `S.darkMode` | Boolean |
| `S.noAnim` | Boolean |

### PWA & Outils

| Outil | Fichier / CDN | Fonction |
|-------|---------------|----------|
| Service Worker | `sw.js` | Cache hors-ligne, cache-first strategy. Version dans `CACHE_NAME` |
| Manifest | `manifest.json` | App installable sur mobile (standalone) |
| QR Code | CDN `qrcode-generator` | Transfert profil par QR (Réglages → Générer QR) |
| Export PDF | CDN `html2canvas` + `jsPDF` | Export Historique et cours en PDF |
| Auto-restore | Hash URL `#restore=...` | Scan QR → profil restauré automatiquement |

Pour mettre à jour le cache PWA : incrémenter la version dans `sw.js` (ex: `zenkai-v32` → `zenkai-v33`).

`CORE_ASSETS` ne doit lister **que des fichiers existants** : `cache.addAll()` échoue en bloc au moindre 404, et le service worker ne s'installe alors jamais. Jamais de `'./'` ni d'`index.html` (simple redirection vers l'app, inutile hors-ligne). Les fichiers sont précachés avec `cache:'reload'` pour contourner le cache HTTP de GitHub Pages (`max-age=600`). La navigation sert toujours le HTML en cache : les profs ne reçoivent une nouvelle version que si `CACHE_NAME` change.

### Fonctions clés

| Action | Fonctions impliquées |
|--------|---------------------|
| Naviguer | `nav()`, `openCours()`, `render()`, `buildSidebar()` |
| Profil | `getSensei()`, `setSenseiField()`, `senseiFullName()`, `senseiProf()` |
| Skin/thème | `applySkin()`, `toggleTheme()`, `spawnParticles()`, `applyThemeOnLoad()` |
| Citations | `getQuote()`, `applySenseiName()`, `senseiTypeInfo()` |
| Cours donné | `addCoursGiven()`, `removeCoursGiven()`, `getCoursHistory()` |
| Copie | `clipCopy()`, `copyNotes()`, `copyAndOpen()`, `copyModuleAnnonces()` |
| Présentation | `openPresentation()` |
| Persistence | `load()`, `save()`, `chk()`, `tog()`, `getNote()`, `setNote()` |
| Onboarding | `showOnboarding()`, `startTourGuide()`, `finishOnboarding()`, `isFirstVisit()` |
| Sons | `playClick()`, `playSuccess()` |
| Sidebar | `getSidebarLabel()`, `getTourTip()` |
| Export | `doExport()`, `doImport()`, `doReset()`, `resetBilanJour()` |
| QR Code | `generateQR()`, auto-restore via hash URL `#restore=` |
| PDF | `exportPDF()` (html2canvas + jsPDF) |
| Confetti | `celebrate()` — déclenché quand un cours atteint 100% |
| Raccourcis | 1-9 = les neuf premiers onglets de la barre latérale (dans l'ordre de `VIEWS`), 0 = le dixième, Échap = retour/fermer, P = présentation |

### Procédure pour ajouter un cours

1. Ajouter dans `D.cours[]` : `{id, titre, cat, mod, rang, cible, auteur, desc, techs[]}` — pas de clé `prereq`
2. Ajouter dans `CONTENU[id]` : HTML du guide oral (onglet 🎤 Support oral)
3. Ajouter dans `NOTES_PROF[id]` : `{copy: '...', html: '...'}` (bouton « Copier pour les élèves » + onglet 📋 Marqueurs)
4. Ajouter dans `SENSEI_QUOTES[id]` : objet avec 16 clés (sage, dur, guerrier, bienveillant, mysterieux, stratege, veteran, fraternel, ironique, ermite, ombre, sensei_noble, rebelle, mentor, chasseur, tacticien)
5. Ajouter dans `COURS_FLAVOR[id]` : `{intro: {16 types}, nature: {5 natures}}` (marqueurs dynamiques)
6. Si nature-spécifique : ajouter dans `COURS_NATURE`
7. Si spéc combat : ajouter dans `COURS_SPEC` + `SPEC_FLAVOR[id]` ; si voie de la lame : ajouter dans `COURS_LAME`
8. Mettre à jour `donnees_cours.json`
9. `graphify update .` puis `git add . && git commit -m "..." && git push`

### Icônes

**Modules** : Fondamentaux 🏛️, Chakra 🔮, Combat ⚔️, Taijutsu 🥋, Ninjutsu ⚡, Tactique 🎯, Spécialisation 🕵️, Terrain 🗺️, Traditions 🌿

**Techniques** : connaissance 📖, mudras 🤞, taijutsu 🥋, chakra 🔥, tactique 🎯, ninjutsu ⚡

## Règles importantes

### Les documents sont pour le professeur, PAS pour les élèves
- Tous les fichiers sont des **supports personnels du sensei**
- Ne jamais ajouter de quizz, activités ludiques, jeux ou exercices interactifs
- Pas de mode INTERACTIF dans les cours sauf demande explicite

### Style et ton
- Registre immersif RP, pas scolaire
- Référence qualité : `théorique/Nindo.docx`
- Langue : français

### Fichiers .docx
- Certains proviennent de copier-coller Discord (nettoyer emojis Discord, timestamps, réactions)
- Senseis auteurs : Akio Fukurō, Jihon Ichirin, Inoshi Baikutai, Gaoh Uragiri, Yumi Amano, Gromlof, Yamamoto Jakka, Tetsuya Fubetsu, Nagi Kinzetsu, Yaïko Okira, Kazuma Sosochi

### Cohérence lore Zenkai-RP
- 5 clans fondateurs : Senju, Uchiha, Hyūga, Nara, Akimichi
- Chronologie (Chroniques, Tomes I à IV) : Hashirama, Tobirama, Hikamatsu Nara, Aruma Senju, Seiji Hyūga, Ranma Senju, (Yoru Uchiha, non compté), Shikada Nara (7e), Zhao Hyūga (8e). La Bibliothèque du Savoir fait foi (tranché par l'utilisateur le 21/12) : la succession de Tobirama « ne fut pas sans tensions », la crise existe donc, mais Hikamatsu est bien reconnu Troisième Hokage. Ne plus écrire « pas de 3e Hokage ». Le Vault ne connaît pas encore ces noms. Dans le cours Histoire de Konoha (source : `théorique/histoire du village.md`), trois phrases s'écartent volontairement de la source pour suivre les Chroniques : les Senju ne sont pas « moins visibles » (ils donnent encore deux Hokage, Aruma et Ranma), Tobirama « meurt au combat, resté en arrière pour ses compagnons », et le village s'écrit « Village Caché de la Feuille ». Question ouverte : le Tome II écrit une fois « Shikara Nara » (destinataire du dernier message de Shikaru), ailleurs « Shikada Nara » ; le nom n'est pas repris dans l'app tant que l'auteur n'a pas tranché
- 10 rangs (Apprenti Genin → Hokage), senseis à partir de Genin Confirmé
- Cycle : Katon > Futon > Raiton > Doton > Suiton > Katon
- 12 mudras, 9 Kekkei Genkai (2 natures) + 6 Kekkei Genkai spéciaux (chakra pur) + 1 Kekkei Tōta (Jinton = 3 natures)
- Kenjutsu : Nitōryū inventé par Myosashi Shinmen (Pays du Fer)
- Images de référence : `img_cycle_natures.png` (cycle), `img_kekkei_genkai.png` (diagramme KG)

### Synchronisation
- HTML, JSON et fichiers source doivent rester synchronisés
- Chaque cours = 5-6 composants : `D.cours[]`, `CONTENU{}`, `NOTES_PROF{}`, `SENSEI_QUOTES{}` (16 types), `COURS_FLAVOR{}`, optionnel `COURS_NATURE`
- Après modif : bumper `CACHE_NAME` dans `sw.js` + `git push` pour déployer sur GitHub Pages

### Vérification automatique

```bash
npm install          # une seule fois : installe jsdom pour le test navigateur
node tools/verifier.mjs
```

`tools/verifier.mjs` contrôle en un seul passage :

| Contrôle | Ce qu'il attrape |
|----------|------------------|
| Syntaxe JS | une accolade ou un backtick manquant dans les ~790 Ko de script |
| Cours | ids en double, rangs hors échelle, techniques en double |
| Personnalisation | les 16 types de `SENSEI_QUOTES`, les 16 intros et 5 natures de `COURS_FLAVOR`, les 5 variantes de `SPEC_FLAVOR`, `NATURE_CLOSING` par module |
| Couverture | un cours sans `CONTENU`, sans `NOTES_PROF` ou sans marqueurs |
| Clés orphelines | une entrée qui ne correspond à aucun cours |
| Hors-RP | vocabulaire de jeu vidéo ou HTML brut dans `NOTES_PROF[].copy` |
| Redites | une phrase longue partagée par deux supports oraux (hors fallback de nature) |
| Synchronisation | HTML et `donnees_cours.json` : nombre, ordre et contenu |
| Chargement | un script externe revenu dans le `<head>`, une empreinte SRI manquante, un `@import` CSS |
| Test navigateur | l'app chargée dans un DOM simulé : 12 vues et tous les cours visibles rendus sans erreur |

**Le hook le déclenche tout seul.** `.claude/settings.json` déclare un `PostToolUse` sur `Edit|Write` qui lance `node tools/verifier.mjs --hook` : le vérificateur lit le JSON de l'appel sur stdin, ne fait rien si le fichier touché n'est ni l'app ni ses données, et sort en code 2 si quelque chose casse — l'erreur remonte alors immédiatement. Silencieux quand tout va bien. Environ 1,4 s.

### Sécurité
- `esc()` échappe `& < > " '` — l'utiliser pour tout contenu utilisateur dans innerHTML
- `safeAvatar()` n'accepte qu'une DataURL `data:image/(png|jpeg|gif|webp);base64,…` stricte (un guillemet ne peut pas sortir de l'attribut `src`)
- `validateSaveData()` sanitize les champs sensei importés (longueur, HTML strippé), ramène `type` / `nature` / `specCombat` / `typeLame` inconnus au défaut, et ne garde de `cours_history` importé que les entrées au format d'`addCoursGiven()` (id `[\w-]+`, date `jj/mm/aaaa`, heure `hh:mm`)
- Le titre d'un cours de l'historique passe par `esc()` à l'affichage (Historique, timeline Fin de mois)
- L'auto-restore `#restore=` s'exécute sur l'événement `load`, pas pendant le chargement du script : avant, `S` était vide et `save()` écrasait l'historique local du prof
- `save()` est protégé par try/catch (stockage plein ou bloqué → toast au lieu d'un crash)
- Raccourcis clavier : ignorés dans un champ et quand Ctrl / Cmd / Alt est enfoncé (Ctrl+P n'ouvre plus la présentation)
- Les 4 bibliothèques CDN (QR, PDF, confettis) ne sont plus dans le `<head>` : `loadLib()` les charge au premier clic, avec `integrity` en sha384 et `crossorigin`. Gain : 596 Ko hors du chemin critique, et plus aucune requête vouée à échouer au démarrage hors-ligne.
- Les URLs CDN pointent vers des **fichiers statiques** du paquet. Jamais de `.min.js` généré à la volée par jsDelivr (son en-tête dit « Do NOT use SRI with dynamically generated files ») : QR sur cdnjs (`qrcode-generator/1.4.4`), confettis en `canvas-confetti@1.9.4/dist/confetti.browser.js`. jsPDF reste en 2.5.2 (les majeures 3 et 4 changent l'API) ; ses CVE connues touchent `addImage` avec des données externes, l'app ne lui passe que son propre canvas.
- Pour changer de version de bibliothèque, recalculer l'empreinte :
  `curl -sSL <url> | openssl dgst -sha384 -binary | openssl base64 -A`
