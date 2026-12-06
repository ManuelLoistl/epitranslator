# EpiTranslator

**Live at [epitranslator.com](https://epitranslator.com).**

EpiTranslator helps disease modelers bring an existing model into the **Pandemic
Simulator** by creating a draft version rewritten into the Pandemic Simulator's
compartmental Python schema
([`model.py`](https://github.com/WHO-Collaboratory/pandemic-simulator-compartment/blob/main/compartment/model.py)). A disease model written in **any language** (R, Python, Julia, C++, Stan, etc.) is pasted or uploaded into EpiTranslator and streamed back for review alongside a **translation report** that flags anything
needing a closer look. The application uses Claude (Opus 5.5 by default, configurable) via the Anthropic API for disease model translation, based on the [WHO-Collaboratory/pandemic-simulator-compartment](https://github.com/WHO-Collaboratory/pandemic-simulator-compartment) documentation instructions, including prompts provided for model translation.

It's a translation *aid*: it does the tedious first pass, but the modeler
reviews, adjusts, and owns the result. There is no automated model validation by
design, the code is shown raw for a modeler to check.

## Using it

At **[epitranslator.com](https://epitranslator.com)**:

1. **Paste or upload** a model on the left. If it spans several files, add
   them all (up to 10) — upload, drag-and-drop, or paste into named blocks; they
   are concatenated into one source. *Include* the model definition and the files
   holding parameter values / initial conditions; *skip* run scripts, plots, and
   tests; export binary data (`.rds`/`.mat`/`.npy`) to text first. (A contact
   matrix mainly conveys age structure. The schema uses built-in Prem 2021
   matrices, not pasted cell values.)
2. Optionally pick a **disease category**, which serves as a disambiguation hint only; it never
   overrides the source.
3. Press **Translate**. The `model.py` streams into the right pane with syntax
   highlighting.
4. Review the **translation report**: an attention banner (parameters not in the source,
   dropped structure, a dynamics-free source) and an audit of every compartment,
   parameter, and intervention, each tagged with its provenance:
   `source` / `converted` / `derived` / `not in source`.
5. Review the generated **`model.md`** — the documentation file that sits next to
   `model.py` in the model's folder — and copy or download it alongside the code.
6. **Copy or download** the `model.py` and `model.md`, make final adjustments and
   take them into the Pandemic Simulator.

### Adding the model to the Pandemic Simulator

A model directory in the simulator holds five files. EpiTranslator produces the
two that are authored — `model.py` and `model.md` — and the simulator's own
tooling generates the rest (`__init__.py`, `main.py`, `example-config.json`).
From a checkout of
[pandemic-simulator-compartment](https://github.com/WHO-Collaboratory/pandemic-simulator-compartment):

1. Scaffold the directory (this creates the boilerplate files):

   ```bash
   python -m compartment.new_model <name> --label "<Label>" --disease-type <DISEASE_TYPE>
   ```

   Use the same `<DISEASE_TYPE>` as `set_model_info()` in the translated
   `model.py`. The scaffold appends `_model`, so `<name>` becomes
   `compartment/models/<name>_model/`.
2. Replace the generated `model.py` and `model.md` with EpiTranslator's output.
3. Generate the example configuration from the model's schema:

   ```bash
   python -m compartment.generate_artifact --model-dir compartment/models/<name>_model \
       --example-config --config-output compartment/models/<name>_model/example-config.json
   ```

4. Run it, then the simulator's smoke tests:

   ```bash
   python -m compartment.models.<name>_model.main --mode local \
       --config_file compartment/models/<name>_model/example-config.json --output_file results/<name>.json
   python -m pytest tests/test_smoke.py -m integration -k <name>_model
   ```

See the simulator's
[model integration guide](https://github.com/WHO-Collaboratory/pandemic-simulator-compartment/blob/main/docs/guides/model-integration-documentation.md)
for naming conventions and the full authoring reference.

The **Schema reference** button (top right) shows the exact target schema.

## The target framework

EpiTranslator translates *into* the **Pandemic Simulator**'s compartmental model
format — the Python `model.py` a modeler authors, from which the simulator
generates its JSON run-config and registries. The repo below, published on the
WHO Collaboratory GitHub account, is
authoritative for how a `model.py` must be structured and what the schema can
(and can't) express:

- **Repository** — [WHO-Collaboratory/pandemic-simulator-compartment](https://github.com/WHO-Collaboratory/pandemic-simulator-compartment)
- **Writing a model** — [docs/DEVELOPING_MODELS.md](https://github.com/WHO-Collaboratory/pandemic-simulator-compartment/blob/main/docs/DEVELOPING_MODELS.md)
- **Interventions** — [docs/INTERVENTIONS.md](https://github.com/WHO-Collaboratory/pandemic-simulator-compartment/blob/main/docs/INTERVENTIONS.md)
- **Contact matrices / age structure** — [docs/CONTACT_MATRICES.md](https://github.com/WHO-Collaboratory/pandemic-simulator-compartment/blob/main/docs/CONTACT_MATRICES.md)
- **The framework code** — the real `Model` base class and parameter schema live in
  [`compartment/model.py`](https://github.com/WHO-Collaboratory/pandemic-simulator-compartment/blob/main/compartment/model.py)
  and [`compartment/parameters.py`](https://github.com/WHO-Collaboratory/pandemic-simulator-compartment/blob/main/compartment/parameters.py).

A translation is only as good as the fit between the source and the schema the
repo defines. When a model carries machinery the compartmental schema can't
express (e.g. an economic layer, agent-based rules, or bespoke intervention
scheduling), the report flags what was approximated or dropped, a cue to review
closely.

## Behind the curtain

The translation is driven by a prompt assembled from three shared components,
kept close to the originals published in the repo's documentation (in
`prompt_assets/`):

| Component | File | What it is |
|---|---|---|
| Instructions | [`prompt_assets/system_prompt.md`](prompt_assets/system_prompt.md) | The translation instructions. |
| Target schema | [`prompt_assets/target_schema.py`](prompt_assets/target_schema.py) | An annotated reference of the framework's `Model`, `ParameterSchemaBuilder`, and `ValueType` — the same schema the app's **Schema reference** shows. |
| Worked examples | [`prompt_assets/examples/`](prompt_assets/examples) | Before/after pairs (`source.<ext>` + `target.py`) — the highest-leverage of the three. |

Any change EpiTranslator makes to those three shared components is recorded in
[`docs/prompt-change-log.md`](docs/prompt-change-log.md), so it is clear where
these prompts differ from the originals in the repo's documentation, and why. Each edited prompt remains and will always remain as close as possible to the Pandemic Simulator's prompt. Only small adjustments necessary to fit the EpiTranslator's automated workflow are done.

On top of that shared core, EpiTranslator adds a few pieces of its own so the
app works end-to-end:

| Addition | Where | What it does |
|---|---|---|
| Multi-file guidance | [`prompt_assets/multi_file_guidance.md`](prompt_assets/multi_file_guidance.md) | Appended to the instructions when more than one file is submitted, telling the model how to reconcile several sources into a single `model.py`. |
| Structure guidance | [`prompt_assets/structure_guidance.md`](prompt_assets/structure_guidance.md) | Appended to the instructions; tells the model to express structure the source actually has — age/demographic groups, Erlang sub-stages, vaccination strata, stochastic dynamics, metapopulation — and to invent nothing the source lacks. |
| Seeding guidance | [`prompt_assets/seeding_guidance.md`](prompt_assets/seeding_guidance.md) | Appended to the instructions; teaches the framework's initial-population seeding contract — the default seeds compartments literally named `S`/`I`, so a model whose compartments are named otherwise must override `get_initial_population()`. |
| File headers | assembly code | When several files are submitted, each is wrapped in a `=== file: <name> ===` header so the model can tell them apart. A single pasted source is passed through unchanged. |
| Disease-category hint | assembly code | When a category is picked, one line (`Disease category hint: …`) is added to the message — used only to disambiguate, never to override what the source says. |
| Report instructions | [`prompt_assets/output_report.md`](prompt_assets/output_report.md) | Drives a **separate, structured** model call that produces the translation report (origin / severity / category and the fidelity notes). |
| Metadata guidance | [`prompt_assets/metadata_guidance.md`](prompt_assets/metadata_guidance.md) | Appended to the instructions; tells the model when to call `set_model_metadata(...)` with provenance the source actually carries, and never to invent it. |
| `model.md` instructions | [`prompt_assets/model_doc.md`](prompt_assets/model_doc.md) | Drives a third model call that writes the `model.md` documentation file the framework reads into the model artifact. |

So the app makes **three** model calls: one streams the bare `model.py` —
regenerated if a draft comes back truncated — a second, structured call driven by
`output_report.md` produces the translation report, so the report can never leak
into the code, and a third produces the `model.md` documentation file (a failure
there is silent — the translation still stands). The first
call's shared prefix — instructions + schema + examples — is cached, so repeat
translations only re-pay for the newly pasted source; the second and third calls
are separate, smaller requests.

---

*Self-hosting: the repo ships a `Dockerfile` bound to `$PORT` (runs on any
container host); the only required variable is `ANTHROPIC_API_KEY`.*
