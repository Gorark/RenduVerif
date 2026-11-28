<div align="center">
  <h1>Rendu Vérif</h1>
  <p><strong>Des verdicts de rendu appuyés par des preuves.</strong></p>
  <p>Deux skills complémentaires pour vérifier un devoir de programmation avant sa remise, sans transformer les inconnues en feu vert.</p>
  <p><code>Codex</code> &nbsp;·&nbsp; <code>ChatGPT</code> &nbsp;·&nbsp; <code>2 skills</code> &nbsp;·&nbsp; <code>aucun serveur MCP</code></p>
</div>

---

## Ce que le plugin vérifie

Rendu Vérif examine un rendu scolaire ou universitaire à partir des consignes, du barème et des sources réellement accessibles. Il sépare les défauts confirmés, les points conformes et les contrôles qui restent impossibles.

| Skill | Utilité |
| --- | --- |
| **rendu-verif** | Vérification technique d’un projet de programmation : tests, environnements, copies livrées et limites des essais. |
| **strict-submission-review** | Revue exigeante du rendu contre les critères, les consignes et les sources du cours. |

Le processus suit une règle simple :

```text
consignes + sources + rendu
          ↓
critères observables → contrôles → preuves → verdict
```

Une source de cours obligatoire inaccessible bloque le verdict « prêt à rendre ». Le plugin n’envoie pas de fichiers à un service externe, ne modifie pas le rendu et ne le soumet pas.

## Installation dans Codex

Depuis un terminal où Codex CLI est installé :

```bash
codex plugin marketplace add Gorark/rendu-verif
codex plugin add rendu-verif@rendu-verif
```

La première commande ajoute ce dépôt comme marketplace. La seconde installe le plugin et ses deux skills. Dans Codex CLI, tu peux aussi ouvrir `/plugins`, choisir la marketplace `rendu-verif`, puis installer le plugin depuis l’interface.

Pour mettre à jour la marketplace :

```bash
codex plugin marketplace upgrade rendu-verif
```

## Installation dans ChatGPT

Le dépôt fournit un catalogue GitHub compatible avec l’import des marketplaces de plugins ChatGPT ([guide officiel](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github)). **Cette méthode demande un administrateur de l’espace de travail.**

1. Ouvre **Admin Console → Plugins → Add → Import marketplace**.
2. Dans **Source**, colle `https://github.com/Gorark/rendu-verif`.
3. Laisse **Path** vide, puis choisis la branche `main` si le champ apparaît.
4. Importe la marketplace et vérifie le résultat. Le plugin **Rendu Vérif** apparaîtra ensuite dans le répertoire de l’espace de travail.
5. Les membres peuvent ouvrir sa fiche et choisir **Install** selon la politique de leur espace.

Un import GitHub rend le plugin disponible dans le répertoire de l’espace : il ne contourne pas les règles de l’administrateur, le plan, la région ou les politiques d’installation du compte. Les mises à jour de la branche par défaut sont synchronisées quotidiennement par ChatGPT.

## Ce que ce plugin n’installe pas

Rendu Vérif est un **plugin de skills uniquement**. Il n’ajoute pas de serveur MCP, d’outil connecté, de clé API ni d’accès à un dépôt. Les fichiers et services disponibles dépendent des permissions déjà accordées à la conversation et à la plateforme.

## Structure du dépôt

```text
.agents/plugins/marketplace.json   Catalogue importable par Codex et ChatGPT
.codex-plugin/plugin.json          Manifest du plugin natif
plugin.json                        Métadonnées de compatibilité
skills/
├── rendu-verif/SKILL.md
└── strict-submission-review/SKILL.md
```

## Origine et confidentialité

Cette publication est une copie autonome du paquet. Les noms propres liés à l’installation privée ont été remplacés par des formulations génériques; les consignes de vérification ont été conservées. Le dépôt ne contient ni cours, ni rendu d’étudiant, ni historique de conversation, ni journal local.

## Licence

Aucune licence n’est incluse pour le moment. Un dépôt public peut être consulté et cloné, mais cela ne donne pas automatiquement le droit de redistribuer ou de modifier son contenu.

