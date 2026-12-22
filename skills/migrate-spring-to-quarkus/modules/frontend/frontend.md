# Module: Frontend / View Layer

Migrate templates, static assets, and view-related code from Spring to Quarkus.

Load [references/dependency-map.md](../../references/dependency-map.md) before starting.

All files to transform are in `<target>` (already copied there by the build module). Do not modify `<source>`.

Read `<target>/migration-spec.yaml` at module start if it exists:
- If `decisions.view_layer == 'none'`: Skip frontend migration.
- If `decisions.view_layer` is `qute`, `myfaces`, or `freemarker`: Proceed with the steps below.

## Instructions

### Step 1: Detect View Technologies in `<source>`

Inspect `<source>` to determine which view technologies are present:

| Technology | Detection Check in `<source>` | Sub-module to Load |
|---|---|---|
| **Thymeleaf** | `.html` in `src/main/resources/templates/` with `th:*` attributes, or `spring-boot-starter-thymeleaf` in build file | [thymeleaf.md](thymeleaf.md) |
| **JSP** | `.jsp` / `.jspx` in `src/main/webapp/` or `src/main/resources/META-INF/resources/`, `jstl`, or `tomcat-embed-jasper` in build file | [jsp.md](jsp.md) |
| **FreeMarker** | `.ftl` / `.ftlh` / `.ftlx` in `src/main/resources/templates/`, `freemarker.*` imports, `FreeMarkerConfigurer` bean, or `spring-boot-starter-freemarker` | [freemarker.md](freemarker.md) |
| **JSF** | `.xhtml` in `src/main/webapp/` or `src/main/resources/META-INF/resources/`, `faces-config.xml`, `@ManagedBean`, `@FacesConverter`, `@FacesValidator`, `@ViewScoped` | [jsf.md](jsf.md) |

Multiple technologies may be present in the same project. If so, execute the relevant sub-modules in sequence.

### Step 2: Move Static Resources

Move static assets from Spring Boot locations to Quarkus `META-INF/resources`:

```
# BEFORE (Spring Boot / Java EE)
src/main/resources/static/css/style.css
src/main/resources/static/js/app.js
src/main/webapp/images/logo.png

# AFTER (Quarkus)
src/main/resources/META-INF/resources/css/style.css
src/main/resources/META-INF/resources/js/app.js
src/main/resources/META-INF/resources/images/logo.png
```

### Step 3: Remove CSRF Tokens

Quarkus does not use Spring Security's CSRF mechanism in templates. Remove these from HTML and JavaScript:

```html
<!-- DELETE from HTML: -->
<meta name="_csrf" th:content="${_csrf.token}"/>
<meta name="_csrf_header" th:content="${_csrf.headerName}"/>
<input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}"/>
```

```javascript
// DELETE from JS:
const token = document.querySelector('meta[name="_csrf"]')?.content;
const header = document.querySelector('meta[name="_csrf_header"]')?.content;
```

If the application requires CSRF protection in Quarkus, use `quarkus-rest-csrf`.

### Step 4: Execute Technology Guides

Execute each detected sub-module guide (`thymeleaf.md`, `jsp.md`, `freemarker.md`, `jsf.md`) and verify its Validation Checklist.

Record the UI migration type of each executed sub-module (see [UI migration types](../../references/mtools-mcp.md#ui-migration-types)), e.g. `thymeleaf-qute` for [thymeleaf.md](thymeleaf.md) or `jsf-myfaces` for [jsf-myfaces.md](jsf-myfaces.md).

### Step 5: Validate

> Execution order: the Execution Protocol in [SKILL.md](../../SKILL.md) runs COMPILE (step 5) before VALIDATE (step 6). Perform Step 6 (Compile) below first, then this validation. Do not run either twice.

- [ ] **Validate the view layer migration.** Read [references/mtools-mcp.md](../../references/mtools-mcp.md) for the MCP tool definition, then call `quarkit_validate` with:
  - `validator: "ui"`
  - `target`: `<target>`, `source`: `<source>`
  - `uiMigrationType`: the UI migration types recorded in Step 4, comma-separated when several technologies were migrated (e.g. `"thymeleaf-qute,jsp-qute"`)

  You MUST attempt this call. If the tool is not available, log "mtools MCP not available, skipping automated UI validation" and proceed. If no sub-module was executed in Step 4 (only static resources were moved), skip this step: the validator needs at least one UI migration type.
- [ ] Review the rules reported under `[PASS]`, `[FAIL]` and `[WARN]`.
- [ ] Address any `[FAIL]` items (leftover legacy files, tags or dependencies, misplaced templates or static resources, CSRF tokens, missing `@CheckedTemplate` templates, view count mismatch, failing Quarkus build) before moving to the next module.

### Step 6: Compile

- [ ] Compile: `cd <target> && ./mvnw clean compile -DskipTests` (Maven) or `cd <target> && ./gradlew clean compileJava -x test` (Gradle)