# Icônes de l'extension

Ces icônes sont référencées dans `manifest.json` et doivent être incluses dans toute installation ou release :
- `icon16.png` (16x16 pixels)
- `icon48.png` (48x48 pixels)
- `icon128.png` (128x128 pixels)

## Comment générer les icônes

### Option 1 : Utiliser un outil en ligne
1. Allez sur https://www.favicon-generator.org/
2. Uploadez votre image
3. Téléchargez les fichiers PNG aux bonnes tailles

### Option 2 : Utiliser ImageMagick (ligne de commande)
```bash
convert original.png -resize 16x16 icon16.png
convert original.png -resize 48x48 icon48.png
convert original.png -resize 128x128 icon128.png
```

Les fichiers PNG générés doivent rester dans ce dossier afin que les chemins du manifeste fonctionnent.

## Design recommandé
- Icône carrée, centré
- Fond transparent ou couleur unie
- Couleur : violet (#667eea) pour matche avec le design du popup
- Simple et reconnaissable à petite taille
