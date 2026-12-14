# Make.com avis : combien coûte vraiment un scénario en crédits, quel plan choisir et quels pièges éviter avant de vous abonner ?

Make (l'ancien Integromat) reste l'outil d'automatisation le plus puissant de sa catégorie pour les workflows à plusieurs étapes, et pour la plupart des freelances, agences et PME, le plan **Core en facturation annuelle suffit**. Mais deux détails changent la facture finale : le prix affiché dépend de votre région (de 9 à 12 $ par mois pour Core, pour 10 000 crédits), et chaque vérification de déclencheur consomme un crédit, même quand il ne trouve aucune donnée. Cet avis sur Make détaille les cinq plans, le coût réel des crédits, les limites côté données et ce que les utilisateurs en disent vraiment.

> **En bref :** si vous enchaînez plusieurs applications dans un même scénario (formulaire → scoring → email → Slack), Core à 10 000 crédits couvre la majorité des usages. Commencez par le plan Free, sans limite de durée, pour mesurer votre consommation avant de payer. 👉 [Comparer les plans et voir le tarif affiché pour votre région](https://www.make.com/en/pricing?pc=mation)

## Les cinq plans de Make en un coup d'œil

| Plan | Annuel (par mois) | Mensuel* | Crédits | Ce qui change en plus | Lien |
| --- | --- | --- | --- | --- | --- |
| Free | 0 $ | 0 $ | 1 000/mois | 2 scénarios actifs, exécutions espacées de 15 min, fichiers de 5 Mo | [ Essayer gratuitement](https://www.make.com/en/register?pc=mation) |
| Core | 9 $ | 16 $ | 10 000 | Scénarios illimités, exécutions chaque minute, API Make, fichiers de 100 Mo | [ Voir le plan Core](https://www.make.com/en/pricing?pc=mation) |
| Pro | 16 $ | 28 $ | 10 000 | Exécution prioritaire, variables personnalisées, recherche dans les journaux, fichiers de 250 Mo | [ Voir le plan Pro](https://www.make.com/en/pricing?pc=mation) |
| Teams | 29 $ | 51 $ | 10 000 | Équipes et rôles, modèles de scénarios partagés, fichiers de 500 Mo | [ Voir le plan Teams](https://www.make.com/en/pricing?pc=mation) |
| Enterprise | Sur devis | Sur devis | Sur devis | SSO, protection de dépassement, applications d'entreprise, support 24 h/24 | [ Voir les options Enterprise](https://www.make.com/en/pricing?pc=mation) |

*Tarifs annuels du palier le plus bas, relevés fin novembre 2026. Le prix dépend de votre position : Core s'affiche à 11 $ en Europe de l'Ouest et au Canada (Pro 20 $, Teams 36 $) et à 12 $ aux États-Unis (Pro 21 $, Teams 38 $). Les tarifs mensuels cités correspondent aux États-Unis ; dans les pays au tarif le plus bas, le prix mensuel est plus proche du tarif annuel, mais vérifiez toujours le montant affiché sur la page officielle avant de valider.

Deux règles à connaître avant de cliquer : l'abonnement se résilie à tout moment avec effet en fin de période payée, mais **il n'est pas remboursable** et se renouvelle pour la même durée si vous ne le résiliez pas. Et les prix sont affichés en dollars, hors taxes.

## Ce que Make fait mieux que ses concurrents

La différence tient en un mot : le canevas visuel. Là où Zapier affiche une liste linéaire d'étapes, Make dessine chaque scénario en modules reliés par des lignes. Vous voyez les routes parallèles, les boucles, les filtres et les conditions d'un coup d'œil, et après chaque exécution, chaque module expose les données reçues et renvoyées. Pour déboguer, c'est un confort que les listes linéaires n'offrent pas.

La logique avancée est incluse dès le plan gratuit : routeurs avec filtre sur chaque branche, itérateurs et agrégateurs pour traiter des listes, data stores (une petite base interne pour faire circuler une donnée entre deux scénarios), et gestion d'erreurs avec retry et alertes. Les routeurs et les modules de gestion d'erreurs ne consomment aucun crédit. Le module HTTP permet d'appeler n'importe quelle API en JSON, et les webhooks couvrent les applications sans connecteur natif, ce qui rend la limite du catalogue moins bloquante.

L'IA est poussée sur tous les plans, Free compris : modules natifs pour OpenAI (GPT-4o), Claude et Gemini, assistant Maia dans l'éditeur, Make AI Agents en beta, et un serveur MCP pour laisser Claude ou ChatGPT déclencher vos scénarios. Attention, les étapes IA sont facturées en plus, au token.

Un bémol honnête : la courbe d'apprentissage est réelle. Un auteur français qui l'utilise depuis deux ans estime qu'il faut 1 à 2 semaines pour être autonome sur des scénarios simples, et 1 à 2 mois pour maîtriser itérateurs et gestion d'erreurs. C'est plus difficile que Zapier, plus accessible que le code. Ses propres chiffres donnent une idée du retour sur investissement : un pipeline de leads (Tally → Notion → Claude → Slack → calendrier) monté en 2h30 lui fait gagner 45 minutes par semaine ; une synchro de stock e-commerce montée en 4 heures, environ 3 heures par jour.

## Le vrai coût : les crédits se consument même quand il ne se passe rien

C'est la partie que la plupart des tests survolent, et c'est celle qui décide de votre facture.

**Chaque vérification de déclencheur coûte 1 crédit, même sans donnée nouvelle.** Le guide officiel de consommation le dit explicitement. Concrètement, un scénario qui interroge sa source toutes les 15 minutes brûle environ **2 880 crédits par mois** en simples vérifications, avant d'avoir traité quoi que ce soit. Un polling chaque minute monte à environ 43 200 crédits par mois. La parade est simple : dès que l'application source le permet, remplacez le polling par un webhook, qui ne consomme qu'à la réception réelle de données. À défaut, allongez l'intervalle et filtrez avant les étapes coûteuses.

**Les crédits du plan Core expirent à la fin du mois, même en paiement annuel.** Seuls les plans Pro et Teams en annuel conservent les crédits 12 mois, ce qui absorbe les mois chargés. Le plan Enterprise seul protège contre le dépassement. Si vous saturez votre quota, les scénarios s'arrêtent : les webhooks entrants font la queue, les scénarios programmés reprennent au dernier succès quand les crédits reviennent. Vous pouvez acheter des crédits supplémentaires par lots de 1 000 (au prix au crédit de votre plan, majoré de 25 %, soit environ 1,50 $ les 1 000 sur Core annuel aux États-Unis), mais gare à l'achat automatique : il ajoute 10 000 crédits d'un coup, alors que passer au palier de 20 000 ne coûte parfois que 9 $ de plus.

Pour estimer votre besoin : un scénario de 5 modules exécuté 100 fois par jour consomme environ 15 000 crédits par mois. Un usage freelance classique avec 3 à 5 scénarios à volume modéré tient en général dans les 10 000 de Core. Un scénario Free qui vérifie une source chaque heure consomme 720 crédits de vérification par mois, donc il tient dans le quota ; le même scénario en polling 15 minutes ne tient pas.

Autre limite à garder en tête : l'historique d'exécution est plafonné à 30 jours sur Free et Core, ce qui complique l'enquête sur un incident ancien. Pro ajoute la recherche dans les journaux.

Si tout cela vous parle mais que vous hésitez encore sur les volumes, le plus simple reste de mesurer avant d'acheter. 👉 [Créer un compte gratuit et suivre votre consommation réelle pendant quelques semaines](https://www.make.com/en/register?pc=mation)

## Vos données et la langue : deux limites à connaître avant de créer le compte

À l'inscription, vous choisissez la zone de données (EU1, EU2, US1 ou US2, hébergées chez AWS), et ce choix ne se modifie plus ensuite. Pour un lecteur attentif au RGPD, un point mérite d'être pesé : l'assistant Maia traite les requêtes aux États-Unis, même quand le compte est en zone européenne. Il n'existe pas d'auto-hébergement (l'agent on-premise est réservé à l'Enterprise), donc vos données transitent par les serveurs de Make quoi qu'il arrive.

L'interface, l'aide, la Make Academy et le forum communautaire sont en anglais. Rien de rédhibitoire pour qui lit l'anglais technique, mais c'est un critère réel pour une équipe francophone non technique.

Si ces deux points sont bloquants pour vous, regardez du côté de n8n : auto-hébergeable gratuitement, environ 400 intégrations extensible, code personnalisé complet. C'est plus exigeant à installer et à maintenir, mais vos données restent chez vous.

## Make.com avis clients : 4,8 sur Capterra, 2,7 sur Trustpilot

Les notes opposent deux réalités, et il faut les lire ensemble. Sur Capterra, les professionnels lui attribuent **4,8/5**. Sur Trustpilot, la note moyenne tombe à environ **2,7/5** (166 avis relevés mi-2026), avec des extrêmes des deux côtés.

Les critiques récurrentes des mécontents : la complexité pour les profils non techniques (un utilisateur raconte qu'une publication sur son blog Shopify lui a pris une journée entière sur Make, là où ChatGPT a produit une alternative en 5 minutes), un support jugé peu efficace, une interface lente sur les gros scénarios, et des reproches plus spécifiques : un affilié signalait fin 2026 une commission de 232,84 $ approuvée en août mais toujours non versée plus de trois mois après, et d'autres utilisateurs dénonçaient des emails marketing sans lien de désinscription.

Les avis positifs tiennent surtout à deux choses : le plan gratuit fait des choses que Zapier ne permet pas (un utilisateur cite la republication automatique de ses avis 5 étoiles sur Facebook, offerte par Make alors que Zapier ne le gérait pas et qu'Integrately la verrouillait derrière un paywall), et le rapport puissance/prix. Face aux critiques, l'équipe Make répond en orientant vers Make Academy et Maia, ce qui confirme que l'outil suppose un investissement d'apprentissage.

À qui faire confiance ? Les deux plateformes sont fiables pour les notes elles-mêmes ; la lecture la plus juste est que Make est excellent entre les mains de quelqu'un qui prend le temps de l'apprendre, et frustrant pour qui veut un résultat en un après-midi sans y toucher ensuite.

## Make face à Zapier et n8n

| Critère | Make | Zapier | n8n |
| --- | --- | --- | --- |
| Unité facturée | Chaque action de module, plus chaque vérification de déclencheur | Chaque tâche (les déclencheurs ne comptent pas) | L'exécution complète, quel que soit le nombre d'étapes |
| Premier plan payant | Core, 9 à 12 $/mois en annuel, 10 000 crédits | Professional, 19,99 $/mois en annuel, 750 tâches | Starter, 20 €/mois en annuel, 2 500 exécutions |
| Intégrations natives | 3 500+ annoncées (la FAQ du site mentionne encore 1 000+) | 6 000 à 8 000 selon les sources | 400+, extensible |
| Logique avancée | Routeurs, itérateurs, agrégateurs, gestion d'erreurs | Paths basiques | Très complète, code inclus |
| Auto-hébergement | Non | Non | Oui, gratuit |

Pour un workflow multi-étapes, Make revient nettement moins cher : à 750 tâches mensuelles, Zapier Professional coûte déjà plus du double de Core, et les tâches se facturent à chaque étape. Sur une automatisation à une seule étape avec un déclencheur rare, les deux coûtent à peu près pareil, puisque Zapier ne facture pas les déclencheurs. Pour un débutant qui veut un résultat immédiat, Zapier reste plus facile. Pour un profil technique ou une organisation qui doit garder ses données en interne, n8n gagne. Make occupe la place du milieu : presque toute la puissance, sans gérer d'infrastructure.

## Questions fréquentes

**Make.com vaut-il vraiment le coup ?** Oui si vous répétez chaque semaine les mêmes tâches multi-applications (routage de leads, publication, reporting). Non si vos outils s'intègrent déjà nativement entre eux, ou si personne ne peut consacrer quelques semaines à construire et maintenir les scénarios.

**Est-ce difficile à apprendre ?** Plus que Zapier, moins que le code. Comptez 1 à 2 semaines pour être à l'aise, 1 à 2 mois pour les fonctionnalités avancées. Les cours gratuits de la Make Academy accélèrent nettement.

**Make est-il moins cher que Zapier ?** Sur les workflows multi-étapes, presque toujours. Core démarre entre 9 et 12 $ par mois en annuel contre 19,99 $ pour Professional chez Zapier, avec dix fois plus d'opérations incluses. Comparez le même workflow des deux côtés avant de trancher.

**Les fonctionnalités IA coûtent-elles plus cher ?** Les modules IA sont disponibles sur tous les plans, mais chaque étape IA est facturée au token en plus du crédit de l'opération. Pour un usage IA intensif, prévoyez ce surcoût.

**Est-ce fiable pour du travail client ?** Oui, à condition de concevoir pour l'échec : gestionnaires d'erreurs sur les modules externes, notification dès qu'un scénario tombe, et vérification régulière de l'historique. Les pannes classiques viennent d'une connexion d'application à revalider ou d'une colonne renommée dans une source.

## Le choix en une ligne

Polling à 15 minutes ou plus, plusieurs étapes par scénario, besoin de routeurs et de filtres ? Core en annuel suffit, et inutile de payer Pro pour les variables tant que vous n'en avez pas besoin partagées par une équipe. Volume qui varie d'un mois à l'autre ou besoin de recherche dans les journaux ? Passez à Pro, dont les crédits annuels se conservent 12 mois. Plusieurs personnes doivent construire ensemble ? Teams.

Avant de valider, trois vérifications : regardez le prix affiché pour votre région (il varie du simple au tiers), choisissez consciemment votre zone de données à l'inscription car elle est définitive, et configurez vos déclencheurs en webhook plutôt qu'en polling. 👉 [Ouvrir votre compte Make et choisir votre zone dès l'inscription](https://www.make.com/en/register?pc=mation)
