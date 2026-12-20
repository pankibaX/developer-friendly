# Upgrade Breaker Catalogue (Java, Spring Boot / Cloud, Angular)

### Scope
This catalogue assumes the project is on **Spring Boot 3.x or later**. If the project is on Spring Boot 2.x:
- report Spring Boot as `Non-Compliant`, and add a `Scope` note in the Executive Summary saying that the Boot 2 → 3 migration (`javax` → `jakarta`, Hibernate 6, Spring Security 6, Sleuth → Micrometer Tracing, etc.) is **not covered** by this catalogue;
- do not plan or apply a Boot upgrade in Phase 2;
- still run all other checks (N-1, BOM, usage, Java, Angular).

### How to use the catalogue
- **Applies:**
  - `3→4`: the project is on Boot 3.x and must reach any 4.x line.
  - `→4.1+`: the target is Boot 4.1 or later.
  - `Cloud`: Spring Cloud is present.
  - `Always`: every Boot 4.x project.
  - `JDK→21` / `JDK→23+` / `JDK→24+` / `JDK→25`: the target Java version (build or runtime) is at or above that release, and the current version is below it.
  - `NG→21` / `NG→22`: that Angular major is on the upgrade path (the current major is below it).
  - `NG any`: every Angular upgrade.
- **Severity:**
  - `Breaking`: fails at compile time or at startup.
  - `Silent`: no error, but behavior, data, or configuration changes. **Always treat as High risk**, because tests may not catch it.
  - `Deprecated`: works today, but removal is scheduled. Acceptable only as a time-boxed bridge.
  - `Advisory`: a verification or testing requirement, not a code defect.
- Only report a rule as `Found` when you can cite the exact file and line or element. Never infer a finding without evidence.
- This catalogue was compiled from official Spring, Spring Cloud, Hibernate, Oracle JDK, and Angular release notes and migration guides, plus well-documented ecosystem issues, as of 2026-12-20. It is not exhaustive. Always run the **freshness check** (see *Live Baseline Resolution*) for the target line.
- **Grep helper** to give the user when source code is not provided:
  ```bash
  grep -rnE "com\.fasterxml\.jackson\.(databind|core)|ObjectMapper|Jackson2ObjectMapperBuilder|@JsonComponent|@JsonMixin|javax\.annotation|javax\.inject|@MockBean|@SpyBean|authorizeRequests|\.and\(\)|ListenableFuture|session\.(save|update|saveOrUpdate|load|delete)\(|@Where|@Proxy|@Loader|RestTemplate|SecurityJackson2Modules|setSecurityManager|java\.security\.manager|sun\.misc\.Unsafe|finalize\(\)|java\.locale\.providers|ZGenerational|UseJVMCICompiler" src/ pom.xml .mvn/ Dockerfile*

  # Frontend (run from the Angular project root)
  grep -rnE "ChangeDetectionStrategy\.Default|changeDetection|provideZoneChangeDetection|provideZonelessChangeDetection|withFetch|withXhr|reportProgress|UploadProgress|paramsInheritanceStrategy|canMatch|withIncrementalHydration|\[field\]|markAsTouched" src/
  grep -nE "strictTemplates|karma|protractor|tslint|node-sass|flex-layout|custom-webpack|\"typescript\"|\"zone\.js\"|\"engines\"" angular.json package.json tsconfig*.json
  ```

### 1. Platform Baselines
| ID | Applies | Detect | Problem | Severity | Fix |
|---|---|---|---|---|---|
| PLT-01 | 3→4 | `maven.compiler.release` / `java.version` < 17 | Boot 4 requires Java 17+ | Breaking | Upgrade the JDK first (prefer the current LTS per the baseline) |
| PLT-02 | 3→4 | Kotlin < 2.2 | Boot 4 requires Kotlin 2.2+ | Breaking | Upgrade Kotlin |
| PLT-03 | 3→4 | GraalVM native-image < 25 | Boot 4 requires native-image 25+ | Breaking | Upgrade GraalVM |
| PLT-04 | →4.1+ | jOOQ present with Java < 21 | Boot 4.1 requires jOOQ 3.20+, which requires Java 21+ | Breaking | Move to Java 21+, or keep jOOQ out of the upgrade scope |
| PLT-05 | 3→4 | Current Boot is not the latest 3.5.x | Spring's official path is: latest 3.5.x → resolve deprecations → 4.0 | Advisory | Step to the latest 3.5.x first |
| PLT-06 | 3→4 | Code still uses Boot 3.x deprecated APIs | APIs deprecated in Boot 3.x are removed in 4.0 | Breaking | Fix deprecation warnings on 3.5.x first |

### 2. Jackson 3 (Default JSON Library in Boot 4)
| ID | Applies | Detect | Problem | Severity | Fix |
|---|---|---|---|---|---|
| JKS-01 | 3→4 | `import com.fasterxml.jackson.databind.*` / `.core.*` | Jackson 3 moves group IDs and packages to `tools.jackson`. Annotations (`com.fasterxml.jackson.annotation`) keep the old namespace | Breaking | Migrate imports to `tools.jackson.*` |
| JKS-02 | 3→4 | `@Bean ObjectMapper`, `Jackson2ObjectMapperBuilder`, `Jackson2ObjectMapperBuilderCustomizer` | Boot 4 auto-configures a `JsonMapper` (and an `XmlMapper`); an `ObjectMapper` bean no longer replaces them, so the custom configuration is **silently ignored** | Silent | Define a `JsonMapper` bean, or use `JsonMapperBuilderCustomizer` |
| JKS-03 | 3→4 | `@JsonComponent`, `@JsonMixin`, `JsonObjectSerializer`, `JsonValueDeserializer` | Renamed in Boot 4 | Breaking | `@JacksonComponent`, `@JacksonMixin`, `ObjectValueSerializer`, `ObjectValueDeserializer` |
| JKS-04 | 3→4 | Properties `spring.jackson.read.*`, `spring.jackson.write.*`, `spring.jackson.parser.*` | Moved under `spring.jackson.json.read` / `spring.jackson.json.write`; the old keys are ignored | Silent | Rename the keys; run `spring-boot-properties-migrator` temporarily to detect them |
| JKS-05 | Always | `spring-boot-jackson2` dependency, `spring.jackson2.*` properties, `spring.jackson.use-jackson2-defaults=true` | Jackson 2 bridge, deprecated with removal planned in a future 4.x (the deprecated-API list indicates 4.3) | Deprecated | Allow only as a time-boxed exception with a migration ticket |
| JKS-06 | Always | `jackson-bom.version` / `jackson.version` override pinned to 2.x | Pins Jackson behind the Boot 4 BOM | Breaking/High | Remove the override; migrate to Jackson 3 |
| JKS-07 | 3→4 | Manual `JavaTimeModule` / module registration | Jackson modules are auto-detected in Boot 4 (`spring.jackson.find-and-add-modules`) | Advisory | Remove the redundant registration |
| JKS-08 | 3→4 | `SecurityJackson2Modules` | Spring Security 7 uses Jackson 3 | Breaking | Use `SecurityJacksonModules` with `JsonMapper.Builder` |
| JKS-09 | 3→4 | `SpringDataJacksonConfiguration`, `SpringDataJacksonModules`, `GeoModule`, `ProjectingJackson2HttpMessageConverter` | Deprecated for removal in Spring Data 2025.1 | Deprecated | Plan a replacement |
| JKS-10 | Always | Jersey (`spring-boot-starter-jersey`) | Jersey 4 does not support Jackson 3, so the app must use `spring-boot-jackson2` | Advisory | Record it as a known exception (it links to JKS-05) |
| JKS-11 | 3→4 | OpenRewrite Boot 4 recipe output | The recipe adds `spring-boot-jackson2` and leaves Jackson 2 imports, so the migration looks done but is not | Advisory | Do a manual second pass to native Jackson 3 |

### 3. Hibernate 7 / Jakarta Persistence 3.2 (Pulled in by Boot 4)
| ID | Applies | Detect | Problem | Severity | Fix |
|---|---|---|---|---|---|
| HIB-01 | 3→4 | `hibernate-jpamodelgen` | Replaced by `hibernate-processor` | Breaking | Swap the artifact in the annotation-processor path |
| HIB-02 | 3→4 | `hibernate-enhance-maven-plugin` (old coordinates) | Plugin moved to `org.hibernate.orm:hibernate-maven-plugin`; in 7.0, `enableLazyInitialization` and `enableDirtyTracking` default to `false` | Breaking + Silent | Use the new coordinates; set both options explicitly |
| HIB-03 | 3→4 | `session.load/save/update/saveOrUpdate/delete`, `CascadeType.SAVE_UPDATE` / `DELETE` | Removed or renamed | Breaking | `getReference` / `persist` / `merge` / `remove`; `CascadeType.PERSIST` / `MERGE` / `REMOVE` |
| HIB-04 | 3→4 | `@Proxy`, `@Where`, `@WhereJoinTable`, Hibernate `@Table` / `@ForeignKey` / `@Index` / `@OrderBy`, `@IndexColumn`, `@Loader`, `@Persister`, `@LazyToOne`, `@LazyCollection`, `@Target`, `@SelectBeforeUpdate` | Annotations removed | Breaking | `@SQLRestriction`, `@SQLJoinTableRestriction`, JPA `@Table` / `@ForeignKey` / `@Index`, `@OrderColumn`, `@TargetEmbeddable`, etc. |
| HIB-05 | 3→4 | New entity cascading PERSIST/ALL to a detached entity; `@Id` / `@MapsId` associations relying on implicit cascade | Now throws `EntityExistsException` at flush; `@Id` / `@MapsId` no longer get an implicit `cascade=PERSIST` | Silent (runtime) | `merge` the detached entity first; add `cascade` explicitly |
| HIB-06 | 3→4 | `createQuery("from X, Y")` without a result type; Criteria `get`/`join` on subtype attributes | Ambiguous HQL is rejected; subtype access needs `treat()` | Silent (runtime) | Add an explicit `select` or result class; use `treat()` |
| HIB-07 | 3→4 | Misplaced mapping annotations (e.g., `@Column` on a getter in a field-access entity), `SEQUENCE` without `@SequenceGenerator`, `isX()` names on `@Basic`, converters on `@Id` / `@Version` / `@Enumerated` | Stricter validation now fails at startup | Breaking (startup) | Fix the mappings |
| HIB-08 | 3→4 | Native queries reading date/time columns | Native queries now return `java.time` types by default | Silent | Adapt the code, or set `hibernate.query.native.prefer_jdbc_datetime_types=true` |
| HIB-09 | 3→4 | Oracle with `float`/`double` fields; basic array columns; `char`/`Character` fields; `ddl-auto=update`/`validate` | Oracle maps to `binary_float`/`binary_double`; arrays map to XML/JSON array types (data must be re-saved); `char` maps to `varchar(1)`; timestamp precision changes | Silent (data/schema) | Plan the DB migration, or set `hibernate.dialect.oracle.use_binary_floats=false` / `hibernate.type.preferred_array_jdbc_type` |
| HIB-10 | 3→4 | `hibernate-proxool`, `hibernate-vibur`, UCP pool, `TeradataDialect` | Removed or no longer published | Breaking | Use HikariCP / Agroal; check the dialect |
| HIB-11 | 3→4 | `StatelessSession` usage | Now uses the second-level cache by default; `hibernate.jdbc.batch_size` no longer affects it | Silent | `setCacheMode(CacheMode.IGNORE)`; review batching |
| HIB-12 | 3→4 | `hibernate.version` override pinned to 6.x | Pins Hibernate behind the Boot 4 BOM | High | Remove the override; migrate to 7 |
| HIB-13 | 3→4 | Any JPA application | Community reports of large query slowdowns after moving to Hibernate 7.x (unconfirmed root cause) | Advisory | Require a performance comparison before production |

### 4. Starters, Modules & Build
| ID | Applies | Detect | Problem | Severity | Fix |
|---|---|---|---|---|---|
| STR-01 | 3→4 | `spring-boot-starter-web`, `-web-services`, `-aop`, `-oauth2-*` | Renamed and deprecated starters | Deprecated | `-webmvc`, `-webservices`, `-aspectj`, `-security-oauth2-*` |
| STR-02 | Always | `spring-boot-starter-classic`, `spring-boot-starter-test-classic` | Temporary migration bridge | Deprecated | Move to the modular starters |
| STR-03 | 3→4 | `flyway-core` / `liquibase-core` without `spring-boot-starter-flyway` / `-liquibase` | Boot 4 needs the technology starter; without it, **database migrations may not run** | Silent / High | Add the starter |
| STR-04 | 3→4 | `spring-retry` without an explicit version | Spring Retry is no longer managed by the Boot BOM | Breaking (build) | Declare a version, or move to Framework 7's built-in `@Retryable` |
| STR-05 | 3→4 | `spring-authorization-server.version` property | No longer effective; Authorization Server is part of Spring Security 7 | Silent (ineffective override) | Use `spring-security.version` |
| STR-06 | 3→4 | `<optional>true</optional>` dependencies needed at runtime | Optional dependencies are no longer packaged into the uber jar | Silent (runtime ClassNotFound) | `<includeOptional>true</includeOptional>`, or make them non-optional |
| STR-07 | 3→4 | `RestTemplate` / `RestClient` / `WebClient` usage relying on `spring-boot-starter-webmvc` | The webmvc starter no longer brings HTTP-client auto-configuration | Breaking | Add the HTTP client starter/module explicitly |
| STR-08 | 3→4 | WAR packaging with `spring-boot-starter-tomcat` | Changed for WAR deployments | Breaking | Use `spring-boot-starter-tomcat-runtime` |
| STR-09 | 3→4 | `spring-boot-starter-batch` with DB-backed job metadata | The batch starter now keeps metadata **in memory** (no restartability) | Silent / High | Use `spring-boot-starter-batch-jdbc` |
| STR-10 | 3→4 | A shared internal starter or library built for both Boot 3 and Boot 4 | Strongly discouraged by Spring | Advisory | Publish separate artifacts per Boot major |

### 5. Removed Features
| ID | Applies | Detect | Problem | Severity | Fix |
|---|---|---|---|---|---|
| RMV-01 | 3→4 | `spring-boot-starter-undertow` | Undertow support removed (no Servlet 6.1 release) | Breaking | Use Tomcat or Jetty |
| RMV-02 | 3→4 | `<executable>true</executable>` (launch-script jars) | Fully executable jars removed | Breaking | Run with `java -jar` / a service wrapper |
| RMV-03 | 3→4 | `<loaderImplementation>CLASSIC</loaderImplementation>` | Classic loader removed | Breaking | Remove the setting |
| RMV-04 | 3→4 | Reactive Pulsar client, Spring Session Hazelcast/MongoDB, Spock | Support or management removed | Breaking | Use the vendor-maintained integration; replace Spock |
| RMV-05 | →4.1+ | `-Djarmode=layertools` (Dockerfiles, CI) | The layertools jar mode is removed in 4.1 | Breaking | Use `-Djarmode=tools` |
| RMV-06 | →4.1+ | Any API deprecated in Boot 4.0 | Removed in 4.1 | Breaking | Fix 4.0 deprecation warnings first |
| RMV-07 | →4.1+ | Apache Derby | Integration deprecated (Derby is retired) | Deprecated | Use H2 / HSQLDB |

### 6. Spring Framework 7
| ID | Applies | Detect | Problem | Severity | Fix |
|---|---|---|---|---|---|
| FWK-01 | 3→4 | `javax.annotation.*` (`@PostConstruct`, `@PreDestroy`, `@Resource`), `javax.inject.*` | Support removed; the annotations are **silently ignored** (e.g., lifecycle methods no longer run) | Silent / High | `jakarta.annotation.*`, `jakarta.inject.*` |
| FWK-02 | 3→4 | `ListenableFuture`, OkHttp3 integration, `spring-jcl` | Removed | Breaking | `CompletableFuture`; another HTTP client; Commons Logging |
| FWK-03 | 3→4 | `AntPathMatcher` / `UrlPathHelper` used for MVC request mapping | Deprecated | Deprecated | Use `PathPattern` (the default) |
| FWK-04 | 3→4 | `org.springframework.lang.Nullable` in Actuator endpoints; null-checker or Kotlin builds | Migration to JSpecify | Breaking (actuator) | `org.jspecify.annotations.Nullable` |
| FWK-05 | Always | `RestTemplate` | Deprecated for removal | Deprecated | Migrate to `RestClient` |
| FWK-06 | 3→4 | `HttpMessageConverters` bean | Deprecated | Deprecated | `ClientHttpMessageConvertersCustomizer` / `ServerHttpMessageConvertersCustomizer` |

### 7. Spring Security 7
| ID | Applies | Detect | Problem | Severity | Fix |
|---|---|---|---|---|---|
| SEC-01 | 3→4 | `.and()` in the `HttpSecurity` DSL; `authorizeRequests(` | Removed | Breaking | Lambda DSL; `authorizeHttpRequests` |
| SEC-02 | 3→4 | `AccessDecisionManager`, `AccessDecisionVoter` | Moved to the `spring-security-access` module; superseded by `AuthorizationManager` | Breaking | Migrate to `AuthorizationManager` |
| SEC-03 | 3→4 | OAuth2 client password grant | Removed | Breaking | Authorization code (or client credentials) |
| SEC-04 | 3→4 | Security config not yet on 6.5 | Spring Security 6.5 provides the preparation steps for 7.0 | Advisory | Apply the 6.5 preparation guide first |

### 8. Testing
| ID | Applies | Detect | Problem | Severity | Fix |
|---|---|---|---|---|---|
| TST-01 | 3→4 | `@MockBean`, `@SpyBean` | Removed | Breaking | `@MockitoBean`, `@MockitoSpyBean` (not allowed in `@Configuration` classes) |
| TST-02 | 3→4 | `@SpringBootTest` tests injecting `MockMvc` / `TestRestTemplate` / `WebTestClient` | No longer provided automatically | Breaking | `@AutoConfigureMockMvc`; `@AutoConfigureTestRestTemplate` with the `spring-boot-resttestclient` module; or `RestTestClient` |
| TST-03 | 3→4 | `@WithMockUser`, `@WithUserDetails` | Requires `spring-boot-starter-security-test` | Breaking | Add the starter |
| TST-04 | 3→4 | `@Mock` / `@Captor` fields relying on `MockitoTestExecutionListener` | Listener removed; mocks stay null | Silent | `@ExtendWith(MockitoExtension.class)` |
| TST-05 | →4.1+ | CI using `-DskipTests` | No longer skips AOT processing of tests | Advisory (CI) | Use `-Dmaven.test.skip=true` |

### 9. Renamed / Changed Properties (Ignored Silently If Not Migrated)
| ID | Applies | Detect | Problem | Severity | Fix |
|---|---|---|---|---|---|
| PRP-01 | 3→4 | `spring.data.mongodb.uri/host/port/database/username/password/ssl.*` | Moved to `spring.mongodb.*`; UUID and BigDecimal representations no longer have defaults | Silent | Rename; set the representations explicitly |
| PRP-02 | 3→4 | `spring.session.redis.*`, `spring.session.mongodb.*` | Moved to `spring.session.data.redis.*` / `spring.session.data.mongodb.*` | Silent | Rename |
| PRP-03 | 3→4 | `spring.dao.exceptiontranslation.enabled` | Removed | Silent | `spring.persistence.exceptiontranslation.enabled` |
| PRP-04 | 3→4 | `spring.kafka.retry.topic.backoff.random`; `StreamBuilderFactoryBeanCustomizer`; `RabbitRetryTemplateCustomizer` | Removed or replaced | Breaking/Silent | `...backoff.jitter`; `StreamsBuilderFactoryBeanConfigurer`; `RabbitTemplateRetrySettingsCustomizer` / `RabbitListenerRetrySettingsCustomizer` |
| PRP-05 | 3→4 | Elasticsearch `RestClient`, `RestClientBuilderCustomizer` | Replaced by `Rest5Client`; the low-level `rest-client` artifacts are no longer managed by Boot | Breaking | `Rest5ClientBuilderCustomizer` |
| PRP-06 | 3→4 | `server.forward-headers-strategy` in a WAR deployment | No longer applied to WARs | Silent | Register a `ForwardedHeaderFilter` bean |
| PRP-07 | 3→4 | Health probes, DevTools LiveReload | Liveness/readiness probes now enabled by default; LiveReload disabled by default | Advisory | Confirm the intended behavior |

Recommend adding `spring-boot-properties-migrator` (runtime scope, temporarily) during the upgrade to surface renamed properties, and removing it afterwards.

### 10. Spring Cloud
| ID | Applies | Detect | Problem | Severity | Fix |
|---|---|---|---|---|---|
| CLD-01 | Cloud | Boot ↔ Cloud pair not in the compatibility table (e.g., Cloud 2025.0.x with Boot 4.0.1+) | Incompatible release train | Breaking / Non-Compliant | Align the train with the Boot line |
| CLD-02 | Cloud | `spring-cloud-starter-parent` as the Maven parent | Artifact removed in 2025.1 | Breaking | `spring-boot-starter-parent` plus a `spring-cloud-dependencies` BOM import |
| CLD-03 | Cloud | `spring-cloud-starter-gateway`, `spring-cloud-gateway-server`, `spring-cloud-gateway-mvc`; routes under `spring.cloud.gateway.*` / `spring.cloud.gateway.mvc.*` | Gateway 5.x uses `spring-cloud-starter-gateway-server-webflux` / `-webmvc` and the property prefixes `spring.cloud.gateway.server.webflux.*` / `.server.webmvc.*`; **routes under the old prefix are ignored** | Breaking + Silent / High | Rename the artifacts and property keys |
| CLD-04 | Cloud | Gateway `WebClientRouting` infrastructure | Deprecated in 2025.0, scheduled for removal in 5.0 | Breaking | Migrate the routing configuration |
| CLD-05 | Cloud (→2026.0) | Eureka client relying on `@LoadBalanced` builders to reach the Eureka server; OpenFeign nested `@SpringQueryMap`; Spring Cloud Function RSocket/gRPC; Spring Cloud Stream reactive Kafka binder / Schema Registry | Behavior changes and deprecations in 2026.0 | Silent / Deprecated | Retest client calls; plan replacements for the deprecated modules |
| CLD-06 | Cloud | Any project on Spring Cloud 2025.1 | Projects moved to 5.0.x, with breaking changes for Jackson 3, JSpecify, and Framework 7 / Boot 4 | Advisory | Review each used module's release notes |

### 11. Java / JDK Upgrades
| ID | Applies | Detect | Problem | Severity | Fix |
|---|---|---|---|---|---|
| JDK-01 | JDK→23+ | Annotation processors (Lombok, MapStruct, `hibernate-processor`, `spring-boot-configuration-processor`, Immutables) on the classpath, with no `<annotationProcessorPaths>` and no `-proc:full` in `maven-compiler-plugin` | Since JDK 23, `javac` no longer runs annotation processors found on the classpath by default, so generated code (getters, mappers, metamodel) is missing | Breaking (compile) | List each processor in `<annotationProcessorPaths>` (preferred), or add `<arg>-proc:full</arg>`. OpenRewrite: `org.openrewrite.java.migrate.EnableLombokAnnotationProcessor` |
| JDK-02 | JDK→21 | `mockito-core` / `mockito-inline` / `mockk` / `byte-buddy-agent` in tests, with no `-javaagent` in the Surefire/Failsafe `argLine` | Since JDK 21, the JVM warns when an agent is loaded dynamically; a future release will block it by default, which breaks inline mocking | Advisory (future Breaking) | Add the Mockito agent as `-javaagent` to **both** Surefire and Failsafe (OpenRewrite: `AddMockitoJavaAgentToMavenSurefirePlugin`). `-XX:+EnableDynamicAgentLoading` only hides the warning; it is not a fix |
| JDK-03 | JDK→24+ | `System.setSecurityManager`, `-Djava.security.manager`, `SecurityManager` / `AccessController` / policy files | The Security Manager is permanently disabled, and its API is slated for removal | Breaking (runtime) | Remove the dependency on it; use OS / container-level isolation |
| JDK-04 | JDK→24+ | Direct use of `sun.misc.Unsafe` memory-access methods, or old versions of libraries known to use them (e.g., Netty, serialization or caching libraries) | A runtime warning on first use; the methods are terminally deprecated, with removal planned | Deprecated | Upgrade the libraries; for own code, use the `VarHandle` / FFM API |
| JDK-05 | JDK→24+ | Native code: `System.loadLibrary`, JNA, native transports (e.g., Netty epoll / io_uring) | JNI use now triggers warnings; a future release will restrict JNI by default | Advisory | Add `--enable-native-access=<module or ALL-UNNAMED>` to the launch config; track library updates |
| JDK-06 | JDK→24+ | `-XX:-ZGenerational` / `-XX:+ZGenerational` in JVM options (Dockerfile, `JAVA_OPTS`, Helm values) | Non-generational ZGC is removed; ZGC is always generational | Breaking (JVM flags) | Remove the flag; re-check GC tuning |
| JDK-07 | JDK→25 | `-XX:+UseJVMCICompiler` / `-XX:+EnableJVMCI` (experimental Graal JIT) | The experimental Graal JIT has been removed from the JDK | Breaking (JVM flags) | Remove the flags, or use a GraalVM distribution |
| JDK-08 | JDK→23+ | `-Djava.locale.providers=COMPAT` (or `JRE`); tests asserting exact date/number/currency strings | Legacy JRE locale data is removed, so CLDR formatting applies and formatted output can change | Silent | Remove the COMPAT setting; fix tests and any parsing that depends on exact formats |
| JDK-09 | Always | `finalize()` overrides | Finalization is deprecated for removal | Deprecated | Use `try-with-resources` / `Cleaner` |
| JDK-10 | JDK→25 | Build tools and bytecode libraries older than their Java 25-compatible versions: Gradle < 9.1, Byte Buddy < 1.17.x, and old Lombok / JaCoCo / PMD / ASM-based plugins | Tools that can't read Java 25 class files fail at build or test time | Breaking (build) | Gradle 9.1+ (Java 24 needs 8.14+). For the full list, use OpenRewrite `org.openrewrite.java.migrate.UpgradePluginsForJava25` as the reference, and verify the versions at scan time |
| JDK-11 | Any JDK change | Mismatch between `maven.compiler.release` / toolchain, the Dockerfile base image, and the CI JDK version; use of `-source` / `-target` instead of `--release` | The code is built for one Java version but runs or is tested on another | Breaking / Silent | Align all three; use `<maven.compiler.release>` |
| JDK-12 | Any JDK change | Any Java upgrade | Even if the app starts, library compatibility issues may surface at runtime | Advisory | Run the full test suite on the target JDK, and compile with the target JDK early |

### 12. Angular / Node / TypeScript Upgrades
| ID | Applies | Detect | Problem | Severity | Fix |
|---|---|---|---|---|---|
| NG-01 | NG any | The current → target Angular path spans more than one major | `ng update` migrations are designed to run one major at a time | Advisory (process) | Upgrade one major per step: `ng update @angular/core@<n> @angular/cli@<n>`. Review the official update guide (angular.dev/update-guide) for each step |
| NG-02 | NG any | Third-party Angular libraries (Angular Material/CDK, NgRx, component libraries, `ngx-*`) whose `peerDependencies` don't include the target major | Install conflicts (`ERESOLVE`) or runtime errors | Breaking | Upgrade the libraries in step with Angular; replace abandoned ones |
| NG-03 | NG any | `tslint`, `protractor`, `node-sass`, `@angular/flex-layout`, `@angular-builders/custom-webpack`, or the legacy webpack `browser` builder | Deprecated or unsupported tooling that blocks upgrades | Deprecated | ESLint (`angular-eslint`), Playwright/Cypress, `sass`, CSS layout, the `application` (esbuild) builder |
| NG-04 | NG→21 | Node outside `^20.19` / `^22.12` / `^24` (`engines`, `.nvmrc`, CI, `frontend-maven-plugin`); TypeScript < 5.9 | Angular 21's minimum runtime and compiler requirements | Breaking | Upgrade Node and TypeScript first |
| NG-05 | NG→21 | `zone.js` in polyfills and **no** `provideZoneChangeDetection()` in the app config after the upgrade, or a manual switch to zoneless | Zoneless change detection is the default. `ng update` adds `provideZoneChangeDetection()` to keep existing apps on zone.js; without it, UI updates that relied on zone.js (e.g., from `setTimeout` or third-party callbacks) stop rendering | Silent | Keep `provideZoneChangeDetection()` until the app is verified zoneless-ready; migrate to signals / `markForCheck()` deliberately |
| NG-06 | NG→21 | `karma.conf.js`, the Karma test builder, `jasmine` | Vitest is the default for new projects; `ng update` does not convert existing Karma setups, and Karma is deprecated | Deprecated | Plan the migration (`ng g @angular/core:karma-to-vitest`, or the CLI `migrate-karma-to-vitest` migration in v22); rewrite custom webpack test setups manually |
| NG-07 | NG→21 | Signal Forms usage with `[field]` | Experimental API; the binding was renamed to `[formField]` in 21.0.9 | Breaking | Rename to `[formField]` |
| NG-08 | NG→21 | Any API deprecated in v19 or earlier | Several of these APIs are removed in v21 | Breaking | Fix deprecation warnings on the current major before upgrading |
| NG-09 | NG→22 | Node 20; TypeScript < 6 | Angular 22 requires TypeScript 6 and drops Node 20 | Breaking | Upgrade TypeScript and Node (also align `frontend-maven-plugin` in BFF projects) |
| NG-10 | NG→22 | Components with no `changeDetection` set; `ChangeDetectionStrategy.Default` | `OnPush` becomes the default, and `Default` is renamed `Eager`. The migration adds `Eager` to components without a strategy; if the migration is skipped, components that mutate state in place stop updating | Silent | Run the `ng update` migration; review and move components to `OnPush` deliberately |
| NG-11 | NG→22 | `strictTemplates` not enabled in `tsconfig` | `strictTemplates` becomes the default; the migration adds `strictTemplates: false` | Breaking (compile) / Advisory | Accept the migration, then plan to enable strict templates |
| NG-12 | NG→22 | Templates using `?.` whose result is compared with `null` or relies on `null` | In templates, optional chaining now returns `undefined` (as in TypeScript) instead of `null`. The migration wraps affected expressions in `$safeNavigationMigration()` | Silent | Review the wrapped expressions; fix the comparisons |
| NG-13 | NG→22 | Router: `canMatch` guards; child routes that read parent route params; no `paramsInheritanceStrategy` set | `canMatch` gets a third `currentSnapshot` parameter (migrated automatically). `paramsInheritanceStrategy` now defaults to `'always'`, with **no** migration | Silent | Set `paramsInheritanceStrategy: 'emptyOnly'` to keep the old behavior, or test the new behavior |
| NG-14 | NG→22 | `provideHttpClient(withFetch())`; `reportProgress: true`; `HttpEventType.UploadProgress` | Fetch becomes the default and `withFetch()` is deprecated. Fetch doesn't support upload progress, and `reportProgress` is deprecated in favor of `reportUploadProgress` / `reportDownloadProgress`. The migration adds `withXhr()` where XHR must be kept | Silent (upload progress) | Keep `withXhr()` for upload-progress features; migrate to the new progress options |
| NG-15 | NG→22 | Components matched by several selectors on one element; input/output aliases with duplicate names | New compile errors: NG8023 and NG1054 | Breaking (compile) | Fix the selectors and aliases |
| NG-16 | NG→22 | SSR / hydration (`provideClientHydration`, `provideServerRendering`) | Incremental hydration becomes the default (the migration adds `withNoIncrementalHydration()` to keep the old behavior); `provideServerRendering` has a 1 MB default `maxResponseBodySize` | Silent | Review the hydration behavior; raise the response limit if large SSR pages are served |
| NG-17 | NG→22 | Signal Forms: a `touched` model binding; `markAsTouched()` | `touched` becomes an input plus a `touch()` output (manual change, no migration); `markAsTouched()` now also marks descendants | Breaking / Silent | Update the bindings manually; pass `{ skipDescendants: true }` where needed |

### 13. Migration Tooling (Reference in Remediation)
- **OpenRewrite:**
  - The Spring Boot 4.0 migration recipe (see JKS-11 for its Jackson limitation).
  - `org.openrewrite.java.spring.cloud2025.UpgradeSpringCloud_2025_1` (it also replaces `spring-cloud-starter-parent`).
  - `org.openrewrite.java.spring.cloud2025.SpringCloudGatewayProperties` (Gateway property prefix rename).
- `spring-boot-properties-migrator`, for detecting renamed and removed properties at startup.
- The Spring Security 6.5 migration-preparation guide.
- **Java:** OpenRewrite `org.openrewrite.java.migrate.UpgradePluginsForJava25`, `EnableLombokAnnotationProcessor`, `AddMockitoJavaAgentToMavenSurefirePlugin`; the Oracle JDK Migration Guide ("Significant Changes in the JDK" and "Removed APIs" for each release on the path).
- **Angular:** `ng update` (one major at a time), the interactive update guide at angular.dev/update-guide, `ng g @angular/core:karma-to-vitest`.
- The official migration guides: Spring Boot 4.0 Migration Guide, Upgrading to Spring Framework 7.x, Hibernate ORM 7.x Migration Guides.
