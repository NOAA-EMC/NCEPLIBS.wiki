# Release process

1. Update issues and projects.
2. Update the `VERSION` file and ensure the change is included in the release tag.
3. Prepare the documentation:
   - **Repositories with GHA-based `docs.yml` workflow:** Ensure all documentation changes are included in the release tag. The workflow publishes the versioned documentation when the release is published.
   - **Other repositories:** Build the documentation and push it directly to the `gh-pages` branch.
4. Edit the release notes.
5. Publish the release on GitHub. For repositories with the documentation workflow, check the **docs** workflow and verify the versioned documentation.
6. Draft the next version’s release notes and start its project board (for example, `NCEPLIBS-w3emc-2.13.0`).
7. Update the [Spack package](https://github.com/spack/spack-packages/) with the new release. See [Spack recipes & maintenance](https://github.com/NOAA-EMC/NCEPLIBS/wiki/Spack-recipes-&-maintenance).

## Documentation workflow

For repositories using the GHA-based `docs.yml` workflow:
- Configure **Settings → Pages → Source** as **GitHub Actions**. The `gh-pages` branch must exist and be writable by the workflow; a PAT is not normally needed.
- Pushes to `develop` publish `/latest/`, overwriting each time.
- Pull requests build documentation but do not publish it.
- A published release builds documentation from its tag and saves it under `/<tag>/`. Existing version directories are preserved.
- If a release build fails, rerun its **docs** workflow. If that does not work, then the release must be manually built added to the `gh-pages` branch. Then re-run the workflow manually (`workflow_dispatch`) to incorporate the updated release docs.