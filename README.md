# Le chat IA de WAVE AGENT

Cette page explique comment fonctionne le chat de WAVE : ce qui se passe entre la question et la réponse. Le code du
chat est dans le dossier [`client/`](https://github.com/AteaMR987/wave-agent-ia/tree/main/client) du dépôt wave-agent-ia, à côté de l'agent dont il partage les types, la compilation
et les tests. Chaque lien ci-dessous ouvre le fichier concerné.

Le chat est une page web (React) servie par WAVE web. L'application WAVE pour Windows l'affiche dans son onglet
« Chat » (`http://127.0.0.1:3001/chat`).

## Sommaire

- [Les quatre façons de répondre](#les-quatre-façons-de-répondre)
- [Les étapes d'une réponse](#les-étapes-dune-réponse)
- [Ce qui protège la réponse](#ce-qui-protège-la-réponse)
- [Ce que le chat sait afficher](#ce-que-le-chat-sait-afficher)
- [Conversations et réponses longues](#conversations-et-réponses-longues)
- [Le chat dans l'application](#le-chat-dans-lapplication)
- [Les parties de WAVE AGENT](#les-parties-de-wave-agent)

## Les quatre façons de répondre

La barre sous le champ de saisie ([`wave-mode-bar.tsx`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/components/wave-mode-bar.tsx))
propose quatre modes :

| Mode | Ce qu'il fait |
| --- | --- |
| **Rapide** | Une réponse courte, en quelques secondes : 3 à 8 lignes, sans titres ni tableaux sauf demande |
| **Normal** | Une réponse détaillée et pédagogique : termes définis, étapes expliquées, au moins un exemple, un visuel quand il aide |
| **Ultra** | Aucune limite de longueur ni de visuels ; pour un projet ou un devoir, tous les fichiers, complets, à télécharger en .zip |
| **Agent WAVE** | L'agent agit sur les fichiers et les outils, toujours avec l'accord de l'utilisateur ([`routes/agent.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/server/src/routes/agent.ts), [`services/agent/loop.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/server/src/services/agent/loop.ts)) |

Les consignes de Rapide, Normal et Ultra sont dans [`answer-modes.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/answer-modes.ts).
Elles s'ajoutent à la fin de la consigne générale de WAVE ([`memory.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/memory.ts)),
pour avoir le dernier mot sur la longueur.

## Les étapes d'une réponse

Avant d'écrire, WAVE prépare la réponse en plusieurs étapes, lancées en parallèle quand c'est possible et chacune
chronométrée ([`phases.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/phases.ts)). Une étape
trop longue ou en échec est ignorée sans bloquer la réponse, et une étape réussie peut être reprise telle quelle pendant
15 minutes. Le panneau « Comment WAVE a trouvé » ([`answer-trace.tsx`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/components/answer-trace.tsx))
montre chaque étape, sa durée et son résultat. Dans l'ordre :

| Étape (nom affiché) | Ce qu'elle apporte | Code |
| --- | --- | --- |
| Fichiers du projet | Les passages utiles des fichiers du projet ouvert | [`project-files.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/project-files.ts) |
| Méthodes d'expert choisies | Les méthodes de travail adaptées à la demande (code, rédaction, recherche…) | [`services/wave-skills.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/server/src/services/wave-skills.ts) |
| Tes cours et tes souvenirs | Les souvenirs et les documents appris, cherchés par les mots et par le sens | [`memory.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/memory.ts) |
| Sources scientifiques et web | Recherche web et articles scientifiques (OpenAlex, Semantic Scholar, Crossref, Europe PMC, HAL) | [`web-sources.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/web-sources.ts), [`services/research.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/server/src/services/research.ts) |
| Données en direct (API publiques) | Une donnée réelle et à jour (météo, taux, pays…) tirée d'une API publique gratuite | [`public-data.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/public-data.ts) |
| Documentation officielle | Les pages de documentation de la bibliothèque de WAVE | [`library.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/library.ts) |
| Solveur exact (GeoGebra) | Un calcul exact au lieu d'un calcul du modèle | [`solver.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/solver.ts) |
| Vérification Wolfram\|Alpha | Le résultat vérifié par Wolfram\|Alpha | [`math-check.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/math-check.ts) |
| Calculs électroniques exacts | Les calculs d'électronique faits par le serveur, pas par le modèle | [`electronics.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/electronics.ts) |
| Schéma dessiné et vérifié | Un schéma de circuit dessiné et contrôlé par des règles de branchement | [`electronics.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/electronics.ts) |
| Calculs exacts de développeur | Empreintes (hash), base64, encodage d'URL, UUID, JWT, bases numériques, dates… calculés par le serveur | [`dev-tools.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/dev-tools.ts) |
| Rédaction de la réponse | Le modèle écrit, avec tout ce qui précède | [`PlaygroundPage.tsx`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/pages/PlaygroundPage.tsx) |
| Code vérifié par de vrais outils | Le code de la réponse passé à de vrais vérificateurs | [`code-check.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/code-check.ts) |
| Contrôle indépendant | Un second modèle vérifie la réponse affirmation par affirmation | [`fact-check.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/fact-check.ts) |

Le choix du modèle pour chaque étape (local ou en ligne, selon le mode) est dans
[`online-routing.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/online-routing.ts).

## Ce qui protège la réponse

| Protection | Ce qu'elle fait | Code |
| --- | --- | --- |
| Anonymisation | Avant tout envoi à un modèle en ligne, masque les e-mails, IBAN, numéros de sécurité sociale, cartes, téléphones et secrets, puis les rétablit à l'affichage | [`anonymize.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/anonymize.ts) |
| Sources auditées | Chaque citation de la réponse doit renvoyer à une source réellement trouvée | [`web-sources.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/web-sources.ts), [`sources-list.tsx`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/components/sources-list.tsx) |
| Contrôle indépendant | Les passages contredits sont marqués, et un bouton réécrit la réponse avec les corrections | [`fact-check.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/fact-check.ts), [`fact-check-panel.tsx`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/components/fact-check-panel.tsx) |
| Historique ajusté | Les conversations longues sont réduites (images anciennes retirées) pour tenir dans le contexte du modèle, qui en est prévenu | [`history.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/history.ts) |
| Erreurs utiles | Une erreur dit quoi faire, pas seulement ce qui a échoué | [`error-help.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/error-help.ts) |

## Ce que le chat sait afficher

Les réponses sont en Markdown ([`markdown.tsx`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/components/markdown.tsx)),
avec en plus :

| Bloc | Rendu | Code |
| --- | --- | --- |
| Formules | Mathématiques mises en forme (KaTeX) | [`markdown.tsx`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/components/markdown.tsx) |
| ` ```chart ` | Graphes de fonctions et de données, avec des curseurs | [`chart-block.tsx`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/components/chart-block.tsx) |
| ` ```geogebra ` | Une figure GeoGebra interactive, téléchargeable en .ggb | [`geogebra-block.tsx`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/components/geogebra-block.tsx) |
| ` ```mermaid ` | Diagrammes de processus | [`mermaid-block.tsx`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/components/mermaid-block.tsx) |
| ` ```circuit ` | Schémas électriques aux symboles normalisés, avec une simulation « Et si ? » | [`circuit-block.tsx`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/components/circuit-block.tsx), [`circuit-simulation.tsx`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/components/circuit-simulation.tsx) |

Le choix du visuel le plus utile pour une question est dans [`visuals.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/visuals.ts).
Après la réponse, WAVE propose des questions pour aller plus loin ([`follow-ups.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/follow-ups.ts)).

## Conversations et réponses longues

- Les conversations sont gardées par WAVE web dans sa base locale ([`routes/conversations.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/server/src/routes/conversations.ts),
  côté chat : [`playground-conversations.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/playground-conversations.ts)).
- Une réponse en cours continue même si on quitte la page, et on la retrouve en revenant
  ([`live-answer.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/live-answer.ts)).
- Tout part de la page du chat, [`PlaygroundPage.tsx`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/pages/PlaygroundPage.tsx),
  et de son champ de saisie, [`wave-composer.tsx`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/components/wave-composer.tsx).

## Le chat dans l'application

Quand l'application WAVE affiche le chat, elle le signale à la page (`window.__WAVE_APP__`). Le chat passe alors en
« mode application » : couleurs et polices de WAVE, une seule barre latérale simplifiée, thème clair
([`wave-app.ts`](https://github.com/AteaMR987/wave-agent-ia/blob/main/client/src/lib/wave-app.ts)). Le côté application
est décrit dans le [README de l'application](https://github.com/AteaMR987/wave-application), partie « WAVE web et l'onglet Chat ».

## Les parties de WAVE AGENT

Tout est rassemblé dans le dépôt central [wave-agent](https://github.com/AteaMR987/wave-agent) : un dossier par dépôt, cliquable.

| Pour modifier… | Dépôt |
| --- | --- |
| l'application Windows (fenêtre, voix, veilleur « Salut WAVE », Google Agenda, Teams) | [wave-application](https://github.com/AteaMR987/wave-application) |
| l'agent IA (modèles, outils, mémoire) et le code du chat | [wave-agent-ia](https://github.com/AteaMR987/wave-agent-ia) |
| l'explication du chat IA | [wave-chat-ia](https://github.com/AteaMR987/wave-chat-ia) |
| le relais vers Hermes Agent | [wave-openclaw](https://github.com/AteaMR987/wave-openclaw) |
| le guide et les réglages de l'IA locale | [ia-locale](https://github.com/AteaMR987/ia-locale) |
| la présentation de WAVE | [wave-presentation](https://github.com/AteaMR987/wave-presentation) |
| les pages publiques (accueil, confidentialité) | [wave](https://github.com/AteaMR987/wave) |
