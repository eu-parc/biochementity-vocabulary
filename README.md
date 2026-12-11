## Biochementity Vocabulary Dropbox to Nanopublication Template

This repository implements a staged vocabulary workflow for biochementities:

## The vocabulary as RDF

The whole Biochemical and Chemical Entity Vocabulary is available as one Turtle file: <https://eu-parc.github.io/biochementity-vocabulary/vocabulary.ttl>. It holds the vocabulary's metadata (description, licence, publisher, repository, keywords, preferred prefix and namespace) and every approved term as Nanodash shows it, each as stated in its current nanopublication.

The `pages.yaml` workflow builds it from the nanopub network with [`scripts/export_vocabulary_rdf.py`](scripts/export_vocabulary_rdf.py), on every push to `main` and weekly, and publishes it with the GitHub Pages site. To build it locally: `uv run --no-project --with rdflib python scripts/export_vocabulary_rdf.py biochem --output vocabulary.ttl`.

## Proposing a new biochementity

1. All new biochementity info can be added to one or more `*.yaml` files following this structure. This is a minimal example for such a `*.yaml`. The full contract is the json-schema in [schema/dropbox-biochementity.schema.json](schema/dropbox-biochementity.schema.json), with a worked example in [schema/dropbox-biochementity.example.yaml](schema/dropbox-biochementity.example.yaml).

```yaml
# Optional file-level default suggester (ORCID); applied to entries without their own.
suggester: https://orcid.org/0000-0002-1825-0097
biochementity_subclasses:
- id: environmentalbiochementity
  name: "environmental biochementity"
  description: All abiotic environmental compartments in which chemicals can be measured
  parent_biochementities:
    - https://w3id.org/peh/terms/BioChemEntity
  group_labels:
    - 'pesticides'
- id: bioticbiochementity
  name: "biotic biochementity"
  description: All biological organisms and their tissues
  parent_biochementities:
    - https://w3id.org/peh/terms/BioChemEntity
```
Note that the identifier field does not need to be provided; identifiers are minted on the fly.

The optional `suggester` field (an ORCID) records who proposed the term; it becomes the `prov:wasAttributedTo` provenance of the resulting nanopublication. Set it once at the top of the file as a default, or per entry to override.

### Field reference

| Field | Required | Description |
| --- | --- | --- |
| `name` | Yes | Human-readable label for the biochementity. |
| `id` | No | Identifier for the term. Leave this out for new terms unless you are replacing an existing term. |
| `description` | No | Free-text description of the `BioChemEntity`. |
| `group_labels` | No | Free-text labels for grouping biochementities, such as `pesticides` or `PFAS`. Ideally, reuse existing labels. |
| `context_aliases` | No | Context-specific aliases for a property. Each item has `property_name`, `context`, and `alias`; `context` must be an institute or project identifier, such as a ROR URL. |
| `has_role` | No | Identifier of a chemical role, such as `https://identifiers.org/CHEBI:25944` for pesticides. |
| `is_metabolite_of` | No | Identifier of another `BioChemEntity` of which this entity is a metabolite. |
| `is_isomer_of` | No | Identifier of another `BioChemEntity` of which this entity is an isomer. |
| `parent_biochementities` | No | List of identifiers for `BioChemEntities` this `BioChemEntity` is a subset or element of. For example, 2-methyl furan is itself a furan. This list should always include `https://w3id.org/peh/terms/BioChemEntity`. |
| `exact_matches` | No | List of identifiers for already published chemicals that are identical to the term defined here. |

Use `context_aliases` when a particular institute or project uses a local alias for a property value:

```yaml
context_aliases:
  - property_name: short_name
    context: https://ror.org/04gq0w522
    alias: omc
```

In this example, `omc` is an alias for the `short_name` value in the context of the institute identified by `https://ror.org/04gq0w522`.

2. Open a PR with these `*.yaml` files added to the dropbox.

## Under the hood

1. New YAML vocab files are dropped into `dropbox/`.
2. Processing converts them into transient RDF assertions under `build/`.
3. The minted combined YAML file is copied to `archive/` with a ULID suffix to avoid overwriting earlier submissions, and processed source YAML files are removed from `dropbox/`.
4. Publishing creates nanopublications from the transient assertions.
5. Publishing also writes a timestamped term-to-nanopub redirect mapping into `redirect/`.
6. Successfully published nanopublications are written to `published/`.

## Folder Semantics

- `dropbox/`: incoming YAML vocabulary files
- `archive/`: processed combined YAML files with minted identifiers and ULID-labeled filenames
- `redirect/`: timestamped term identifier to nanopub identifier mappings produced during publishing
- `published/`: assertions already published as nanopublications
- `build/`: transient build artifacts

## Local Usage

Install dependencies:

```bash
uv sync
```

Download a tagged `peh.yaml` snapshot into `schema/`:

```bash
make fetch-peh-schema
```

Override the upstream tag when you want a different schema release:

```bash
make fetch-peh-schema PEH_SCHEMA_TAG=v0.4.0
```

Process incoming YAML from `dropbox/`:

```bash
make pipeline
```

Dry-run publish (no move to `published/`):

```bash
make publish-pipeline DRY=--dry-run
```

Real publish (requires nanopub credentials in environment):

```bash
export NANOPUB_PRIVATE_KEY=...
export NANOPUB_PUBLIC_KEY=...
export INTRO_NANOPUB_URI=...
make publish-pipeline
```

Each publish run writes a uniquely named redirect mapping file such as
`redirect/term-to-nanopub_20260424T120102Z.tsv`.

End-to-end local smoke test:

```bash
make test-flow
```

## GitHub Workflows

- `publish.yaml`: validates proposals and publishes nanopublications on:
  - pull requests with `dropbox/**` changes (test publish),
  - pushes to `main` with `dropbox/**` changes (production),
  - manual `workflow_dispatch` runs (`dry-run`, `test-publish`, or `production`).

In production mode, processed source YAML files are archived, published nanopublications are committed under `published/`, and the redirect mapping is committed from `redirect/`.
