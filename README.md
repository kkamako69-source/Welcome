# Morning Starr — Project Atlas

Ce dépôt est le **point d'entrée de l'écosystème numérique Morning Starr**. Il aide à retrouver les projets officiels, comprendre le rôle de chaque dépôt et éviter les modifications en double.

> Les statuts ci-dessous distinguent les sites publiés, les applications en préparation et les archives. Un dépôt GitHub ou un contrôle CI vert ne signifie pas, à lui seul, qu'un produit est prêt pour le public.

## Projets principaux

| Projet | Rôle | Source officielle |
|---|---|---|
| **Morning Starr Morgan** | Site artistique, identité, réseaux, culture et projets | [Site officiel](https://kkamako69-source.github.io/Morning_Starr-pro/) · [Dépôt](https://github.com/kkamako69-source/Morning_Starr-pro) |
| **Punchi Battle** | Arène communautaire de punchlines : comptes, thèmes, soumissions modérées et votes | [Application](https://kkamako69-source.github.io/punchi-battle/) · [Dépôt](https://github.com/kkamako69-source/punchi-battle) |
| **Austine** | Automatisation éditoriale, recherche, assemblage vidéo FFmpeg et contrôle des publications | [Revue de sécurisation des services](https://github.com/kkamako69-source/Morning_Starr-pro/pull/25) |

## Dépôts de référence et archives

| Dépôt | Statut | Règle de maintenance |
|---|---|---|
| [bigkama](https://github.com/kkamako69-source/bigkama) | Ancienne maquette de Punchi Battle | Archive historique ; ne pas y réactiver l'authentification ni les votes. |
| [Welcom](https://github.com/kkamako69-source/Welcom) | Variante de la page Morning Starr | Copie alternative ; les nouvelles fonctionnalités vont dans Morning_Starr-pro. |
| **Welcome** | Index de l'écosystème | Maintenir les liens, les rôles et les statuts de projets. |

## Règles de qualité communes

1. **Une source de vérité par produit.** Les archives et les variantes ne doivent pas devenir des copies concurrentes.
2. **Une fonction annoncée doit fonctionner.** Les données fictives sont identifiées comme démonstration et ne sont jamais mélangées aux données réelles.
3. **Sécurité avant ouverture.** Authentification, contrôle d'accès, validation des entrées, gestion des secrets, sauvegardes et modération doivent être testés.
4. **Mobile et faible débit.** Interface responsive, images différées, dépendances limitées et interactions utilisables au clavier.
5. **Pas de faux succès.** Une tâche planifiée, une PR ouverte ou un statut « en attente » n'est pas une preuve de publication ou de déploiement.
6. **Déploiement maîtrisé.** Modifications proposées sur une branche, contrôles automatiques vérifiés, puis publication contrôlée.

## Vérifications

Chaque projet conserve ses tests adaptés. Consulte ses workflows dans le dossier .github/workflows/ et sa documentation avant toute opération de déploiement.

- [Punchi Battle — sécurité et configuration](https://github.com/kkamako69-source/punchi-battle/tree/main/supabase)
- [Morning Starr — site et documentation](https://github.com/kkamako69-source/Morning_Starr-pro)
- [Austine — revue des protections et conditions de remise en ligne](https://github.com/kkamako69-source/Morning_Starr-pro/pull/25)
- [Site alternatif Welcom](https://github.com/kkamako69-source/Welcom)

---

**Principe directeur :** l'écosystème doit être lisible, cohérent, maintenable et honnête sur ce qui fonctionne réellement.
