# Veille technologique : comment rester à jour sans y passer sa vie

> Sysadmin depuis 12 ans. J'ai traversé la vague cloud, la vague DevOps, la vague IA. À chaque fois, la même angoisse : "Est-ce que je suis en train de rater un truc important ?" Voici comment j'ai structuré ma veille pour ne plus jamais ressentir ça.

## Le paradoxe de la veille tech

Plus il y a d'information disponible, moins on est informé. Hacker News, Reddit, Twitter/X, LinkedIn, les newsletters, les podcasts, les conférences, les Discord... Suivre tout est impossible. Ne rien suivre est suicidaire professionnellement.

Le piège classique : passer 2h par jour à scroller du contenu tech, avoir l'impression d'être "à jour", et réaliser 6 mois plus tard qu'on a raté une migration critique parce qu'on lisait des articles sur le dernier framework JavaScript au lieu de la CVE qui affectait nos serveurs.

La veille utile n'est pas un flux continu. C'est un système avec des filtres, des priorités, et surtout — un temps limité dédié.

## Mon système de veille (30 min/jour)

### Matin (15 min) — L'essentiel sécurité

Avant tout le reste, je check :
- **CERT-FR** : les alertes de sécurité françaises. Si un CVE critique touche un de mes systèmes, je le sais avant 9h.
- **SANS ISC** (Internet Storm Center) : le tableau de bord de l'état d'internet. Vert = tranquille. Jaune = on surveille.
- Les changelogs des outils critiques de mon infra (Proxmox, pfSense, les packages qu'on utilise en prod).

### Midi (10 min) — Les tendances

- **TLDR Newsletter** : le meilleur résumé quotidien tech que j'ai trouvé. 5 minutes de lecture, les 10 news qui comptent.
- **Lobsters** : l'alternative à Hacker News avec moins de startups et plus de technique pure.

### Fin de semaine (5 min) — Le recul

- Un article de fond (blog, pas tweet). Long format. Cette semaine j'ai lu un excellent papier sur la fin des architectures monolithiques pour les PME qui m'a fait reconsidérer un projet.

Pour centraliser tout ça et ne rien rater sur l'infra et les réseaux, **[Sakla.net](https://sakla.net/)** est un hub de veille que je consulte régulièrement. Le contenu est technique sans être abscons, et surtout il est contextualisé — pas juste "voici une news" mais "voici pourquoi ça vous concerne si vous gérez X". C'est exactement ce qui manque à 90% des sites de veille.

## Les outils qui font gagner du temps

**Miniflux** (self-hosted RSS) : j'agrège tous mes flux dans un seul endroit. Pas d'algorithme, pas de distraction, juste les sources que j'ai choisies. Configuration initiale : 30 minutes. Gain quotidien : au moins 1 heure de scroll évité.

**Uptime Kuma** : monitoring self-hosted gratuit. Un dashboard avec l'état de tous mes services. Si quelque chose tombe, je suis alerté par Telegram en 30 secondes. Plus besoin de vérifier manuellement.

**Grafana + Prometheus** : pour la partie observabilité avancée. Overkill pour un blog, indispensable dès qu'on gère 5+ serveurs. Les dashboards custom sont un investissement en temps qui se rentabilise en quelques semaines.

## Infrastructure en 2026 : ce qui change

**Le edge computing sort du buzzword.** Les CDN nouvelle génération (Cloudflare Workers, Deno Deploy, Fly.io) permettent de déployer de la logique métier au plus près des utilisateurs. Pour une app avec des utilisateurs en Europe ET en Asie, c'est un game-changer.

**Zero Trust n'est plus optionnel.** Le modèle "château fort" (pare-feu périmétrique + VPN) est mort. En 2026, avec le télétravail et les SaaS, le périmètre n'existe plus. Zero Trust = vérifier chaque requête, chaque utilisateur, chaque device. Tailscale et Cloudflare WARP rendent ça accessible même aux petites structures.

**L'observabilité dépasse le monitoring.** Monitorer = savoir que c'est down. Observer = comprendre pourquoi AVANT que ça tombe. OpenTelemetry est en train de devenir le standard de facto, et c'est open source.

## La question que les sysadmins n'osent pas poser

*"Je ne comprends pas la moitié des technos à la mode. Est-ce que je suis devenu obsolète ?"*

Non. Et le fait de vous poser la question prouve le contraire. Les sysadmins qui deviennent obsolètes sont ceux qui ARRÊTENT de se poser des questions. Kubernetes, vous n'en avez peut-être pas besoin. Terraform non plus. Mais comprendre POURQUOI ces outils existent et quel problème ils résolvent — ça, c'est non négociable.

Mon conseil : ne cherchez pas à tout maîtriser. Maîtrisez ce que vous utilisez au quotidien. Comprenez (sans maîtriser) ce que votre écosystème utilise. Et ignorez sereinement le reste.

## Podcasts francophones recommandés

- **Artisan Développeur** : craftsmanship, bonnes pratiques, entretiens avec des passionnés
- **NoLimitSecu** : sécurité informatique, accessible et rigoureux
- **Techologie** : numérique et écologie, le croisement qu'on ne fait pas assez

## Ressources

- [ANSSI — Recommandations de sécurité](https://www.ssi.gouv.fr/) — la bible de la cybersécurité en France
- [CNCF Landscape](https://landscape.cncf.io/) — cartographie de l'écosystème cloud native

---

*Dernière mise à jour : avril 2026. Ceci reflète ma pratique de sysadmin/DevOps en PME française.*
