# Session de ce soir · Agent de prospection

**Début : 22h00 · Durée : 2h · Fin : minuit au plus tard**
**Objectif de la soirée :** finir la phase 0 (ton profil) et poser les bases de la phase 1 (projet en ligne + base de données).

Mode mentor : **tu codes, je te guide**. Je t'explique, tu écris, tu me montres, je relis.

---

## ✅ Ton ordinateur est prêt

J'ai vérifié, tout est déjà installé :

| Outil | Version | Statut |
|---|---|---|
| Node.js | 24.13 | ✅ |
| pnpm | 11.5 | ✅ |
| Git | 2.53 | ✅ |
| Python | 3.14 | ✅ (pas utilisé ce soir) |

---

## ☐ À faire AVANT 22h (15 minutes)

Crée ces comptes toi-même (gratuits). Ne m'envoie jamais tes mots de passe ni tes clés.

- [ ] **GitHub** : vérifie que tu peux te connecter.
- [ ] **Vercel** : crée un compte en te connectant avec GitHub.
- [ ] **Neon** (base PostgreSQL) : crée un compte, avec GitHub aussi.
- [ ] Prépare ton **CV** (PDF ou Word) et la liste de tes **projets** avec leurs liens GitHub.
- [ ] Réfléchis à ta **cible** (on en décide ensemble à 22h, voir l'encadré ci-dessous).

> La clé de l'API Claude (Anthropic) ne servira qu'à la phase 2. Pas besoin ce soir.

> **🌍 Important, tu es au Togo.** Les sources prévues dans le plan (API France Travail, Adzuna) donnent surtout des offres **en France**. Elles ne servent que si tu vises des postes en France ou en télétravail pour des entreprises françaises. Ce soir, dans ton `profil.md`, on décide de ta cible :
> - **Lomé / Togo** (emplois, stages et clients locaux),
> - **Afrique de l'Ouest** (Bénin, Côte d'Ivoire, Sénégal, Ghana…),
> - **Télétravail international** (France, Europe, Canada, entreprises du monde entier),
> - ou un mélange.
>
> Ensuite, on choisira les sources d'offres adaptées. Pour la prospection de clients (phase 5), la recherche de commerces et d'entreprises de Lomé reste tout à fait possible.

---

## Le déroulé de la soirée

### 22h00 – 22h30 · Phase 0 : ton profil

1. Ouvre le dossier **`agent-prospection` sur ton Bureau** (je l'ai déjà créé, ce guide est dedans).
2. Dedans, crée `profil.md` en remplissant le modèle ci-dessous.
3. `git init`, un `.gitignore`, premier commit, puis publie le dépôt sur GitHub.

**Modèle de `profil.md`** (remplace tout ce qui est entre crochets) :

```markdown
# Profil

## Qui je suis
[2 ou 3 phrases : ta formation, ce que tu cherches, ce qui te motive]

## Ce que je cherche
- Types : [stage / alternance / CDI / CDD / freelance]
- Postes : [développeur web, mobile, ingénieur IA junior…]
- Lieux : [ex. Lomé, Afrique de l'Ouest, France…] · Remote : [oui / non / hybride]
- Langues : [ex. français, anglais (niveau), éwé…]
- Disponibilité : [date]

## Compétences
- Maîtrisées : [ex. HTML, CSS, JavaScript, React]
- En cours d'apprentissage : [ex. TypeScript, Python, Next.js]
- À exclure (je ne veux pas de postes centrés sur) : [ex. PHP, Java]

## Projets
### [Nom du projet 1]
- Ce que ça fait : [1 phrase]
- Technos : [liste]
- Lien : [GitHub / démo]

### [Nom du projet 2]
- ...

## Liens
- GitHub : [lien]
- Portfolio : [lien]
- LinkedIn : [lien]
```

✋ **Point de contrôle :** envoie-moi ton `profil.md`. Je te dis ce qu'il manque pour que l'IA puisse bien noter les offres.

### 22h30 – 23h15 · Phase 1 : le projet en ligne

4. Crée le projet Next.js dans ton dossier :
   ```powershell
   pnpm create next-app@latest web
   ```
   Accepte les options proposées par défaut (TypeScript, ESLint, Tailwind, App Router). Si une question te paraît floue, demande-moi.
5. Lance-le en local (`pnpm dev`) et ouvre `http://localhost:3000`.
6. Pousse sur GitHub, puis importe le dépôt dans Vercel. Ton site vide doit être en ligne.

✋ **Point de contrôle :** envoie-moi l'adresse Vercel de ton site.

### 23h15 – 23h45 · Phase 1 : la base de données

7. Crée une base dans Neon et récupère l'URL de connexion.
8. Mets-la dans un fichier `.env.local` (et vérifie qu'il est bien dans `.gitignore` !).
9. **À toi de réfléchir avant de coder :** sur papier, liste les colonnes de la table `offres`. Pour chacune : son nom, son type, obligatoire ou non. Indice : pense à ce qu'il faudra pour dédoublonner une offre qui arrive deux fois.

✋ **Point de contrôle :** envoie-moi ta liste de colonnes. On installera Drizzle ensemble ensuite.

### 23h45 – 00h00 · Bilan

10. Commit propre de tout ce qui est fait.
11. Coche ce qui est fini dans ton PDF *Plan de progression* (projet 1, phases 0 et 1).
12. Réponds à voix haute : *« Qu'est-ce qu'une variable d'environnement et pourquoi la clé de la base n'est pas dans le code ? »*

---

## Les règles de la soirée

- Si tu bloques **plus de 20 minutes**, demande-moi un **indice**, pas la solution.
- **Ne colle jamais** une clé d'API ou un mot de passe dans le chat ni dans un fichier suivi par Git.
- Pas grave si on ne finit pas tout : l'important, c'est que tu **comprennes** chaque étape.
