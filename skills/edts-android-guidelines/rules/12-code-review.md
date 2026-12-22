# Code Review Checklist Rules

Use this checklist whenever reviewing a pull request, patch, or local change set in an EDTS Android project. It lists the EDTS-specific conventions to verify; each section links to the rule file that defines them.

## 1. Review Order

1. **Detect the project type first** using [1-project-detection.md](1-project-detection.md): View-based vs. Compose, Single- vs. Multi-Module.
2. **Apply the shared checks** in sections 2 and 5–9.
3. **Apply the generation-specific checks**: section 3 for View-based projects, section 4 for Compose projects. In a project that is mid-migration, judge each file by the convention of the module it lives in.

---

## 2. Architecture & Boundaries (all projects)

- **No logic in the UI layer**: reject business, database, or network logic in Activities, Fragments, or Composable functions.
- **Domain models only**: repositories return domain models, never raw network responses (`ApiResponse`, `XxxResponse`) or Room entities. Room annotations must not reach ViewModels or Composables ([7-local-storage.md](7-local-storage.md)).
- **Clean ViewModels**: ViewModels do not import `android.*` or `androidx.*` classes beyond `ViewModel`, `viewModelScope`, and lifecycle/state APIs ([8-code-quality.md](8-code-quality.md)).
- **UI state on the Main thread**: `LiveData.setValue` and `StateFlow` updates happen on the Main thread; from background work use `postValue` or `MutableStateFlow.update {}`.

---

## 3. View-based Projects (XML + Koin)

Rules: [3-view-based.md](3-view-based.md).

- **Naming**: repository interface `IXxxRepository`, implementation `XxxRepository`; use case interface `XxxUseCase`, implementation `XxxInteractor`. Both use case files live in `core-domain`.
- **Koin registration**: every new ViewModel, UseCase, Repository, and DataSource is registered with the correct scope — `viewModel {}` for ViewModels, `factoryOf(...)` for UseCases, `singleOf(...)` for Repositories and DataSources. A missing registration crashes at runtime, not at compile time.
- **Base classes**: Activities extend `BaseActivity<VB>` (or the project subclass), Fragments extend `BaseFragment<VB>`. No `findViewById`; use ViewBinding.
- **LiveData**: ViewModels expose `LiveData` backed by a private `MutableLiveData`. Observation happens only in `setupObserver()`.
- **Cross-feature navigation**: features navigate through `ModuleNavigator`, never `Intent(this, OtherFeatureActivity::class.java)` or direct imports of another feature.

---

## 4. Compose Projects (Hilt)

Rules: [4a-compose-multi-module.md](4a-compose-multi-module.md) or [4b-compose-single-module.md](4b-compose-single-module.md).

- **Naming**: repository interface `XxxRepository`, implementation `XxxRepositoryImpl` (e.g. `ProductRepository` / `ProductRepositoryImpl`). Never the `I` prefix.
- **Hilt wiring**: ViewModels use `@HiltViewModel` + `@Inject constructor`. Repository interfaces are bound to their `Impl` with `@Binds` in a `@Module` / `@InstallIn` module. No Koin in Compose code.
- **ViewModel**: extends `ViewModel()` directly (not `BaseComposeViewModel`), exposes `StateFlow` backed by a private `MutableStateFlow`, and handles user actions through `processIntent()`.
- **Screen state**: a single immutable `data class`, updated only with `.copy()` / `update {}`. User actions are a `sealed interface` intent.
- **Screens**: obtain the ViewModel with `hiltViewModel()` and collect state with `collectAsStateWithLifecycle()` (not `collectAsState()`). Host activities extend `BaseComposeActivity`.
- **Loading state**: screens that show remote data use a shimmer loading state (`ShimmerComp` or the shimmer modifier), not a spinner or a blank page.
- **Navigation**: Navigation 3 with `@Serializable` routes. Features never import other feature modules directly.
- **Images & previews**: images load with Coil (`AsyncImage`). Previews do no DI lookup and no network calls.

---

## 5. Networking

Rules: [5-networking.md](5-networking.md).

- Use the single `EdtsKu` OkHttp/Retrofit client; no standalone Retrofit builders.
- Remote data sources extend `BaseDataSource` and wrap every call in `getResult`.
- API states use `id.co.edtslib.data.Result`, not Kotlin's `Result`. Payloads use `ApiResponse` / `ApiContentResponse`.
- Repositories use `NetworkBoundGetResource` / `NetworkBoundProcessResource` where they fit, instead of hand-rolled equivalents.
- `HttpLoggingInterceptor` is debug-only.

---

## 6. Mapping & Local Storage

Rules: [6-mapping.md](6-mapping.md), [7-local-storage.md](7-local-storage.md).

- Mappers live in `data/mapper/remote/` or `data/mapper/local/`.
- Complex, nested, or list mapping uses MapStruct `@Mapper` interfaces. Kotlin extension mappers are allowed only for simple, single-level models.
- Room uses KSP (KAPT is forbidden). DAO reads return `Flow`. Entities are mapped to domain models inside the repository.

---

## 7. Code Quality

Rules: [8-code-quality.md](8-code-quality.md).

- Logging uses Timber only; flag `Log.*` and `println()`.
- Dependency versions live in `gradle/libs.versions.toml`. No `compileSdk` / `targetSdk` / `minSdk` change without developer confirmation.
- Naming conventions and Kotlin idioms follow [8-code-quality.md](8-code-quality.md).

---

## 8. Security

Rules: [9-security.md](9-security.md).

- **No hardcoded secrets**: API keys, base URLs, client secrets, and credentials live in the gitignored `gradle.properties` and are read through `BuildConfig`. Base URLs and SSL pins are hex-encoded ([5-networking.md](5-networking.md)).
- **No cleartext traffic**: reject `android:usesCleartextTraffic="true"` in production manifests and any `http://` endpoint.
- **No sensitive logs**: reject logging of tokens, passwords, cookies, or raw PII.
- **Secure storage**: session tokens, credentials, and PII are stored with `EncryptedSharedPreferences` or `HttpHeaderLocalSource`.

---

## 9. Tests

Rules: [10-unit-testing.md](10-unit-testing.md), [11-ui-testing.md](11-ui-testing.md).

- **Stack**: JUnit4 + MockK + Google Truth + `runTest`. Turbine is optional for Flow assertions.
- **Coverage**: new or changed public methods with branching logic have at least one test per branch; the class reaches > 80% branch coverage.
- **Scope**: unit tests target ViewModels, UseCases/Interactors, Repositories, Mappers, and pure utilities — never Composables, Activities, Fragments, or third-party libraries.
- **Structure**: test lives in the same package path under `test/`; the subject is named `sut`; test names use backticks; bodies follow Arrange/Act/Assert.
- **Setup**: `@Before` resets mocks with `clearAllMocks()`. ViewModel tests that use `viewModelScope` use `MainDispatcherRule`.
- **UI tests**: repositories are replaced with hand-rolled fakes, analytics and trackers are stubbed, and every `loadKoinModules` in `@Before` has a matching `unloadKoinModules` in `@After`.

---

## 10. Severity

Cite the file path and line number for every finding. Use these severity levels:

- `CRITICAL`: security issues — hardcoded secrets, credentials in plain storage, cleartext traffic, token or PII logging.
- `HIGH`: architecture boundary violations (logic in the UI layer, direct feature-to-feature coupling), missing Koin registration on a reachable path, crash risks, incorrect threading.
- `MEDIUM`: quality issues — missing unit tests for branching public logic, wrong naming convention, wrong mapping approach, redundant files.
- `LOW`: style, formatting, minor code organization.
