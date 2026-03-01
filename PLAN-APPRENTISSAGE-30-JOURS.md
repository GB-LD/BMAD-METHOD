# Plan de Pratique IA — 30 Jours

> Objectif : Maîtriser la création d'agents, workflows et modules BMAD
> Rythme : 1 exercice par jour (~45-90 min)
> Pré-requis : Accès à un LLM (Claude, GPT, etc.) + ce dépôt cloné localement

---

## SEMAINE 1 — Prompt Engineering & Persona Design

### Jour 1 — Anatomie d'un agent BMAD

**Objectif :** Comprendre la structure d'un fichier agent YAML

**Exercice :**

1. Ouvrir et lire `src/bmm/agents/pm.agent.yaml` (John, le Product Manager)
2. Identifier les 4 sections clés : `metadata`, `persona`, `menu`, `critical_actions`
3. Répondre à ces questions :
   - Quel est le style de communication de John ?
   - Quels principes guident ses décisions ?
   - Combien de commandes a-t-il dans son menu ?
   - Quel type de handler utilise chaque commande (`exec` vs `workflow`) ?
4. Faire le même exercice avec `architect.agent.yaml` (Winston)
5. Écrire dans un carnet : les 3 différences fondamentales entre les deux personas

**Fichiers :** `src/bmm/agents/pm.agent.yaml`, `src/bmm/agents/architect.agent.yaml`

---

### Jour 2 — Rédiger sa première persona

**Objectif :** Créer une persona d'agent from scratch

**Exercice :**

1. Choisir un domaine que vous connaissez bien (cuisine, musique, sport, finance...)
2. Écrire une persona YAML avec les 4 champs obligatoires :

```yaml
persona:
  role: "" # ex: "Coach fitness spécialisé en programmes personnalisés"
  identity: "" # ex: "10 ans d'expérience en coaching athlètes amateur et pro"
  communication_style: "" # ex: "Direct et motivant, utilise des métaphores sportives"
  principles: |
    - # 3 à 5 principes qui guident les décisions de l'agent
```

3. Tester la persona en copiant votre texte dans un LLM comme system prompt
4. Avoir une conversation de 5 messages — l'agent reste-t-il "en personnage" ?
5. Ajuster si nécessaire : souvent le `communication_style` est trop vague

**Critère de réussite :** L'agent maintient sa persona de façon cohérente sur 5+ échanges

---

### Jour 3 — Prompt structuré : les règles explicites

**Objectif :** Comprendre pourquoi et comment écrire des contraintes explicites

**Exercice :**

1. Lire `src/utility/agent-components/activation-rules.txt`
2. Lire la section "MANDATORY EXECUTION RULES" dans `src/bmm/workflows/2-plan-workflows/create-prd/steps-c/step-02-discovery.md`
3. Identifier les patterns de contraintes :
   - `🛑 NEVER` — interdit absolu
   - `✅ ALWAYS` — obligation absolue
   - `🚫 FORBIDDEN` — interdit contextuel
   - `📖 CRITICAL` — rappel prioritaire
4. Écrire 10 règles pour votre agent du Jour 2 en utilisant ces patterns
5. Tester : donner à votre agent des instructions qui violent ses règles — résiste-t-il ?

**Exemple de règle :**
```
🛑 NEVER donner un programme d'entraînement sans connaître le niveau de l'utilisateur
✅ ALWAYS demander si l'utilisateur a des blessures ou limitations physiques
🚫 FORBIDDEN de recommander des suppléments alimentaires
```

---

### Jour 4 — Templates de sortie (Output Shaping)

**Objectif :** Apprendre à guider la structure des réponses de l'IA

**Exercice :**

1. Lire un template BMAD : `src/bmm/workflows/2-plan-workflows/create-prd/template.md`
2. Observer comment le template :
   - Définit la structure exacte du document (sections H2/H3)
   - Utilise des frontmatter YAML pour le tracking d'état
   - Inclut des placeholders (`{{variable}}`) à remplacer
3. Créer un template de sortie pour votre domaine. Exemple pour un coach :

```markdown
---
client: "{{client_name}}"
objectif: "{{goal}}"
stepsCompleted: []
---

# Programme d'Entraînement — {{client_name}}

## Profil Client
### Niveau actuel
### Objectifs
### Contraintes & Limitations

## Programme Semaine 1
### Jour 1
### Jour 2
...
```

4. Tester : demander à votre agent de remplir ce template via conversation

---

### Jour 5 — Few-shot vs Zero-shot dans la pratique

**Objectif :** Comprendre quand donner des exemples aide (ou nuit)

**Exercice :**

1. Prendre votre agent du Jour 2
2. **Test Zero-shot** : lui demander de classifier quelque chose sans exemple
   - Ex: "Classifie ce client par niveau de forme physique"
3. **Test Few-shot** : donner 3 exemples avant de demander
   - Ex: "Exemples : 'Course 5km en 30min' → Intermédiaire, 'Ne fait jamais de sport' → Débutant, '10 ans de crossfit compétition' → Avancé. Maintenant classifie : 'Fait du yoga 2x/semaine depuis 6 mois'"
4. Comparer la qualité des deux réponses
5. Lire comment BMAD utilise des CSV de données comme few-shot implicite :
   `src/bmm/workflows/2-plan-workflows/create-prd/data/project-types.csv`

**Conclusion à tirer :** Les CSV de classification BMAD sont du few-shot intégré au workflow

---

### Jour 6 — Le rôle de l'identité dans la qualité des réponses

**Objectif :** Mesurer l'impact de l'identity sur la profondeur des réponses

**Exercice :**

1. Créer 3 versions de la même persona avec des identity différentes :
   - **Version A :** `identity: "Expert en fitness"` (vague)
   - **Version B :** `identity: "Coach certifié NSCA avec 10 ans d'expérience en préparation physique d'athlètes olympiques, spécialisé en périodisation et récupération"` (spécifique)
   - **Version C :** Copier le style BMAD (ex: John le PM : `"Product management veteran with 8+ years launching B2B and consumer products..."`)
2. Poser la même question complexe aux 3 versions
3. Comparer : laquelle donne les réponses les plus expertes ?
4. Écrire votre conclusion sur le rapport spécificité / qualité

---

### Jour 7 — Synthèse Semaine 1 : Assembler un agent complet

**Objectif :** Créer un fichier agent YAML complet et fonctionnel

**Exercice :**

1. Assembler tout ce que vous avez appris en un seul fichier `mon-agent.yaml` :

```yaml
agent:
  metadata:
    id: "custom/agents/mon-agent.md"
    name: "Prénom"
    title: "Titre du rôle"
    icon: "🎯"
    capabilities: "compétence1, compétence2, compétence3"

  persona:
    role: "..." # Jour 2
    identity: "..." # Jour 6
    communication_style: "..." # Jour 2
    principles: | # Jour 2
      - ...

  critical_actions: # Jour 3
    - "..."

  menu:
    - trigger: "CMD1 or fuzzy match on commande-1"
      action: "Description de l'action"
      description: "[CMD1] Description pour le menu"
```

2. Valider la structure contre le schéma BMAD : `tools/schema/agent.js`
3. Tester l'agent complet dans un LLM en copiant le YAML comme contexte

---

## SEMAINE 2 — Architecture d'Agents & Handlers

### Jour 8 — Le cycle de vie d'un agent (Activation)

**Objectif :** Comprendre le boot sequence d'un agent BMAD

**Exercice :**

1. Lire `src/utility/agent-components/activation-steps.txt`
2. Dessiner le diagramme du cycle de vie :
   ```
   Step 1: Load persona → Step 2: Load config.yaml → Step 3: Store variables
   → Step N-3: Show greeting + menu → Step N-2: Announce /bmad-help
   → Step N-1: HALT (wait input) → Step N: Process input (number/text/fuzzy)
   ```
3. Lire `src/utility/agent-components/activation-rules.txt`
4. Identifier les 4 règles fondamentales (langue, personnage, menu, lazy-loading)
5. Implémenter un boot sequence pour votre agent du Jour 7 :
   - Comment salue-t-il l'utilisateur ?
   - Quelles variables charge-t-il ?
   - Quel menu affiche-t-il ?

---

### Jour 9 — Les handlers : le routage des commandes

**Objectif :** Maîtriser les 7 types de handlers BMAD

**Exercice :**

1. Lire chaque fichier handler dans `src/utility/agent-components/` :
   - `handler-workflow.txt` — exécute un workflow YAML complet
   - `handler-exec.txt` — exécute un fichier markdown d'instructions
   - `handler-action.txt` — exécute un prompt inline ou par référence
   - `handler-data.txt` — charge des données
   - `handler-tmpl.txt` — charge un template
   - `handler-validate-workflow.txt` — lance une validation
   - `handler-multi.txt` — combine plusieurs handlers
2. Pour chaque handler, écrire une phrase qui résume son usage
3. Ajouter 3 items de menu à votre agent avec des handlers différents :
   - Un `action` (prompt inline)
   - Un `exec` (fichier externe)
   - Un `multi` (sous-choix)

---

### Jour 10 — Le handler `action` en profondeur

**Objectif :** Créer des prompts réutilisables déclenchés par le menu

**Exercice :**

1. Observer comment `action="#id"` fonctionne dans le `handler-action.txt`
2. Créer 3 prompts custom pour votre agent :

```yaml
prompts:
  - id: evaluer-niveau
    content: |
      Évalue le niveau de l'utilisateur en posant 5 questions ciblées.
      Classifie en : Débutant, Intermédiaire, Avancé, Expert.
      Explique ton raisonnement.

  - id: creer-programme
    content: |
      Crée un programme personnalisé en suivant ces étapes :
      1. Résumer le profil client
      2. Définir les objectifs SMART
      3. Proposer le programme semaine par semaine
      ...
```

3. Ajouter les entrées de menu correspondantes :

```yaml
menu:
  - trigger: EN or fuzzy match on evaluer-niveau
    action: "#evaluer-niveau"
    description: "[EN] Évaluer le Niveau du client"
```

4. Tester dans un LLM : est-ce que les prompts se déclenchent correctement ?

---

### Jour 11 — Le handler `exec` : orchestration par fichiers

**Objectif :** Créer un fichier d'instructions externe exécuté par l'agent

**Exercice :**

1. Lire un exemple réel : `src/bmm/workflows/2-plan-workflows/create-prd/workflow-create-prd.md`
2. Observer la structure :
   - Frontmatter YAML (config, paths)
   - Section "Your Role" (instruction de persona merge)
   - "WORKFLOW ARCHITECTURE" (règles d'exécution)
   - "INITIALIZATION SEQUENCE" (séquence de démarrage)
3. Créer votre propre fichier `workflow-evaluer-client.md` :

```markdown
---
name: evaluer-client
description: "Évaluer le profil complet d'un nouveau client"
---

# Évaluation Client

**Goal:** Évaluer le profil complet d'un nouveau client

**Your Role:** Coach facilitateur qui découvre les besoins du client

## SÉQUENCE

### 1. Questions de base
- Âge, taille, poids
- Historique sportif
- Objectifs

### 2. Évaluation physique
- Tests de mobilité
- Tests de force
- Tests d'endurance

### 3. Classification
- Niveau global
- Points forts
- Axes d'amélioration
```

4. Lier ce fichier à votre agent via un handler `exec`

---

### Jour 12 — Le handler `multi` : menus à sous-choix

**Objectif :** Créer des menus imbriqués avec fuzzy matching

**Exercice :**

1. Relire `handler-multi.txt`
2. Observer un usage réel dans un agent BMAD (chercher `type="multi"` dans les agents)
3. Créer un item de menu multi pour votre agent :

```yaml
- trigger: PR or fuzzy match on programmes
  type: multi
  description: "[PR] Programmes d'entraînement"
  handlers:
    - match: "force"
      action: "Créer un programme de musculation/force"
    - match: "cardio"
      action: "Créer un programme cardio/endurance"
    - match: "flexibilité"
      exec: "./workflows/programme-flexibilite.md"
    - match: "personnalisé"
      action: "#creer-programme"
```

4. Tester le fuzzy matching : l'agent comprend-il "je veux un programme de muscu" ?

---

### Jour 13 — Memories et contexte persistant

**Objectif :** Comprendre comment maintenir le contexte entre les interactions

**Exercice :**

1. Lire `src/utility/agent-components/agent.customize.template.yaml`
2. Comprendre les 3 mécanismes de contexte dans BMAD :
   - **Config** (`config.yaml`) — variables globales projet
   - **Memories** (`.customize.yaml`) — contexte persistant par agent
   - **Frontmatter** (documents de sortie) — état du workflow en cours
3. Créer un fichier `mon-agent.customize.yaml` :

```yaml
memories:
  - "Le client préfère s'entraîner le matin avant le travail"
  - "Blessure au genou droit en 2023 — éviter les impacts"
  - "Objectif principal : marathon en moins de 4h d'ici 6 mois"
```

4. Tester : ces mémoires influencent-elles les recommandations de l'agent ?
5. Expérimenter : à partir de combien de mémoires l'agent commence-t-il à en oublier ?

---

### Jour 14 — Synthèse Semaine 2 : Agent complet avec handlers

**Objectif :** Assembler un agent fonctionnel avec menu, handlers, et prompts

**Exercice :**

1. Mettre à jour `mon-agent.yaml` avec tout ce que vous avez appris :
   - Boot sequence complet (activation steps)
   - 5+ items de menu utilisant différents handlers
   - Au moins 2 prompts custom
   - Memories pertinentes
2. Créer l'arborescence de fichiers :

```
mon-agent/
├── mon-agent.yaml          # Définition de l'agent
├── mon-agent.customize.yaml  # Personnalisation
├── prompts/
│   ├── evaluer-niveau.md
│   └── creer-programme.md
└── workflows/
    └── evaluer-client.md
```

3. Tester le flux complet : activation → menu → choix → exécution → retour au menu

---

## SEMAINE 3 — Workflows Step-by-Step

### Jour 15 — Anatomie d'un workflow complet

**Objectif :** Comprendre l'architecture step-file de bout en bout

**Exercice :**

1. Lire dans l'ordre :
   - `src/bmm/workflows/2-plan-workflows/create-prd/workflow-create-prd.md`
   - `src/bmm/workflows/2-plan-workflows/create-prd/steps-c/step-01-init.md`
   - `src/bmm/workflows/2-plan-workflows/create-prd/steps-c/step-02-discovery.md`
   - `src/bmm/workflows/2-plan-workflows/create-prd/steps-c/step-12-complete.md`
2. Dessiner le diagramme du flux complet (12 steps)
3. Identifier dans chaque step :
   - La section "YOUR TASK" (objectif du step)
   - Les "MANDATORY EXECUTION RULES"
   - Les "SUCCESS/FAILURE METRICS"
   - Le menu A/P/C et sa logique
4. Répondre : pourquoi chaque step est un fichier séparé ?

---

### Jour 16 — Écrire son premier workflow step

**Objectif :** Créer un step file avec toutes les sections requises

**Exercice :**

1. Choisir un processus simple de votre domaine (ex: "évaluation initiale d'un client")
2. Créer `step-01-accueil.md` en suivant le pattern BMAD :

```markdown
---
name: 'step-01-accueil'
description: 'Accueillir le client et recueillir les informations de base'
nextStepFile: './step-02-evaluation.md'
outputFile: '{output_folder}/profil-client.md'
---

# Step 1 : Accueil Client

**Progress: Step 1 of 5** — Next: Évaluation physique

## MANDATORY EXECUTION RULES (READ FIRST):
- 🛑 NEVER générer un programme sans avoir complété TOUS les steps
- ✅ ALWAYS poser les questions une par une, pas en bloc
- 📋 YOU ARE A FACILITATOR, not a content generator

## YOUR TASK:
Recueillir les informations de base du client...

## SÉQUENCE:
### 1. Présentation
### 2. Informations personnelles
### 3. Historique sportif
### 4. Objectifs

## N. Present MENU OPTIONS
Display: "**Select:** [A] Advanced Elicitation [C] Continue to Évaluation (Step 2/5)"

## SUCCESS METRICS:
✅ Toutes les informations de base recueillies
✅ Client mis à l'aise
❌ Questions posées en bloc (intimidant)
❌ Contenu généré sans input du client
```

---

### Jour 17 — Frontmatter et tracking d'état

**Objectif :** Gérer l'état d'un workflow via le frontmatter YAML

**Exercice :**

1. Relire `step-02-discovery.md` — observer comment il lit et écrit le frontmatter
2. Comprendre le pattern :
   - Le step **lit** le frontmatter du document de sortie (state)
   - Le step **exécute** sa logique
   - Le step **met à jour** le frontmatter (ajoute son nom à `stepsCompleted`)
3. Créer le template de sortie de votre workflow :

```yaml
---
client_name: ""
date: ""
stepsCompleted: []
classification:
  niveau: ""
  objectif_principal: ""
  contraintes: []
---

# Profil Client — {{client_name}}
```

4. Simuler manuellement : après step-01, le frontmatter doit contenir
   `stepsCompleted: ["step-01-accueil"]`

---

### Jour 18 — Chaîner les steps : le flux séquentiel

**Objectif :** Créer un workflow complet de 4 steps chaînés

**Exercice :**

1. Écrire 4 steps pour votre workflow :
   - `step-01-accueil.md` — Informations de base (Jour 16)
   - `step-02-evaluation.md` — Évaluation physique
   - `step-03-programme.md` — Création du programme
   - `step-04-validation.md` — Validation et remise du programme
2. Chaque step doit :
   - Avoir un `nextStepFile` vers le suivant
   - Mettre à jour le frontmatter
   - Avoir un menu A/C minimum
   - Avoir des SUCCESS/FAILURE metrics
3. Créer le fichier `workflow.md` d'entrée qui charge la config et lance step-01
4. Tester le flux complet dans un LLM (copier chaque step quand le précédent est terminé)

---

### Jour 19 — Context Boundaries : contrôler ce que l'IA sait

**Objectif :** Comprendre le concept de "Context Boundaries" dans les steps

**Exercice :**

1. Relire les sections "CONTEXT BOUNDARIES" dans les steps du PRD workflow
2. Comprendre pourquoi c'est critique :
   - L'IA "voit" tout ce qui est dans le contexte
   - Si on charge tout d'un coup, l'IA peut "court-circuiter" les étapes
   - Les Context Boundaries listent explicitement ce qui EST et N'EST PAS disponible
3. Ajouter des Context Boundaries à vos 4 steps :

```markdown
## CONTEXT BOUNDARIES:
- ✅ Available: Informations de base du client (step 1)
- ✅ Available: Résultats d'évaluation physique (step 2)
- ❌ NOT Available: Programme d'entraînement (pas encore créé)
- ❌ NOT Available: Validation finale (step 4)
```

4. Tester : que se passe-t-il si vous donnez tout le contexte d'un coup vs step by step ?

---

### Jour 20 — Le pattern A/P/C : points de décision utilisateur

**Objectif :** Maîtriser le pattern Advanced Elicitation / Party Mode / Continue

**Exercice :**

1. Lire le workflow Advanced Elicitation : `src/core/workflows/advanced-elicitation/workflow.xml`
2. Lire le workflow Party Mode : `src/core/workflows/party-mode/workflow.md`
3. Comprendre le cycle :
   ```
   Contenu généré → Menu A/P/C → [A] Re-examiner avec techniques
                                → [P] Débat multi-agents
                                → [C] Valider et continuer
   ```
4. Implémenter le pattern A/P/C dans votre step-03 :
   - [A] : proposer 3 approches alternatives pour le programme
   - [P] : faire débattre un "coach force" et un "coach cardio"
   - [C] : valider le programme tel quel
5. Écrire la logique de retour au menu après A ou P

---

### Jour 21 — Synthèse Semaine 3 : Workflow complet fonctionnel

**Objectif :** Avoir un workflow complet et testé

**Exercice :**

1. Assembler votre workflow final :

```
mon-workflow/
├── workflow.md              # Point d'entrée + config
├── template.md              # Template de sortie
├── data/
│   └── niveaux.csv          # Données de classification
└── steps/
    ├── step-01-accueil.md
    ├── step-02-evaluation.md
    ├── step-03-programme.md
    └── step-04-validation.md
```

2. Tester le flux complet dans un LLM du début à la fin
3. Vérifier que :
   - Le frontmatter est mis à jour à chaque step
   - L'agent reste en personnage tout au long
   - Le menu A/C fonctionne correctement
   - Les context boundaries sont respectées
4. Noter les points d'amélioration

---

## SEMAINE 4 — Techniques Avancées & Multi-Agent

### Jour 22 — Chain of Thought structuré

**Objectif :** Forcer l'IA à montrer son raisonnement avant d'agir

**Exercice :**

1. Observer le pattern dans BMAD : "Show your analysis before taking any action"
2. Comparer deux versions de votre step-03 (création programme) :
   - **Version A** : "Crée un programme pour le client"
   - **Version B** : "Avant de créer le programme : 1) Résume le profil, 2) Identifie les contraintes, 3) Choisis l'approche, 4) Justifie chaque choix, 5) PUIS génère le programme"
3. Comparer la qualité des deux sorties
4. Ajouter des checkpoints de raisonnement à tous vos steps

---

### Jour 23 — Adversarial Review : la revue contradictoire

**Objectif :** Implémenter une revue qui cherche les problèmes, pas les confirmations

**Exercice :**

1. Lire la doc : `docs/explanation/adversarial-review.md`
2. Créer un step `step-04b-review.md` qui applique une revue adversariale :

```markdown
## YOUR TASK:
Tu dois CRITIQUER le programme créé. Ton objectif est de trouver des PROBLÈMES.

### Dimensions de revue :
1. **Sécurité** — Y a-t-il des risques de blessure ?
2. **Progressivité** — La progression est-elle réaliste ?
3. **Cohérence** — Le programme correspond-il aux objectifs ?
4. **Faisabilité** — Le client peut-il réellement suivre ce programme ?
5. **Récupération** — Y a-t-il assez de repos ?

### Règles :
- Tu DOIS trouver au moins 3 problèmes (vrais ou potentiels)
- Classe chaque problème : CRITIQUE / IMPORTANT / MINEUR
- Propose une correction pour chaque problème
```

3. Tester : l'adversarial review trouve-t-il des vrais problèmes ?

---

### Jour 24 — Multi-agent : Party Mode

**Objectif :** Faire collaborer plusieurs agents dans une même conversation

**Exercice :**

1. Lire les steps de Party Mode :
   - `src/core/workflows/party-mode/steps/step-01-agent-loading.md`
   - `src/core/workflows/party-mode/steps/step-02-discussion-orchestration.md`
2. Créer une scène Party Mode pour votre domaine :
   - Agent 1 : Coach Force (prioritise la musculation)
   - Agent 2 : Coach Cardio (prioritise l'endurance)
   - Agent 3 : Nutritionniste (prioritise l'alimentation)
3. Écrire le prompt d'orchestration :

```markdown
## PARTY MODE: Débat Programme Client

### Agents présents :
- **Marco** (Coach Force) : "Les fondations, c'est la force. Tout le reste suit."
- **Léa** (Coach Cardio) : "Sans cardio, pas de santé. La force seule ne suffit pas."
- **Sophie** (Nutritionniste) : "80% des résultats viennent de l'assiette."

### Sujet : Quel programme recommander pour [profil client] ?

### Règles :
- Chaque agent argumente depuis sa spécialité
- Les agents DOIVENT se contredire sur au moins un point
- Le facilitateur synthétise les points d'accord et de désaccord
```

4. Tester dans un LLM et observer si les agents ont des perspectives distinctes

---

### Jour 25 — Advanced Elicitation : les 60+ techniques

**Objectif :** Utiliser des méthodes de raisonnement structuré

**Exercice :**

1. Lire `docs/explanation/advanced-elicitation.md`
2. Choisir 5 techniques et les appliquer à un problème de votre domaine :

| Technique | Application |
|-----------|-------------|
| **Pré-mortem** | "Le client a abandonné au bout de 2 semaines. Pourquoi ?" |
| **Inversion** | "Comment concevoir le PIRE programme possible ?" |
| **First Principles** | "Quels sont les principes fondamentaux d'un bon programme ?" |
| **Questionnement Socratique** | Poser 5 questions qui creusent le "pourquoi" |
| **Red Team** | "Si j'étais un concurrent, comment attaquerais-je ce programme ?" |

3. Pour chaque technique, écrire le prompt qui la déclenche
4. Intégrer la technique Pré-mortem dans votre step-04b review

---

### Jour 26 — Scale-Adaptive Content : ajuster la profondeur

**Objectif :** Adapter la complexité du workflow au contexte

**Exercice :**

1. Observer comment BMAD utilise `user_skill_level` et la complexité du domaine
2. Créer 3 versions de votre step-03 (création programme) :
   - **Mode Débutant** : questions simples, programme basique, beaucoup de guidage
   - **Mode Intermédiaire** : questions techniques, programme structuré
   - **Mode Avancé** : périodisation, méso-cycles, charge progressive
3. Implémenter la logique d'adaptation :

```markdown
## SCALE ADAPTATION:
- IF user_skill_level == "beginner": Simplifier le vocabulaire, limiter à 3 exercices par séance
- IF user_skill_level == "intermediate": Vocabulaire technique, 5-6 exercices, périodisation simple
- IF user_skill_level == "advanced": Jargon avancé, périodisation ondulée, RPE/RIR
```

4. Tester les 3 modes — le contenu s'adapte-t-il vraiment ?

---

### Jour 27 — Validation de données : CSV et classification

**Objectif :** Utiliser des données structurées pour guider les décisions de l'IA

**Exercice :**

1. Lire `src/bmm/workflows/2-plan-workflows/create-prd/data/project-types.csv`
2. Comprendre comment les workflows chargent les CSV et en extraient les informations
3. Créer un CSV de données pour votre domaine :

```csv
objectif,duree_min_semaines,seances_par_semaine,focus_principal,risques
perte_poids,12,3-4,deficit_calorique+cardio,surentrainement;carence
prise_muscle,16,4-5,hypertrophie+surplus,blessure;plateau
marathon,20,4-6,endurance+tempo,blessure;surentrainement
remise_en_forme,8,2-3,general+progressif,demotivation;trop_vite
```

4. Intégrer ce CSV dans votre workflow step-02 pour guider la classification
5. Écrire l'instruction de lookup : "Charge le CSV, trouve la ligne qui correspond, extrait les champs pertinents"

---

### Jour 28 — Module config : variables et personnalisation

**Objectif :** Créer un système de configuration pour votre module

**Exercice :**

1. Lire `src/bmm/module.yaml` et `src/core/module.yaml`
2. Créer un `module.yaml` pour votre module :

```yaml
module:
  metadata:
    id: fitness-coach
    name: "Fitness Coach Module"
    version: "1.0.0"

  config:
    variables:
      - key: coach_name
        prompt: "Quel est le nom de votre coach IA ?"
        default: "Alex"
      - key: speciality
        prompt: "Spécialité (force/cardio/général) ?"
        default: "général"
      - key: output_folder
        prompt: "Dossier de sortie des programmes"
        default: "_programmes"

  agents:
    - id: "fitness-coach"
      file: "agents/coach.yaml"

  workflows:
    - id: "evaluer-client"
      file: "workflows/evaluer-client/workflow.md"
```

3. Mettre à jour vos steps pour utiliser `{coach_name}`, `{output_folder}`, etc.

---

### Jour 29 — Schema Validation : assurer la qualité

**Objectif :** Valider que vos agents respectent le schéma BMAD

**Exercice :**

1. Lire `tools/schema/agent.js` — comprendre les champs obligatoires
2. Lire `tools/validate-agent-schema.js` — comprendre la validation
3. Vérifier votre `mon-agent.yaml` contre le schéma :
   - `metadata.id` — format correct ?
   - `metadata.name` — présent ?
   - `persona.role`, `identity`, `communication_style`, `principles` — tous présents ?
   - `menu` — chaque item a un trigger et au moins un handler ?
4. Corriger les erreurs de validation
5. Écrire un checklist de validation pour vos futurs agents

---

### Jour 30 — Projet final : Module complet

**Objectif :** Assembler un module BMAD complet et autonome

**Exercice :**

1. Assembler tout votre travail en un module structuré :

```
mon-module/
├── module.yaml                    # Configuration du module
├── config.yaml                    # Variables runtime
├── agents/
│   ├── coach.yaml                 # Agent principal
│   └── coach.customize.yaml       # Personnalisation
├── workflows/
│   └── evaluer-client/
│       ├── workflow.md            # Point d'entrée
│       ├── template.md            # Template de sortie
│       ├── data/
│       │   └── niveaux.csv        # Données de classification
│       └── steps/
│           ├── step-01-accueil.md
│           ├── step-02-evaluation.md
│           ├── step-03-programme.md
│           ├── step-04-review.md   # Adversarial review
│           └── step-05-validation.md
├── tasks/
│   └── adversarial-review.md      # Tâche réutilisable
└── data/
    └── objectifs.csv              # Données de référence
```

2. Test d'intégration complet :
   - Activation de l'agent → menu → lancement du workflow → 5 steps → output final
3. Checklist finale :
   - [ ] L'agent salue correctement avec le nom de l'utilisateur
   - [ ] Le menu affiche toutes les commandes
   - [ ] Chaque step charge et sauvegarde le frontmatter
   - [ ] Le pattern A/C fonctionne à chaque step
   - [ ] L'adversarial review trouve de vrais problèmes
   - [ ] Le template de sortie est correctement rempli
   - [ ] Les context boundaries sont respectées
   - [ ] L'agent reste en personnage du début à la fin

---

## Récapitulatif par semaine

| Semaine | Focus | Jours | Livrable |
|---------|-------|-------|----------|
| **1** | Prompt Engineering & Persona | 1-7 | Agent YAML complet avec persona |
| **2** | Handlers & Architecture | 8-14 | Agent avec menu, handlers, prompts |
| **3** | Workflows Step-by-Step | 15-21 | Workflow complet de 4 steps |
| **4** | Techniques avancées & Module | 22-30 | Module BMAD complet et fonctionnel |

## Conseils

- **Testez chaque jour** dans un LLM réel — la théorie seule ne suffit pas
- **Comparez toujours** deux versions (avec/sans la technique) pour mesurer l'impact
- **Relisez le code BMAD** quand vous bloquez — chaque pattern y est illustré
- **Gardez un carnet** de vos observations et conclusions
- **Itérez** — votre agent du jour 7 sera très différent de celui du jour 30
