# Analyze and Validate Projects via the mtools MCP Server

The `mtools` MCP server is a Quarkus MCP server that exposes the following tools:

| Tool | Description | Parameters |
|------|-------------|------------|
| `quarkit_analyze` | Scan a project for classes, annotations, interfaces, pom dependencies, and properties | `query` (required), `project_path` |
| `quarkit_validate` | Validate a migrated Quarkus project against its Spring source | `target` (required), `source` (required for persistence, service, messaging, ui, all), `validator`, `skipCompile`, `parser`, `strategy`, `transport`, `uiMigrationType` |
| `quarkit_references_list` | List available Spring to Quarkus reference maps (annotation, config, dependency) | none |
| `quarkit_reference_lookup` | Look up migration mappings for a Spring annotation, config property, or dependency | `map` (required), `section`, `key`, `mode` |

## Verify connectivity

Call `tools/list`:
- Expected tools present -> Everything's OK.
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
| `source` | `string` | For `persistence`, `service`, `messaging`, `ui` and `all` | — | Directory path of the original Spring project. |
| `validator` | `string` | No | `all` | Specific validator to run: `project-setup`, `persistence`, `service`, `messaging`, `ui`, or `all`. |
| `skipCompile` | `string` | No | `"false"` | When `"true"` (case-insensitive), skip the build check of the validators. Any other value means the build runs. |
| `parser` | `string` | No | `"treesitter"` | Parser engine to use for source parsing: `treesitter` or `javaparser`. |
| `strategy` | `string` | For `service` | `""` | Migration strategy: `full-quarkus` or `spring-compat`. The tool does not read `migration-spec.yaml`, so pass `decisions.strategy` from it. With `validator: "all"`, the `service` validator only runs when this is set. Any other value returns an error. |
| `transport` | `string` | No | `""` | Messaging transport chosen for the project: `kafka`, `amqp` (RabbitMQ or AMQP 1.0) or `artemis-jms`. Used by the `messaging` validator, which then also checks that the target uses a connector of that transport. The tool does not read `migration-spec.yaml`, so pass `decisions.messaging_transport` from it, unless it is `none`. Any other value returns an error. |
| `uiMigrationType` | `string` | For `ui` | `""` | UI migration path(s) checked by the `ui` validator. Comma-separated when the project mixes view technologies (e.g. `thymeleaf-qute,jsp-qute`). See [UI migration types](#ui-migration-types). With `validator: "all"`, the `ui` validator only runs when this is set. |

### Available validators

| Validator | Checks |
|-----------|--------|
| `project-setup` | `pom.xml` and `src/main/resources/application.properties` exist, no `@SpringBootApplication` / `@EnableAutoConfiguration` / `@SpringBootTest` in Java files, no `org.springframework*` dependencies in `pom.xml`, POM coordinates (`groupId`, `artifactId`, `version`), `quarkus-maven-plugin`, `quarkus-bom` in `dependencyManagement`, standard Maven directories (`src/{main,test}/{java,resources}`), `mvn compile` |
| `persistence` | Entity count, all entities migrated, table names, ID strategy, fields (type, column), relationships (`mappedBy`, collection type), compilation (`mvn compile`, or `gradle compileJava` for Gradle projects) |
| `service` | Needs the `strategy` argument. `full-quarkus`: no Spring DI annotations (`@Service`, `@Component`, `@Repository`, `@Autowired`, `@Value`, `@Qualifier`, `@Scope`), no `ApplicationContext`/`BeanFactory`/`@EventListener`/`@Enable*` imports, no Spring `@Transactional`/`@Scheduled`/`@Async`/`@Configuration`/`@Bean`. `spring-compat`: no `@Primary`/`@Lazy`/`@Profile`/`@Conditional*`, no `@Transactional(propagation = NESTED)` (`readOnly`/`timeout` → `[WARN]`), no `@Scheduled` `fixedDelay` or `cron` + `initialDelay`, `@Bean` only inside `@Configuration`, and `quarkus-spring-di`/`-tx`/`-scheduled` in the build file when used. Both: no `@Async`, no `SpringApplication.run`/`@SpringBootApplication`/`CommandLineRunner`/`ApplicationRunner` leftovers, every source bean has a scoped target class (`[WARN]` if absent), source runner → `@QuarkusMain`/`@TopCommand` (`[WARN]`), scheduled-method count not lower than source, no `javax.annotation.PostConstruct`/`PreDestroy`. Excludes `src/test`. |
| `messaging` | Compares Spring messaging (Kafka, RabbitMQ, JMS) with Quarkus SmallRye Reactive Messaging; the `transport` argument is optional. If the source has no Spring messaging, it reports a single `[PASS]` and skips the other rules. No Spring messaging annotations, imports or dependencies left, no `spring.kafka.*`/`spring.rabbitmq.*`/`spring.activemq.*`/`spring.artemis.*`/`spring.jms.*` properties (`[WARN]`), each Spring broker has its Quarkus connector (RabbitMQ needs `smallrye-rabbitmq`, not AMQP 1.0), every Spring topic/queue/destination is present in the channel configuration, every `@KafkaListener`/`@RabbitListener`/`@JmsListener` maps to an `@Incoming` method, every template/`@SendTo` producer maps to an `@Channel` `Emitter` or `@Outgoing`, message types preserved (`[WARN]`), every channel used in code has connector configuration (`[WARN]` when it relies on connector auto-attachment), no channel used as both incoming and outgoing (`SRMSG00073`), no orphaned configured channel, with `transport` set the target uses a connector of that transport, Kafka consumer group ids preserved in `group.id` (`[WARN]`), `@Incoming` methods that are `@Transactional` or use repositories/REST clients have `@Blocking` (`[WARN]`), destinations that cannot be resolved statically (constants, SpEL, unknown placeholders) to verify manually (`[WARN]`), compilation (`mvn compile`, or `gradle compileJava` for Gradle projects) |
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

**Service validator (strategy is read from `decisions.strategy` in `<target>/migration-spec.yaml` and passed in):**
```json
{
  "target": "<quarkus-directory>",
  "source": "<spring-directory>",
  "validator": "service",
  "strategy": "full-quarkus"
}
```
Use `"spring-compat"` when `decisions.strategy` is `spring-compat`. `strategy` is required: omitting it for `validator: "service"` returns an error, and with `validator: "all"` the `service` validator is skipped with a `[WARN]`.

**UI validator for a project mixing Thymeleaf and JSP views:**
```json
{
  "target": "<quarkus-directory>",
  "source": "<spring-directory>",
  "validator": "ui",
  "uiMigrationType": "thymeleaf-qute,jsp-qute"
}
```

**Messaging validator (`transport` is `decisions.messaging_transport` from `<target>/migration-spec.yaml`; reports a single `[PASS]` when the source has no Spring messaging):**
```json
{
  "target": "<quarkus-directory>",
  "source": "<spring-directory>",
  "validator": "messaging",
  "transport": "kafka"
}
```
Omit `transport` when `decisions.messaging_transport` is `none` or not set.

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

## Reference Lookup (`quarkit_references_list`, `quarkit_reference_lookup`)

The MCP server provides access to Spring to Quarkus reference mappings for annotations, configuration properties, and dependencies.

### List reference maps (`quarkit_references_list`)

Call `quarkit_references_list` to list available reference maps along with their sections and record counts.

### Look up a reference (`quarkit_reference_lookup`)

Call `quarkit_reference_lookup` to look up how a Spring annotation, configuration property, or dependency is migrated to Quarkus.

#### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|:--------:|---------|-------------|
| `map` | `string` | **Yes** | — | Reference map to search: `annotation`, `config`, or `dependency`. |
| `section` | `string` | No | — | Section of the map (e.g. `'Dependency Injection'`). When `key` is omitted, all rows in the section are returned. |
| `key` | `string` | No | — | Spring annotation, property, or dependency to search for (e.g. `'@Primary'`). |
| `mode` | `string` | No | `"full"` | `'full'` returns all fields; `'compat'` returns only `spring`, `quarkus`, and `compat`. |

## Error handling

| Failure | Cause | Action |
|---|---|---|
| "Access denied: path traversal ('..')" | `..` in a path argument | Use a path without `..`. |
| "Access denied: path … is outside the allowed directories" | Path not under `quarkit.allowed-dirs` | Tell the user to relaunch with `-Dquarkit.allowed-dirs=<dir>` as shown in the message. STOP |
| "Unknown validator: '…'" / "Error: unknown validator '…'" | Name not discovered (validators are lowercase, e.g. `all`, `persistence`, `project-setup`, `service`, `messaging`, `ui`) | Use one from the list in the message, or `all`. |
| "Error: source project path is required for the '…' validator" | `source` missing for `persistence`, `service`, `messaging`, `ui` or `all` | Pass the `<source>` path. |
| "Error: UI migration type cannot be empty" / "Error: Invalid UI migration type: '…'" | `uiMigrationType` missing or misspelled for the `ui` validator | Use the values from [UI migration types](#ui-migration-types). |
| "Error: UI migration types '…' and '…' cannot be combined" | A technology given as both migrated to Qute and preserved | Pass only the path that was executed. |
| `[WARN] ui — not run: set uiMigrationType to validate the view layer` | `validator: "all"` without `uiMigrationType` | Expected when the project has no view layer; otherwise call again with `uiMigrationType`. |
| "Error: strategy is required for the 'service' validator" / "Error: unknown strategy '…'" | `strategy` missing or not `full-quarkus` / `spring-compat` | Pass `decisions.strategy` from `<target>/migration-spec.yaml`. |
| `[WARN] service — not run: set strategy to validate the service layer` | `validator: "all"` without `strategy` | Call again with `strategy`. |
| "Error: unknown transport '…'" | `transport` not `kafka` / `amqp` / `artemis-jms` | Pass `decisions.messaging_transport` from `<target>/migration-spec.yaml`, or omit it. |
| `[FAIL] Messaging transport — Transport '…' selected but no matching connector found` | Target does not use the connector of the chosen transport | Migrate to the connector/extension of the chosen transport, or fix `decisions.messaging_transport` if the plan was wrong. |
| "Error: target/source project path does not exist" | Wrong path | Fix the path to point to the correct directory. |
| "Error: query must have at least 2 parts" | Malformed query | Fix the query. |
