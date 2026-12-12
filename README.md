# cmake_template

<!-- repo-description:begin -->
The template every Nomisma C++ repo is created from, and the lab where build-system and C++ features (modules first) are tried before real repos rely on them.
<!-- repo-description:end -->

## Licensing

The project's license is in [LICENSE][license], with its default for new files recorded in
[project_license.json][policy]. Copied toolchain and scaffold material retains
MIT; its notice is in [cmake/kit/LICENSE][mit]. Third-party dependencies retain
their own licenses. See [license selection][licensing].

## Build

Install the tools listed in [docs/kit/build.md][toolchain], then:

```bash
./bootstrap.sh                   # fresh builds, tests and checks for every preset but release
cmake --workflow --preset dev    # configure, build and test one preset
```

Everyday commands, the presets and what bootstrap checks: [docs/kit/build.md][build].

## Docs

Agents start at [AGENTS.md][agents], people at [docs/][docs]. Adding a library, an
app, tests or a dependency: [docs/kit/howto.md][guide]. Releases: [CHANGELOG.md][changelog].

<!-- template-only:begin -->
## A new repo from the template

On GitHub, "Use this template" (or `gh repo create --template`), then
`python3 tools/init_project.py <name> --license MIT` (or `SUL-1.0` or `proprietary`),
which removes the example code and the lab. This template itself is MIT licensed. See
[docs/kit/new_repo.md][new-repo].

Test all three choices without creating GitHub repositories:

```bash
python3 tests/kit/project_license/check.py --source .
```

The test uses temporary local repositories, builds a generated app, verifies licensing and
sync preservation, and removes its scratch directories. It also runs in the `complete` kit tests.

## What's inside

The CMake project and installed package are named `cmake_template`. The illustrative library
is named `example` (`nom::example`); its code and tests exercise the build system.

- **Example library `example`** (`src/example/`): the native named module `nom.example`, with
  interface partitions, a template, compiled implementation units, a config-like type, and a
  macro header. JSON parsing uses a third-party header behind the module API.
- **Apps:** `hello` through `import nom.example;`
  (`build/dev/bin/hello build/dev/config/hello/settings.json`); `boost_example`, which adds
  Boost's program options, filesystem and gzip streams (`build/dev/bin/boost_example --help`);
  and lab experiments in `apps/sandbox/`.
- **Tests:** `tests/unit/` holds Catch2 suites that import the module; `tests/integration/`
  checks library usage from a separate project and config installation; `tests/kit/` checks the
  kit and its tools with throwaway projects and repos. They are labeled `unit`, `integration` and
  `kit`: `ctest --preset dev` runs the unit tests, `ctest --preset complete` all of them, and
  `ctest --preset complete -L kit` one label.
- **Python package:** the optional `nomisma_example` wheel exposes the example C++ API and
  bundles its shared library. [Opt-in checks][wheel-checks] cover source and
  installed-library builds.
- **Build system:** presets, the CMake kit (`cmake/kit/`), dependencies as submodules in
  `external/`, and Boost from system packages.
- **Checks and CI:** SPDX headers, formatting, naming and the release-tag check, on a shared CI
  image. Validate a newly initialized repo locally with `./bootstrap.sh`.
- **Lab:** [docs/lab/][lab].

## Example wheel checks

The checks build the `nomisma_example` wheels, install them in fresh virtual environments and
call the native API outside the source and build trees, without the original native artifacts.
They also check metadata and bundled runtime libraries. The `ci-template` workflow runs them;
locally, create the [packaging environment][wheels], then:

```bash
cmake --preset ci -DCMAKE_TEMPLATE_TEST_PYTHON_PACKAGE=ON \
  -DNOM_PYTHON_EXECUTABLE="$PWD/build/python-env/bin/python"
ctest --preset ci -R python_package --output-on-failure
```
## Standard-library module review

The examples use C++23 `import std;` with CMake 4.4 or newer and `IMPORT_STD` in the shared
target helpers. The focused
[test][module-test] covers standard containers and algorithms
across a module/implementation boundary, template instantiation in the consumer, and Catch2
macro headers alongside imports. The [option checks][option-checks]
exercise interface-library diagnostics and experimental-warning selection through real presets.
The existing library usage tests cover both `FetchContent`
and installed-package consumers. Setup and limitations are in [the build guide][modules].

```sh
cmake --fresh --preset complete
cmake --build --preset complete
ctest --test-dir build/complete --output-on-failure -R 'std_modules|library_usage'
```
<!-- template-only:end -->

[license]: LICENSE
[policy]: project_license.json
[mit]: cmake/kit/LICENSE
[licensing]: docs/kit/new_repo.md#licensing
[toolchain]: docs/kit/build.md#toolchain
[build]: docs/kit/build.md
[agents]: AGENTS.md
[docs]: docs/README.md
[guide]: docs/kit/howto.md
[changelog]: CHANGELOG.md

<!-- template-only:begin -->
[new-repo]: docs/kit/new_repo.md
[wheel-checks]: #example-wheel-checks
[lab]: docs/lab/README.md
[wheels]: docs/kit/build.md#native-python-wheels
[module-test]: tests/kit/std_modules/std_modules_test.cxx
[option-checks]: tests/kit/std_modules/check_test.py
[modules]: docs/kit/build.md#modules
<!-- template-only:end -->
