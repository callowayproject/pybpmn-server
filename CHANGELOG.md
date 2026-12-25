# Changelog

## 0.2.0 (2026-12-25)

[Compare the full difference.](https://github.com/callowayproject/pybpmn-server/compare/0.1.0...0.2.0)

### Fixes

- Fix settings configuration of global elements. [2289297](https://github.com/callowayproject/pybpmn-server/commit/22892979f9cc9d2ad9708728cfb86fab9cc36484)

### New

- Add `set_current_node` method to `Token` for updating the current node and improve logging. [8addfa9](https://github.com/callowayproject/pybpmn-server/commit/8addfa9b0255c7a118ddc9a1af3f67fab41c6e2e)

- Add `AppDelegate` interface integration and refine engine and token interface definitions. [1877570](https://github.com/callowayproject/pybpmn-server/commit/1877570ad5051386f8251d192809920c1ee98b4d)

- Add support for loading `tasks` from definitions in `node_loader`. [0e28128](https://github.com/callowayproject/pybpmn-server/commit/0e281288233d92795d306f65f98db89563eda1d5)

- Add process engine implementation, refine type handling, and replace `ULID` with `str` in models. [fce5c8d](https://github.com/callowayproject/pybpmn-server/commit/fce5c8d7b2b46ea0dc55107bbf5ed54bfdf38c08)

- Add `uv.lock` file to manage dependencies and ensure consistent builds. [c11f383](https://github.com/callowayproject/pybpmn-server/commit/c11f3833a32b05ae42bc98c3c3ae67261a984b65)

- Add tests for BPMN scenarios, token behavior, server initialization, and update dependencies. [4441643](https://github.com/callowayproject/pybpmn-server/commit/444164337d584965aa1a9911c446e9cf3f51c00d)

- Add `cron_utils` and `cron` modules for handling timers, ISO8601 specs, and cron expressions. [12358fa](https://github.com/callowayproject/pybpmn-server/commit/12358faa4007a7923eb575b8c91891de2c0b5d9a)

- Add email backend module with support for dummy, local memory, and console functionality. [5336392](https://github.com/callowayproject/pybpmn-server/commit/5336392334416c9cbfab2c27a9135444a29224de)

- Add Beads configuration and setup files for AI-native issue tracking. [0a73a54](https://github.com/callowayproject/pybpmn-server/commit/0a73a54e70bd33dfd878b1dd42de8b66bb826c13)

- Add `AGENTS.md` with guidelines for issue tracking and mandatory workflows. [32e51b3](https://github.com/callowayproject/pybpmn-server/commit/32e51b3ebe37d3a7fdb61f4bbc5dc5c2c8b2372c)

- Add and implement `ModelsDatastore` with tests; refactor data object definitions and enhance datastore structure. [457b103](https://github.com/callowayproject/pybpmn-server/commit/457b10324ca3c1a59ac22d68f97d1fc9abe598fe)

- Add tests and implementation for `Aggregate` class in datastore module. [499e33c](https://github.com/callowayproject/pybpmn-server/commit/499e33cd1be0dd2f2c4c7e047b45383ba90a5dd2)

- Add tests and implementation for `InstanceLocker` in datastore module. [479f1bc](https://github.com/callowayproject/pybpmn-server/commit/479f1bcff713404957925596872c83223804f146)

- Add tests and implementations for MongoDB datastore and refine data object definitions. [47bb18f](https://github.com/callowayproject/pybpmn-server/commit/47bb18f83cf1f47eb72e5c317ac6bfc2b0b4c728)

- Add tests and implementations for `data_handler` and `query_translator` modules. [c4568b8](https://github.com/callowayproject/pybpmn-server/commit/c4568b8255f9f7c81facc8133fe8f11c258a644c)

- Add interface definitions for core PyBPMN Server components and dependencies. [cbc998c](https://github.com/callowayproject/pybpmn-server/commit/cbc998c7ccec7c4d97ecb39c445abc37c639256a)

### Other

- Build(deps): bump the github-actions group across 1 directory with 9 updates. [b1e71ec](https://github.com/callowayproject/pybpmn-server/commit/b1e71ec5f3745fc65fbfc01861656c1648b86160)

  Bumps the github-actions group with 9 updates in the / directory:

  | Package | From | To |
  | --- | --- | --- |
  | [actions/checkout](https://github.com/actions/checkout) | `4` | `6` |
  | [actions/download-artifact](https://github.com/actions/download-artifact) | `4` | `8` |
  | [actions/setup-python](https://github.com/actions/setup-python) | `5` | `6` |
  | [astral-sh/setup-uv](https://github.com/astral-sh/setup-uv) | `5` | `7` |
  | [github/codeql-action](https://github.com/github/codeql-action) | `3` | `4` |
  | [docker/login-action](https://github.com/docker/login-action) | `3` | `4` |
  | [docker/metadata-action](https://github.com/docker/metadata-action) | `5` | `6` |
  | [docker/build-push-action](https://github.com/docker/build-push-action) | `6` | `7` |
  | [actions/attest-build-provenance](https://github.com/actions/attest-build-provenance) | `2` | `4` |

  Updates `actions/checkout` from 4 to 6

  - [Release notes](https://github.com/actions/checkout/releases)
  - [Changelog](https://github.com/actions/checkout/blob/main/CHANGELOG.md)
  - [Commits](https://github.com/actions/checkout/compare/v4...v6)

  Updates `actions/download-artifact` from 4 to 8

  - [Release notes](https://github.com/actions/download-artifact/releases)
  - [Commits](https://github.com/actions/download-artifact/compare/v4...v8)

  Updates `actions/setup-python` from 5 to 6

  - [Release notes](https://github.com/actions/setup-python/releases)
  - [Commits](https://github.com/actions/setup-python/compare/v5...v6)

  Updates `astral-sh/setup-uv` from 5 to 7

  - [Release notes](https://github.com/astral-sh/setup-uv/releases)
  - [Commits](https://github.com/astral-sh/setup-uv/compare/v5...v7)

  Updates `github/codeql-action` from 3 to 4

  - [Release notes](https://github.com/github/codeql-action/releases)
  - [Changelog](https://github.com/github/codeql-action/blob/main/CHANGELOG.md)
  - [Commits](https://github.com/github/codeql-action/compare/v3...v4)

  Updates `docker/login-action` from 3 to 4

  - [Release notes](https://github.com/docker/login-action/releases)
  - [Commits](https://github.com/docker/login-action/compare/v3...v4)

  Updates `docker/metadata-action` from 5 to 6

  - [Release notes](https://github.com/docker/metadata-action/releases)
  - [Commits](https://github.com/docker/metadata-action/compare/v5...v6)

  Updates `docker/build-push-action` from 6 to 7

  - [Release notes](https://github.com/docker/build-push-action/releases)
  - [Commits](https://github.com/docker/build-push-action/compare/v6...v7)

  Updates `actions/attest-build-provenance` from 2 to 4

  - [Release notes](https://github.com/actions/attest-build-provenance/releases)
  - [Changelog](https://github.com/actions/attest-build-provenance/blob/main/RELEASE.md)
  - [Commits](https://github.com/actions/attest-build-provenance/compare/v2...v4)

  ______________________________________________________________________

  **updated-dependencies:** - dependency-name: actions/checkout
  dependency-version: '6'
  dependency-type: direct:production
  update-type: version-update:semver-major
  dependency-group: github-actions

  **signed-off-by:** dependabot[bot] <support@github.com>

- Docs: expand AGENTS.md with comprehensive guidelines for commands, code style, testing, and logging. [670d795](https://github.com/callowayproject/pybpmn-server/commit/670d795823af281bd5d28712530eefbb5f3bfd98)

- Integrate OpenTelemetry tracing across engine and elements, add InMemorySpanExporter, and refactor services and data handling for consistency. [59febcc](https://github.com/callowayproject/pybpmn-server/commit/59febcc802eeaf61ffe3ab62f39dc6531d11b771)

- Convert TODOs to Beads issues. [e5bfe5b](https://github.com/callowayproject/pybpmn-server/commit/e5bfe5b693df54ca05d5fc34b4c4c22ed3fa65e0)

- Introduce behavior classes and loader for BPMN elements. [f5dc03d](https://github.com/callowayproject/pybpmn-server/commit/f5dc03dd75fe375fe52041a0225c885948fcd5f9)

- Set default `sync-branch` in Beads configuration. [dcb752a](https://github.com/callowayproject/pybpmn-server/commit/dcb752a216fd6588d426c889336e25a1002a29ce)

### Updates

- Refactor: remove `history_time_to_live`, update `ownerToken` to `owner_token`, and fix `emoji` paths in `mkdocs.yml`. [aa00bff](https://github.com/callowayproject/pybpmn-server/commit/aa00bff5c9aea89fdecc409b5d6603432a50e6df)

- Refactor: update `.gitignore` for additional temporary files, add type annotations in test cases, refactor token tests with `TokenFactory`, extract `process_start_event` for clarity, and enhance error handling and logging in `Token` methods. [0bcc237](https://github.com/callowayproject/pybpmn-server/commit/0bcc237a7e523ef7d01e799b89581d14c46c0d57)

- Refactor: enhance docstrings across multiple modules for clarity, simplify `get_server` parameters, and improve method annotations in `script_handler`. [67d5f00](https://github.com/callowayproject/pybpmn-server/commit/67d5f004de7279f6a68b91e88544956e4798c422)

- Refactor: replace `APIData`, `APIModel`, and `APIComponent` with updated `APIDataStore` and `APIModelDataStore`, introduce `get_server` for default server initialization, enhance type annotations, and clean up unused code. [597bba8](https://github.com/callowayproject/pybpmn-server/commit/597bba8306ed061ab046e6687a643dbd5c5f6d3f)

- Refactor: add comprehensive test data factories with `TokenFactory` and related classes, update `conftest.py` with token fixtures, introduce `polyfactory`, and add tests for factory validations. [6f65fdc](https://github.com/callowayproject/pybpmn-server/commit/6f65fdc619270ecb7602db0c7fc488564d77cc4b)

- Refactor: remove unused generated DMN-related files, update `__init__.py` in `pybpmn_server.dmn.generated` to eliminate unused imports, and clean up redundant code for improved maintainability. [5e7e0f4](https://github.com/callowayproject/pybpmn-server/commit/5e7e0f481d82a60e764c666eb78d8f0cca93f265)

- Refactor: improve docstrings in `engine.py` and `node.py` for clarity, and add new `elements.md` reference documentation. [651ad0a](https://github.com/callowayproject/pybpmn-server/commit/651ad0af791eff3400f168df025ec74e6358243b)

- Refactor: simplify conditional logic in `last_item` and `execution` methods, move `default_settings` import to `__init__`, and remove unused commented code in `load_process_definition`. [855c450](https://github.com/callowayproject/pybpmn-server/commit/855c4503e0c18dd7c4cc38c471dacb957a76a2fe)

- Refactor: update `test_profile` to use `caplog` over `capsys` for logging validation, replace `cache` with `cache_manager`, add `cron` property to `Settings`, and enhance related type annotations. [4a0b5b4](https://github.com/callowayproject/pybpmn-server/commit/4a0b5b4c3bff0c40621f810cdc333dd5c9d642ca)

- Refactor: update `.gitignore` to exclude machine-specific sync state files for clarity and maintainability. [369264f](https://github.com/callowayproject/pybpmn-server/commit/369264fb2f60f78f7990e337f7a24ddd4f94c806)

- Refactor: fix parameter name in `execute` method and correct exception handling call in `AGENTS.md`. [ce2ef37](https://github.com/callowayproject/pybpmn-server/commit/ce2ef37bce48dea9d60105dc28256f4cd2fa8e5c)

- Refactor: remove `Listener`, `ServerComponent`, and related unused code, update `IBPMNServer.listener` type, and clean up `bpmn_server` initialization logic. [d3d9bda](https://github.com/callowayproject/pybpmn-server/commit/d3d9bdac3df77ea01acfa29de6cd615dfdd4d798)

- Refactor: enhance type annotations, add comprehensive docstrings, remove unused imports, and improve method consistency in `CacheManager` and `ICacheManager`. [35449f8](https://github.com/callowayproject/pybpmn-server/commit/35449f852a501b4d99409ccdc4f38a866f4c2504)

- Refactor: simplify conditional logic in `gateway`, add comprehensive docstrings, enhance logging, and improve type annotations. [850bd4d](https://github.com/callowayproject/pybpmn-server/commit/850bd4de6bf029180a4b7dbe9ad0f963553956bc)

- Refactor: rename `ILoopBehaviour` to `ILoopBehavior`, enhance type annotations, improve conditional logic, add detailed docstrings, and adjust imports for clarity and consistency. [63a2a33](https://github.com/callowayproject/pybpmn-server/commit/63a2a33b3e46460bb92bd2057e43c1ee941f1d17)

- Refactor: update `start` method to include `model_source` parameter, improve logging, and adjust execution status check logic. [971bf25](https://github.com/callowayproject/pybpmn-server/commit/971bf25f7c8c21d8c36b173efbe15443f8e050db)

- Refactor: remove unused stub implementations and associated imports for cleaner and more maintainable codebase. [a6a41b8](https://github.com/callowayproject/pybpmn-server/commit/a6a41b840c8a1b74096b0ae8a22963dbf4554c9d)

- Refactor: extract `sanitize_data` and `exception` as standalone utilities, update type annotations, add detailed docstrings, and refine `Engine` interface definitions. [7ac14ef](https://github.com/callowayproject/pybpmn-server/commit/7ac14ef52166fcdf9b272e71ce517132975e8992)

- Refactor: enhance type annotations, improve `signal_item` logic, adjust logging, and refine `report_token` handling. [03b2cd3](https://github.com/callowayproject/pybpmn-server/commit/03b2cd3749bbddd101e9ef4b2b3cba532bf56776)

- Refactor: add detailed docstrings, enhance type safety, adjust imports, and improve `node` property logic in `Item` class. [437c63d](https://github.com/callowayproject/pybpmn-server/commit/437c63d91baf057260ae2ce3a0c1101ec31ee791)

- Refactor: improve typing annotations, simplify conditional logic, and adjust imports for clarity and consistency. [f61ea71](https://github.com/callowayproject/pybpmn-server/commit/f61ea71fedbad74d353127296bc5c70e32fdd71a)

- Refactor: enhance `Cron` class functionality with detailed docstrings, stricter type annotations, improved timer handling logic, and integration with configuration settings. [e3f9c8d](https://github.com/callowayproject/pybpmn-server/commit/e3f9c8d6bb903536367beebc54d07b7c13541843)

- Remove `.output.txt` file and fix formatting, linting, and documentation issues across the codebase. [8ecea9f](https://github.com/callowayproject/pybpmn-server/commit/8ecea9f91594688984e8801aebff00de6b10c6ea)

- Refactor: remove redundant `server` attribute in `engine` method calls for timer behaviors. [fd2d45c](https://github.com/callowayproject/pybpmn-server/commit/fd2d45c49ad4544a338ba25c91e64785e4fed80a)

- Refactor: rename `db_configuration` to `db_config` and add `update_timer` method to `IDataStore` interface. [950ceef](https://github.com/callowayproject/pybpmn-server/commit/950ceef3610188db31c067f5027ba146895a2ad5)

- Refactor: simplify delay calculation, add return type annotations, improve docstrings, and adjust import structure for clarity. [0cb06c9](https://github.com/callowayproject/pybpmn-server/commit/0cb06c999d6096d00f499fec31bf08c7fa7a9f37)

- Refactor: add logging setup for enhanced error handling and debugging, replace `print` calls with `logger` usage, and simplify token processing logic. [fd734e9](https://github.com/callowayproject/pybpmn-server/commit/fd734e92721c38e227490b76f6fbda0e40da8082)

- Refactor: update interface definitions for enhanced typing, introduce `IEngine` protocol, and remove duplicate implementation. [1de5b7b](https://github.com/callowayproject/pybpmn-server/commit/1de5b7b613c8d6ef50224703e8b292484753d08e)

- Refactor: improve type handling, integrate `ParseResult` support, and standardize BPMN element metadata usage. [78cafa5](https://github.com/callowayproject/pybpmn-server/commit/78cafa53cd57078a787fd65e2a65d45e1e48dc0b)

- Refactor: update imports to align with `database_settings` renaming, replace `ULID` with `str` in models, and add utility functions and properties in `configuration.py`. [2cdd279](https://github.com/callowayproject/pybpmn-server/commit/2cdd279c1bed85f1dd937ff7351d728c84ec649e)

- Refactor: add newline for readability in email module initialization. [1fb060e](https://github.com/callowayproject/pybpmn-server/commit/1fb060e89921f55cd55e0b4c98391ccaa0f272e3)

- Refactor: update imports to reflect `configuration.py` changes, cleanup unused `TYPE_CHECKING`, and enhance type handling in tests and datastore methods. [3c71d22](https://github.com/callowayproject/pybpmn-server/commit/3c71d22b041023cb71579c7abf7f9d0fbdd7bb47)

- Refactor: update imports to use `configuration.py` and add `send_mail` utility function. [8edfff1](https://github.com/callowayproject/pybpmn-server/commit/8edfff1f7e1d0b9bacbca774ef06e5b0bff9f7a1)

- Refactor: rename `default_configuration.py` to `configuration.py` for clarity. [5b11b89](https://github.com/callowayproject/pybpmn-server/commit/5b11b8917a9f55655e71862e0ffbf54874f23438)

- Refactor: relocate interface definitions, update imports, and enhance type annotations across modules. [9d1f636](https://github.com/callowayproject/pybpmn-server/commit/9d1f636b012a998a5224adcd0121ebad0ecc50bb)

- Refactor engine module: replace interface definitions with concrete `Item`, `Loop`, and `Token` class implementations. [9aa1420](https://github.com/callowayproject/pybpmn-server/commit/9aa1420d800cd6f1071d5677b3959efc5cf9cef8)

- Refactor data object definitions: migrate from interfaces to datastore module using Pydantic models. [4abc5e0](https://github.com/callowayproject/pybpmn-server/commit/4abc5e0100c5e1ab9dd8a9e828ee1363d618b06a)

- Refactor `user` interface definitions: simplify and relocate to API module. [97fc629](https://github.com/callowayproject/pybpmn-server/commit/97fc6294f88c167195d441e15d4c81f0f658f252)

## 0.1.0 (2025-12-19)

### Other

- Initial commit. [26c3359](https://github.com/callowayproject/pybpmn-server/commit/26c3359ea0308c40b05fd1f246c28c124f0edccc)
