# ✦ Aurum Chat

Messagerie privée noir et dorée — temps réel, comptes utilisateurs, système d'amis.  
**Stack** : HTML/CSS/JS pur + Supabase (PostgreSQL + Auth + Realtime)  
**Hébergement** : GitHub Pages (gratuit, zéro serveur)

---

## Lancer en local

Ouvre simplement `index.html` dans ton navigateur.  
Ou lance un petit serveur local :
```bash
npx serve .
# puis ouvre http://localhost:3000
```

## Déployer sur GitHub Pages

1. Push ce dépôt sur GitHub
2. Va dans **Settings → Pages**
3. Source : **Deploy from a branch** → branche `main` → dossier `/ (root)`
4. Clique **Save**
5. Ton app est en ligne sur `https://TON_USERNAME.github.io/NOM_DU_REPO`

---

## Fonctionnalités

- Inscription / Connexion (Supabase Auth)
- Messagerie temps réel (Supabase Realtime)
- Historique des messages (PostgreSQL)
- Système d'amis (demande → accepter / refuser)
- Indicateur "est en train d'écrire…"
- Statut en ligne / hors ligne
- Responsive mobile
