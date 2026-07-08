# Calc — calculatrice universelle

## Ce que tu as ici

Une calculatrice complète (addition, soustraction, multiplication, division,
pourcentage, +/-) qui fonctionne dans n'importe quel navigateur, sur
téléphone, tablette ou ordinateur. C'est une **PWA** (Progressive Web App) :
si tu l'ouvres depuis Chrome (Android) ou Safari (iPhone), tu peux
"l'installer" sur l'écran d'accueil et elle se comporte comme une vraie app,
même hors-ligne.

Le code t'appartient à 100%. Tu peux le modifier, le déployer, le vendre,
en faire ce que tu veux.

## Tester tout de suite

Ouvre `index.html` dans un navigateur. C'est tout — pas d'installation,
pas de dépendance.

Pour tester "comme une vraie app" sur ton téléphone : héberge ces fichiers
quelque part en ligne (voir plus bas) et ouvre l'URL depuis ton téléphone,
puis "Ajouter à l'écran d'accueil".

## Mettre l'app en ligne gratuitement (avant même de penser aux stores)

Comme c'est juste 4 fichiers statiques, tu peux l'héberger gratuitement :
- **Netlify** ou **Vercel** : glisser-déposer le dossier, ligne en 2 minutes
- **GitHub Pages** : gratuit, lié à un dépôt GitHub

Une fois en ligne, n'importe qui peut l'utiliser depuis un lien — sans
passer par un store. Si ton objectif est juste "que les gens l'utilisent",
c'est souvent suffisant, gratuit, et tu gardes 100% du contrôle.

## Le chemin réel vers Google Play Store et Apple App Store

Être honnête sur ce que ça implique, pour que tu puisses décider en connaissance de cause :

### Étape 1 — Transformer le web app en app native
Cette calculatrice est du HTML/CSS/JS. Pour la soumettre sur les stores, il
faut l'emballer avec un outil comme **Capacitor** (le plus simple aujourd'hui) :
```
npm install @capacitor/core @capacitor/cli
npx cap init
npx cap add android
npx cap add ios
```
Ça génère un vrai projet Android Studio et un vrai projet Xcode autour de
ton code existant — tu ne réécris rien.

### Étape 2 — Comptes développeur (obligatoires, payants)
- **Google Play Console** : 25 $ US, paiement unique, à vie. Nécessite une
  pièce d'identité valide.
- **Apple Developer Program** : 99 $ US **par an**. Nécessite aussi une
  vérification d'identité, et pour un compte individuel, généralement une
  pièce d'identité + parfois une preuve d'adresse.

Ni Google ni Apple ne demandent un statut migratoire — juste une identité
vérifiable et un moyen de paiement international (carte bancaire). C'est le
point à vérifier en premier selon ta situation actuelle : as-tu accès à une
carte bancaire internationale et une pièce d'identité valide ?

### Étape 3 — Compilation et soumission
- Android : générer un `.aab` signé via Android Studio, l'uploader sur Play
  Console, remplir la fiche (description, captures d'écran, politique de
  confidentialité). Validation généralement en quelques heures à 2 jours.
- iOS : compiler via Xcode (nécessite un Mac, ou un service cloud comme
  MacinCloud/Codemagic si tu n'en as pas), soumettre via App Store Connect.
  Validation par Apple : souvent 1 à 3 jours, parfois des allers-retours si
  l'app est jugée "trop simple" (Apple rejette parfois les calculatrices
  génériques — il faudra un vrai plus par rapport à la calculatrice native :
  historique, thèmes, conversion de devises, etc.)

## Mon conseil concret

Vu que tu démarres et que ton objectif est de construire une activité
économique : ne vise pas les stores en premier avec une simple calculatrice
générique — Apple en particulier est strict là-dessus, et la calculatrice
native suffit à la plupart des gens. Deux options plus rentables :

1. **Ajoute une vraie valeur différenciante** avant de soumettre (thèmes
   visuels, calculs financiers, convertisseur de devises RD$/USD/EUR utile
   pour la diaspora, mode hors-ligne robuste) — ça donne une vraie raison
   d'exister sur un store et une vraie raison de payer si tu veux monétiser.
2. **Lance-la en PWA gratuite d'abord** (lien partageable, zéro coût, zéro
   compte développeur), récolte des retours d'utilisateurs réels, puis
   investis les 25-99 $ dans les stores une fois que tu sais que ça
   intéresse des gens.

Je peux t'aider à faire évoluer cette base vers n'importe laquelle de ces
directions dès que tu veux.
