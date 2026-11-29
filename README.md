# ChatGoob

**Un assistant campus qui répond à partir de documents et de contributions vérifiées par la communauté.**

L’application porte le nom **CampusSignal**. Elle réunit la recherche documentaire et le partage d’informations sur les écoles et les campus. Une réponse affiche ses sources pour permettre à l’utilisateur de remonter au document de référence.

## Parcours utilisateur

1. Sélectionner une école et poser une question dans l’assistant.
2. Lire les extraits pertinents et ouvrir les pages citées.
3. Proposer une information en renseignant sa source, sa date de vérification et sa durée de validité.
4. Consulter les propositions de la communauté et examiner leurs sources avant de voter.
5. Retrouver les informations validées dans les résultats de recherche et les documents du campus.

Une proposition rejoint la recherche après validation communautaire. Si sa durée de validité expire ou si son statut change, la plateforme l’écarte des documents actifs. Lorsque les sources disponibles ne suffisent pas, l’assistant l’indique.

## Architecture

| Composant | Rôle |
| --- | --- |
| **React, TypeScript et Vite** | Interface de recherche, tableau de bord, collecte guidée et consultation des contributions. |
| **FastAPI et Python** | Comptes, sessions, règles de validation et API de recherche. |
| **SQLite** | Stockage des contributions, des votes et de l’historique des décisions. |
| **Recherche documentaire locale** | Indexation lexicale des documents et restitution d’extraits avec citations. Le mode par défaut fonctionne sans clé API. |

## Exemple

Pour une question comme « Où consulter les horaires de la bibliothèque ? », l’assistant cherche dans les documents de l’école sélectionnée. Une information proposée par un membre entre dans le corpus lorsqu’elle satisfait les règles de validation. La citation donne au lecteur un point de départ pour vérifier la réponse.

## Contenu de ce dépôt

Cette page présente le projet et son architecture. Le code de l’application et le corpus documentaire sont conservés dans le dépôt de travail privé.
