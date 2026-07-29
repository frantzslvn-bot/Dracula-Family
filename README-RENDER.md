# 🧛 ᴅʀᴀᴄᴜʟᴀ'ꜱ ꜰᴀᴍɪʟʏ ᴀᴜʀᴀ⁹⁹⁹

## Déploiement sur Render (Gratuit)

### Étapes

1. Va sur https://render.com et crée un compte gratuit.
2. Clique sur **New +** → **Web Service**.
3. Choisis **Deploy from Existing Code** puis :
   - Connecte ton dépôt GitHub (recommandé), ou
   - Fais un **Manual Deploy** avec un fichier ZIP.

---

## Option A — Déploiement via GitHub (Recommandé)

1. Push ce projet sur un dépôt GitHub.
2. Connecte ton compte GitHub à Render.
3. Sélectionne le dépôt **ᴅʀᴀᴄᴜʟᴀ'ꜱ ꜰᴀᴍɪʟʏ ᴀᴜʀᴀ⁹⁹⁹**.
4. Render détectera automatiquement Node.js.

---

## Option B — Déploiement manuel

1. Compresse le projet en fichier `.zip`.
2. Sur Render, sélectionne **Manual Deploy**.
3. Téléverse le fichier ZIP.

---

## Configuration Render

- **Environment :** Node
- **Build Command :** `npm install`
- **Start Command :** `node index.js`
- **Instance Type :** Free

---

## Accès au Bot

Une fois le déploiement terminé, Render te fournira une URL du type :

```
https://draculas-family-aura999.onrender.com
```

Pour générer ton code de connexion WhatsApp, ouvre :

```
https://draculas-family-aura999.onrender.com/pair
```

---

## ⚠️ Limitation du plan gratuit

Le service gratuit de Render passe en veille après **15 minutes d'inactivité**.

Au prochain accès, il redémarre automatiquement (environ **30 secondes**).

Pour maintenir le bot actif 24h/24, tu peux utiliser **UptimeRobot** afin de ping l'URL toutes les **10 minutes**.