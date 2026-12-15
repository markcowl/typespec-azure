# Reusable ARM tools

This branch collects reusable TypeSpec exporter collateral produced while building ARM resource inventory and comparison reports. It intentionally excludes generated reports, report-specific prompts, and unrelated `resolveArmResources` experiments.

Stable branch: <https://github.com/markcowl/typespec-azure/tree/reusable-arm-tools>

## Artifact catalog

| Artifact                                  | Path                                                                                                                                                                                            | Intended use                                                                                                                                                                                                                                                  | Entry points                                                                                                                                                                                                           |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `@azure-tools/typespec-data-exporter`     | [`packages/typespec-data-exporter`](https://github.com/markcowl/typespec-azure/tree/reusable-arm-tools/packages/typespec-data-exporter)                                                         | Build deterministic, typed TypeSpec data exporters with separate extraction, dataset, serialization, and emission stages. Includes CSV, JSON, and YAML serializers, portable source links, and the `ArtifactSerializer<T>` custom serializer extension point. | Package import `@azure-tools/typespec-data-exporter`; APIs include `defineDataExporter`, `runDataExporter`, `createArtifact`, `createCsvSerializer`, `jsonSerializer`, `yamlSerializer`, and `getSourceReference`.     |
| `@azure-tools/typespec-arm-resource-data` | [`packages/typespec-arm-resource-data`](https://github.com/markcowl/typespec-azure/tree/reusable-arm-tools/packages/typespec-arm-resource-data)                                                 | Export deterministic ARM resource and operation datasets from `resolveArmResources`, including canonical resource/operation keys, source links, sorting, and duplicate resource analysis.                                                                     | Package import `@azure-tools/typespec-arm-resource-data`; programmatic APIs include `collectArmResourceData` and `collectResolvedArmResourceData`; TypeSpec emitter name is `@azure-tools/typespec-arm-resource-data`. |
| Exporter contributor instructions         | [`.github/instructions/typespec-data-exporter.instructions.md`](https://github.com/markcowl/typespec-azure/blob/reusable-arm-tools/.github/instructions/typespec-data-exporter.instructions.md) | Guide future exporter work toward typed APIs, deterministic output, explicit serializer registration, portable source links, diagnostics, tests, and documentation.                                                                                           | Automatically scoped to `packages/typespec-data-exporter/**/*` and `packages/typespec-*-data/**/*`.                                                                                                                    |

The package READMEs contain focused API and emitter examples:

- [`@azure-tools/typespec-data-exporter` usage](https://github.com/markcowl/typespec-azure/blob/reusable-arm-tools/packages/typespec-data-exporter/README.md)
- [`@azure-tools/typespec-arm-resource-data` usage](https://github.com/markcowl/typespec-azure/blob/reusable-arm-tools/packages/typespec-arm-resource-data/README.md)

Example emitter configuration:

```yaml
emit:
  - "@azure-tools/typespec-arm-resource-data"
options:
  "@azure-tools/typespec-arm-resource-data":
    format: json
    source-url-template: "https://github.com/org/repo/blob/{revision}/{path}#L{line}"
    source-revision: "<commit>"
```

## Validation

From the repository root, with the repository's `mise` tools installed:

```bash
mise exec -- pnpm -r --filter "@azure-tools/typespec-data-exporter..." --filter "@azure-tools/typespec-arm-resource-data..." build
mise exec -- pnpm -r --filter "@azure-tools/typespec-data-exporter" --filter "@azure-tools/typespec-arm-resource-data" test
mise exec -- pnpm format
mise exec -- pnpm lint
```

## Package feeds

Never install from the public npm registry (`registry.npmjs.org`).

- Default registry for every install: the CFS proxy, `https://packagefeedproxy.microsoft.io/npm/`.
- Newly published `@typespec/*` and `@azure-tools/*` packages can stay quarantined in CFS for a while, so the install fails with `ERR_PNPM_FETCH_404`. Get those packages from the Azure SDK feed, `https://pkgs.dev.azure.com/azure-sdk/public/_packaging/azure-sdk-for-js/npm/registry/`. Scope it to our package scopes rather than setting it as the global registry:

  ```bash
  pnpm install \
    --config.registry=https://packagefeedproxy.microsoft.io/npm/ \
    --config.@typespec:registry=https://pkgs.dev.azure.com/azure-sdk/public/_packaging/azure-sdk-for-js/npm/registry/ \
    --config.@azure-tools:registry=https://pkgs.dev.azure.com/azure-sdk/public/_packaging/azure-sdk-for-js/npm/registry/
  ```

- After installing, run `git diff --stat pnpm-lock.yaml`. Revert any rewritten tarball URLs or integrity hashes for packages you did not mean to change.

## Related repository

Counterpart reusable tooling for Azure REST API specifications: <https://github.com/markcowl/azure-rest-api-specs/tree/reusable-arm-tools>.

## Copilot collateral

This session produced no standalone Copilot skill in this repository. It used the repository's existing `update-resolve-arm-resources` skill, which is not session-produced collateral and is therefore not copied or modified on this branch.
