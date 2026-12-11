# Overview: Continuous integration in NCEPLIBS
NCEPLIBS repositories have continuous integration workflows for building and testing code modifications via GitHub Actions (GHA).

## Custom GitHub actions & reusable workflows
The NCEPLIBS team maintains several custom GitHub actions and reusable workflows to support many NCEPLIBS CI workflows (and may be of some use to other NOAA/NWS developers). See each action's repository for documentation, including usage examples.

| Action | Description |
| ------ | ----------- |
| [ci-install-intel-toolkit](https://github.com/NOAA-EMC/ci-install-intel-toolkit) | Installs Intel Classic & oneAPI compilers, MPI, and/or MKL |
| [ci-test-spack-package](https://github.com/NOAA-EMC/ci-test-spack-package) | Builds and tests packages through Spack |
| [ci-check-spack-recipe](https://github.com/NOAA-EMC/ci-check-spack-recipe) | Checks modified Spack recipes against CMakeLists.txt |
| [ci-build-nceplibs](https://github.com/NOAA-EMC/ci-build-nceplibs) | Checks out and builds various NCEPLIBS codes |
| [ci-build-cmake-code](https://github.com/NOAA-EMC/ci-build-cmake-code) | Checks out and builds GitHub-hosted CMake projects (i.e., individual NCEPLIBS codes) |
| [ci-cdash](https://github.com/NOAA-EMC/ci-cdash) | Generates and uploads CDash dashboards |
| [ci-llm-code-review](https://github.com/NOAA-EMC/ci-llm-code-review) | Experimental action for LLM-generated code reviews |
| [ci-validate-pr](https://github.com/NOAA-EMC/ci-validate-pr) | Reusable workflows for PR validation: LLM usage notice validation, custom contributor requirements, patch code coverage (used to require test coverage for new code using Codecov) |
| [spack-helpers](https://github.com/NOAA-EMC/spack-helpers) | Spack custom commands for stack validation, package swapping, Python venv creation, and misc. other tasks |

The ci-test-spack-package action optionally uses cached binary packages generated in a CI workflow under the [ci-common-build-cache](https://github.com/NOAA-EMC/ci-common-build-cache) repository.