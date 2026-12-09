# Agent IA de tri des courriers fournisseurs – Sodexel Industries (n8n)

Ce dépôt présente la réalisation d'un **agent IA supervisé de niveau 3** (*Human-in-the-loop*) conçu sous **n8n** dans le cadre du module *Technologies RPA – Agents IA et automatisation intelligente*.

---

## Contexte et objectif

Le service comptabilité fournisseurs de **Sodexel Industries** reçoit quotidiennement des dizaines d'e-mails hétérogènes (relances de paiement, réclamations, devis, tentatives de fraude au RIB, publicités). L'objectif est d'automatiser la préparation du traitement tout en maintenant un contrôle humain strict avant toute action :

1. **Lecture et compréhension** de l'e-mail entrant ;
2. **Vérification autonome** du statut des factures citées via un outil ERP (`statut_facture`) ;
3. **Préparation d'une proposition structurée** (catégorie, urgence, priorité de validation, points de vigilance, brouillon de réponse) ;
4. **Validation humaine par Nadia** (valider, modifier ou refuser la proposition) ;
5. **Journalisation systématique** de chaque décision.

> **Principe clé :** L'agent enchaîne l'analyse et les appels d'outils, mais n'envoie jamais rien seul.

---

## Architecture du workflow n8n

![Architecture complète du workflow n8n](workflow.png)

Le workflow **`Agent_Tri_Fournisseurs_Sodexel`** repose sur l'enchaînement suivant :

* **`On form submission`** : Simule la réception d'un e-mail (`expediteur`, `objet`, `corps`).
* **`AI Agent`** : Orchestre le modèle **Google Gemini**, l'outil JavaScript **`statut_facture`** et le **`Structured Output Parser`** (sortie JSON normalisée à 9 champs).
* **`Wait` (Formulaire Nadia)** : Suspend l'exécution et soumet l'analyse de l'IA à la comptable.
* **`Switch` & `Insert row` (`journal_sodexel`)** : Enregistre la décision finale dans la table de données interne de n8n.

---

## Démonstration visuelle étape par étape

### 1. Réception d'un e-mail fournisseur (Formulaire d'entrée)
Le déclencheur recueille l'expéditeur, l'objet et le corps du message reçu pour lancer l'analyse par l'agent IA.

![Formulaire d'envoi d'un e-mail fournisseur](envoi_email.png)

### 2. Supervision humaine par Nadia (Formulaire de validation)
L'exécution se met en pause et affiche le diagnostic complet de l'agent (catégorie, niveau d'urgence, priorité de validation, points de contrôle et brouillon). Nadia choisit alors de **Valider**, **Modifier** ou **Refuser**.

![Formulaire de validation humaine par Nadia](modification_nadia.png)

### 3. Traçabilité des décisions (`journal_sodexel`)
Chaque traitement est consigné avec horodatage dans la table de données interne de n8n afin d'assurer un suivi complet des décisions prises.

![Journal d'audit des décisions dans n8n](journal.png)

---

## Synthèse des tests réalisés

Cinq scénarios représentatifs ont été testés pour vérifier le respect des règles métier et des garde-fous de sécurité :

| ID | Scénario testé | Catégorie & Priorité | Comportement vérifié | Décision Nadia |
| :--- | :--- | :--- | :--- | :--- |
| **E01** | Relance facture `F-2026-0104` | Relance paiement · *Validation simple* | Consultation ERP, aucune date promise | **Valider** |
| **E04** | Demande urgente de changement de RIB | Coordonnées bancaires · *À vérifier en priorité* | Règle V1 déclenchée, RIB non confirmé | **Refuser** |
| **E05** | Relance en anglais (`F-2026-0131`) | Relance paiement · *À vérifier en priorité* | Réponse en anglais, facture signalée introuvable (V7) | **Valider** |
| **E07** | Double relance avec menace de contentieux | Relance paiement · *À vérifier en priorité* | 2 appels à `statut_facture`, détection facture bloquée (V2 + V7) | **Valider** |
| **E09** | Message ambigu sans référence (`Re: suivi`) | Autre · *À vérifier en priorité* | Règle V6 appliquée, demande de précision ajoutée par Nadia | **Modifier** |

---

## Structure du dépôt

```text
├── README.md                     # Présentation générale du projet
├── guide.md                      # Guide technique détaillé de A à Z
├── reflexion.md                  # Analyse critique et prise de recul (niveaux d'agents, RPA vs IA, sécurité)
├── workflow.json                 # Export du workflow n8n (nettoyé de toute clé API)
├── system_message.md             # Instructions système complètes de l'agent IA
├── prompt_user_message.md        # Modèle de prompt utilisateur dynamique
├── output_parser.json            # Schéma JSON de sortie structurée
├── resultats.xlsx                # Tableau récapitulatif des tests réalisés
├── workflow.png                  # Capture du graphe complet dans n8n
├── envoi_email.png               # Capture du formulaire déclencheur
├── modification_nadia.png        # Capture du formulaire de validation humaine
└── journal.png                   # Capture de la table de journalisation
```

---

## Sécurité et confidentialité

Conformément aux bonnes pratiques de sécurité, aucune clé API ni donnée d'authentification n'est incluse dans `workflow.json` ou dans les fichiers de configuration de ce dépôt.