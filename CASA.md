# OpenClaw (casa): fork irrobustito

Fork personale di [techartdev/OpenClawHomeAssistant](https://github.com/techartdev/OpenClawHomeAssistant)
basato sul tag upstream **v0.5.98** (commit `13d3116`, OpenClaw `2026.11.4`), che è la
versione revisionata. Il branch di lavoro (e branch di default del fork) è `casa`.

## Perché il fork

L'add-on upstream è pensato per "fare tutto": rete host, accesso a `/share` e `/media`,
terminale attivo di default, Homebrew installato con `curl | bash` dallo script HEAD,
opzioni per entrare via SSH nel router, download da npm all'avvio. Per un assistente
che deve solo parlare con Home Assistant via MCP e rispondere su Telegram è superficie
d'attacco inutile. Il fork toglie tutto ciò che non serve e fissa le versioni di ciò che
resta, così ogni build è riproducibile e revisionabile.

## Modifiche rispetto a upstream v0.5.98

### `openclaw_assistant/config.yaml`
- `name: OpenClaw (casa)`, `version: 0.5.98-casa1`, `url` puntato al fork.
- `host_network: false` (era `true`): il container sta sulla rete interna `hassio`.
  L'Ingress continua a funzionare: nginx ascolta su `48099` e accetta solo
  `127.0.0.1`, `::1` e `172.30.32.2` (il proxy Ingress del Supervisor).
- `map`: solo `addon_config:rw` (rimossi `share:rw` e `media:rw`).
- `enable_terminal: false` di default.
- Rimosse le opzioni e lo schema `router_ssh_host`, `router_ssh_user`, `router_ssh_key_path`.
- Rimossa l'opzione `persist_brew_tools` (Homebrew non c'è più) e la voce
  `.linuxbrew` da `backup_exclude`.
- `timezone` di default `Europe/Rome`.
- Invariati (già sicuri): `hassio_api: false`, `homeassistant_api: false`,
  `gateway_bind_mode: loopback`, `gateway_auth_mode: token`, `auto_configure_mcp: false`.

### `openclaw_assistant/Dockerfile`
- **Rimosso Homebrew**: niente utente `linuxbrew`, niente
  `curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh | bash`,
  niente `brew update --force`, niente `brew install gcc`, niente wrapper `brew`
  (`brew-wrapper.sh` eliminato), PATH senza `/home/linuxbrew`.
- **Rimosso `node-llama-cpp@3.18.1`** (niente modelli/embeddings locali).
- `ttyd 1.7.7`: stessa versione fissa, ora con **verifica sha256** per arch
  (x86_64, aarch64, armhf; checksum dal file `SHA256SUMS` della release).
- `pnpm` fissato a `12.20.0` (upstream installava `pnpm` senza versione).
- Invariati: Node 24 da NodeSource (repo apt firmato), `openclaw@2026.11.4`,
  `mcporter@0.12.3`, Chromium da Debian.

### `openclaw_assistant/run.sh`
- Rimossa la lettura delle opzioni `router_ssh_*` e la loro scrittura in
  `/config/CONNECTION_NOTES.txt`. Nessuna chiave SSH viene mai scritta (neanche upstream
  la generava, ma ora non c'è più nessun riferimento).
- Rimossa la sezione di persistenza Homebrew (`/config/.linuxbrew`) e la modifica del PATH.
- **Disabilitata la "runtime repair"**: upstream, se `openclaw.json` era stato scritto
  da una versione più nuova, eseguiva `npm install -g openclaw@<versione>` all'avvio
  (download non revisionato). Ora si limita a un avviso.
- URL MCP automatico: `http://homeassistant:8123/api/mcp` (o `ha_base_url` se impostato)
  invece di `supervisor/core` / `localhost:8123`, che senza rete host e senza
  `homeassistant_api` non funzionerebbero.
- Nessun download di skill da ClawHub/Internet: upstream non ne fa all'avvio; resta
  solo la copia locale (rsync) delle skill *built-in* già incluse nel pacchetto npm
  di OpenClaw verso `/config/.openclaw/skills`.

### Altri file
- `repository.yaml`: nome/URL/maintainer del fork.
- `translations/*.yaml`: rimosse le voci `router_ssh_*` e `persist_brew_tools`.
- `landing.html.tpl`: esempio `mcporter` con `http://homeassistant:8123/api/mcp`.
- `DOCS.md`, `README.md`, `SECURITY.md` sono quelli upstream (in inglese): le parti su
  Homebrew, router SSH, `share`/`media` e rete host **non valgono** per questo fork.

## Conseguenze di `host_network: false`

- Il gateway OpenClaw ascolta su `127.0.0.1:18789` **dentro** il container: non è
  raggiungibile dalla LAN. Non ci sono `ports:` esposte.
- La Control UI web del gateway non è quindi apribile da browser; upstream non la
  passa nemmeno via Ingress (l'Ingress mostra solo landing page e terminale).
- `access_mode` `lan_https`, `lan_reverse_proxy`, `tailnet_https` e
  `gateway_bind_mode` `lan`/`tailnet` **non sono supportati** in questo fork (servirebbero
  rete host o porte mappate). Usare `custom`/`local_only` con `loopback`.
- Telegram e Groq sono connessioni in uscita: funzionano normalmente.
- Per la configurazione iniziale: attivare temporaneamente `enable_terminal`, aprire il
  terminale dall'Ingress (protetto dal login HA), configurare con la CLI `openclaw`,
  poi disattivare di nuovo il terminale.

## Configurazione prevista

Opzioni add-on (esempio):

```yaml
timezone: Europe/Rome
enable_terminal: false          # true solo durante la configurazione
gateway_bind_mode: loopback
gateway_auth_mode: token
access_mode: custom
homeassistant_token: "<token dell'utente HA dedicato, NON admin>"
auto_configure_mcp: true        # oppure configurazione manuale con mcporter
gateway_env_vars:
  - name: GROQ_API_KEY
    value: "<chiave Groq inserita dall'utente>"
```

- **Modello**: provider Groq, modello `groq/openai/gpt-oss-120b`; la chiave
  `GROQ_API_KEY` la inserisce l'utente nelle opzioni (`gateway_env_vars`), mai nel repo.
- **MCP verso Home Assistant**: server `HA` su `http://homeassistant:8123/api/mcp`
  (integrazione "Model Context Protocol Server" di HA), autenticato con il token
  long-lived di un **utente HA dedicato non amministratore**. Esporre ad Assist solo le
  entità che l'agente può controllare.
- **Telegram**: `dmPolicy: allowlist` con il proprio **user ID numerico** in
  `allowFrom`; gruppi disabilitati (`groupPolicy: disabled`).
- **Skill**: nessuna skill pubblica (niente ClawHub, niente `npm`/`pnpm` di skill).
  Mantenere `persist_node_global: false`.
- **Aggiornamenti automatici di OpenClaw**: disattivarli, la versione la decide il fork:
  `openclaw config set update.checkOnStart false` e
  `openclaw config set update.auto.enabled false`.

## Come aggiornare

1. `git fetch upstream --tags`
2. Rivedere le differenze dal nuovo tag:
   `git diff v0.5.98 vX.Y.Z -- openclaw_assistant/ repository.yaml`
   con attenzione a Dockerfile (nuovi download, `curl | sh`, versioni non fissate),
   `run.sh` (rete, `npm install`, skill), `config.yaml` (permessi, mappe, API).
   Controllare anche il changelog di OpenClaw per la nuova versione npm.
3. Ribasare: `git checkout casa && git rebase --onto vX.Y.Z v0.5.98 casa`
   (risolvere i conflitti mantenendo le modifiche elencate sopra).
4. Aggiornare `version` (es. `X.Y.Z-casa1`), questo file e il CHANGELOG.
5. Ripetere i controlli: YAML valido, `shellcheck run.sh`,
   `grep -rnE 'curl|wget|npx|git clone|clawhub|npm (i|install)' openclaw_assistant`.
6. `git push --force-with-lease origin casa`, tag `vX.Y.Z-casaN` e release.
