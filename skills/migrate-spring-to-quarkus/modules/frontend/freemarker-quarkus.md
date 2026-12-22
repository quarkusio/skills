# Module: Frontend / View Layer — FreeMarker with Quarkus (quarkus-freemarker)

Preserve the FreeMarker view layer using the Quarkiverse
`io.quarkiverse.freemarker:quarkus-freemarker` extension.

All files to transform are in `<target>`. Do not modify `<source>`.

Load [references/config-map.md](../../references/config-map.md) (Templating, FreeMarker) before starting.

## What to do

- [ ] Add `io.quarkiverse.freemarker:quarkus-freemarker` using the Quarkus extension tooling (see [Dependencies](#dependencies))
- [ ] Move `.ftl`, `.ftlh`, and `.ftlx` files to `src/main/resources/freemarker/templates/` (default location of the extension)
- [ ] Migrate `spring.freemarker.*` configuration properties using config-map.md
- [ ] Register the custom directives of `FreeMarkerConfigurer` with `quarkus.freemarker.directives.*` (see [Directives](#4-directives)), then remove the `FreeMarkerConfigurer` and `FreeMarkerViewResolver` Spring beans and their imports
- [ ] Migrate controllers: replace Spring MVC `ModelAndView` return with JAX-RS resources using injected `freemarker.template.Configuration` (see [Critical Rules](#critical-rules))
- [ ] Remove `<#import "/spring.ftl" as spring>` directives and all `<@spring.*>` macro calls (see [Spring Macro Removal](#spring-macro-removal))
- [ ] Remove Spring CSRF tokens from FreeMarker templates and JavaScript
- [ ] Move static assets to `src/main/resources/META-INF/resources/`
- [ ] Run the [Validation checklist](#validation-checklist)

## Dependencies

Use the Quarkus extension tooling to automatically resolve the compatible version:

**Maven:**
```bash
./mvnw quarkus:add-extension -Dextensions="io.quarkiverse.freemarker:quarkus-freemarker"
```

**Gradle:**
```bash
./gradlew addExtension --extensions="io.quarkiverse.freemarker:quarkus-freemarker"
```

> `io.quarkiverse.freemarker:quarkus-freemarker` is a Quarkiverse extension — it is not part of the Quarkus
> platform BOM. Always use the `quarkus:add-extension` / `addExtension` commands above so the correct version
> compatible with your Quarkus stream is resolved automatically.

## Critical Rules

### 1. Template Location

Place `.ftl`, `.ftlh`, and `.ftlx` files under `src/main/resources/freemarker/templates/`, keeping their
sub-directories. This is the default location: do not set `quarkus.freemarker.base-path` or `quarkus.freemarker.includes`.

### 2. Controller Migration Pattern

Spring MVC controllers return a view name string or `ModelAndView`; the framework drives rendering.
In Quarkus, inject `freemarker.template.Configuration` and render the template explicitly:

```java
// BEFORE (Spring MVC):
@Controller
public class ProductController {
    @GetMapping("/products")
    public String list(Model model) {
        model.addAttribute("products", productService.findAll());
        return "products";          // resolves to products.ftl
    }
}

// AFTER (Quarkus JAX-RS):
@Path("/products")
@ApplicationScoped
@Produces(MediaType.TEXT_HTML)
public class ProductResource {

    @Inject
    freemarker.template.Configuration cfg;  // injected by quarkus-freemarker

    @Inject
    ProductService productService;

    @GET
    public String list() throws IOException, TemplateException {
        Map<String, Object> model = new HashMap<>();
        model.put("products", productService.findAll());

        Template template = cfg.getTemplate("products.ftl");
        StringWriter writer = new StringWriter();
        template.process(model, writer);
        return writer.toString();
    }
}
```

Key points:
- `cfg.getTemplate(name)` resolves from the template location — use the filename including extension.
- A resource rendering a single template can inject it instead: `@Inject @TemplatePath("products.ftl") Template products;` (`io.quarkiverse.freemarker.TemplatePath`).
- `template.process(model, writer)` throws checked `IOException` and `TemplateException`; declare or wrap them.
- Return the rendered `String` from the JAX-RS method with `@Produces(MediaType.TEXT_HTML)`.

### 3. No `ModelAndView` in Quarkus

`org.springframework.web.servlet.ModelAndView` has no Quarkus equivalent. Remove it entirely.
Pass all data through the `Map<String, Object>` model argument to `template.process()`.

### 4. Directives

Custom directives registered on `FreeMarkerConfigurer` must be moved before the bean is removed, keeping the same alias:

```java
// BEFORE (Spring):
configurer.setFreemarkerVariables(Map.of("base64", new Base64Directive()));
```

```properties
# AFTER (Quarkus, application.properties):
quarkus.freemarker.directives.base64=org.acme.Base64Directive
```

The directive class needs a public no-argument constructor.

## Spring Macro Removal

The Spring FreeMarker macro library (`/spring.ftl`) is not available in Quarkus. All references must be removed:

```ftl
<!-- REMOVE: import directive -->
<#import "/spring.ftl" as spring>

<!-- REMOVE: message macro — replace with a hardcoded string or pass the message from Java -->
<@spring.message "label.submit"/>

<!-- REMOVE: form macros — replace with plain HTML -->
<@spring.formInput "user.name"/>
```

**Replacements:**

| Spring macro | Quarkus replacement |
|---|---|
| `<@spring.message "key"/>` | Pass the resolved message string from Java via the model map |
| `<@spring.formInput "obj.field"/>` | `<input type="text" name="field" value="${obj.field}">` |
| `<@spring.formTextarea "obj.field"/>` | `<textarea name="field">${obj.field}</textarea>` |
| `<@spring.formSingleSelect "obj.field" options/>` | Plain `<select>` with `<#list options ...>` |
| `<@spring.bind "obj.field"/>` | Remove; bind manually via the model map |

## Validation checklist

- [ ] `quarkus-freemarker` dependency is present in build file
- [ ] No `spring-boot-starter-freemarker` or standalone `freemarker` dependency remains
- [ ] `FreeMarkerConfigurer` and `FreeMarkerViewResolver` beans and imports are removed
- [ ] All `.ftl`, `.ftlh`, and `.ftlx` files are located under `src/main/resources/freemarker/templates/`
- [ ] Custom directives of `FreeMarkerConfigurer` are registered with `quarkus.freemarker.directives.*`
- [ ] No `spring.freemarker.*` properties remain in `application.properties`
- [ ] No `<#import "/spring.ftl" as spring>` directives or `<@spring.*>` macro calls remain
- [ ] Controllers inject `freemarker.template.Configuration` and render via `template.process()`
- [ ] Static assets are placed in `src/main/resources/META-INF/resources/`
- [ ] Spring CSRF tokens (`_csrf`, `_csrf_header`) are removed from templates and JavaScript
