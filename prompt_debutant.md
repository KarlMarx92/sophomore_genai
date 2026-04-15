# Bloc 3 — Le Prompt Engineering
## Version Mistral Le Chat · chat.mistral.ai
### Master Classe IA Générative · ESGI Paris

---

##  Setup 
1. Ouvre **chat.mistral.ai** dans ton navigateur
2. Connecte-toi (compte gratuit suffit) ou continue sans compte
3. Sélectionne le modèle **Mistral Small** (gratuit, suffisant pour cet atelier)
4. C'est tout — pas d'installation, pas de code

---

##  Objectif
Tu vas envoyer le **même prompt** en 4 versions progressives et observer comment la qualité de la réponse évolue à chaque niveau.

**Cas fil rouge** : générer une description de poste pour un Data Engineer.

---

##  Niveau 1 — Zero-Shot : prompt minimal

**Copie-colle exactement ce texte dans Le Chat :**

```
Écris une description de poste pour un Data Engineer.
```

**Envoie et observe :**
- La réponse est-elle utilisable directement sur un site de recrutement ?
- Quel ton a choisi Mistral ?
- Qu'est-ce qui manque ?

>  **Garde la réponse** : copie-la dans un doc texte, on va comparer avec la suite.

---

##  Niveau 2 — Rôle + Contexte

**Copie-colle ce texte dans une NOUVELLE conversation :**

```
Tu es un expert RH spécialisé dans le recrutement tech.
Tu écris des offres d'emploi attractives pour des startups françaises.

Écris une description de poste pour un Data Engineer.
L'entreprise est une startup fintech parisienne de 50 personnes.
Le poste est en CDI, stack : Python, Spark, AWS.
```

**Envoie et compare avec le Niveau 1 :**
- Le ton a-t-il changé ?
- La réponse est-elle plus ciblée ?
- Combien de lignes supplémentaires ont suffi pour améliorer le résultat ?

---

##  Niveau 3 — Few-Shot + Format imposé

**Copie-colle ce texte dans une NOUVELLE conversation :**

```
Tu es un expert RH spécialisé dans le recrutement tech.
Tu écris des offres d'emploi attractives, concises et engageantes.

Voici un exemple d'offre que j'aime :
---
**ML Engineer — FinTech disruptive**
Tu rejoins une équipe de 5 ingénieurs passionnés.
Mission : déployer des modèles de détection de fraude en production.
Stack : Python, PyTorch, Kubernetes, GCP.
Bonus si : tu as contribué à un projet open source.
---

Maintenant écris une offre similaire pour un Data Engineer avec :
- Startup fintech parisienne, 50 personnes
- CDI, stack Python / Spark / AWS
- Équipe data de 3 personnes à rejoindre

Format de sortie obligatoire :
**[Titre du poste]**
[Accroche en 1 phrase]
Mission : [description]
Stack : [technologies]
Bonus si : [compétence différenciante]
```

**Envoie et observe :**
- Mistral a-t-il respecté le format demandé ?
- Le style ressemble-t-il à l'exemple fourni ?
- Ce résultat serait-il publiable directement ?

---

##  Niveau 4 — Chain-of-Thought

Ici on demande à l'IA de **raisonner étape par étape** avant de répondre.

**D'abord, envoie CE prompt (sans chain-of-thought) :**

```
Une entreprise veut intégrer l'IA générative dans son service client.
Elle reçoit 500 emails par jour. L'équipe actuelle est de 5 personnes.
Est-ce une bonne idée et par où commencer ?
```

**Note la réponse, puis dans une NOUVELLE conversation envoie ceci :**

```
Une entreprise veut intégrer l'IA générative dans son service client.
Elle reçoit 500 emails par jour. L'équipe actuelle est de 5 personnes.
Est-ce une bonne idée et par où commencer ?

Réfléchis étape par étape :
1. Analyse le contexte et les volumes
2. Identifie les tâches automatisables vs non automatisables
3. Propose une roadmap en 3 phases
4. Donne une recommandation finale avec les risques principaux
```

**Compare les deux réponses :**
- Laquelle est la plus structurée ?
- Laquelle te paraît la plus fiable ?
- Pourquoi "réfléchis étape par étape" change-t-il le résultat ?

---

##  Niveau 5 (Bonus) — Ton propre cas métier

Reprends le cas que ton groupe a identifié au **Bloc 2** et construis un prompt de niveau 3 ou 4.

**Template à adapter :**

```
Tu es un expert en [TON SECTEUR].
[Décris le rôle et le style attendu]

[Optionnel : un exemple de ce que tu veux]

Ta mission :
[Décris la tâche précisément]

Format de sortie :
[Décris exactement ce que tu veux en retour]
```

---

>  **La règle d'or** : plus tu donnes de contexte et d'exemples, meilleur est le résultat.

---
