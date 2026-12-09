# Guide de réalisation de A à Z – Agent IA de tri des courriers fournisseurs (n8n)

Ce guide détaille l'ensemble des étapes techniques suivies pour déployer **n8n** en local et construire le workflow **`Agent_Tri_Fournisseurs_Sodexel`** (agent IA supervisé de niveau 3).

---

## Phase 1 : Installation et préparation de l'environnement

### 1. Déploiement local de n8n avec Docker Desktop
1. Vérifier que **Docker Desktop** est démarré sur le poste.
2. Créer un volume persistant pour conserver les workflows et les identifiants :
   ```bash
   docker volume create n8n_data
   ```
3. Lancer l'instance n8n configurée sur le fuseau horaire français (`Europe/Paris`) :
   ```bash
   docker run -it --rm --name n8n -p 5678:5678 -e GENERIC_TIMEZONE="Europe/Paris" -e TZ="Europe/Paris" -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
   ```
4. Ouvrir `http://localhost:5678` dans le navigateur, créer un compte local et créer un nouveau workflow nommé **`Agent_Tri_Fournisseurs_Sodexel`**.

### 2. Obtention de la clé API Gemini (Google AI Studio)
1. Se connecter sur [aistudio.google.com](https://aistudio.google.com) (niveau sans frais / *Free tier*).
2. Générer une clé API via **Get API key → Create API key**.
3. Dans n8n, enregistrer cette clé dans **Credentials → Google Gemini(PaLM) Api** (elle n'est jamais écrite en dur dans le workflow).

---

## Phase 2 : Construction du workflow dans n8n

### Étape 1 – Le formulaire d'entrée (`On form submission`)
Pour simuler l'arrivée d'un e-mail fournisseur dans la boîte `comptabilite-fournisseurs@sodexel.fr` :
1. Ajouter le déclencheur **On form submission** (*n8n Form Trigger*).
2. Définir le titre du formulaire : `Nouvel e-mail fournisseur`.
3. Ajouter trois champs :
   * `expediteur` (*Text*)
   * `objet` (*Text*)
   * `corps` (*Textarea*, obligatoire)

### Étape 2 – L'agent IA et ses instructions (`AI Agent` + `Google Gemini Chat Model`)
1. Ajouter un nœud **AI Agent** après le déclencheur.
2. Connecter le sous-nœud **Google Gemini Chat Model** sur l'entrée *Chat Model* (modèle `gemini-3.5-flash-lite` ou `gemini-2.5-flash`).
3. Dans **Prompt (User Message)** (*Define below*), insérer les variables du formulaire (cf. `prompt_user_message.md`) :
   ```text
   Voici un e-mail reçu. Expéditeur : {{ $json.expediteur }}. Objet : {{ $json.objet }}. Corps : {{ $json.corps }}. Prépare ta proposition pour Nadia.
   ```
4. Dans **Options → System Message**, intégrer les règles métier complètes de Sodexel (cf. `system_message.md`) :
   * Rôle d'assistant supervisé (aucun envoi autonome) ;
   * Classification en 5 catégories (`Relance paiement`, `Réclamation`, `Coordonnées bancaires`, `Devis`, `Autre`) et routage destinataire ;
   * Niveaux d'urgence (`Haute`, `Moyenne`, `Basse`) ;
   * Critères de validation prioritaire **V1 à V7** formulés en règles strictes (`Si... alors...`) ;
   * Interdits absolus : aucune promesse de date/montant de paiement, aucune confirmation de changement de RIB, aucune réponse aux publicités, aucune invention de statut de facture.

### Étape 3 – La sortie structurée (`Structured Output Parser`)
Pour garantir une structure de données exploitable par les nœuds suivants :
1. Activer **Require Specific Output Format** dans le nœud **AI Agent**.
2. Relier un nœud **Structured Output Parser** sur le connecteur *Output Parser*.
3. Générer le schéma JSON à 9 champs à partir de l'exemple fourni dans `output_parser.json` (`categorie`, `urgence`, `factures`, `statut_factures`, `destinataire`, `action_proposee`, `reponse_proposee`, `priorite_validation`, `points_a_verifier`).

### Étape 4 – L'outil autonome de consultation ERP (`statut_facture`)
Pour permettre à l'agent de vérifier seul les factures citées dans les e-mails :
1. Ajouter un **Code Tool** sur le connecteur *Tool* de l'**AI Agent**.
2. Nommer l'outil `statut_facture` avec la description :
   > `Renvoie le statut d’une facture fournisseur à partir de son numéro (format F-AAAA-NNNN).`
3. Implémenter le script JavaScript interrogeant le référentiel simulé des factures (`F-2026-0104` à `F-2026-0128`) et retournant `"Facture introuvable dans l'ERP"` si le numéro est inconnu.

### Étape 5 – La validation humaine et le journal (`Wait` → `Switch` → `Data table`)
1. **Mise en pause (`Wait`)** : Configurer `Resume = On Form Submitted` avec le titre `Validation comptable – Nadia`. Afficher dans la description la synthèse produite par l'agent (`{{ $json.output... }}`) et ajouter deux champs :
   * `decision` (*Dropdown List* obligatoire : `Valider`, `Modifier`, `Refuser`) ;
   * `reponse_corrigee` (*Textarea* facultatif).
2. **Routage (`Switch`)** : Séparer les trois sorties (`Valider`, `Modifier`, `Refuser`) selon `{{ $json.decision }}`.
3. **Traçabilité (`Data table` – `journal_sodexel`)** : Créer une table de données contenant 8 colonnes (`date_heure`, `expediteur`, `objet`, `categorie`, `priorite`, `action_proposee`, `decision`, `reponse_finale`) et relier les 3 sorties du `Switch` vers un nœud **Insert row** :
   * Expression utilisée pour `reponse_finale` :
     ```javascript
     {{ $json.decision === 'Refuser' ? 'Refusé' : ($json.reponse_corrigee || $('AI Agent').item.json.output.reponse_proposee) }}
     ```

---

## Phase 3 : Campagne de tests et export sécurisé

1. **Tests de validation** : Exécution des 5 e-mails clés (`E01`, `E04`, `E05`, `E07`, `E09`) et consignation des résultats dans `resultats.xlsx`.
2. **Vérification de sécurité** : Export du workflow via **Menu `⋯` → Download** (`workflow.json`) et contrôle manuel afin de garantir l'absence totale de clé API dans les fichiers livrés.