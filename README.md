# Gabarit de présentation — CLESSN

Gabarit de présentation [Quarto RevealJS](https://quarto.org/docs/presentations/revealjs/) utilisant le thème **wabi** — une esthétique minimaliste japonaise conçue pour les présentations académiques du [CLESSN](https://clessn.com) et de l'[Université Laval](https://www.ulaval.ca).

---

## Utilisation

### Installer le gabarit

Dans un terminal, naviguer vers le dossier où vous souhaitez créer votre présentation, puis exécuter :

```bash
quarto use template clessn/gabarit_presentation
```

Quarto vous demandera si vous souhaitez utiliser le répertoire courant ou en créer un nouveau. Le fichier `template.qmd` sera automatiquement renommé selon le nom que vous aurez choisi.

### Rendre la présentation

```bash
quarto render nom_de_votre_fichier.qmd
```

Ou, pour un aperçu en temps réel :

```bash
quarto preview nom_de_votre_fichier.qmd
```

---

## Structure du gabarit

```
├── template.qmd     ← Point de départ : remplacer le contenu fictif
├── wabi.scss        ← Fichier de thème (ne pas modifier sauf pour personnaliser)
└── images/
    └── ul_logo.png  ← Logo institutionnel
```

---

## Personnalisation

### Métadonnées de la présentation

Dans le bloc YAML en tête de `template.qmd` :

```yaml
title: "Titre de la présentation"
subtitle: "Sous-titre ou description"
author: "Prénom Nom"
institute: "Université Laval — CLESSN"
footer: "Titre court"
```

### Logo

Le logo de l'Université Laval est inclus par défaut. Pour le remplacer ou le retirer :

```yaml
# Remplacer par votre logo :
logo: images/votre_logo.png

# Retirer le logo :
# logo: images/ul_logo.png
```

### Couleur d'accent

Le thème utilise un charbon (`#2e2e2e`) comme seule couleur d'accent. Pour modifier :

```scss
// Dans wabi.scss, section /*-- scss:defaults --*/
$body-color: #2e2e2e;   // Remplacer par la couleur souhaitée
$link-color: #2e2e2e;   // Idem
```

### Transitions

```yaml
transition: fade        # fade, slide, convex, concave, zoom, none
transition-speed: slow  # slow, default, fast
```

---

## Philosophie du thème `wabi`

Le thème s'inspire du minimalisme japonais contemporain — *ma* (l'espace négatif) et *kanso* (la simplicité). Chaque élément est intentionnel; rien n'est décoratif pour le plaisir de l'être.

- **Fond** : blanc cassé chaud (*kinari*, la couleur de la soie brute)
- **Typographie** : Inter, poids fin, espacement généreux
- **Couleur** : une seule couleur d'accent, jamais deux
- **Structure** : un seul filet fin sous les titres de section — la seule décoration permise
- **Ombres** : aucune

---

## Dépendances

- [Quarto](https://quarto.org) ≥ 1.4
- Connexion internet pour le chargement des polices Google Fonts (Inter)

---

## Licence

MIT — libre d'utilisation et de modification.
