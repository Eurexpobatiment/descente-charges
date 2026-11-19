# Calculateur de descente de charges – Eurexpo

Application web (GitHub Pages) qui calcule la charge par point d'appui ramenée au m² de plaque de répartition et la compare à la limite admissible de l'emplacement (sol enrobé, caniveau, au-dessus galerie).

- Données : **Firebase** (projet `equipe-batiment`, comme les autres applis) depuis le 9 nov. 2026 :
  - `DcConfig/refs` : plaques et emplacements, modifiables dans l'appli (carte « Références », code d'accès Bâtiment) ;
  - `DcHistorique` : calculs enregistrés, affichés dans la carte « Historique » (clic sur une ligne = recharger le calcul).
  - En secours, l'appli reprend les valeurs du classeur (4 plaques KSI, 3 emplacements).
- Règles Firestore : bloc `firestore-descente-charges.rules`, publié dans les règles du projet le 9 nov. 2026.
- Rapport PDF : fabriqué dans la page (jsPDF), avec la position sur le plan (vue d'ensemble + zoom). Rien dans Drive.
- Le Google Sheet « Calculateur Descente de Charges » n'est plus lu par l'appli ; il reste comme archive.
- Plan interactif (depuis le 19 nov. 2026) : on clique à l'endroit prévu, l'appli détecte le hall et l'emplacement (caniveau, au-dessus galerie, sol) sous **chaque appui** si les dimensions de l'équipement sont saisies.
  - `plan-eurexpo.json` : géométrie en mètres tirée du PDF AutoCAD « BatiScript_plan_de_masse » (échelle 1/800) : calques `CANIVEAUX-*` (caniveaux, et petits éléments < 1,5 m = trappes/regards, comptés comme caniveau), `CONTOUR HACHURE` (galeries techniques), `MUR-*` (contours des halls, approchés).
  - `plan-fond.webp` : fond de plan (0,25 m par pixel). Précision de la détection : environ 0,5 m ; alerte si un appui est à moins d'1 m d'un caniveau ou d'une galerie.
  - La position est enregistrée dans le champ `pos` de `DcHistorique` (règles à jour dans `firestore-descente-charges.rules`). Tant que les règles ne sont pas republiées, le calcul est enregistré sans la position.
  - Pour mettre le plan à jour : refaire l'extraction depuis un nouveau PDF du même plan AutoCAD (mêmes calques).
- Tracé d'une zone (depuis le 19 nov. 2026) : bouton « ▭ Tracer une zone », puis glisser coin à coin sur le plan. Le rectangle (orienté comme le hall) donne la position et les dimensions au sol ; on retient la limite la plus faible entre les appuis et toute la zone tracée.
- Si le calcul ne passe pas, l'appli (et le rapport PDF) invite à contacter Hervé Desgranges ou Yoann Thevenon (service Bâtiment).
- Ancien plan `plan-sous-sol.png` : plus utilisé par la page (gardé en archive). `/v2/` redirige vers la racine.
