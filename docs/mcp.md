# Configuration MCP

## Problème

Au démarrage d'une session Cowork / Claude Code sur le web, les serveurs MCP
`context7` et `playwright` échouaient avec :

```
MCP context7: Couldn't start for Cowork and Code sessions. Error: Request timed out
MCP playwright: Couldn't start for Cowork and Code sessions. Error: Request timed out
```

Les deux serveurs étaient déclarés comme connecteurs distants (transport HTTP).
Or l'environnement d'exécution distant route tout le trafic sortant via un proxy
qui n'autorise qu'une liste restreinte de domaines. Les endpoints MCP hébergés
sont refusés au niveau du tunnel :

```
$ curl https://mcp.context7.com/mcp
curl: (56) CONNECT tunnel failed, response 403

# journal du proxy (__agentproxy/status)
"kind": "connect_rejected",
"detail": "gateway answered 403 to CONNECT (policy denial or upstream failure)",
"host": "mcp.context7.com:443"
```

La poignée de main MCP n'aboutit donc jamais et le client abandonne sur un
timeout — d'où le message trompeur « Request timed out ».

## Solution

`.mcp.json` déclare les deux serveurs en **stdio local** plutôt qu'en HTTP
distant. Les paquets sont récupérés depuis `registry.npmjs.org`, qui fait partie
des domaines autorisés, et le processus tourne dans le conteneur :

| Serveur    | Paquet                   | Démarrage à froid |
| ---------- | ------------------------ | ----------------- |
| context7   | `@upstash/context7-mcp`  | ~6,7 s            |
| playwright | `@playwright/mcp@latest` | ~2,8 s            |

`.claude/settings.json` porte `MCP_TIMEOUT` à 60 s pour couvrir la première
installation `npx` (le défaut de 30 s est juste), et `MCP_TOOL_TIMEOUT` à 120 s
pour les appels d'outils longs (navigation Playwright).

`enableAllProjectMcpServers` évite d'avoir à approuver manuellement les serveurs
du projet à chaque nouvelle session.

## Notes

- **Chromium est déjà présent** dans l'environnement distant
  (`PLAYWRIGHT_BROWSERS_PATH=/opt/pw-browsers`) ; `PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1`
  empêche le postinstall npm de le retélécharger. Les deux variables sont
  reprises depuis l'environnement quand elles existent, avec repli sur ces
  valeurs.
- **`CONTEXT7_API_KEY`** est optionnel : sans clé, context7 fonctionne avec des
  quotas réduits. Définis la variable dans ton environnement pour l'utiliser.
- **Limite connue** : ce changement corrige le *démarrage* des serveurs. Dans cet
  environnement distant précis, la politique réseau bloque aussi `context7.com`
  lui-même, donc les recherches de documentation resteront en échec tant que ce
  domaine n'est pas ajouté à la liste autorisée de l'environnement. En local, ou
  dans un environnement à politique réseau permissive, les deux serveurs sont
  pleinement fonctionnels.
