# White-Board

Tableau blanc infini dans un seul fichier HTML, sans installation ni dépendance.

Ouvre `index.html` dans ton navigateur. Pour Google Drive et Gmail, il faut l'ouvrir par une adresse web (voir plus bas).

## Outils
- Sélection (V), Main (H), Stylo (P), Surligneur (S), Gomme (E)
- Texte (T), Post-it (N), Rectangle (R), Ellipse (O), Flèche (A)
- Carte mentale (M) : Tab ajoute une branche, Entrée une idée sœur
- Fiche de révision (F) : question / réponse, bouton « Retourner » ; « Réviser » remet toutes les fiches côté question

## Importer
Bouton **Importer**, ou glisser-déposer, ou coller (Ctrl+V) sur le tableau :
- **Images** : réduites à 1600 px max, redimensionnables (rond bleu en bas à droite), on peut dessiner dessus
- **PDF** : chaque page devient une image à annoter (40 pages max)
- **Textes** (.txt, .md, .csv, texte collé) : deviennent une grande note
- **Tableau exporté** (.json) : remplace le tableau actuel (Ctrl+Z pour revenir)
- **Google Drive** : Docs (texte), Sheets (CSV), Slides (PDF), PDF, images
- **Gmail** : recherche dans tes e-mails ; l'e-mail devient une note, ses images et PDF joints sont importés aussi

## Divers
- Molette : zoom · Espace + glisser : se déplacer
- Ctrl+Z / Ctrl+Y : annuler / rétablir · Suppr : effacer la sélection
- Sauvegarde automatique dans le navigateur (IndexedDB) ; Exporter / Importer en JSON (images comprises)

## Brancher Google Drive et Gmail

Google n'accepte que les pages servies par une adresse web, pas un fichier ouvert en double-clic. Deux options :
- **GitHub Pages** (recommandé) : sur GitHub, Settings → Pages → Branch `main`, dossier `/ (root)`. Le tableau sera sur `https://theuserdoesnotexist.github.io/White-Board/`.
- **En local** : dans ce dossier, `python -m http.server 8080` puis ouvre `http://localhost:8080`.

Ensuite, une seule fois, sur https://console.cloud.google.com :
1. Crée un projet (ex. « White-Board »).
2. **APIs et services → Bibliothèque** : active **Google Drive API**, **Google Picker API** et **Gmail API**.
3. **Google Auth Platform** (écran de consentement OAuth) : type **Externe**, nom de l'appli, ton e-mail. Dans **Audience**, ajoute ton adresse Gmail comme **utilisateur test**. Dans **Accès aux données**, ajoute les champs d'application `drive.file` et `gmail.readonly`.
4. **Identifiants → Créer → ID client OAuth** : type **Application Web**. Dans **Origines JavaScript autorisées**, mets `https://theuserdoesnotexist.github.io` et/ou `http://localhost:8080`.
5. **Identifiants → Créer → Clé API**. Restreins-la à l'API Google Picker et à ton site (référents HTTP).
6. Dans le tableau : **Importer → Réglages Google**, colle l'ID client et la clé API.

Bon à savoir :
- L'appli reste en mode « test » : seuls les comptes ajoutés comme utilisateurs test peuvent se connecter, et Google redemande la connexion à peu près chaque semaine. C'est normal pour un usage perso.
- Drive n'ouvre que les fichiers que tu choisis (`drive.file`). Gmail est en lecture seule.
- Les jetons de connexion restent en mémoire et ne sont jamais enregistrés. L'ID client et la clé API sont gardés dans ce navigateur ; ils ne sont pas secrets.
