# Analyze and Validate Projects via the mtools MCP Server

The `mtools` MCP server is a Quarkus MCP server that exposes the following tools:

| Tool | Description | Parameters |
|------|-------------|------------|
| `quarkit_analyze` | Scan a project for classes, annotations, interfaces, pom dependencies, and properties | `query` (required), `project_path` |
| `quarkit_validate` | Validate a migrated Quarkus project against its Spring source | `target` (required), `source`, `validator`, `skipCompile`, `parser`, `uiMigrationType` |

## Verify connectivity

Call `tools/list`:
- Both tools present -> Everything's OK.
- Cannot connect -> "Cannot connect to the mtools MCP server. Make sure it is running." STOP
- A tool is missing -> report the missing tool name. STOP

## Analyze application (`quarkit_analyze`)

Call the `quarkit_analyze` MCP tool to scan a project and list its classes, interfaces, annotations, Maven dependencies, and properties.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|:--------:|---------|-------------|
| `query` | `string` | **Yes** | — | Semicolon-separated list of query expressions (e.g. `java class all;pom dependency all`). |
| `project_path` | `string` | No | `.` | Directory path where the project to analyze is located. |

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

## Validate migration (`quarkit_validate`)

Call the `quarkit_validate` MCP tool to check a migrated Quarkus project against the original Spring project.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|:--------:|---------|-------------|
| `target` | `string` | **Yes** | — | Directory path of the migrated Quarkus project. |
| `source` | `string` | For `persistence`, `ui` and `all` | — | Directory path of the original Spring project. |
| `validator` | `string` | No | `all` | Specific validator to run: `project-setup`, `persistence`, `ui`, or `all`. |
| `skipCompile` | `string` | No | `"false"` | When `"true"` (case-insensitive), skip the build check of the validators. Any other value means the build runs. |
| `parser` | `string` | No | `"treesitter"` | Parser engine to use for source parsing: `treesitter` or `javaparser`. |
| `uiMigrationType` | `string` | For `ui` | `""` | UI migration path(s) checked by the `ui` validator. Comma-separated when the project mixes view technologies (e.g. `thymeleaf-qute,jsp-qute`). See [UI migration types](#ui-migration-types). With `validator: "all"`, the `ui` validator only runs when this is set. |

### Available validators

| Validator | Checks |
|-----------|--------|
| `project-setup` | `pom.xml` and `src/main/resources/application.properties` exist, no `@SpringBootApplication` / `@EnableAutoConfiguration` / `@SpringBootTest` in Java files, no `org.springframework*` dependencies in `pom.xml`, POM coordinates (`groupId`, `artifactId`, `version`), `quarkus-maven-plugin`, `quarkus-bom` in `dependencyManagement`, standard Maven directories (`src/{main,test}/{java,resources}`), `mvn compile` |
| `persistence` | Entity count, all entities migrated, table names, ID strategy, fields (type, column), relationships (`mappedBy`, collection type), compilation (`mvn compile`, or `gradle compileJava` for Gradle projects) |
| `ui` | View layer migration for the given `uiMigrationType`: static resources in `META-INF/resources/`, no Spring CSRF tokens, legacy view technology files, tags, expressions, dependencies and Java classes removed, Qute setup (`quarkus-rest-qute`, templates in `src/main/resources/templates/`, `@CheckedTemplate` template locations, `@MessageBundle` for `{msg:...}`, JAX-RS `@Path` resources) or FreeMarker/MyFaces setup, source/target view parity, Quarkus build (`mvn clean package`, or `gradle clean build` for Gradle projects, which validates templates at build time) |
| `all` | Run all available validators along with their checks. |

### UI migration types

Pick the `uiMigrationType` value from the view technology detected in `<source>` and the `decisions.view_layer` value in `<target>/migration-spec.yaml`:

| View technology in `<source>` | `decisions.view_layer` | `uiMigrationType` |
|---|---|---|
| Thymeleaf | `qute` | `thymeleaf-qute` |
| JSP | `qute` | `jsp-qute` |
| FreeMarker | `qute` | `freemarker-qute` |
| FreeMarker | `freemarker` | `freemarker-quarkus` |
| JSF | `qute` | `jsf-qute` |
| JSF | `myfaces` | `jsf-myfaces` |

When `decisions.view_layer` is not set, use the sub-module that was executed: e.g. [freemarker-quarkus.md](../modules/frontend/freemarker-quarkus.md) → `freemarker-quarkus`, [jsf-myfaces.md](../modules/frontend/jsf-myfaces.md) → `jsf-myfaces`.

A technology is either migrated to Qute or preserved, so `freemarker-qute` cannot be combined with `freemarker-quarkus`, nor `jsf-qute` with `jsf-myfaces`.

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

**UI validator for a project mixing Thymeleaf and JSP views:**
```json
{
  "target": "<quarkus-directory>",
  "source": "<spring-directory>",
  "validator": "ui",
  "uiMigrationType": "thymeleaf-qute,jsp-qute"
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

When several UI migration types are validated, the rules specific to one type are suffixed with it, e.g. `no_jsp_files (jsp-qute)`.

## Error handling

| Failure | Cause | Action |
|---|---|---|
| "Access denied: path traversal ('..')" | `..` in a path argument | Use a path without `..`. |
| "Access denied: path … is outside the allowed directories" | Path not under `quarkit.allowed-dirs` | Tell the user to relaunch with `-Dquarkit.allowed-dirs=<dir>` as shown in the message. STOP |
| "Unknown validator: '…'" / "Error: unknown validator '…'" | Name not discovered (validators are lowercase, e.g. `all`, `persistence`, `project-setup`, `ui`) | Use one from the list in the message, or `all`. |
| "Error: source project path is required for the '…' validator" | `source` missing for `persistence`, `ui` or `all` | Pass the `<source>` path. |
| "Error: UI migration type cannot be empty" / "Error: Invalid UI migration type: '…'" | `uiMigrationType` missing or misspelled for the `ui` validator | Use the values from [UI migration types](#ui-migration-types). |
| "Error: UI migration types '…' and '…' cannot be combined" | A technology given as both migrated to Qute and preserved | Pass only the path that was executed. |
| `[WARN] ui — not run: set uiMigrationType to validate the view layer` | `validator: "all"` without `uiMigrationType` | Expected when the project has no view layer; otherwise call again with `uiMigrationType`. |
| "Error: target/source project path does not exist" | Wrong path | Fix the path to point to the correct directory. |
| "Error: query must have at least 2 parts" | Malformed query | Fix the query. |
