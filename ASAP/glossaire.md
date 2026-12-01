# Glossaire — ASAP (Sanofi)

> **Capacité ASAP :** modifications en masse de droits sur les projets Jira et les espaces Confluence.
> **Exemple traité :** uniquement les **espaces Confluence**. Aucun ticket Jira n’intervient : les droits sont appliqués puis tracés dans Confluence. Les entrées Jira ci-dessous décrivent la capacité du produit, pas le scénario étudié.

| terme | définition |
|-------|------------|
| ASAP | Application interne permettant aux techniciens informatiques de Sanofi d'effectuer des modifications en masse de droits. Elle sait agir sur les projets Jira et les espaces Confluence ; **dans cet exemple, seul le cas des espaces Confluence est étudié**. |
| Périmètre ASAP | Ne pas confondre : **capacité** = projets Jira + espaces Confluence ; **exemple** = espaces Confluence uniquement. Dans l'exemple, aucun ticket ni projet Jira n'intervient : les besoins viennent d'une décision d'équipe ou d'un mail, et les modifications sont appliquées et tracées dans Confluence. |
| Interface | Point d'accès **graphique** d'ASAP, créé en **R1/R2** (pas dans le MVP) : depuis cet écran, on sélectionne utilisateurs et espaces Confluence, puis on lance la modification. Elle évite de dépendre des autres scripts du dépôt Git et de la ligne de commande (H7). |
| Jira | Outil de suivi des tâches et des incidents. **Hors exemple : aucun ticket ni aucune modification n'est fait dans Jira dans le scénario traité.** |
| Confluence | Outil collaboratif de documentation (wiki) où sont rédigées les procédures et les pages de référence. |
| Sanofi | Entreprise pharmaceutique cliente du projet, dont les collaborateurs sont les utilisateurs finaux des services supportés. |
| Ticket (issue) | Unité de travail dans Jira. **Hors exemple : les besoins et demandes ne passent pas par un ticket ici.** |
| Projet Jira | Périmètre regroupant tickets, champs et autorisations d'équipe. **Hors exemple.** |
| Espace Confluence | Conteneur de pages dédié à une équipe ou un domaine, avec ses propres droits d'accès. **C'est l'objet dont on modifie les droits dans cet exemple.** |
| Page Confluence | Document collaboratif consultable et modifiable par les personnes autorisées, avec un historique des versions. |
| Besoin (décision d'équipe) | Origine interne d'une modification : l'équipe décide elle-même d'ajuster les droits d'un espace Confluence, sans demande externe. |
| Demande (par mail) | Origine externe d'une modification : un collaborateur demande un accès par mail au support informatique. |
| Demande de droits | Besoin décidé en équipe ou demande reçue par mail, qui doit préciser les utilisateurs, l'espace Confluence ciblé et le type de droits attendu. Voir `event-storming.md`. |
| Modèle ASAP | Paramétrage d'une automatisation prédéfinie, par exemple la modification des droits d'utilisateurs sur un ou plusieurs espaces Confluence. **Dans le MVP, ce paramétrage se fait dans le script ; l'interface graphique correspondante arrive en R1/R2.** |
| Champ personnalisé | Information propre à Sanofi ajoutée dans Jira. **Hors exemple.** |
| Étiquette (label) | Mot-clé associé à une page Confluence pour la classer et la retrouver. **Hors exemple pour les tickets Jira.** |
| Modification en masse | Opération qui applique une même modification à plusieurs utilisateurs et espaces Confluence sélectionnés en une seule fois. |
| Lot (batch) | Ensemble d'utilisateurs et d'espaces Confluence traités ensemble lors d'une modification en masse. |
| Script local | Script existant pour **d'autres traitements** que la modification des droits Confluence : non déployé, lancé depuis un dépôt Git, documentation absente ou obsolète (hotspot H7 de `event-storming.md`). |
| Script de modification des droits Confluence | Automatisation **qui n'existe pas aujourd'hui** : les droits des espaces Confluence sont modifiés manuellement. Sa création est précisément l'objet d'ASAP (hotspot H6). |
| Ligne de commande (CLI) | Mode d'exécution de ces autres scripts, réservé aux personnes à l'aise avec le développement ; les non-développeurs en sont dépendants (hotspot H7). |
| JQL | Langage de requête de Jira permettant de sélectionner des tickets selon des critères. **Hors exemple.** |
| Workflow | Suite d'états et de transitions définissant le cycle de vie d'un ticket Jira. **Hors exemple.** |
| État / transition | Position d'un ticket dans un workflow et passage qui le fait évoluer. **Hors exemple.** |
| Compte client (instance Atlassian) | Compte Confluence du client Sanofi dans lequel ASAP applique les modifications et enregistre l'historique des actions. |
| Type de droits (niveau de droits) | Niveau accordé sur l'espace Confluence ciblé : lecture, écriture ou administration. Il doit toujours être explicite dans le besoin ou la demande (voir hotspot H2 de `event-storming.md`). |
| Restauration (rollback) | Fonctionnalité pas encore développée dans ASAP : il n'existe pas de bouton pour annuler une modification, seule la traçabilité des actions est disponible. |
| Provisioning (ajout de droits) | Action d'ajouter des droits qui n'existaient pas pour un utilisateur sur un espace Confluence. |
| Déprovisioning (retrait de droits) | Action de supprimer des droits existants pour un utilisateur sur un espace Confluence. |
| Modification de droits | Changement du type de droits accordés, par exemple l'ajout ou le retrait du droit d'écriture sur un espace Confluence. |
| Décommissionnement | Retrait progressif d'un ancien espace Confluence devenu obsolète, après migration des contenus utiles. |
| Technicien informatique (support IT) | Personne chargée d'assister les collaborateurs et d'intervenir sur les outils, contenus et accès ; interne Sanofi ou prestataire externe. C'est l'acteur principal d'ASAP, aussi appelé « technicien(ne) en charge de la solution Jira/Confluence » dans l'impact mapping initial. |
| Administrateur ASAP | Personne habilitée à configurer ASAP, ses autorisations et ses modèles. |
| Administrateur Confluence | Personne qui connaît les droits existants d'un espace Confluence et valide la procédure avec le technicien. À distinguer de l'**administrateur ASAP**, qui configure l'outil. |
| Chef de projet / responsable d'équipe | Personne qui pilote ou valide les modifications demandées pour son périmètre. |
| Utilisateur métier / demandeur | Collaborateur Sanofi à l'origine d'une demande par mail ou d'un besoin décidé en équipe, ou qui consulte le résultat des modifications. |
| Droits d'accès (permissions) | Règles définissant qui peut lire, modifier ou administrer un espace Confluence ou une page. |
| Journal d'audit (traçabilité) | Historique des actions enregistré dans le compte Confluence : utilisateur concerné, nouveaux droits attribués, espace ciblé et confirmation que la modification s'est bien effectuée. |
| Recette | Environnement de test séparé de la production, utilisé pour valider une modification avant application réelle. |
| Production | Environnement réel utilisé par les collaborateurs de Sanofi, où les modifications sont appliquées effectivement. |
| Données des collaborateurs | Informations relatives aux collaborateurs Sanofi (identité, accès, droits) traitées par ASAP ; aucune donnée client ou patient n'est manipulée. |
| Incident | Événement inattendu qui perturbe un service et nécessite une intervention corrective. |
| Demande de changement | Requête formelle visant à modifier un service, une configuration ou un outil — ici un espace Confluence — généralement après validation. |
| Utilisateur final | Collaborateur Sanofi qui consomme l'accès obtenu sur un espace Confluence, ou le document issu du travail du support. |
