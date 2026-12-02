# Release Telegraf pour SlapOS : décision à prendre

Statut : **en attente de décision**. Rien de ce qui suit n'est implémenté,
sauf l'option A (l'état actuel).

## Contexte

La release actuelle ([software.cfg](software.cfg)) compile un Telegraf complet
(v1.39.3, `CGO_ENABLED=0`, 245 entrées et 68 sorties dans le binaire).
Un seul software type, `default`, accepte ces paramètres
([instance-input-schema.json](instance-input-schema.json)) :

- `agent` : intervalle, hostname, debug.
- `opcua` : entrée OPC UA structurée (obligatoire : `endpoint`).
- `mqtt` : sortie MQTT structurée (obligatoire : `servers`).
- `extra-config` : TOML brut ajouté à la fin du fichier généré.

Testé sur un nœud SlapOS : OPC UA vers MQTT. Non testé : tout ce qui touche
Wendelin, MQTT en entrée.

Besoin à venir : couvrir quatre combinaisons, soit OPC UA ou MQTT en entrée,
MQTT ou HTTP (Wendelin) en sortie. Exemples dans [EXAMPLES.md](EXAMPLES.md).

Comparaison avec ce que fait Nexedi : la release Fluentd a un type `default`
structuré (spécifique à Wendelin) et un type séparé `expert` avec un seul
paramètre `conf-text` (la configuration complète). La release Grafana a un
type `agent` qui embarque Telegraf, sans configuration libre.

Deux décisions indépendantes : la **forme des paramètres** (axe 1) et
**l'endroit où l'on héberge la release** (axe 2).

---

## Axe 1 : forme des paramètres

### Option A : ne rien changer

`opcua` + `mqtt` + `extra-config`. Les cas Wendelin passent par
`extra-config`.

Plus :
- Rien à développer, déjà testé de bout en bout.
- `extra-config` accepte n'importe quel plugin.

Moins :
- Le TOML doit être écrit dans une chaîne JSON (il faut un `jq` ou un
  échappement à la main).
- Les cas MQTT en entrée vers HTTP ne sont possibles que si l'utilisateur
  omet `opcua` et `mqtt` et écrit tout en TOML : c'est de l'`expert` sans
  le nom.
- Un doublon est possible si on déclare un plugin à la fois en paramètre et
  en `extra-config`. Rien ne le détecte.
- Différent de la convention Nexedi (deux types).

### Option B : ajouter un type `expert` (`conf-text`)

Le type `default` reste tel quel. Le nouveau type `expert` prend un seul
paramètre, la configuration complète. La release y ajoute seule la sortie
`health`, pour que la promesse SlapOS fonctionne.

Plus :
- Proche de la convention Nexedi (Fluentd).
- Le TOML est portable : on le teste en local avec Telegraf, on le reprend
  tel quel de la documentation officielle.
- Couvre les quatre cas Wendelin et MQTT sans développer de plugin dédié.
- Peu de développement : une entrée dans [software.cfg.json](software.cfg.json),
  un schéma d'une propriété, une branche dans les templates.

Moins :
- L'utilisateur écrit tout ; aucune validation de son TOML (une erreur fait
  planter Telegraf au démarrage, comme le « no inputs found » déjà vu).
- Les fichiers de certificats ne sont pas gérés pour les plugins : il faut
  prévoir au moins un dossier où les déposer. Non étudié en détail.
- Deux schémas et deux types à maintenir et à tester.

### Option C : ajouter des paramètres ciblés, sans listes

Garder la structure actuelle et ajouter seulement ce qui manque : une entrée
`mqtt-input` et une sortie `wendelin`, à côté de `opcua` et `mqtt`.

Plus :
- Confort pour les cas courants sans réécrire le schéma.
- Compatible avec l'existant.

Moins :
- Un seul exemplaire de chaque (pas deux sources OPC UA, pas deux références
  Wendelin).
- Pas de routage entre entrées et sorties : tout va partout.
- Chaque nouveau besoin ajoute un paramètre de premier niveau.

### Option D : listes typées `inputs` et `outputs`

Voir la section « Proposal » de [EXAMPLES.md](EXAMPLES.md). Types d'entrée :
`opcua`, `mqtt`. Types de sortie : `mqtt`, `wendelin`. Routage par `name` et
`from`.

Plus :
- Plusieurs sources et plusieurs références Wendelin sans TOML.
- Schéma strict : les fautes de frappe sont repérées avant le démarrage.
- Pas de TOML à échapper pour les cas couverts.

Moins :
- Le plus gros développement : schéma réécrit, boucles dans
  [telegraf.toml.in](telegraf.toml.in), certificats par élément dans
  [instance.cfg.in](instance.cfg.in), tests du routage.
- Casse les paramètres actuels (`opcua` et `mqtt` de premier niveau).
- Ne couvre que quelques plugins : tout le reste exige du TOML de toute façon,
  donc un type `expert` ou `extra-config` reste nécessaire.
- Le bénéfice ne profite qu'à SlapOS : la configuration n'est pas portable.

### Tableau de synthèse

| | A | B | C | D |
|---|---|---|---|---|
| Développement | aucun | faible | moyen | élevé |
| Quatre cas couverts | oui, via TOML | oui, via TOML | oui, dont deux en structuré | oui, en structuré |
| Plusieurs références Wendelin | à la main | à la main | non | oui |
| Config portable hors SlapOS | partiellement | oui | non | non |
| Cohérent avec Fluentd | non | oui | non | partiellement |
| Compatibilité avec l'existant | totale | totale | totale | cassée |

---

## Axe 2 : hébergement

La page « Request » de Rapid.Space lit `software.cfg.json` depuis le
navigateur. Une politique de sécurité (CSP) n'autorise que `lab.nexedi.com`.
Avec une URL GitHub, le formulaire reste vide (erreur
`violates the following Content Security Policy directive: "connect-src 'self'
data: lab.nexedi.com"`). La demande par la ligne de commande n'est pas
concernée.

### Option H1 : rester sur GitHub

Plus :
- Rien à faire ; la release est déjà compilée sur le nœud.
- La demande par `slapos request` fonctionne
  (`--force-serialisation json-in-xml --parameters-file`).

Moins :
- Pas de formulaire web pour les utilisateurs.
- Chaque demande se fait en ligne de commande.

### Option H2 : héberger sur `lab.nexedi.com`

Fork de `slapos` ou projet propre sur le GitLab de Nexedi.

Plus :
- Le formulaire fonctionne.
- Conventions et revue de Nexedi ; le dépôt `slapos` peut accueillir la
  release à terme.

Moins :
- Nouvelle URL : SlapOS refait un build complet de la release (plusieurs
  heures ; celui-ci a duré de 15 h 28 à 19 h 10).
- Il faut un compte et accepter leur processus de revue.
- Les `extends` de [software.cfg](software.cfg) pointent sur un commit figé de
  `slapos` ; à revoir si on passe dans leur dépôt.

### Option H3 : demander à Rapid.Space d'ajouter `raw.githubusercontent.com`

Plus :
- Pas de déplacement de dépôt, pas de rebuild.

Moins :
- Dépend d'eux, et c'est une politique de sécurité : réponse incertaine.
- Ne couvre que Rapid.Space.

---

## Questions ouvertes

1. **Format du corps envoyé à Wendelin.** Le plugin Fluentd de Nexedi fait un
   `POST <uri>/ingest?reference=<ref>`, en `application/octet-stream`, avec
   authentification basique, et envoie l'encodage propre à Fluentd.
   Telegraf enverrait du JSON ou du `msgpack`. À valider avec ce qui lit la
   référence côté Wendelin.
2. **Certificats en mode `expert`** (options B, D) : où l'utilisateur les
   dépose-t-il, et comment la release les écrit-elle ?
3. **Une instance ou plusieurs ?** Une instance par flux (simple) ou une
   instance avec plusieurs flux (options C, D) ?
4. **Quels autres plugins sont attendus à court terme ?** S'il n'y en a pas,
   l'option D a peu de raisons d'être.

## Orientation provisoire (à confirmer)

- Axe 1 : **B**. Le TOML est portable et le développement reste faible.
  D n'apporte que peu pour son coût, car tout plugin hors liste exige du TOML.
- Axe 2 : **H1** tant que le besoin est la ligne de commande ; **H2** si le
  formulaire doit servir à d'autres.

Cette orientation vient de l'échange avec le propriétaire du projet ; elle
n'est pas figée.
