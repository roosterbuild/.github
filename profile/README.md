<p align="center">
  <img src="https://raw.githubusercontent.com/roosterbuild/.github/main/profile/rooster-logo.svg" alt="Rooster" height="56">
</p>

<h3 align="center">Orchestrate dbt without Airflow.</h3>

<p align="center">
  A self-hosted scheduler and control panel for dbt Core. One binary, no DAG code, no metadata database to babysit.
</p>

---

**Rooster** runs your dbt projects on a schedule and shows every model as it runs. When something breaks, it tells you exactly which node failed and why.

- **One binary.** Scheduler, worker, web UI and storage in a single process. SQLite built in, Postgres when you grow.
- **Your dbt project, as is.** No Python DAG files and no dbt integration layer. dbt already knows your graph.
- **Live runs and lineage.** Watch models start and finish, read the logs as they stream, retry from the node that failed.
- **Data-state skipping** (opt-in). Rooster reads how many rows each model actually changed. When an upstream model changes nothing, its downstream models can be skipped instead of rebuilt.
- **Credentials stay with you.** Rooster only references profiles and targets in your `profiles.yml`. It never stores warehouse secrets.

### Install

    brew install roosterbuild/tap/rooster
    rooster serve

macOS and Linux. `.deb` and `.rpm` packages are on the [releases](https://github.com/roosterbuild/rooster-releases/releases) page.

### Status

Rooster is in **pre-release**. Expect rough edges and changes between versions. Feedback and bug reports are very welcome in [issues](https://github.com/roosterbuild/rooster-releases/issues).

<sub>dbt is a trademark of dbt Labs, Inc. Rooster is not affiliated with dbt Labs.</sub>
