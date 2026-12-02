# On-demand browser support

 Browser transport, targeted page/composer helpers and launch-safety checks for
 explicitly requested browser support. The original package and command names
 are retained for compatibility. No task lifecycle or external authority is
 provided by this repository.

 Global supervision, account/project discovery, automatic rollover/recovery,
 registration/resume and the historical installer are permanently retired.
 Their entrypoints reject unconditionally. Keep those guards in place; do not
 restore retired units or execute historical checkpoints. Service templates
 are inert source files and are not installed by this package.

 The `doctor` command is an explicitly requested connectivity diagnostic; it
 never claims or resumes a task. Real browser operations require a separately
 authorized session. Profiles, endpoints, chat/session data and checkpoints
 belong in private runtime storage outside this repository.

 Install the package dependencies in your chosen Python environment. Offline
 checks use fake browser objects and temporary storage, without launching a
 browser or contacting ChatGPT:

 ```bash
 PYTHONPATH=src python3 -B -m unittest discover -s tests -v
 ```

## Procedura per agenti

1. **Prepara.** Apri `AGENTS.md` e `project-capsule.yaml` nella radice; verifica con `git status --short --branch` e `git rev-parse HEAD` quale sorgente stai leggendo.
2. **Esegui.** Per un problema di trasporto, verifica configurazione del bridge e compatibilità della versione `websockets` con i test locali. Prima di aprire un browser, identifica superficie e sessione già autorizzate. Verifica una sola operazione richiesta attraverso il bridge on-demand. I comandi storici di supervisione rimangono inattivi e non sono una procedura di recupero.
3. **Valida.** Per una modifica esegui `mv-workflow plan --base origin/<ramo-canonico>` e `mv-workflow check --mapped --base origin/<ramo-canonico>` da quel worktree. Sostituisci `<ramo-canonico>` con il ramo indicato dal progetto. Se il piano segnala un percorso senza verifica, esegui il controllo pertinente definito nella capsula e registra il motivo della scelta. Per una regressione generale usa `mv-workflow check --select test_full`.
4. **Registra.** Registra SHA, comando, exit code e prova osservata. Usa `PASS_LOCAL` per i controlli riusciti su Fedora. Riporta a parte il riscontro operativo eventualmente richiesto e il punto esatto da cui riprendere in caso di blocco.
