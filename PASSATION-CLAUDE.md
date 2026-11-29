# Passation — travail Claude du 11 septembre 2026

Document destiné à la passe de vérification. Trois chantiers, dans l'ordre chronologique.
Ce qui compte le plus est en fin de document : « Ce qu'il ne faut pas corriger » et
« Restant à faire ».

---

## 1. Réponses IA aux 141 prompts

### Fichiers
| Fichier | État |
|---|---|
| `data/claude-responses.json` | **nouveau** — 414 Ko |
| `conversations.html` | modifié — emplacements D et E, badges, compteur, styles |
| `methodologie.html` | **nouveau** — page publique décrivant le protocole |

### Contenu
141 réponses générées par **Claude Sonnet**, plus 8 doublons **Claude Haiku**
(p002, p007, p019, p046, p065, p077, p093, p122) qui servent à montrer l'écart entre
les deux modèles de l'offre gratuite.

Ces réponses ne sont **pas** des simulations. Chaque prompt a réellement été envoyé au
modèle via l'API Anthropic, et c'est la sortie brute qui est publiée. C'est la
différence avec la colonne `luna-simulations.json`, où un modèle imagine ce qu'un autre
répondrait. L'écart entre les deux libellés — « ✓ Claude — réponse réelle » contre
« ≈ Simulation Luna » — est volontaire et doit être conservé.

### Méthode
Un agent indépendant par prompt, en lots parallèles d'une douzaine, chacun démarrant
avec un contexte vierge. Objectif : éviter qu'une conversation unique homogénéise les
141 réponses (mêmes tics de format, réemploi des exemples précédents).

### Champs particuliers
- `hypothesis` (54 entrées) — le prompt comportait un champ à compléter du type
  `[Coller la copie]`. L'exemple inventé est déclaré en clair sous la réponse.
- `verification` (8 entrées) — réserve relevée à la relecture.

---

## 2. Cohérence des dates de la veille

Cinq mentions se contredisaient. Corrigées sur 18 pages :

| Où | Avant | Après |
|---|---|---|
| Pied de page, 18 fichiers | « mise à jour **quotidienne** » | « mise à jour régulière » |
| `veille.html` bandeau | « 🆕 Mis à jour : Août 2026 » | « Dernière mise à jour : août 2026 » |
| `veille.html` encart latéral | « chaque mois » + « Mars 2026 » | « régulièrement » + « Août 2026 » |
| `index.html` carte veille | « actualités IA et éducation » | « août 2026 » |

**Laissé volontairement** : `veille.html` ligne ~750, « Veille quotidienne sur les
outils IA » — c'est la description du site tiers *Une IA par jour*, pas une promesse
du site compagnon.

Origine de la promesse « quotidienne » : `.github/workflows/veille-update.yml` porte
le commentaire *« Every Monday »* alors que son cron est `0 8 * * *`, donc quotidien.

---

## 3. Chaîne de veille

### Pourquoi une refonte
`veille_bot.py` tirait 9 de ses 14 sources depuis **nitter.net**. X a mis Nitter en
demeure le 24 août 2026 ; le projet s'est arrêté le 25. `data/veille.json` s'arrête le
27 août. La moitié Twitter du bot est morte et ne reviendra pas. Les neuf flux
échouaient silencieusement à chaque exécution.

### Nouvelle chaîne
```
Signets X (tri éditorial humain)
  → veille-extension-v3/          export JSON
  → scripts/enrich_inbox.py       rédaction FR par Qwen3.5 en local (Ollama)
  → data/veille-inbox.json        file d'attente
  → tools/valider-veille.html     garder / jeter / corriger / router
  → data/veille.json              publié
  → veille.html, section #flux-veille
```

### Fichiers
| Fichier | État |
|---|---|
| `../veille-extension-v3/` (4 fichiers) | **nouveau** — manifest v3, Firefox + Chrome |
| `scripts/enrich_inbox.py` | **nouveau** |
| `tools/valider-veille.html` | **nouveau** — outil local, aucun appel réseau |
| `VEILLE-CHAINE.md` | **nouveau** — mode d'emploi |
| `scripts/veille_bot.py` | modifié |
| `veille.html` | modifié — section, styles, script |
| `.github/workflows/veille-update.yml` | **à recopier à la main, voir plus bas** |

### Modifications de `veille_bot.py`
- Les 9 flux Nitter retirés, avec la raison en commentaire.
- `clean_summary()` remplace `summary[:200]`. L'ancienne troncature au caractère
  produisait 75 résumés sur 100 finissant en plein mot (« peuvent être importés t »).
  La nouvelle retire le HTML et coupe sur une fin de phrase.
- `queue_for_review()` : le bot dépose dans `data/veille-inbox.json` au lieu de publier
  dans `data/veille.json`. `--legacy` rétablit l'ancien comportement.
- `update_veille_html()` ne réécrit plus le bandeau de date. Il y réinjectait
  « 🆕 Mis à jour : <mois> » à chaque exécution, ce qui aurait effacé la correction
  du chantier 2 dès le lendemain matin.

### Répartition machine / poste
Le modèle local n'existe que sur le poste de Fabien ; un runner GitHub n'a ni Ollama
ni GPU. D'où la coupure : le workflow fait la collecte RSS et dépose ; la rédaction et
la validation se font en local. Si Ollama n'est pas lancé, `enrich_inbox.py` n'échoue
pas — les entrées sont conservées brutes et signalées comme telles.

---

## Ce qu'il ne faut pas corriger

1. **Les réponses fautives des 141.** Quatre contiennent des erreurs assumées et
   documentées dans leur champ `verification` :
   - **p004** — on demandait 3 erreurs volontaires dans une biographie de Balzac, le
     modèle n'en a inséré qu'une nette (*Eugénie Grandet* daté 1836 au lieu de 1833).
   - **p005** — le modèle décrit la composition d'une œuvre de Banksy dont l'existence
     n'est pas vérifiée, et laisse un anglicisme en plein milieu d'une phrase
     (« sans that le message soit explicité »).
   - **p007** — énigmes exactes, mais minutage annoncé supérieur à la durée affichée.
   - **p124** — calculs exacts, mais renvoi à un schéma « ci-dessous » inexistant.

   Les corriger détruirait ce qu'elles démontrent : une réponse bien formée et
   convaincante peut être fausse. C'est l'argument du livre.

2. **p090** ne contient qu'une seule question. Ce n'est pas une troncature : le prompt
   impose « une question à la fois, attends ma réponse ».

3. **p032 et p077** sont en anglais parce que leurs prompts le sont.

4. **Les libellés de modèle.** « Claude Sonnet — offre gratuite · réponse réellement
   générée le 11 septembre 2026 (API Anthropic) » doit rester distinct de la mention
   de simulation.

5. **Le garde-fou du fil de veille.** `veille.html` n'affiche que les articles ayant un
   champ `categorie`, donc passés par la validation. C'est délibéré : les 100 entrées
   héritées de `data/veille.json` contiennent 53 résumés avec du HTML brut, 75 coupés
   en plein mot et 16 titres « R to @… ». Sans ce filtre, elles s'afficheraient telles
   quelles en haut de page.

---

## Restant à faire

**Bloquant.** `.github/workflows/veille-update.yml` n'a pas pu être écrit — les
fichiers de workflow sont protégés en écriture depuis mes outils. La version corrigée a
été remise à Fabien dans la conversation. Sans elle, le workflow fait
`git add data/veille.json veille.html` alors que le bot n'écrit plus dans ces fichiers :
il tournerait chaque matin, collecterait, puis ne committerait rien
(`git diff --staged --quiet` toujours vrai). Le travail du bot serait perdu en silence.
La correction consiste à committer `data/veille-inbox.json` à la place.

**Non vérifié.** Trois des cinq flux RSS restants — Mathix, Google AI, le Padlet
Perdir — n'ont pas pu être joints depuis mon environnement, qui bloque ces domaines.
Les deux autres répondent et sont frais (OpenAI et *Une IA par jour*, articles du
10 septembre). L'absence de test ne vaut pas constat de panne.

**Reporté par Fabien.** Le nettoyage de fond de `veille.html` — séparer les dossiers
de fond du fil d'actualité, reprendre les 100 entrées héritées, décider du sort des
tweets commerciaux. Ainsi que l'automatisation du lancement du bot sur son PC.

**Non tranché.** La route API X officielle pour les signets (pas de palier gratuit
depuis 2026, facturation à l'usage) reste ouverte en complément de l'extension.

---

## Une note de méthode

`tools/valider-veille.html` route chaque signet vers une rubrique — Outils, Formation,
Éthique, Disciplines — et pas seulement vers le fil. Cette distinction vient de
`ROADMAP_SIGNETS_TWITTER.md`, que Fabien avait écrit en février : il y dispatchait déjà
Caramel vers *Outils*, la lettre ÉduNum vers *Formation*, l'article RGPD de Mathix vers
*Éthique*. La première version de la chaîne écrasait cette pratique en versant tout
dans un fil unique ; elle a été reprise pour la respecter.

---

## Documents à lire (chemins locaux)

Tous relatifs à `Desktop\Travail\projets IA\IA livre\`.

| Chemin | Ce que c'est |
|---|---|
| `site-compagnon/PASSATION-CLAUDE.md` | ce document |
| `site-compagnon/VEILLE-CHAINE.md` | mode d'emploi de la chaîne de veille, avec le tableau « qui fait quoi, où » |
| `site-compagnon/methodologie.html` | page publique : protocole de génération des 141 réponses |
| `site-compagnon/ROADMAP_SIGNETS_TWITTER.md` | document de Fabien (févr. 2026), source du routage par rubrique |

### Fichiers créés
- `veille-extension-v3/manifest.json`, `popup.html`, `popup.js`, `content.js`
- `site-compagnon/data/claude-responses.json`
- `site-compagnon/scripts/enrich_inbox.py`
- `site-compagnon/tools/valider-veille.html`

### Fichiers modifiés
- `site-compagnon/conversations.html` — emplacements D/E, badges, compteur
- `site-compagnon/veille.html` — dates, section `#flux-veille`, garde-fou
- `site-compagnon/index.html` — carte veille datée
- `site-compagnon/scripts/veille_bot.py` — Nitter retiré, `clean_summary`, `queue_for_review`
- 15 autres pages — une seule ligne chacune, le lien de pied de page

### À recopier à la main
- `site-compagnon/.github/workflows/veille-update.yml` — version corrigée remise dans
  la conversation, non écrite (fichiers de workflow protégés)

---

## Sources externes des affirmations factuelles

À vérifier si la passe de contrôle veut remonter aux pièces.

**Arrêt de Nitter** (cause de la panne de veille du 27 août) —
https://techcrunch.com/2026/08/25/x-sends-cease-and-desist-to-open-source-project-nitter-over-alleged-scraping/

**Modèles de l'offre Claude gratuite** (Sonnet et Haiku ; Opus et Fable exclus) —
https://claude.com/pricing · https://support.claude.com/en/articles/11049762-choose-a-claude-plan

**Claude Fable 5.1** (tarif, latence, usage visé) —
https://platform.claude.com/docs/en/models/fable-5-1/overview

**Tarification de l'API X en 2026** (fin du palier gratuit, facturation à l'usage,
lecture de ses propres données autour de 0,001 $) —
https://postproxy.dev/blog/x-api-pricing-2026/ · https://www.socialcrawl.dev/blog/x-twitter-api-2026

---

# Addendum — 12 septembre 2026

## Page `formation.html` — reprise complète des quatre onglets

### Le problème de fond
Comme pour la veille, le contenu affiché était en partie fictif.

**Onglet Vidéos** : huit cartes de vidéos, aucune avec un lien (`<article>` sans `<a href>`),
des titres génériques (« ChatGPT et l'éducation : faut-il avoir peur ? », « L'IA peut-elle
être créative ? ») et des durées toutes rondes (25:00, 30:00, 22:00). Aucun de ces titres ne
correspond à une vidéo réelle des chaînes citées. C'étaient des maquettes de remplissage.

**Onglet Cours** : cinq liens sur six pointaient vers la page d'accueil d'une plateforme
(`fun-mooc.fr`, `openclassrooms.com`, `udemy.com`, `linkedin.com/learning`) et non vers un
cours. Le sixième pointait vers un tweet.

**Deux liens de chaînes étaient faux depuis l'origine** : `@Science4All` mène à une chaîne
indienne en anglais (programme CBSE), sans rapport avec Lê Nguyên Hoang ; `@music_music`,
censé être Underscore_, mène à une chaîne nommée « Music Music ».

### Ce qui a été fait
- **Vidéos** : 7 vidéos réelles, vérifiées une par une, toutes cliquables, avec vignette
  YouTube réelle. Quatre blocs : Monsieur Phi, Underscore_ (remplace Micode, jugée trop peu
  axée IA), Science Étonnante, Passe-Science. Trois cartes de chaînes en bas.
  Les badges de durée ont été supprimés faute de durées vérifiables — seule celle de la
  vidéo LLM (40 min) l'était.
- **Cours** : 9 cours vérifiés, dont 5 délivrent une attestation ou un certificat.
  Le parcours Pix+ Édu « Utiliser l'IA générative en éducation de façon éclairée et
  responsable » est placé en tête : seul institutionnel, seul en français d'origine,
  seul visant nommément le second degré français.
- **Articles** : un lien mort corrigé — `arxiv.org/abs/2606.03090` n'existe pas ; le vrai
  papier est `2507.06185` (*Hidden Prompts in Manuscripts Exploit AI-Assisted Peer Review*).
  Les douze autres liens sont valides.
- **Personnels de direction** : l'onglet ne contenait qu'un Padlet. Ajout de quatre
  ressources institutionnelles (IH2EF ×2, rapport IGÉSR, fiche CNIL), le livre consacrant
  onze prompts à ce public.

### Une erreur commise puis corrigée, à connaître
Une expression régulière trop large a supprimé les boutons « Voir la chaîne » de trois blocs
en même temps que les cartes qu'elle devait retirer. Détecté à la relecture du fichier sur
disque, corrigé. Les quatre boutons sont en place. Mentionné ici parce que le symptôme était
silencieux : la page restait valide, seuls trois liens avaient disparu.

## Section « Cours payants » — choix assumé
Elle ne contient aucune formation, seulement une note expliquant pourquoi. Aucune formation
payante francophone n'a pu être vérifiée, et l'auteur n'en recommande pas non plus. Recommander
une formation sur la foi d'une fiche marketing aurait reproduit le défaut corrigé plus haut.
Ne pas « remplir » cette section sans vérification.

## Page `a-propos.html` — SIGNALÉ, NON CORRIGÉ

Sur demande de l'auteur, cette page n'a pas été touchée. Trois points relevés :

1. **Date de parution fausse** : la page annonce « Février 2026 » pour un livre qui paraît le
   15 septembre 2026.
2. **Nombre de pages douteux** : la page annonce « ~110 pages ». Le PDF de travail LaTeX de
   mars 2026 en compte **186**. L'écart est trop important pour venir de la mise en page de
   l'imprimeur — à trancher sur le BAT ou avec l'éditrice.
3. **Promesse de fréquence** : « outils complémentaires mis à jour mensuellement », même
   famille que le « mise à jour quotidienne » corrigé la veille.

La bio se limite par ailleurs à « enseignant passionné par la pédagogie et les nouvelles
technologies », alors que l'auteur est formateur académique IA pour l'académie d'Amiens,
coordinateur de discipline, membre de jury de CAPES et correcteur au CNED. Une réécriture a
été proposée et laissée à sa décision.
