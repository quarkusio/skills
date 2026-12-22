---
name: migrate-spring-to-quarkus
description: Migrates Spring Boot applications to Quarkus using a modular, gate-driven approach. 
  Supports Spring compatibility extensions and full Quarkus migration paths. 
  Use when the user wants to migrate, convert, or port a Spring Boot app to Quarkus, mentions "spring to quarkus", 
  "quarkus migration", "replace spring", or asks about migrating "pom.xml", "build.gradle", "Spring MVC", "Spring Data JPA", "Thymeleaf", "@SpringBootApplication".
license: Apache-2.0
metadata:
  author: Quarkus Community - https://github.com/quarkusio/quarkus
---

# Spring Boot to Quarkus Migration

Modular, gate-driven migration of Spring Boot applications to Quarkus.

## Critical Rules

- **Never delete code you cannot migrate.** If you cannot fully migrate a piece of code, leave the original in place with a `// TODO: Migration required — <reason>` comment explaining what needs to change and why. This applies to:
    - Methods, classes, or annotations you don't know how to convert
    - Spring-specific patterns without a clear Quarkus equivalent
    - Configuration or wiring code whose purpose is unclear
      If you must remove code (e.g., a Spring-only base class), document what was removed and why in a `// REMOVED:` comment at the same location.
- **Don't break the build.** Run the compile command in `<target>` after each phase (`cd <target> && ./mvnw clean compile -DskipTests` for Maven, `cd <target> && ./gradlew clean compileJava -x test` for Gradle). Never move to the next phase with a broken build.
- **Source is read-only.** Never modify files in `<source>`. All changes go into `<target>`. The only exception is `<source>/migration-metadata/`, where extraction metadata may be written.
- **Document every decision.** When choosing between migration approaches, explain the trade-off to the user.
- **No silent changes.** Every file modification must be intentional and traceable. If a check fails after a phase, diagnose and fix — don't skip the check or delete the failing code.

## Reference Files

Load the relevant reference file when working on a module:

| Reference | Use during |
|---|---|
| [references/dependency-map.md](references/dependency-map.md) | Build module: dependency and plugin mapping |
| [references/annotation-map.md](references/annotation-map.md) | Service and REST modules: annotation, DI, REST, Data, Security migration |
| [references/config-map.md](references/config-map.md) | Build module: configuration property migration |


## Step 1: Execute Modules

## Instructions

- Execute the instructions of the modules according to the following Decision Gate Table
- **One module at a time, strictly in order.** Load only ONE module file at a time. Do NOT read the next module file until the current module has completed every step of the Execution Protocol (including COMPILE and VALIDATE). Never combine the persistence, service and rest modules in one edit or one command, and never defer a module's validation to a later module.
- Logging is mandatory and uses these exact formats (print them in the chat, in this order, for every module):
  1. Before the module starts: `Module <name> — Gate result: <PASS|SKIP|ALWAYS> and <CONDITION_EVALUATED>`
  2. After COMPILE: `Module <name> — Compile: <OK|FAILED> (<command>)`
  3. After VALIDATE: `Module <name> — Validator: <validator-name> <passed>/<total> passed, <failed> failed, <warnings> warnings` (or `Validator: none` / `Validator: UNAVAILABLE — <reason>`)
  4. At the end: `Module <name> — COMPLETE` (or `SKIPPED — <reason>`)

  Example:
  ```
  Module persistence — Gate result: PASS and @Entity found in Todo.java
  Module persistence — Compile: OK (mvn clean compile -DskipTests)
  Module persistence — Validator: persistence 8/9 passed, 0 failed, 1 warnings
  Module persistence — COMPLETE
  ```
- Every module (including SKIPPED ones) must write `<target>/migration-reports/<module>-report.json` (schema below) before the next module is loaded.
- Create `<target>/migration-metadata/migration-context.json` when the planning module finishes (schema below) and update it after every module.
- If you deviate from any of the above (for example, a tool is unavailable), say so explicitly in the log line and in the module report `notes`.

### Module report and context schemas

`<target>/migration-reports/<module>-report.json`:

```json
{
  "module": "<name>",
  "status": "SUCCESS | SKIPPED | PARTIAL | FAILED",
  "gate_result": "PASS | SKIP | ALWAYS",
  "gate_condition": "<what was evaluated>",
  "timestamp": "<ISO-8601>",
  "compile": { "command": "<cmd>", "result": "OK | FAILED | NOT_APPLICABLE" },
  "validator": { "name": "<validator or none>", "passed": 0, "total": 0, "failed": 0, "warnings": 0, "result": "PASS | FAIL | UNAVAILABLE | NOT_APPLICABLE" },
  "files_changed": ["<path>"],
  "notes": []
}
```

`<target>/migration-metadata/migration-context.json`:

```json
{
  "generatedAt": "<ISO-8601>",
  "sourcePath": "<source>",
  "targetPath": "<target>",
  "completedModules": ["prerequisite", "planning"],
  "currentModule": "<name or null>",
  "moduleReports": { "<module>": "migration-reports/<module>-report.json" }
}
```

### Decision Gate Table

- For each module, evaluate whether it applies by inspecting `<source>`. A module executes only when its gate status is: **PASS**.
- Inspect `<source>` to determine the gate result -- do not rely on blind grep commands; use your understanding of the codebase.

| Module                                        | Gate Check                                                                                                                | Gate Result                                                                              |
|-----------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| [prerequisite](modules/prerequisite/prerequisite.md) | JDK version, build tool (Maven ≥ 3.6 recommended 3.9+ / Gradle ≥ 7 recommended 8.x), container runtime                           | **ALWAYS** — **ABORT** entire migration if any hard check fails; no subsequent module runs |
| [planning](modules/planning/planning.md)      | Prerequisite check passed                                                                                                 | **ALWAYS** — generates `<target>/migration-spec.yaml`                                    |
| [build](modules/build/build.md)               | Spring Boot parent/starters/`spring-boot-maven-plugin` in `pom.xml`, or Spring Boot/`io.spring.dependency-management` plugins in `build.gradle(.kts)` | **PASS** if Spring Boot build markers found; **SKIP** otherwise                          |
| [persistence](modules/code/persistence.md)    | `@Entity`, `JpaRepository`, `CrudRepository`, or `@Repository` in Java sources                                            | **PASS** if JPA/persistence annotations found; **SKIP** otherwise                        |
| [service](modules/code/service.md)            | `@Service`, `@Component`, `@Autowired`, `@Configuration`, `@Bean`, `@Scheduled`, `@Async`, `@Transactional`, `@Value`, `CommandLineRunner`, `ApplicationRunner`, or `@SpringBootApplication` in Java sources | **PASS** if any found; **SKIP** otherwise |
| [rest](modules/code/rest.md)                  | `@Controller`, `@RestController`, `@RequestMapping`, `@GetMapping`, `@PostMapping`, `@PutMapping`, or `@DeleteMapping` in Java sources | **PASS** if any found; **SKIP** otherwise |
| [messaging](modules/code/messaging.md)        | `@KafkaListener`, `@RabbitListener`, `@JmsListener`, `@SendTo`, `@EnableKafka`, `@EnableRabbit`, `KafkaTemplate`, `RabbitTemplate`, or `JmsTemplate` in Java sources | **PASS** if any found; **SKIP** otherwise                                                |
| [frontend](modules/frontend/frontend.md)      | Thymeleaf/JSP templates in `templates/` or `webapp/`, static resources in `static/`, JSF XHTML files in `webapp/` or `META-INF/resources/`, FreeMarker templates (`.ftl`, `.ftlh`, `.ftlx`), `freemarker.*` imports, or `FreeMarkerConfigurer` bean | **PASS** if view layer found; **SKIP** otherwise                                         |
| [testing](modules/testing/testing.md)         | Spring test annotations in test sources (`@SpringBootTest`, `@WebMvcTest`, `@MockBean`)                                   | **PASS** if Spring tests found; **SKIP** otherwise                                       |
| [cleanup](modules/cleanup/cleanup.md)         | Leftover Spring artifacts after all other modules                                                                          | **ALWAYS** -- runs after all other modules                                                |

### Execution Protocol

```
STEP 0 — PREREQUISITE GATE (mandatory, runs before everything else)
  1. LOAD modules/prerequisite/prerequisite.md and execute all checks
  2. IF prerequisite gate == FAIL
       → log "Migration aborted — prerequisite gate failed: <failing check(s)>"
       → STOP immediately. Do not evaluate or execute any further module.
  3. IF prerequisite gate == PASS (warnings are allowed)
       → log "Prerequisite gate: PASS — proceeding with migration"
       → continue to the module loop below

FOR module IN [planning, build, persistence, service, rest, messaging, frontend, testing, cleanup]:
  (strictly sequential — do not LOAD module N+1 until module N reached step 8)

  1. EVALUATE — inspect <source> for the gate condition; log the "Gate result" line
  2. DECIDE
     IF gate == ALWAYS → proceed to step 3
     IF gate == PASS   → proceed to step 3
     IF gate == SKIP   → log "Module {name}: SKIPPED — {reason}", write the report (step 7), continue
  3. LOAD — read ONLY this module's file and its relevant reference files
  4. EXECUTE — read from <source>, write to <target>. Follow the module instructions, adapting to the chosen strategy
  5. COMPILE — run the compile command in <target> (`cd <target> && ./mvnw clean compile -DskipTests` for Maven, `cd <target> && ./gradlew clean compileJava -x test` for Gradle). If no wrapper exists, use `mvn` / `gradle` and log that fact.
     Fails → load [modules/compile-fix.md](modules/compile-fix.md) and follow the retry procedure.
             If compile-fix reports MANUAL_REVIEW_REQUIRED (unresolved errors after 3 retries),
             ask the user whether to continue with the next module or stop the migration.
  6. VALIDATE — run the module's validator NOW, before leaving the module (see Validator Table).
     Any [FAIL] → fix it, re-run COMPILE and VALIDATE. Do not proceed with [FAIL] items open.
     Tool unavailable → log "Validator: UNAVAILABLE — <reason>" and continue.
  7. REPORT — write <target>/migration-reports/<module>-report.json and update
     <target>/migration-metadata/migration-context.json
  8. LOG — print the "COMPLETE" line and mark the checkbox as done
```

### Validator Table

Validators come from the `quarkit_validate` tool of the `mtools` MCP server (see [references/mtools-mcp.md](references/mtools-mcp.md)). Call each one in the VALIDATE step of its own module, never batched later. Pass `skipCompile: "false"` unless the module's COMPILE step has just succeeded.

| Module | `validator` argument | Extra arguments |
|---|---|---|
| build | none (`project-setup` is run by cleanup via `all`; it fails while Spring code is still present) | — |
| persistence | `persistence` | — |
| service | `service` | `strategy` = `decisions.strategy` from `<target>/migration-spec.yaml` |
| rest | none | — |
| messaging | `messaging` | `transport` = `decisions.messaging_transport` from `<target>/migration-spec.yaml` (omit when `none` or not set) |
| frontend | `ui` | `uiMigrationType` per [references/mtools-mcp.md](references/mtools-mcp.md) |
| testing | none | — |
| cleanup | `all` | `strategy` as above; `uiMigrationType` only if a view layer was migrated |

Always pass `source=<source>` and `target=<target>`.

### Running Individual Modules

To run a single module outside the full migration flow, read all the files in the module folder directly:

- "Read `modules/build/build.md` and execute it"
- "Run only the frontend module"
- "Re-run the cleanup module"

The module will use the current `<source>` and `<target>` paths and the chosen strategy (if already decided). If no strategy has been chosen, the module will ask.

## Pre-Verification Self-Check

Before Step 2, confirm for every module in the loop:

- [ ] A `Module <name> — Gate result: ...` log line was printed
- [ ] `<target>/migration-reports/<module>-report.json` exists
- [ ] Compile result is recorded (OK, or NOT_APPLICABLE with a reason)
- [ ] Validator result is recorded (for modules in the Validator Table), with no open [FAIL] items
- [ ] `<target>/migration-metadata/migration-context.json` lists the module in `completedModules`

If anything is missing, go back and run the missing step for that module now, and note the late execution in that module's report `notes`. Do not start Step 2 until this list is fully ticked.

## Step 2: Verify the Migration

All verification checks run against `<target>`. Run each check in order. A check fails = stop and fix before continuing.

| # | Check | Command (run in `<target>`) | Pass criteria |
|---|-------|---------|---------------|
| 1 | **Builds** | `cd <target> && ./mvnw clean package -DskipTests` / `cd <target> && ./gradlew clean build -x test` | Exit code 0, no compilation errors |
| 2 | **No Spring deps** | Search `<target>` build file for `org.springframework` | Zero Spring deps (except Spring compat extensions if using that strategy) |
| 3 | **Has Quarkus** | Search `<target>` build file for `io.quarkus` | Quarkus BOM and at least one extension present |
| 4 | **Tests pass** | `cd <target> && ./mvnw test` / `cd <target> && ./gradlew test` | All tests pass using `@QuarkusTest` |
| 5 | **Starts up** | `cd <target> && ./mvnw quarkus:dev` / `cd <target> && ./gradlew quarkusDev` | App starts, `curl http://localhost:8080/q/health` returns UP |
| 6 | **No leftover templates** | Search `<target>` for Thymeleaf/JSP references | None remaining (unless intentionally kept) |

## Step 3: Reporting

After verification completes, run the [reporting](modules/reporting/reporting.md) module. It reads the verification results and all per-module data to produce:

- `<target>/migration-metadata/execution-metadata.json` -- agent, model, tokens, cost, timing, verification results
- `<target>/migration-summary.md` -- full 13-section migration report

The reporting module must run **after** verification so that it can include check results and record an accurate `finished_at` timestamp.

### Console Summary

After the reporting module completes, present the following directly to the user so they get an immediate overview without opening the generated files.

Answer each question honestly:

1. **What migrated cleanly?** Patterns that mapped 1:1.
2. **What required manual judgment?** Non-obvious decisions made.
3. **What was left as TODO?** Every `// TODO: Migration required` comment and why.
4. **Was any code removed?** What, where, justification. Flag runtime risks.
5. **What checks failed initially?** Failures from verification and how you fixed them.
6. **What's missing from the skill references?** Mappings you had to figure out.

Then present the review as a structured report:

```
## Migration Report: [app-name]

### Summary
- Source: [source directory path]
- Target: [target directory path]
- Strategy: [Full Migration / Spring Compatibility]
- Agent: [AI agent name - e.g claude, pi, opencode, gemini, etc]
- Model: [model name — e.g. claude-sonnet-4-6, check system context]
- Modules completed: [X/10]
- Checks passed: [X/6]
- Token usage: [input tokens / output tokens — check session stats]
- Estimated cost: [~$X.XX — token counts × per-model pricing from anthropic.com/pricing]

### Changes by Module
| Module | Files changed | Key changes |
|--------|--------------|-------------|
| build | pom.xml or build.gradle(.kts), application.properties | ... |
| service | ... | ... |
| rest | ... | ... |
| frontend | ... | ... |
| testing | ... | ... |

### Validation Results
| Check | Result | Notes |
|-------|--------|-------|
| Builds | PASS/FAIL | |
| No Spring deps | PASS/FAIL | |
| Has Quarkus | PASS/FAIL | |
| Tests pass | PASS/FAIL | |
| Starts up | PASS/FAIL | |
| No leftover templates | PASS/FAIL | |

### Unmigrated Code (TODOs)
| File | Line | What | Why not migrated |
|------|------|------|-----------------|

### Removed Code
| File | What was removed | Justification |
|------|-----------------|---------------|

### Skill Improvement Suggestions
- [Any missing mappings, unclear instructions, or edge cases discovered]
```

