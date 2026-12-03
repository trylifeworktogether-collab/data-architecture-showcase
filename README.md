# Alex Zheng — Systems in Motion

An interactive data architecture showcase built with self-contained HTML, CSS, JavaScript and SVG.

## Explore seven systems

- Enterprise GCP data platform
- CI/CD: from commit to production
- Staged migration and modernization
- Complex dbt project: DAG, Slim CI and incremental strategy
- Dataform analytics delivery
- Dataflow streaming and late-event handling
- Enterprise RAG: indexing, retrieval and evidence checks

Explore components, architectural trade-offs, execution phases, illustrative code, and failure paths. All execution traces, metrics and cloud interactions are simulated. These reference designs are not exact reconstructions of employer systems; experience notes distinguish resume-derived context from illustrative implementation details.

## Run locally

Open `index.html` in a browser. No installation, cloud credentials or backend services are required.

## GitHub Pages

Publish the `main` branch from `/ (root)` under **Settings → Pages → Deploy from a branch**. The `.nojekyll` marker serves the static site without Jekyll processing.

Commit an updated `index.html` to `main` to publish changes. Keep `.nojekyll` at the root. Scene links use URL fragments, such as `#dbt`, `#dataform`, `#dataflow`, and `#rag`.

## Content provenance

The architecture layouts and code excerpts demonstrate engineering approaches. They are not complete executable cloud projects. Replace illustrative content with sanitized, shareable project evidence before claiming a specific production implementation or outcome.