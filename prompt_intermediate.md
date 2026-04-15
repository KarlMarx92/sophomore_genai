#  Bloc 4 — Construire un Mini-Produit IA
## Cas : Générateur de Fiches Produit
## Version Mistral Le Chat · chat.mistral.ai
### Master Classe IA Générative · ESGI Paris

---

##  Objectif
Construire un **générateur de fiches produit e-commerce** en utilisant uniquement des prompts bien structurés dans Le Chat.

À la fin tu auras un prompt "template" réutilisable instantanément pour n'importe quel produit.

---

## Étape 1 — Premier essai : prompt brut

**Envoie ce prompt :**

```
Génère une fiche produit pour un casque audio Bluetooth Sony WH-1000XM5.
```

**Observe :**
- Le résultat est-il utilisable sur un site e-commerce ?
- Qu'est-ce qui manque (structure, ton, longueur) ?

---

## Étape 2 — Le prompt professionnel

Maintenant on construit un prompt complet. **Dans une nouvelle conversation, envoie ceci :**

```
Tu es un expert en copywriting e-commerce.
Tu écris des fiches produit qui convertissent : modernes, directes, sans jargon inutile.

Voici les informations techniques du produit :
- Nom : Casque audio Bluetooth Sony WH-1000XM5
- Catégorie : Audio / Casques
- Caractéristiques : Réduction de bruit active, 30h d'autonomie,
  Connexion multipoint (2 appareils), Charge rapide (3h en 10min), Poids 250g
- Prix : 279€
- Cible client : jeunes professionnels qui travaillent en open space ou en télétravail

Génère une fiche produit complète et persuasive avec ce format OBLIGATOIRE :

## [NOM DU PRODUIT]

**[Accroche courte et percutante — 1 phrase]**

### Description
[2-3 phrases qui mettent en valeur le produit pour la cible]

### Points forts
- [Point fort 1]
- [Point fort 2]
- [Point fort 3]

### Pour qui ?
[1 phrase qui s'adresse directement à la cible]

### Prix : [PRIX]€
[Phrase qui justifie le rapport qualité/prix]
```

**Compare avec l'Étape 1 :**
- La structure est-elle respectée ?
- L'accroche est-elle percutante ?
- Le texte parle-t-il vraiment à la cible ?

---

## Étape 3 — Ton template réutilisable

L'idée maintenant : garder le même prompt mais **changer uniquement les données produit**.

**Dans la MÊME conversation qu'à l'Étape 2, envoie ceci :**

```
Parfait. Maintenant génère une fiche pour ce produit avec le même format :

- Nom : Nike Air Max 270
- Catégorie : Chaussures de sport
- Caractéristiques : Semelle Air 270, Tige mesh respirante, Drop 11mm, Coloris multiples
- Prix : 149€
- Cible client : sportifs urbains 18-35 ans
```

>  Tu n'as pas eu besoin de ré-expliquer le format — Mistral s'en souvient dans la même conversation. C'est le principe du **contexte conversationnel**.

**Puis envoie un troisième produit de ton choix** en suivant la même structure.

---

## Étape 4 — Génération en masse simulée

On simule ce que ferait un vrai pipeline automatisé.

**Dans la MÊME conversation, envoie tous les produits d'un coup :**

```
Génère maintenant une fiche pour chacun de ces 3 produits, dans le même format :

PRODUIT 1 :
- Nom : Lampe de bureau LED Halo Pro
- Caractéristiques : 3 températures, intensité réglable, port USB-C intégré
- Prix : 89€
- Cible : télétravailleurs et étudiants

PRODUIT 2 :
- Nom : Thermos Stanley Classic 1L
- Caractéristiques : Maintien chaud 24h, acier inoxydable, garantie à vie
- Prix : 55€
- Cible : aventuriers et amateurs de plein air

PRODUIT 3 :
- Nom : Livre "Clean Code" de Robert C. Martin
- Caractéristiques : 464 pages, exemples en Java, référence industrie
- Prix : 42€
- Cible : développeurs qui veulent progresser
```

**Observe :**
- Mistral a-t-il maintenu le même format pour les 3 ?
- Combien de temps ça a pris vs une rédaction manuelle ?
- Qu'est-ce qu'on corrigerait sur certaines fiches ?

---

## Étape 5 — Export de ton travail

Mistral Le Chat ne sauvegarde pas automatiquement. Pour garder tes fiches :

1. Sélectionne toutes les réponses de Mistral
2. Copie-colle dans un **Google Doc** ou un fichier texte
3. Tu as ton catalogue de fiches prêt à l'emploi

---

##  Étape 6 — Adapte pour ton secteur 

Maintenant que le template fonctionne, adapte-le au cas métier de ton groupe.

**Template universel à adapter :**

```
Tu es un expert en [TON DOMAINE].
[Décris le style et l'objectif]

Voici les informations :
- [Champ 1] : [valeur]
- [Champ 2] : [valeur]
- [Champ 3] : [valeur]

Génère [CE QUE TU VEUX] avec ce format :

[TON FORMAT DE SORTIE]
```

---

##  Ce que tu as construit(si tout le lab est fait)

 Un **prompt template professionnel** réutilisable  
 La logique **rôle + contexte + données + format**  
 La technique de **génération en série** dans une même conversation  
 Un **cas métier** adapté à ton secteur

> **Ce pipeline sans une ligne de code peut générer des centaines de contenus.  
> Avec du code Python + API, il tourne en autonomie complète. C'est le prochain niveau. **
