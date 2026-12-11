# ARGENT — Labo Photo RAW 16 bits pour Android (`arm64-v8a`)

**ARGENT** est un laboratoire photographique non destructif et une caméra manuelle RAW DNG pour Android (`arm64-v8a`), conçu avec un moteur GPU OpenGL ES 3.2 en virgule flottante 16 bits (`GL_RGBA16F`), sans abonnement, sans compte et sans publicité.

### Téléchargement direct (`v1.0.0`)

- **APK Android `arm64-v8a`** (`43,14 Mo`, signé APK v2) :  
  [Télécharger Argent-arm64.apk (v1.0.0)](https://github.com/axeldelaro/argent/releases/download/v1.0.0/Argent-arm64.apk)
- **Portail de téléchargement** :  
  [https://axeldelaro.github.io/argent/](https://axeldelaro.github.io/argent/)

### Capacités intégrées (`v1.0.0`)

- **Décodage RAW, Ultra RAW & Ultra HDR** : lecture des fichiers DNG Bayer (10/12/14 bits), DNG Linéaire 16 bits (Ultra RAW), RAW boîtiers (`ARW`, `CR2`, `CR3`, `NEF`, `RAF`, `ORF`, `RW2`, `TIFF`) en espace `Extended sRGB 16 bits` (`RGBA_F16`) et préservation des `Gainmap` Ultra HDR (Android 14+).
- **Pipeline GPU 16 bits temps réel** : exposition linéaire en IL (EV), contraste, hautes lumières, ombres, blancs, noirs, courbes de tonalité 4 canaux (`RVB`, `Rouge`, `Vert`, `Bleu`) par spline cubique monotone, pipette balance des blancs, vibrance, saturation, Noir & Blanc avec mixeur 8 filtres couleurs.
- **Colorimétrie avancée** : mixeur HSL 8 bandes, étalonnage Color Grading 3 roues (`Ombres`, `Tons moyens`, `Hautes lumières` + équilibre), import de LUT 3D `.cube` (interpolation trilinéaire GPU) et import/export de presets `.xmp`.
- **Effets, Détails & Optique** : texture, clarté, correction du voile, vignettage 4 axes, grain argentique, netteté avec masquage des contours, débruitage bilatéral luminance/couleur, recadrage multi-ratios, redressement, perspective verticale/horizontale, distorsion optique et aberration chromatique.
- **Masquage local non destructif (jusqu'à 6 masques)** : segmentation IA locale du sujet et de l'arrière-plan, pinceau direct sur image, dégradé linéaire et radial interactifs, sélection par plage de luminance et par plage de couleur, inversion et aperçu zone rouge.
- **Retouche locale & Traitement par lots** : correcteur / tampon multi-points interactifs (jusqu'à 16 zones), historique Annuler/Rétablir, comparaison Avant/Après glissante, alerte d'écrêtage, histogramme RVB temps réel, copier/coller de recettes et export par lots.
- **Caméra RAW manuelle Camera2** : capture `RAW_SENSOR` en DNG, sélection multi-objectifs, réglages manuels EV / ISO / Vitesse / Focus / Balance des blancs, retardateur, grille des tiers et niveau d'horizon gyroscopique.
- **Exports haute fidélité** : JPEG Pro, Ultra HDR JPEG (avec `Gainmap`), TIFF 16 bits sans perte, PNG sans perte et WebP, avec conservation EXIF/GPS et signature optionnelle.
