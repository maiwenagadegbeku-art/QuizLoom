# ⚡ QuizLoom

**Générateur de QCM pour Pronote et de quiz web — à partir de tes séances Lesson Loom**

Outil standalone pour enseignants d'anglais LV1 (collège / lycée). QuizLoom transforme le contenu d'une séance en prompt Claude.ai, puis convertit la réponse en **fichier XML importable dans Pronote** ou en **quiz web interactif** à intégrer sur un site — sans serveur, sans installation, sans clé API. **Utilisable en ligne ou téléchargé.**

---

## Prérequis

- Un navigateur moderne (Chrome, Firefox, Edge)
- Un assistant conversationnel : Claude.ai par défaut (un compte gratuit suffit), ou celui de votre choix
- Lesson Loom : facultatif. Tout texte collé convient (article, transcription, notes de cours…) ; Lesson Loom permet seulement d'envoyer une ou plusieurs séances en un clic

Aucune installation, deux façons de l'ouvrir :

- **En ligne**, sans téléchargement ni mot de passe : [lessonloom.fr/app/quizloom.html](https://lessonloom.fr/app/quizloom.html)
- **Téléchargé** : double-clic sur `quizloom.html`

Les deux versions sont les mêmes. QuizLoom ne garde pas vos questions : elles partent dans Pronote ou dans un quiz web. Seul le réglage **⚙ Settings** (adresse de base du quiz web) est retenu par le navigateur : à saisir une fois dans chaque version.

> ### Où va le contenu
>
> QuizLoom ne communique avec aucun service : il fabrique un texte, vous le copiez, et **c'est vous qui décidez où le coller**. Le contenu de votre séance part donc chez l'assistant conversationnel que vous choisissez — vous voyez exactement ce que vous envoyez.
>
> Les consignes de format sont du texte ordinaire : elles fonctionnent avec Claude, mais aussi avec un autre assistant. Le bouton mène à Claude.ai parce que c'est celui que j'utilise ; rien ne vous y oblige.

---

## Workflow

```
QuizLoom          →   Claude.ai            →   QuizLoom          →   Pronote
Génère le prompt      Colle · Envoie           Colle la réponse      Importe le .xml
                      Copie la réponse                ↓
                                                  ou quiz web
                                                  fichier HTML autonome
```

### Étape 1 — Configurer et générer le prompt

**Apporter le contenu de la séance** — deux modes au choix :

- **Coller du texte** : n'importe quel texte, ou depuis Lesson Loom : ouvre une séance → menu Exporter → ⚡ Copier pour QuizLoom → un sélecteur permet de choisir 1, 2 ou plusieurs séances → colle ici
- **Importer un RTF** : le fichier `.rtf` exporté par Lesson Loom, ou un fichier `.txt`

Les deux modes donnent le même résultat.

Un compteur sous le texte indique le nombre de caractères. La séance est prise en compte jusqu'à 15 000 caractères ; au-delà, un avertissement prévient que la fin ne sera pas utilisée.

**Configurer le QCM** :

| Réglage | Valeurs disponibles |
|--------|-------------------|
| Nombre de questions | 3, 4, 5, 6, 8, 10, 12, 15, 20, 25, 30 |
| Niveau CECRL | A1, A1+, A2, A2+, B1, B1+, B2, B2+, C1, C1+ |
| **Formats de question** *(cases à cocher)* | QCM, Vrai / Faux — coche les deux pour les mélanger |
| **Angle de contenu** *(optionnel)* | **Compréhension** : littérale, inférence · **Langue** : vocabulaire, grammaire, connecteurs logiques · **Autre** : civilisation / culture · ou *Tout — mélange équilibré* |

Clique sur **⚡ Générer le prompt** → copie le prompt → ouvre [claude.ai](https://claude.ai) → colle et envoie.

Le prompt contient aussi des **règles de qualité** : propositions fausses plausibles (faux amis, calques du français, mauvais temps, mauvaise préposition), de longueur comparable à la bonne réponse, jamais « All of the above », autant de True que de False, aucun renvoi à un mot souligné ou à une image que l'élève ne verra pas.

---

### Étape 2 — Convertir en XML Pronote

Une fois que Claude.ai a répondu, copie sa réponse et colle-la dans la zone de l'étape 2.

**Format attendu** — les consignes sont déjà incluses dans le prompt, la réponse arrive donc au bon format :

```
[QCM]
C=Choose the correct answer.
What is the capital of the UK?
V=London
Paris
Dublin
E=The document states that London is the capital of the United Kingdom.

[VF]
C=True or false?
Shakespeare wrote "Romeo and Juliet".
V=True
E=The text names Shakespeare as the author of the play.
```

Chaque bloc commence par son tag — `[QCM]` ou `[VF]` — sur sa propre ligne, et les blocs
sont séparés par une ligne vide. Dans chaque bloc : `C=` la consigne adressée à l'élève,
`V=` la ou les bonnes réponses, `E=` l'explication. Les autres propositions n'ont pas de
préfixe.

Un format plus simple, sans tag ni `C=` ni `E=`, reste accepté : QuizLoom traite alors le
bloc comme un QCM. Mais l'explication `E=` alimente le quiz web **et Pronote**, et sans elle les élèves
n'ont aucun retour après leur réponse.

`C=` est une consigne générique — *Choose the correct answer.* — jamais la
question. **La question vient sur la ligne suivante, sans préfixe.**

QuizLoom compte les questions en direct et vérifie le format. **Si un bloc est mal repéré, un encadré orange apparaît** — pendant la saisie, puis de nouveau après la génération — nommant chaque bloc en cause, avec un menu qui permet de corriger son format sur place, sans repasser par Claude.

> ⚠️ **Un bloc sans `V=`.** Si l'assistant oublie de marquer la bonne réponse, QuizLoom **retient la première proposition** pour ne pas perdre la question, et le signale en orange. Cette réponse par défaut a toutes les chances d'être fausse : vérifiez-la avant d'importer dans Pronote.
>
> ⚠️ **Un énoncé manquant.** La ligne qui suit `C=` doit être la question
> elle-même, sans préfixe. Si l'assistant enchaîne directement sur `V=`, la
> question n'a plus d'énoncé : QuizLoom écarte le bloc et le signale en orange,
> plutôt que de fabriquer une question dont la bonne réponse serait fausse.
> Remettez la question sur sa propre ligne et régénérez.

**Un encadré violet « À relire »** signale en plus, dès le collage, les erreurs de contenu fréquentes chez les assistants : une proposition ou une question en double, une explication `E=` qui hésite (« Wait, let me check… »), un renvoi à un mot souligné ou à une image que l'élève ne verra pas, une explication qui contredit la bonne réponse d'un Vrai/Faux. Rien n'est bloqué ni modifié : c'est une invitation à relire la question.

**Remplis les métadonnées** :
- Nom du QCM (ex : `Séance 3 — Vocab`)
- Classe / Niveau (ex : `3E`, `2NDE`…)
- Matière (pré-remplie : `Anglais`)

Coche **Mélanger l'ordre des réponses** (recommandé) → clique **🧩 Générer le fichier XML Pronote** → **⬇️ Télécharger le .xml**.

**Cases à cocher pour tous les QCM** (décochée par défaut) : un QCM à une seule bonne réponse s'affiche lui aussi en cases à cocher, dans Pronote comme dans le quiz web, et la consigne « Choose the correct answer. » ou « …answers. » devient « Choose the correct answer(s). ». L'élève ne sait plus combien de réponses sont justes. Les Vrai/Faux ne changent pas. Cocher toutes les cases ne rapporte rien : le quiz web exige la combinaison exacte, et Pronote compte la question fausse dès qu'une mauvaise case est cochée (réglage par défaut).

---

### Étape 3 — Exporter un quiz web interactif

La même réponse peut aussi devenir un **quiz jouable dans le navigateur** : un fichier HTML autonome, à mettre en ligne ou à intégrer en iframe sur n'importe quel site.

1. Donne un titre au quiz — c'est celui que verront les élèves
2. Coche **Garder l'ordre des questions** si tu veux que tous les élèves aient les questions dans l'ordre de la liste (décochée par défaut : les questions sont mélangées à chaque partie). Les propositions de réponse, elles, sont toujours mélangées dans le quiz web
3. Clique **🌐 Export web quiz**
4. **⬇️ Download HTML** pour récupérer le fichier

**Réglage à faire une seule fois** — le bouton **⚙ Settings**, sous le XML, juste avant l'étape 3 : indique l'adresse de base de ton site, par exemple `https://mon-site.fr/quiz/`. QuizLoom construit alors l'adresse complète de chaque quiz exporté, que tu peux copier d'un clic (**📋 Copy URL**) pour la donner à tes élèves.

Sans cette adresse de base, le bouton **📋 Copy URL** ne copie que le **nom du fichier**, pas une adresse : renseigne-la avant de partager un lien.

Le fichier obtenu ne dépend d'aucun serveur : il se joue tel quel.

#### Intégrer le quiz dans une page

Le quiz envoie sa hauteur à la page qui l'accueille, à chaque changement (question, correction, résultats). Pour que le cadre s'ajuste tout seul, sans barre de défilement, la page doit écouter ce message. Colle ce code dans la page, une seule fois, même s'il y a plusieurs quiz :

```html
<iframe src="https://mon-site.fr/quiz/mon-quiz.html" style="width:100%;border:0" height="500"></iframe>
<script>
window.addEventListener("message", function (e) {
  if (!e.data || e.data.type !== "quizloom-height") return;
  document.querySelectorAll("iframe").forEach(function (f) {
    if (f.contentWindow === e.source) f.style.height = e.data.height + "px";
  });
});
</script>
```

Garde `border:0` : avec une bordure, le cadre ne correspond plus exactement à la hauteur envoyée, et une barre de défilement peut réapparaître. Sans ce code, le quiz fonctionne quand même, dans un cadre de hauteur fixe qu'on fait défiler.

---

### Étape 4 — Import dans Pronote

Dans Pronote : **Outils pédagogiques → QCM → Importer des QCM → depuis des fichiers XML**

Sélectionne le fichier `.xml` téléchargé. Relis toujours le QCM avant de le diffuser.

---

## Fonctionnalités

- **Deux sorties** à partir d'une seule réponse : XML Pronote et quiz web interactif
- **Quiz web** : explication `E=` affichée à la correction · écran de résultats avec les erreurs, et un lien pour revoir toutes les réponses · **Redo wrong answers only**, avec un score à part pour chaque tentative · ordre des questions mélangé ou gardé, au choix · hauteur ajustée automatiquement dans une page qui l'intègre
- **Détection automatique** du format `V=` — un bandeau signale les blocs mal formés, avec correction sur place
- **Encadré « À relire »** — doublons, hésitations de l'assistant, renvois invisibles, Vrai/Faux contredit ; jamais bloquant
- **Règles de qualité dans le prompt** — propositions fausses plausibles, tirées des erreurs typiques d'élèves francophones
- **Cases à cocher pour tous les QCM** (optionnel) — pour ne pas révéler le nombre de bonnes réponses
- **Comptage en direct** des questions pendant la saisie
- **Compteur de caractères** de la séance, avec un avertissement au-delà de 15 000
- **Mélange des réponses** dans le XML Pronote pour éviter les patterns (optionnel ; dans le quiz web, les propositions sont toujours mélangées)
- **Bouton Effacer** sur chaque zone de saisie
- **Guide & Démo** — tour interactif en 10 étapes + séance démo Fairy Tales (2NDE B1+)
- **Copier ces consignes seules** — pour réutiliser le format sans le contenu de la séance
- **RTF stripping** — le fichier RTF Lesson Loom est nettoyé automatiquement avant envoi
- **Dark mode** automatique (suit les préférences système)

---

## Compatibilité Pronote

Le XML généré est compatible avec le format d'import Pronote (questions à choix multiples, encodage UTF-8). Import réel vérifié dans Pronote.

- **Points** : répartis entre les bonnes réponses pour faire toujours 100 % (34 + 33 + 33 avec trois bonnes réponses).
- **Explication `E=`** : envoyée avec chaque proposition ; Pronote l'affiche sous la réponse que l'élève a cochée, à la correction.
- **Fichier robuste** : un « -- » dans le nom du QCM, un caractère invisible copié depuis Word ou un PDF, un « & » ou un « < » dans une question ne font plus refuser le fichier.
- **Réglage à laisser décoché** : dans Pronote, *Modalités d'exécution → « Attribuer les points selon les % définis pour chaque réponse »*. Les propositions fausses de QuizLoom valent 0 % : avec ce réglage, un élève qui coche tout aurait tous les points. Avec le réglage par défaut, une case fausse cochée rend la question fausse.

---

## Lien avec Lesson Loom

Dans Lesson Loom, le menu **Exporter → ⚡ Copier pour QuizLoom** ouvre un sélecteur permettant de cocher 1, plusieurs ou toutes les séances d'une séquence. Le texte est copié dans le presse-papier, prêt à être collé dans QuizLoom.

---

## Limites

- Le contenu de la séance est pris en compte jusqu'à 15 000 caractères (une séance complète, documents compris) ; au-delà, un avertissement s'affiche et la fin n'est pas envoyée
- La qualité du QCM dépend du contenu fourni — plus la séance est détaillée, meilleures sont les questions
- Les libellés de l'étape 3 sont en anglais : ⚙ Settings, Quiz title (shown to students), 🌐 Export web quiz, 📋 Copy URL, ⬇️ Download HTML, ainsi que le réglage « Base URL for web export »
- Le quiz web, côté élève, est en anglais : boutons et messages (Next, See results, Well done!, Redo wrong answers only…)
- Toujours relire et valider les questions avant diffusion aux élèves

---

## Licence et auteure

**GNU Affero General Public License v3 (AGPLv3)** — © Juin 2026 Maïwena Gadegbeku

Vous êtes libre d'utiliser, d'étudier, de modifier et de redistribuer cet outil. En contrepartie, toute version modifiée qui est redistribuée **ou mise à disposition sur un serveur** doit être publiée sous cette même licence, code source compris.

**Crédit obligatoire.** Le fichier [LICENSE](LICENSE) porte une condition
supplémentaire, au titre de l'article 7(b) de l'AGPLv3 : toute version modifiée
diffusée publiquement ou mise à disposition sur un serveur doit créditer
visiblement l'autrice originale, dans son interface ou dans sa documentation. Ce
crédit ne peut être ni retiré, ni dissimulé aux utilisateurs.

Voir le fichier [LICENSE](LICENSE) pour le texte complet, et <https://www.gnu.org/licenses/agpl-3.0.html> pour la licence officielle.

🪄 **QuizLoom** — Développé pour les enseignants d'anglais LV1 dans le secondaire français.
Compagnon de **Lesson Loom** — inspiré de [l'interface Gemini QCM](https://interface-gemini-3377c4.forge.apps.education.fr/#/qcm).

Contact : [contact@lessonloom.fr](mailto:contact@lessonloom.fr)
