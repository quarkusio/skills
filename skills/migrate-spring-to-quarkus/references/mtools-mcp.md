# Analyze and Validate Projects via the mtools MCP Server

The `mtools` MCP server is a Quarkus MCP server that exposes the following tools:

| Tool | Description | Parameters |
|------|-------------|------------|
| `quarkit_analyze` | Scan a project for classes, annotations, interfaces, pom dependencies, and properties | `query` (required), `project_path`, `output_path`, `report_type` |
| `quarkit_validate` | Validate a migrated Quarkus project against its Spring source | `target` (required), `source` (required), `validator`, `skipCompile`, `parser` |

## Verify connectivity

Call `tools/list`:
- Both tools present -> Everything's OK.
- Cannot connect -> "Cannot connect to the mtools MCP server. Make sure it is running."
- A tool is missing -> report the missing tool name.

In the last two cases, do not stop the migration: follow the fallback of the module that needs the tool.

## Analyze application (`quarkit_analyze`)

Call the `quarkit_analyze` MCP tool to scan a project and list its classes, interfaces, annotations, Maven dependencies, and properties.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|:--------:|---------|-------------|
| `query` | `string` | **Yes** | — | Semicolon-separated list of query expressions (e.g. `java class all;pom dependency all`), or the name of a plan packaged with the server (e.g. `spring-quarkus-planning.yml`). |
| `project_path` | `string` | No | `.` | Directory path where the project to analyze is located. |
| `output_path` | `string` | No | `<project_path>/quarkit-analyze.json` | Path of the JSON report saved by the server. |
| `report_type` | `string` | No | `json` | Use `migration-spec` to also write `migration-spec.yaml` next to `output_path`. See [Write `migration-spec.yaml`](#write-migration-specyaml). |

### Query syntax

Query format: `<fileType> <symbol> <operation>`. The operation must be `all`.
`properties all` and `html all` have no symbol (two parts only).

| Query | Scope / Target |
|-------|----------------|
| `java class all` | All Java classes |
| `java interface all` | All Java interfaces |
| `java annotation all` | All Java annotations |
| `java import all` | All Java import statements |
| `pom dependency all` | Maven `pom.xml` dependencies |
| `properties all` | `*.properties` files located directly in `src/{main,test}/resources/` (no symbol) |
| `html all` | `*.html` / `*.htm` files under `src/{main,test}/resources/**` (no symbol) |

### Example invocations

**Targeted query (current directory):**
```json
{
  "query": "pom dependency all"
}
```

**Full scan with explicit project path:**
```json
{
  "project_path": "<path>",
  "query": "java class all;java interface all;java annotation all;pom dependency all;properties all"
}
```

If we require only specific information (e.g. "list the dependencies"), send only the matching queries.

### Output format

On a successful invocation, the results will be in the following format:

```
Total: <N> match(es) across <M> query(ies)

## Query: <query>
Found <X> match(es):
<one match per line, as returned by the tool>
```

> NOTE: A query without results is reported as "No matches found".

### Write `migration-spec.yaml`

The [planning module](../modules/planning/planning.md) uses this call to get the facts about the source project.
It needs a quarkit version with `report_type: migration-spec` ([snowdrop/quarkit#503](https://github.com/snowdrop/quarkit/pull/503)).

```json
{
  "query": "spring-quarkus-planning.yml",
  "project_path": "<target>",
  "output_path": "<target>/quarkit-analyze.json",
  "report_type": "migration-spec"
}
```

`spring-quarkus-planning.yml` is a plan packaged with the server: give only its name, without a path.
The server writes `<target>/migration-spec.yaml` with these fields:

| Section | Fields |
|---|---|
| `source_technology` | `spring_boot_version`, `java_version`, `build_tool` |
| `detected_features` | `spring_web`, `spring_data_jpa`, `spring_security`, `spring_kafka`, `spring_rabbitmq`, `spring_jms`, `spring_scheduled`, `spring_cache` |
| `metadata` | `complexity` |

- `detected_features.view_layer` is not written: detect it manually.
- When the file exists, only these fields change. The other fields are kept, but the comments are lost.
- A version that cannot be found is written as `unknown`.
- A field without a value is not written. The reason is in the `warnings` of the JSON report, not in the response.

On success, the response is a summary that starts with `status: FOUND`, and `outputPath` lists the two files.
When there is nothing to write, the response is an error and `migration-spec.yaml` does not change:

```
Nothing written to '<target>/migration-spec.yaml': <reason>. The JSON analyze report has been saved to the file: <target>/quarkit-analyze.json
```

The planning module says what to do for each error.

## Validate migration (`quarkit_validate`)

Call the `quarkit_validate` MCP tool to check a migrated Quarkus project against the original Spring project.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|:--------:|---------|-------------|
| `target` | `string` | **Yes** | — | Directory path of the migrated Quarkus project. |
| `source` | `string` | **Yes** | — | Directory path of the original Spring project. |
| `validator` | `string` | No | `all` | Specific validator to run: `project-setup`, `persistence`, or `all`. |
| `skipCompile` | `string` | No | `"false"` | When `"true"` (case-insensitive), skip `mvn compile` during validation checks. Any other value means compile is not skipped. |
| `parser` | `string` | No | `"treesitter"` | Parser engine to use for source parsing: `treesitter` or `javaparser`. |

### Available validators

| Validator | Checks |
|-----------|--------|
| `project-setup` | `pom.xml` and `src/main/resources/application.properties` exist, no `@SpringBootApplication` / `@EnableAutoConfiguration` / `@SpringBootTest` in Java files, no `org.springframework*` dependencies in `pom.xml`, POM coordinates (`groupId`, `artifactId`, `version`), `quarkus-maven-plugin`, `quarkus-bom` in `dependencyManagement`, standard Maven directories (`src/{main,test}/{java,resources}`), `mvn compile` |
| `persistence` | Entity count, all entities migrated, table names, ID strategy, fields (type, column), relationships (`mappedBy`, collection type), `mvn compile` |
| `all` | Run all available validators along with their checks. |

### Example invocations

**Full validation (default settings):**
```json
{
  "target": "<quarkus-directory>",
  "source": "<spring-directory>",
  "validator": "all",
  "skipCompile": "false",
  "parser": "treesitter"
}
```

**Targeted validator (skipping compile):**
```json
{
  "target": "<quarkus-directory>",
  "source": "<spring-directory>",
  "validator": "persistence",
  "skipCompile": "true"
}
```

### Output format

On a successful invocation, the results will be in the following format:

```
## <validator name>
Status: <overall status>
Rules: <total> total | <passed> passed | <failed> failed | <warnings> warnings

- [PASS] <rule> — <evidence>
- [FAIL] <rule> — <evidence>
- [WARN] <rule> — <evidence>
```

## Error handling

| Failure | Cause | Action |
|---|---|---|
| "Access denied: path traversal ('..')" | `..` in a path argument | Use a path without `..`. |
| "Access denied: path … is outside the allowed directories" | Path not under `quarkit.allowed-dirs` | Tell the user to relaunch with `-Dquarkit.allowed-dirs=<dir>` as shown in the message. Do not stop the migration: follow the fallback of the module that made the call. |
| "Unknown validator: '…'" / "Error: unknown validator '…'" | Name not discovered (validators are lowercase, e.g. `all`, `persistence`, `project-setup`) | Use one from the list in the message, or `all`. |
| "Error: target/source project path does not exist" | Wrong path | Fix the path to point to the correct directory. |
| "Error: query must have at least 2 parts" | Malformed query | Fix the query. |
| "Nothing written to '…/migration-spec.yaml'" | No value for `migration-spec.yaml`, e.g. the project does not meet the precondition of the plan | Follow Step 1 of the [planning module](../modules/planning/planning.md). |
| "Invalid report_type 'migration-spec'" | The quarkit version is too old | Update quarkit, or use the fallback of the planning module. |
