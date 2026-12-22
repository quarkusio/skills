# Spring Boot to Quarkus Configuration Map

## Server

| Spring Boot | Quarkus |
|---|---|
| `server.port=8080` | `quarkus.http.port=8080` |
| `server.servlet.context-path=/api` | `quarkus.http.root-path=/api` |
| `server.ssl.key-store` | `quarkus.http.ssl.certificate.key-store-file` |
| `server.compression.enabled=true` | `quarkus.http.enable-compression=true` |
| `server.error.include-message=always` | Configure via exception mappers |

**PaaS `$PORT`:** platforms that inject a `$PORT` env var (Heroku, Railway, Cloud Run, Fly) require the app to bind it — use `quarkus.http.port=${PORT:8080}`, the same expression style as Spring's `server.port=${PORT:8080}`.

## Datasource

Use the `%prod.` prefix on datasource properties so that Quarkus Dev Services can automatically provision a database in dev and test modes. Without the prefix, hardcoded connection values override Dev Services in all profiles.

This applies when there are no separate `application-{profile}.properties` files. If profile-specific files exist, place the production datasource config in `application-prod.properties` instead.

| Spring Boot | Quarkus |
|---|---|
| `spring.datasource.url` | `%prod.quarkus.datasource.jdbc.url` |
| `spring.datasource.username` | `%prod.quarkus.datasource.username` |
| `spring.datasource.password` | `%prod.quarkus.datasource.password` |
| `spring.datasource.driver-class-name` | `quarkus.datasource.db-kind` (auto-detected, no `%prod.` needed) |

**`db-kind` is a build-time property — a runtime profile cannot switch the JDBC driver.** Quarkus picks the driver and dialect from `quarkus.datasource.db-kind` during the build (augmentation), not at runtime. If the Spring app switches databases by profile (e.g. H2 in dev, PostgreSQL in prod) and both `quarkus-jdbc-h2` and `quarkus-jdbc-postgresql` are on the classpath, a runtime-only `quarkus.profile=prod` swaps the JDBC **URL** but keeps the build-time driver — boot then fails with `Driver does not support the provided URL`. Build the artifact with the target profile active (`quarkusBuild -Dquarkus.profile=prod`, or pass it as a container build arg), or make the prod `db-kind` the unprofiled default and override to H2 under `%dev`/`%test`.

## JPA / Hibernate

| Spring Boot | Quarkus |
|---|---|
| `spring.jpa.hibernate.ddl-auto=update` | `quarkus.hibernate-orm.schema-management.strategy=update` (before Quarkus 3.40: `quarkus.hibernate-orm.database.generation=update`) |
| `spring.jpa.show-sql=true` | `quarkus.hibernate-orm.log.sql=true` |
| `spring.jpa.properties.hibernate.dialect` | `quarkus.hibernate-orm.dialect` (usually auto-detected) |
| `spring.jpa.properties.hibernate.format_sql` | `quarkus.hibernate-orm.log.format-sql=true` |
| `spring.jpa.open-in-view=false` | Not applicable (no OSIV in Quarkus) |
| `spring.jpa.defer-datasource-initialization` | Use Flyway or `import.sql` |
| `spring.jpa.hibernate.naming.physical-strategy` | `quarkus.hibernate-orm.physical-naming-strategy` |
| `spring.jpa.hibernate.naming.implicit-strategy` | `quarkus.hibernate-orm.implicit-naming-strategy` |

**Naming strategy warning:** Spring Boot defaults to `SpringPhysicalNamingStrategy` which converts camelCase to snake_case (`firstName` → `first_name`). Quarkus uses Hibernate 6's JPA-compliant default which **preserves Java names as-is** (`firstName` → `firstName`). If your database uses snake_case column names (common with Spring Boot apps), you must either:
- Set a physical naming strategy: `quarkus.hibernate-orm.physical-naming-strategy=org.hibernate.boot.model.naming.CamelCaseToUnderscoresNamingStrategy`
- Or update `@Column(name="...")` annotations on each entity field
- **Also update `import.sql` / `data.sql` files** — column names must match the naming strategy

## Flyway

| Spring Boot | Quarkus |
|---|---|
| `spring.flyway.enabled=true` | `quarkus.flyway.migrate-at-start=true` |
| `spring.flyway.locations=classpath:db/migration` | `quarkus.flyway.locations=db/migration` |
| `spring.flyway.baseline-on-migrate=true` | `quarkus.flyway.baseline-on-migrate=true` |

## Logging

| Spring Boot | Quarkus |
|---|---|
| `logging.level.root=INFO` | `quarkus.log.level=INFO` |
| `logging.level.com.example=DEBUG` | `quarkus.log.category."com.example".level=DEBUG` |
| `logging.file.name=app.log` | `quarkus.log.file.enable=true` + `quarkus.log.file.path=app.log` |
| `logging.pattern.console` | `quarkus.log.console.format` |

## Profiles

| Spring Boot | Quarkus |
|---|---|
| `application-{profile}.properties` | `application-{profile}.properties` (same convention) |
| `spring.profiles.active=dev` | `quarkus.profile=dev` or `-Dquarkus.profile=dev` |
| `SPRING_PROFILES_ACTIVE=prod` (env var) | `QUARKUS_PROFILE=prod` (env var) |
| `@Profile("dev")` | `@IfBuildProfile("dev")` |
| `application-test.properties` | `%test.` prefix in `application.properties`, or `application-test.properties` |

Environment overrides use relaxed binding: SmallRye Config maps `FOO_BAR_BAZ` onto `foo.bar-baz`, so most `UPPER_SNAKE` env vars from a Spring deployment keep working (e.g. `APP_MAX_SESSIONS` → `app.max-sessions`).

## CORS

| Spring Boot | Quarkus |
|---|---|
| `@CrossOrigin` or `WebMvcConfigurer` | `quarkus.http.cors=true` |
| -- | `quarkus.http.cors.origins=http://localhost:3000` |
| -- | `quarkus.http.cors.methods=GET,POST,PUT,DELETE` |

## Cache

| Spring Boot | Quarkus |
|---|---|
| `spring.cache.type=caffeine` | Extension `quarkus-cache` (Caffeine-based by default) |
| `@Cacheable("name")` | `@io.quarkus.cache.CacheResult(cacheName = "name")` |
| `@CacheEvict("name")` | `@io.quarkus.cache.CacheInvalidate(cacheName = "name")` |

## Security

| Spring Boot | Quarkus |
|---|---|
| `spring.security.user.name` | `quarkus.security.users.embedded.users.<name>.password` |
| `spring.security.oauth2.client.*` | `quarkus.oidc.*` |
| `spring.security.oauth2.resourceserver.jwt.issuer-uri` | `quarkus.oidc.auth-server-url` |

## Actuator / Health

| Spring Boot | Quarkus |
|---|---|
| `management.endpoints.web.exposure.include=*` | Endpoints auto-exposed at `/q/` |
| `management.endpoint.health.show-details=always` | `quarkus.smallrye-health.ui.always-include=true` |
| `/actuator/health` | `/q/health` |
| `/actuator/metrics` | `/q/metrics` |
| `/actuator/info` | `/q/info` (with `quarkus-info`) |

## Static Resources

| Spring Boot | Quarkus |
|---|---|
| `src/main/resources/static/` | `src/main/resources/META-INF/resources/` |
| `src/main/resources/public/` | `src/main/resources/META-INF/resources/` |
| `spring.web.resources.static-locations` | Quarkus always uses `META-INF/resources/` |

## Templating (Thymeleaf → Qute)

| Spring Boot (Thymeleaf) | Quarkus (Qute) |
|---|---|
| `spring.thymeleaf.prefix=classpath:/templates/` | Templates in `src/main/resources/templates/` (same) |
| `spring.thymeleaf.cache=false` | Automatic in dev mode |
| Missing variable → empty string (silent) | Missing variable → **exception** (strict by default) |

**Qute strict rendering** — this is a significant behavior difference:

| Property | Default | Effect |
|---|---|---|
| `quarkus.qute.strict-rendering` | `true` | Missing variables throw `TemplateException` at runtime |
| `quarkus.qute.property-not-found-strategy` | — | Only applies when `strict-rendering=false`: `noop` (empty, like Thymeleaf), `throw-exception`, `output-original` |

**Migration approach:** Start with `strict-rendering=false` and `property-not-found-strategy=output-original` to find all missing variables, then fix them and enable strict mode.

**`@CheckedTemplate`** validates expressions at **build time** — no Thymeleaf equivalent. Use `@CheckedTemplate(requireTypeSafeExpressions = false)` to relax during migration.

## Templating (FreeMarker preserved with `quarkus-freemarker`)

| Spring Boot (FreeMarker) | Quarkus (`quarkus-freemarker`) |
|---|---|
| `spring.freemarker.template-loader-path=classpath:/templates/` | Remove; templates in `src/main/resources/freemarker/templates/` (default location) |
| `spring.freemarker.template-loader-path=file:/some/dir/` | `quarkus.freemarker.file-paths=/some/dir` |
| `spring.freemarker.default-encoding` | `quarkus.freemarker.default-encoding` |
| `spring.freemarker.settings.number_format` | `quarkus.freemarker.number-format` |
| `spring.freemarker.settings.boolean_format` | `quarkus.freemarker.boolean-format` |
| `spring.freemarker.settings.template_exception_handler` | `quarkus.freemarker.template-exception-handler` (`rethrow`, `debug`, `html-debug`, `ignore`) |
| `spring.freemarker.cache`, `suffix`, `expose-*` | Remove; no Quarkus equivalent |
| `FreeMarkerConfigurer` directive variables | `quarkus.freemarker.directives.<alias>=<class>` |

**Template location:** the default location applies only when neither `quarkus.freemarker.base-path` nor `quarkus.freemarker.includes` is set. To use another location, set **both**: `base-path` without `includes` fails the build.

## Spring Cloud Config Server

| Spring Boot | Quarkus (`quarkus-spring-cloud-config-client`) |
|---|---|
| `spring.cloud.config.uri` | `quarkus.spring-cloud-config.url` (default: `http://localhost:8888`) |
| `spring.cloud.config.name` | `quarkus.spring-cloud-config.name` |
| `spring.cloud.config.label` | `quarkus.spring-cloud-config.label` |
| `spring.cloud.config.username` | `quarkus.spring-cloud-config.username` |
| `spring.cloud.config.password` | `quarkus.spring-cloud-config.password` |
| `spring.cloud.config.fail-fast` | `quarkus.spring-cloud-config.fail-fast` (default: false) |
| `spring.profiles.active` | `quarkus.spring-cloud-config.profiles` |

## Spring Extension Toggle Properties

Each Spring compat extension can be disabled at build time:

| Property | Default | Effect |
|---|---|---|
| `quarkus.spring-di.enabled` | `true` | Disable Spring DI annotation processing |
| `quarkus.spring-cache.enabled` | `true` | Disable Spring Cache annotation processing |