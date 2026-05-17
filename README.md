# Boost Avis

Landing page statique HTML/CSS/JS pour presenter un service premium de collecte d'avis Google pour commerces locaux.

## Fichier exportable

- `index.html` : version autonome prete pour GitHub. Le design, le responsive, les animations et les interactions sont integres dans ce seul fichier.

Les fichiers `styles.css` et `script.js` restent dans le dossier comme fichiers de travail si tu veux continuer a modifier le site plus confortablement, mais ils ne sont plus indispensables pour l'export.

## Tester en local

Ouvrir `index.html` directement dans un navigateur, ou lancer :

```bash
node preview-server.mjs
```

Puis ouvrir :

```text
http://127.0.0.1:4173
```

## Deployer sur GitHub puis Vercel

1. Creer un nouveau repository GitHub.
2. Ajouter au minimum `index.html` a ce repository.
3. Aller sur Vercel.
4. Importer le repository GitHub.
5. Laisser les reglages par defaut :
   - Framework preset : Other
   - Build command : vide
   - Output directory : vide
6. Cliquer sur Deploy.

Le site utilise `index.html` comme page principale. Comme tout est integre dedans, il peut aussi etre teste ou partage seul.

## QR codes dynamiques

Pour imprimer un QR code dont le lien peut changer apres impression, utiliser :

- `qr-tool.html` : outil local pour generer le QR code.
- `go.html` : page de redirection stable a mettre en ligne sur Vercel.
- `qr-links.json` : fichier qui contient les destinations modifiables.

Le QR imprime doit pointer vers une URL du type :

```text
https://boulangerieavisclient.vercel.app/go.html?id=maison-verte
```

Pour changer la destination plus tard, modifier uniquement `qr-links.json`, puis redeployer sur Vercel.
