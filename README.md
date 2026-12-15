# chuggy-darwin

Runs a chuggy worker pool's jobs on a Mac, Apple silicon or Intel. It registers the machine as a pool and runs the pool, from a terminal or under a launchd agent that keeps it running. Jobs run as Linux containers through docker in Colima's VM, from the worker core chuggy-linux runs, and, for a pool registered with `--host`, on the Mac itself. It also runs a member's [chat host](#chat-host).

It needs Node 24 or later, the docker CLI and Colima: `brew install node docker colima`, then `colima start`. On Apple silicon, install Rosetta too, `softwareupdate --install-rosetta --agree-to-license`, and start Colima with `colima start --vz-rosetta`: most work asks for amd64, which an arm64 VM takes only where it runs amd64 through Rosetta, since QEMU, which it runs amd64 through otherwise, is many times slower. Rosetta is still what admits that work, but an image built for `linux/arm64` too, as chuggy's current ones are, then runs natively: docker pulls the VM's own build, and a job's runtime is copied from the same platform's build of chuggy's.

## Install

```sh
npm i -g https://github.com/kasofsk/chuggy-darwin/releases/download/v0.33.0/chuggy-darwin-0.33.0.tgz
```

One tarball serves Apple silicon and Intel. It carries its dependencies, so the install fetches nothing else. `just pack` builds it from a checkout, where `./cli.mjs` stands for `chuggy-darwin`. `chuggy-darwin --version` names the copy installed, and a run keeps it on the release chuggy names: see [Updates](#updates).

## Register

Mint a registration token for the pool in chuggy, then:

```sh
chuggy-darwin register --api <chuggy's origin> --token=<token>
```

Give the token with `=`: a token can begin with `-`, which `--token <token>` would read as an option.

Colima must be running: this asks docker which architecture its VM runs before it spends the token, then declares that platform, `Platform:Linux:Arm64` for an arm64 VM, as Colima's default is on Apple silicon, or `Platform:Linux:Amd64` for an x86_64 one, and writes the pool file chuggy answers with to `~/.config/chuggy/pools/`, named for its tenant, project and pool: `vteng.chuggy.shame.json`. `--api` must be https unless it is this machine's loopback. The secret goes only into the file, mode 600.

A project's task can require capabilities rather than pin an image, such as `Agent:Claude` or `Tool:Xcode`, and is offered only to a pool advertising every one. `register` declares the agents runner.json can run, so write [runner.json](#run) first: `Agent:Claude` for its Claude credential always, since a job that pins its image runs on it, and `Agent:Codex` for its `codexCredential` where an `images` entry declares it or the pool is registered with `--host`; where it cannot read runner.json, it says so and declares none. So a task that pins no image and requires `Agent:Claude` is offered to this runner even where no `images` entry declares Claude, and is refused there: list an image for it or register with `--host`. Declare anything else this machine meets with `--capability <token>`, as often as needed; a token is letters, digits, `_`, `:` and `-`, and the platform is never one, since `register` finds it. `--host` declares the Mac's own platform too, `Platform:MacOS:Arm64` or `Platform:MacOS:Amd64`, and has the pool file say so, so that work naming it runs on the Mac: see [Work that pins no image](#work-that-pins-no-image). The registration token must permit each, or chuggy refuses it and the token stays unspent.

The pool's agent advertises on every poll what it finds when it starts, in place of what the pool was registered with: docker's VM's platform, and on an arm64 VM `Platform:Linux:Amd64` beside it where Colima runs amd64 there through Rosetta, the Mac's under `--host`, the agents runner.json can run, found as `register` finds them, and runner.json's `capabilities` or, where it is absent, the rest of what the pool was registered with, less `Agent:Codex` where it has no image or host to run it. So an edit to runner.json, or Colima started again with another architecture, takes effect when the agent restarts; register again only for a new Mac or pool.

The pool takes the hostname's first label unless `--pool <name>` names it; a name is lowercase letters, digits and hyphens. Registering a pool again, from here or any machine, replaces its registration, and chuggy denies the earlier one.

### A personal runner

A member's personal runner runs only that member's work, in the projects they allowlist for it in chuggy. A tenant administrator grants the member the right to register one; the member mints a personal registration token for the tenant through chuggy's API, `POST /api/v1/tenants/:tenant/personal-runner-registration-tokens`, then:

```sh
chuggy-darwin register --api <chuggy's origin> --token=<token> --personal
```

It takes no `--pool`, and the file is named for the tenant and the member: `vteng.28_3ahttps_3a_2f_2fauth_2echuggy_2eexample_2f0f3c9a52-member.json`. A member may register a personal runner on each of their machines, and every one serves the same projects. It takes jobs alone: chuggy gives a personal runner no session, so its member's chats run on their chat host. Registering again here writes this machine's file over; the registration it held before stays in chuggy, offline once nothing runs it, until its member removes it in chuggy's console. Every other command takes its file as it takes a pool's.

## Run

Colima must be running (`colima start`, whose VM is vz with virtiofs mounts by default; other mount types are untested), with docker's context its unix socket. A job is sized against Colima's VM rather than the Mac, so start Colima with the CPUs and memory the pool's work asks for.

The runner reads `~/Library/Application Support/chuggy-darwin/runner.json`, mode 600:

```json
{
  "claudeTokenFile": "/Users/you/.config/chuggy/claude/token",
  "timeoutSecsMax": 3600,
  "outputBytesMax": 1048576
}
```

`claudeTokenFile` is where `claude setup-token`'s output was saved, a Claude subscription's token; `claudeCredential` names a credential of any kind instead, and a file names one or the other. `codexCredential` (none), `concurrencyMax` (1), `sessionsMax` (2), `environment`, `network` (`chuggy-jobs`), `images` (none), `capabilities` (none, never a platform, each once), `volumes` (none), `pools` (none), `imageUnusedSecsMax` (a week, 604800), `diskFreeGibMin` (20), `memoryFreeGibMin` (0), `memoryReservedGib` (0), `autoUpdate` (`true`) and `reportMetrics` (`false`) are optional. `reportMetrics` `true` has each pool's agent report its work, the Mac's name, and Colima's VM's CPUs, load, memory and free disk against the floor to chuggy, whose Grafana shows them. On a pool registered with `--host`, `environment` may not name `HOME` or `TMPDIR`, which each host job has of its own.

Each pool's agent runs `concurrencyMax` jobs at once and takes no session, since chuggy claims a pool none: where a project routes its threads to runners, a member's threads run on their [chat host](#chat-host). `sessionsMax`, and a pool's `sessionsMax` in `pools`, change nothing a pool's agent takes; a chat host's own limit is `chat.sessionsMax`. A pool whose `concurrencyMax` is 0 takes no work. A file setting `concurrencyMax` and `sessionsMax` both to 0 is refused. For a personal runner whose `concurrencyMax` is 0, `run` says so and exits 0, so launchd leaves it stopped, `once` refuses it, `status` prints it as the limits and `doctor` fails it: set its own `pools.<name>.concurrencyMax` above 0 and load its agent again, or unload this agent. A job no runner has room for waits until one has. `pools` sets one pool's agent apart from the rest, keyed by its pool file's name without `.json`; each limit it names replaces the file's for that agent alone. A pool that takes more jobs at once than the rest:

```json
"concurrencyMax": 1,
"pools": { "vteng.chuggy.shame": { "concurrencyMax": 3 } }
```

An agent reads this file when it starts, so restart it after an edit; `status` and `doctor` print the limits the file now gives the pool they are given, and `doctor` warns of an entry naming no file in `~/.config/chuggy/pools`.

**Volumes** are `volumes`, each `{ "source", "target", "readonly", "scope" }`, mounted into every job at its `target`, read-only where `readonly` is `true`, and never into a session or a job on the Mac itself. A `source` that is an absolute path is a directory of the Mac, held to your home as a credential's file is, and a run refuses to start on one outside it. Any other is a named volume in Colima's VM, which the first job started through chuggy's runtime makes where it is missing, and nothing removes. With `"scope": "project"` a named volume is one per project, and a job, a personal runner's among them, mounts only its own project's; an unscoped one is shared by every project's jobs this Mac runs, each able to read and change what another wrote. `doctor` checks each. What a `target` may be, and how a scoped volume is named and labelled, are the worker core's, as [chuggy-linux's README](https://github.com/kasofsk/chuggy-linux#readme) says. A token a job reads as a file, and an npm cache:

```json
"volumes": [
  { "source": "/Users/you/.config/chuggy/secrets", "target": "/run/secrets/chuggy", "readonly": true },
  { "source": "npm-cache", "target": "/cache/npm" }
]
```

**The disk floor** is `diskFreeGibMin`, held each pass against the space free where docker stores what it holds, which is Colima's VM's disk and not the Mac's: the least of the filesystems under docker's root directory, and under `/var/lib/containerd` where docker stores images through containerd, measured in the VM with `colima ssh`, so `colima` must be on the agent's PATH. Under it, the agent removes the images it may, as the hourly removal below does but keeping only the newest of chuggy's runtime and session images and removing a job's image whatever `imageUnusedSecsMax` says, and takes no job until the disk is over it. Under half of it, it also kills one job a pass, never a session, which chuggy shows as Disk low, waiting for you to free space in the VM and resume it. A VM Colima does not run, such as Docker Desktop's, cannot be measured, and no floor is held. `doctor` and `status` say what is free against the floor; 0 keeps none.

**The memory budget** is the memory of Colima's VM, as docker's `info` says, less `memoryFreeGibMin`, which is kept for what the VM and docker use outside every container. Every running container in the VM counts against it, whichever agent started it: a job or session a runner ran at its memory cap, and anything else at what `docker stats` says it uses. A job is held from when its agent takes it, before its image is pulled, and starts once the room left takes its cap and every job held before it has started; one whose deadline comes too near to start fails as a job lost on its runner, which chuggy resumes up to its retry limit. `memoryReservedGib` is kept from jobs for what always runs beside them, such as a database: a job asking more than the rest, the ceiling, is refused. Each poll tells chuggy the room and the ceiling, so a chuggy that reads them offers only jobs that fit, and the agents on this Mac take those one at a time. Sessions are counted but never held, and may ask the whole budget. Jobs on the Mac itself are not counted. `status` says the room, the budget, the ceiling, the sessions' caps and whether the agent takes jobs, and why a held job waits.

```json
"claudeCredential": { "kind": "Subscription", "tokenFile": "/Users/you/.config/chuggy/claude/token" }
"claudeCredential": { "kind": "ApiKey", "apiKeyFile": "/Users/you/.config/chuggy/anthropic/api-key" }
"claudeCredential": { "kind": "Bedrock", "region": "us-west-2", "apiKeyFile": "/Users/you/.config/chuggy/bedrock/api-key" }
"claudeCredential": { "kind": "Bedrock", "region": "us-west-2", "credentialsFile": "/Users/you/.config/chuggy/aws/credentials", "profile": "chuggy" }
"claudeCredential": { "kind": "Vertex", "region": "us-east5", "project": "your-project", "credentialsFile": "/Users/you/.config/chuggy/vertex/key.json" }
"claudeCredential": { "kind": "Foundry", "resource": "your-resource", "apiKeyFile": "/Users/you/.config/chuggy/foundry/api-key" }
```

- **Subscription**: `claude setup-token`'s output, alone. Jobs share your Claude plan's limits.
- **ApiKey**: a key from the Claude Console, alone. It must be scoped to a workspace: the API refuses an unscoped key unless the request names a workspace in an `anthropic-workspace-id` header, and a job's Claude Code is never handed `ANTHROPIC_CUSTOM_HEADERS`, the variable that could add one.
- **Bedrock**: the AWS region, and a Bedrock API key alone, or an AWS credentials file whose `profile`, `default` where none is named, holds an access key's `aws_access_key_id` and `aws_secret_access_key`. SSO, role and `credential_process` profiles are not read.
- **Vertex**: the region, the Google Cloud project, and the JSON key Google Cloud made for a service account.
- **Foundry**: the Foundry resource and one of its keys, alone. Name its deployments in `environment`, as `ANTHROPIC_DEFAULT_SONNET_MODEL` and its like.

Each credential is one file: mode 600, yours, and under your home, the only directory Colima shares with its VM by default, as named and through any link. Every job and session is told the kind, and handed the file, mounted read-only into a container or read where it is by a job on the Mac itself. A run never reads it. `doctor` alone does, printing only its kind and settings, and every secret in it is scrubbed from what a job or session reports. Claude Code is told its credential is the runner's, so a checkout's own settings choose no other provider and send the credential nowhere else. It is handed only the credential `claudeCredential` or `claudeTokenFile` names: a variable in `environment` that would choose another or where it is sent, such as `ANTHROPIC_API_KEY`, `ANTHROPIC_BASE_URL` or, beside Bedrock, `AWS_PROFILE`, reaches the commands a job runs for the project, its checks among them, but never Claude Code or a command it runs. Every kind but Subscription is billed by its provider.

The Codex credential is `codexCredential`, the `auth.json` `codex login` writes, whether you log in with ChatGPT or an API key, held to the same rules as the Claude one's file:

```json
"codexCredential": { "authFile": "/Users/you/.codex/auth.json" }
```

A job whose task requires `Agent:Codex` is handed this file in place of the Claude credential's, as that one is handed; every other job and every session is handed the Claude one. On a runner that names no `codexCredential`, a job requiring `Agent:Codex` is handed the Claude one; a job requiring two agents is refused. A job copies `auth.json` into a Codex home of its own that is thrown away, so keep the file here fresh yourself. `doctor` checks it where runner.json names it or the pool advertises `Agent:Codex`, printing none of it, and warns where no pool here advertises `Agent:Codex` for it.

**Several credentials per agent.** `claudeCredential` and `codexCredential` may each name a set instead: OAuth credentials (`tokenFile`, or Codex's `authFile`) and API keys (`apiKeyFile`, a key alone), each type taken `InOrder` or `RoundRobin`, and `prefer` choosing between the types, `PreferOAuth`, `OAuthOnly` or `ApiKeyOnly`. Two Claude subscriptions in turn with a Console key behind them, and a ChatGPT login whose API key is held but never used under `OAuthOnly`:

```json
"claudeCredential": {
  "prefer": "PreferOAuth",
  "oauth": { "order": "RoundRobin", "credentials": [
    { "name": "max-1", "tokenFile": "/Users/you/.config/chuggy/claude-max-1/token" },
    { "name": "max-2", "tokenFile": "/Users/you/.config/chuggy/claude-max-2/token" } ] },
  "apiKey": { "order": "InOrder", "credentials": [
    { "name": "console", "apiKeyFile": "/Users/you/.config/chuggy/anthropic/api-key" } ] }
},
"codexCredential": {
  "prefer": "OAuthOnly",
  "oauth": { "order": "InOrder", "credentials": [ { "name": "chatgpt", "authFile": "/Users/you/.codex/auth.json" } ] },
  "apiKey": { "order": "InOrder", "credentials": [ { "name": "openai", "apiKeyFile": "/Users/you/.config/chuggy/openai/api-key" } ] }
}
```

Every form above still reads as a set of one, named `claude` or `codex`; Bedrock, Vertex and Foundry are only ever that one. A name is letters, digits, `-` and `_`, once across both agents, and each file is held to the rules above. Each pool's agent and each chat host chooses every job's and session's credential from its sets, in containers and on the Mac alike, and a run reports the credential's name, never its value. A credential that hit a usage limit sits out until the limit resets, and one out of credits until the agent restarts; what sits out is the service's, which `doctor` cannot read. A credential at its owner's usage threshold on chuggy is passed over as one sitting out is: under `PreferOAuth` a set whose OAuth credentials are all at their thresholds runs on its API key, and under `OAuthOnly` its jobs wait on chuggy until one is free. chuggy keeps a credential's usage by its `name` under the account of the member who registered the runner, so give two credentials on one member's runners the same name only where they are the same credential. `doctor` checks each credential, printing its name, agent, type, file and whether it is readable. It warns of one that cannot be read while its set's policy allows another that can, and fails one outside your home, and every one once the policy allows none; a chat host, handed the directory of each Claude credential, refuses to start unless every one passes.

```sh
chuggy-darwin run --pool ~/.config/chuggy/pools/<file>  # until the plane denies the pool
chuggy-darwin once --pool <file>  # one pass
chuggy-darwin status --pool <file>
chuggy-darwin stop <assignment> --pool <file>
chuggy-darwin doctor --pool <file>  # everything a run needs, changing nothing
```

`CHUGGY_DARWIN_POOL` names the pool file where `--pool` does not. `run` exits 0 when the plane denies the pool, since only a new registration brings it back, or when runner.json leaves a personal runner no work, since only an edit of it does, and 75 once it has installed a release of itself; `once` exits 1 on a denial as on any pass that did not reconcile. `doctor` first names the copy speaking and the Node it runs under. It also says what a run advertises, warning where an arm64 VM runs no amd64 through Rosetta, and warns where no agent serves the pool. While the pool holds work, a run keeps the Mac from idle sleep with `caffeinate -i`, since a sleeping Mac pauses the VM and the work's leases lapse; a closed lid on battery still sleeps. Each pool's control socket, pull credentials and env files live in `~/Library/Caches/chuggy-darwin/`, and ended jobs' logs in `~/Library/Logs/chuggy-darwin/`.

A job that did not end clean, exiting 0 with its work safe, keeps its workspace: its volume in Colima's VM, or on the Mac itself its directory. Each holds disk until you remove it. `doctor` lists every one with its size, ticket, attempt and stage, and why it was kept; [chuggy-common's README](https://github.com/kasofsk/chuggy-common#a-kept-workspace) says how to look inside one, get its work out and remove it; its log directory is `~/Library/Logs/chuggy-darwin/`.

Hourly, a run removes images in Colima's VM that no runner here needs: of each repository chuggy's runtime or sessions came from, every untagged image but the two most recently used, and a job's image this runner pulled once it has gone unused for `imageUnusedSecsMax`, which 0 turns off until the disk is under its floor. No removal is forced, so an image a container uses stays, and neither is one with a tag but the one a job pulled it by; to keep an image, tag it. Every runner on this Mac keeps one record of what it used, in `~/Library/Application Support/chuggy-darwin/images/docker.json`.

A private image is pulled with your own docker login for its registry: run `docker login ghcr.io` once on the Mac, as you. An agent runs with the PATH of the shell `install-agent` was run from and no other variable, so a `DOCKER_CONFIG` set only in a shell does not reach it, and a credential helper your docker configuration names, such as `osxkeychain`, must be on that PATH. The registry the pool was registered for is the exception: a pull from it presents the pool's own token.

## Work that pins no image

A task that pins no image names capabilities instead, and this runner meets them with what you give it. A job naming the VM's platform runs in the first image `images` lists declaring every capability it names, its platform aside, and is otherwise refused:

```json
"images": [{ "image": "ghcr.io/you/swift:6", "capabilities": ["Agent:Claude", "Tool:Swift"] }]
```

On a pool registered with `--host`, a job naming the Mac's platform runs on the Mac itself: as you, in a directory of its own under `~/Library/Application Support/chuggy-darwin/jobs/`, with its own `HOME` and temporary directory, the run's environment and `environment`, and `git` and its agent's command, such as `claude`, found on the run's `PATH`, which for an agent is the shell's `install-agent` was run from. `doctor` names the `claude` such a job runs, and the `codex` where runner.json names a Codex credential, with their versions. It is sized against the Mac, not the VM. Nothing isolates it. It can read and change whatever you can, the other jobs here among it, and reach whatever the Mac reaches; register with `--host` only a Mac whose every project you trust that far. A job that pins an image still runs in a container. A host job is killed, with every process it started, at the sooner of `timeoutSecsMax` and its deadline, or when the runner is stopped; its log is saved beside a container's, and its directory is removed when it ends clean, and otherwise [kept](#run). A runner killed outright, by `SIGKILL` or the kernel, leaves its host jobs running until they end.

## Agent

```sh
chuggy-darwin install-agent --pool <file>
```

This writes `~/Library/LaunchAgents/chuggy-darwin.<pool file less .json>.plist`, which runs `run` for that pool file under the `node` and with the PATH of this shell, since launchd's own PATH finds no Homebrew docker; it takes the link on PATH, such as `/opt/homebrew/bin/node`, which an upgrade keeps. It takes no other variable, so a `DOCKER_HOST` or `DOCKER_CONTEXT` set in the shell does not reach the agent, which uses docker's current context. It prints how to load it. launchd starts the agent when the user logs in to the Mac's desktop, and again after any exit but 0, after a pause, so an agent started before Colima tries again; a pool the plane denied stays down. It runs only while the user is logged in. Its output goes to `~/Library/Logs/chuggy-darwin/chuggy-darwin.<pool file less .json>.log`. `brew services start colima` starts Colima at login too.

Where nobody is logged in at the Mac's screen, as on a Mac reached only over ssh, launchd has no desktop session to load an agent into. `install-agent` then writes the agent for the user's background session instead, and prints how to load it into launchd's `user` domain, where it runs on after the ssh session ends. After the Mac restarts, start Colima and run those commands again.

An agent runs the registration it read when it started, so registering again a pool or personal runner its agent serves prints the `launchctl kickstart` that restarts it on the new one.

## Updates

A run keeps itself on the release chuggy names for it. Once chuggy names a newer one, the run downloads and checks it, installs it over itself and exits 75, and launchd starts the agent again on the new copy; a run started by hand says to start it again. A container runs on through the restart. A job on the Mac itself, from a pool registered with `--host`, would end with the run, so it holds the update back: where the pool holds one, the run checks the release first, then takes no new work until that job ends.

Before installing a release, it checks that the release is this package, newer than the copy running, downloaded from chuggy-darwin's own GitHub releases, byte for byte the one chuggy named, and that it runs under the run's Node and names its own version. Only then does npm install it where this copy is installed. A release that fails a check, or an install that fails, leaves the running copy serving, and the log says why and when it tries again.

It cannot update a copy npm did not install globally, or one under a prefix this user cannot write. `doctor` says whether updates are on, and warns where this install cannot take one. To turn them off, set `"autoUpdate": false` in runner.json and restart the agent; the log then says only that a release is out.

## Chat host

A member's chat host runs their chats in chuggy on this Mac, under their own Claude credential. It takes no jobs. Each chat is a session in one container, the supervisor, which runs for as long as the host does and starts each session as a user of its own. The member mints a chat host token for the tenant through chuggy's API, `POST /api/v1/tenants/:tenant/chat-host-registration-tokens`, then:

```sh
chuggy-darwin register --api <chuggy's origin> --token=<token> --chat
```

It asks docker nothing and declares nothing, so it takes no `--pool`, `--personal`, `--host` or `--capability`. The file is named for the tenant and the member, ending `.chat.host.json`, or `chat-host-<digest>.json` when that name would be longer than the agent's file can be named for. The commands a pool's file takes serve it as a chat host's, the file's kind deciding which; `once` and `stop` refuse it, since a chat host runs only as its service and its sessions are stopped in chuggy:

```sh
chuggy-darwin run --pool <file>  # until the plane denies the host
chuggy-darwin status --pool <file>
chuggy-darwin doctor --pool <file>
chuggy-darwin install-agent --pool <file>
```

The host reads runner.json's Claude credential, `network` and `autoUpdate`, and its own `chat` section, whose every key is optional and which refuses any other:

```json
"chat": { "sessionsMax": 4, "sessionMemoryMib": 1024, "image": { "image": "ghcr.io/you/chat:1", "pull": "missing" } }
```

- **`chat.sessionsMax`** (4): the most sessions the host runs at once.
- **`chat.sessionMemoryMib`** (1024): the memory the supervisor is given for each of those. The supervisor is capped at `sessionsMax` times this, swap included, so the default cap is 4 GiB.
- **`chat.idleSecs`** (none): how long a session may sit idle before it ends, which chuggy holds it to as named rather than capping it at a window of its own. Unset, a session has no idle limit.
- **`chat.deadlineSecs`** (none): how long a session may run before it is stopped, refused above what a session's timer holds. Unset, a session has no deadline.
- **`chat.sessionCapabilities`** (every capability of the roster): the capabilities each thread may hold, which narrow its roster. Set, it also hands each thread's shell a credential, with which the thread's scripts call chuggy through the `chuggy` command, and the host claims no session from a chuggy that does not read it. Unset, a thread holds its whole roster and its shell is handed no credential.
- **`chat.ticketWakes`** (none): `On` or `Off`, whether the host's threads are woken when a ticket they drafted escalates, completes, is abandoned or has its draft deleted. A thread's own choice, made with its [`ticket_wakes` tool](https://github.com/kasofsk/chuggy-common/blob/main/README.md#a-chat-host), overrides it. Unset, and with no choice of the thread's, a thread is not woken for its tickets.
- **`chat.outputBytesMax`** (runner.json's `outputBytesMax`): the most a session may write of its output.
- **`chat.image`** (none): the host's own session image, run in place of the one chuggy names, and pulled `always`, where `missing` from the VM, or `never`. An image chuggy names is pulled where it is missing, under the host's token where it is in chuggy's registry.

**The credential is handed whole, so it lives alone.** The supervisor is handed each Claude credential's directory, read-only, where root alone in its container may enter, and hands each session the credential itself. The file must be the only entry in its directory and not a link, or the host refuses to start. Colima's virtiofs share presents a file to whoever asks of it as theirs, and lets any user in the VM read it, so the supervisor, told the credential is root's, reads it as root holding no capability, and no session's user can reach it, since only root enters its directory. Another process in the VM reading the same file at that moment, such as a job handed the same credential, can make it appear briefly as that process's user; a session that starts then fails to, and the next one starts.

**The supervisor runs as root**, with docker's capabilities cut to those it needs to start a session as another user, no new privileges, and the memory cap above: it shares Colima's VM with any pool here, whose memory budget counts it, so give Colima room for both. Sessions' homes and the repositories' mirrors are kept in two docker volumes in the VM, `chuggy-chat-<digest>-sessions` and `-mirrors`, and each session's log in `~/Library/Logs/chuggy-darwin/`, a file of its own only you can read, which keeps its end once it reaches a cap. A log that cannot be written stops, and the host's log says so once. docker keeps no log of the supervisor. A thread's workspace is kept in the sessions volume across its sessions, the agent's restarts, updates and the VM's restarts, until chuggy names the thread closed; the [core's README](https://github.com/kasofsk/chuggy-common/blob/main/README.md#a-chat-host) says how to inspect or remove one.

It needs Colima's vz VM with virtiofs mounts, Colima's default, and the credential under your home; Docker Desktop and other mount types are untested. The session image must name the users a session runs as, as chuggy's worker image does. `doctor` checks the host's file, runner.json's `chat`, the credential and its directory, docker, the network, the supervisor's container, the memory cap, warning where it is more than the VM has, the host's token, the session image, which it pulls as a run would, and, running that image once as the supervisor runs but with no capability, that root reads the credential through the share as the supervisor will. Where no `run` serves the file, it polls once to learn the image chuggy names. A supervisor's container left running where no service of the host answers refuses every start beside it, and `doctor` names the `docker rm -f` that removes it; a run removes one that has exited. A service that answers what this copy cannot read, such as an older copy mid-update, still holds its supervisor, which `doctor` warns of and never names for removal. `status` says whether the service runs, the settings, the supervisor's phase and image, and its container.

`install-agent` writes its agent as it writes a pool's, named for the file, `~/Library/LaunchAgents/chuggy-darwin.<file less .json>.plist`, which runs `run` beside any pool's agent and logs to `~/Library/Logs/chuggy-darwin/chuggy-darwin.<file less .json>.log`. `run` exits 0 when the plane denies the host, and when a `SIGTERM`, `SIGINT` or `SIGHUP`, such as launchd's stop, ends it, once it has ended its sessions and told chuggy so within launchd's wait for it; and 75 once it has installed a release of itself. launchd restarts it on any exit but 0. While it runs, it keeps the Mac from idle sleep, since a member's chat may come at any time. Registering again replaces the host's registration, and chuggy denies the earlier one, so its agent stops; the command prints the `launchctl kickstart` that restarts it on the new one.

## Tools for your coding agent

```sh
claude mcp add chuggy -- chuggy-darwin mcp --site <origin> --workspace <workspace> --project <project>
```

`mcp` serves a coding agent on this Mac the `chuggy` tools a session pod has, for one project: it reads, drafts, releases, takes and returns tickets, and reads and changes your own agent accounts with `read_usage`, `update_usage_settings`, `retry_paused_agent` and `retire_credential`, merges a ticket's pull request on your word with `merge_pull_request`, and reads and changes the project's connectors with `list_connectors`, `read_connector_history`, `write_connector` and `remove_connector`, a write needing the project's `administer`, under your own sign-in, and decides nothing. Where `CHUGGY_TOKEN` holds an access token made in the project's Settings → Access tokens, `mcp` acts on it in place of the sign-in, for a script no one attends, such as a launchd agent's (set it in the agent's `EnvironmentVariables`); unset or empty, the sign-in is used as below. It takes no pool file. The first call with no sign-in answers with the site's sign-in address for the agent to hand you; the sign-in returns to a page `mcp` holds on `127.0.0.1`, so it is opened in a browser on this Mac. Once you sign in, calls go through, and the token is renewed ahead of its expiry. The renewal token is kept in `~/.config/chuggy/sign-ins`, or `$XDG_CONFIG_HOME/chuggy/sign-ins` where that is set, in a file only you can read, one per site, shared by every chat on the Mac and by chuggy's setup program. The newest access token is kept beside it, so every process on the Mac uses one and renews only as it nears expiry, and a renewal already sent finishes and is stored before `mcp` exits. Where the issuer refuses a renewal, every later answer asking for a sign-in says when and why, until you sign in again.
