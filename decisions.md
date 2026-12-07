# Décisions du projet

> Chaque choix important, avec sa raison. Utile pour toi plus tard, et pour expliquer ton projet en entretien.

## 1. Mode de candidature : validation en 1 clic (07/12/2026)

**Choix :** l'agent cherche, note et rédige. **Il n'envoie rien tout seul.**
Chaque candidature attend ma validation dans le tableau de bord (« Envoyer » ou « Rejeter »).

**Pourquoi :**
- Les plateformes (LinkedIn, Indeed…) interdisent les robots qui postulent : risque de bannir mon compte.
- Une candidature relue et ciblée rapporte plus que 100 envois génériques.
- Si l'IA invente une compétence, c'est mon nom qui est engagé.

**Conséquences pour le code :**
- Chaque offre a un **statut** : `nouvelle` → `a_valider` → `envoyee` / `rejetee` → `reponse_recue` → `entretien`.
- L'envoi se fait seulement après mon clic, par email, avec un **plafond par jour**.
- Les entretiens : c'est toujours moi qui décide.

## 2. L'email est le canal d'envoi principal (07/12/2026)

**Choix :** l'agent rédige et envoie les emails de candidature et de prospection, **après mon clic**.
Deux cas :
- **Offres d'emploi / stage** qui demandent « envoyez votre CV à … » : l'agent repère l'adresse,
  écrit l'objet et le message adaptés à l'offre, **joint mon CV en PDF**, et met l'email en attente de validation.
- **Prospection clients** (entreprises de Lomé, logistique, commerces…) : l'agent propose un email court
  qui présente un service concret (site, outil interne), avec un lien vers mes projets.

**Comment :**
- Envoi depuis **ma propre adresse Gmail** (API Gmail) : les réponses arrivent directement dans ma boîte.
- Le CV joint est un fichier PDF stocké dans le projet (hors Git s'il contient mon téléphone et mon email).
- **Plafonds** : 10 candidatures et 5 emails de prospection par jour au maximum.
- **Jamais deux fois** la même entreprise pour la même offre (dédoublonnage par adresse email + offre).
- Prospection : une seule relance maximum, 7 jours après, et arrêt immédiat si la personne demande de ne plus écrire.

**Pourquoi :**
- Beaucoup d'entreprises au Togo et en Afrique de l'Ouest recrutent par email, pas par formulaire.
- Envoyer depuis Gmail plutôt qu'un service d'envoi en masse évite de finir en spam.
- Les plafonds protègent mon adresse : trop d'envois d'un coup, et Gmail la bloque.

**Conséquences pour le code :**
- Table `offres` : colonnes `email_contact`, `objet_email`, `corps_email`, `date_envoi`.
- Une table `contacts` pour la prospection (entreprise, email, date du dernier envoi, « ne plus contacter »).
- Outil d'envoi appelé **seulement** par le bouton « Envoyer », jamais par l'IA directement.
