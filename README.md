# Agent IA CDP Notion

## Démo

[▶ Voir la démo (3 min)](https://www.loom.com/share/d9dce59e133b4208bdb6ced47609f2fe)

Agent IA autonome de gestion de projet IT connecté à Notion, piloté en langage naturel.

## Stack

n8n 2.19.5 • Mistral API • Notion API • Microsoft Graph • Azure AD • Gmail

## Fonctionnalités

- Créer, lister et mettre à jour des tâches dans Notion
- Générer un compte-rendu de réunion depuis une dictée brute
- Gérer les risques projet (création, mise à jour, suivi)
- Créer et consulter les sprints
- Envoyer des relances email automatiques via Gmail
- Planifier des réunions Teams/Outlook via Microsoft Graph

## Architecture

```text
[Chat Trigger]
      │
      ▼
 [AI Agent] ◄──── [Memory (buffer)]
      │
      ├──── [Mistral Cloud Chat Model]
      │
      │  Outils Notion
      ├──── Create Task Notion
      ├──── Search Tasks
      ├──── Update Task
      ├──── Set Assignee
      ├──── Get Projects
      ├──── Create Reunion
      ├──── Search Reunions
      ├──── Create Risque
      ├──── Update Risque
      ├──── Search Risques
      ├──── Create Sprint
      ├──── Search Sprints
      │
      │  Email & Calendrier
      ├──── Send Relance Gmail
      ├──── Create Outlook Event
      │
      │  Azure (token OAuth)
      ├──── Get Azure Token
      ├──── Store Azure Token
      └──── Validateur JSON
```

## Prérequis

- [n8n](https://n8n.io) (testé en 2.19.5)
- Compte [Mistral AI](https://console.mistral.ai) avec clé API
- Workspace Notion avec une intégration configurée
- Compte Gmail connecté à n8n
- Application Azure AD (pour Microsoft Graph / Teams)

## Déploiement

1. Importer `workflow_public.json` dans n8n via **Settings → Import workflow**
2. Créer les credentials dans n8n :
   - Notion API
   - Mistral Cloud
   - Gmail OAuth2
   - Microsoft Outlook OAuth2 (Azure AD, permissions déléguées)
3. Dans chaque node Notion, remplacer les IDs de bases de données par vos propres IDs
4. Dans le node `AI Agent`, adapter les UUIDs des membres Notion et les emails d'équipe
5. Activer le workflow

## Variables d'environnement

Copier `.env.example` en `.env` et renseigner les valeurs :

```env
N8N_API_KEY=
NOTION_TOKEN=
MISTRAL_API_KEY=
AZURE_CLIENT_ID=
AZURE_TENANT_ID=
AZURE_CLIENT_SECRET=
AZURE_OPENAI_ENDPOINT=
AZURE_OPENAI_KEY=
```

## Contexte

Projet réalisé dans le cadre d'une spécialisation CDP IT IA agentique.  
Cas d'usage : migration Azure d'une PME, pilotage de projet en langage naturel via un agent IA connecté à Notion.
