# TestDino CircleCI Orb

[![CircleCI Orb](https://img.shields.io/badge/orb-testdino%2Ftestdino-blue)](https://circleci.com/developer/orbs/orb/testdino/testdino)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](./LICENSE)

A CircleCI orb that uploads Playwright test reports to [TestDino](https://testdino.com) from your CI pipeline. It runs the TestDino CLI (`tdpw`) over `npx`, so no extra install step is needed.

## What it does

| Capability | Detail |
|:---|:---|
| Upload reports | Sends the Playwright report directory to TestDino |
| Attachment control | Opt in to images, videos, traces, files, or full bundles |
| Custom paths | Point at specific JSON, HTML, or trace locations |
| Runs via `npx` | Uses `tdpw` directly, no global install |
| Token from env | Reads `TESTDINO_TOKEN` (or any env var name you pass) |

> TestDino is Playwright-only. The report directory must be a Playwright report.

## Requirements

- A Node.js environment in the job (the bundled `default` executor provides one via `cimg/node`)
- A TestDino API token (starts with `trx_`), stored as a CircleCI environment variable

## Quick start

```yaml
version: 2.1

orbs:
  testdino: testdino/testdino@1.0.0

jobs:
  test:
    docker:
      - image: mcr.microsoft.com/playwright:v1.40.0-focal
    steps:
      - checkout
      - run: npm ci
      - run: npx playwright test
      - testdino/upload-report:
          token: TESTDINO_TOKEN

workflows:
  test-workflow:
    jobs:
      - test:
          context: testdino-credentials
```

## Set the token

1. Get your token from the TestDino dashboard (it begins with `trx_`).
2. In **Project Settings → Environment Variables**, add `TESTDINO_TOKEN`.
   For shared use across projects, store it in a **Context** (e.g. `testdino-credentials`) and reference it with `context:` on the job.
3. Pass the env var *name* to the orb (`token: TESTDINO_TOKEN`), not the raw value.

## `upload-report` command

Add this step after your Playwright run.

| Parameter          | Type    | Default               | Description                                                 |
| :----------------- | :------ | :-------------------- | :---------------------------------------------------------- |
| `token`            | string  | `TESTDINO_TOKEN`      | Token value or name of the env var holding it               |
| `report_directory` | string  | `./playwright-report` | Directory containing the Playwright report                  |
| `upload_images`    | boolean | `false`               | Include image attachments                                   |
| `upload_videos`    | boolean | `false`               | Include video attachments                                   |
| `upload_traces`    | boolean | `false`               | Include trace files                                         |
| `upload_files`     | boolean | `false`               | Include file attachments (`.md`, `.pdf`, `.txt`, `.log`)    |
| `upload_html`      | boolean | `false`               | Upload the full HTML bundle (JSON + HTML + images + videos) |
| `upload_full_json` | boolean | `false`               | Upload everything (JSON + images + videos + files)          |
| `json_report`      | string  | `""`                  | Path to a specific JSON report                              |
| `html_report`      | string  | `""`                  | Path to a specific HTML report                              |
| `trace_dir`        | string  | `""`                  | Path to a specific trace directory                          |
| `verbose`          | boolean | `false`               | Enable verbose CLI logging                                  |

By default, only the JSON report uploads. Enable the flags above for richer artifacts.

## `upload-playwright-reports` job

A self-contained job that checks out the repo and uploads in one step, using the orb's Node.js executor.

| Parameter          | Type         | Default               | Description                             |
| :----------------- | :----------- | :-------------------- | :-------------------------------------- |
| `token`            | env var name | `TESTDINO_TOKEN`      | Env var holding the TestDino token      |
| `report_directory` | string       | `./playwright-report` | Path to the Playwright report directory |
| `node_version`     | string       | `lts`                 | `cimg/node` image tag for the executor  |

```yaml
workflows:
  upload:
    jobs:
      - testdino/upload-playwright-reports:
          context: testdino-credentials
```

## Examples

**HTML bundle with verbose logging**

```yaml
- testdino/upload-report:
    token: TESTDINO_TOKEN
    upload_html: true
    verbose: true
```

**Full bundle**

```yaml
- testdino/upload-report:
    token: TESTDINO_TOKEN
    upload_full_json: true
```

**Custom paths with images and videos**

```yaml
- testdino/upload-report:
    report_directory: "./test-results"
    token: TESTDINO_TOKEN
    upload_images: true
    upload_videos: true
    json_report: "./test-results/results.json"
    html_report: "./test-results/index.html"
```

See [`src/examples`](./src/examples) for full workflow files.

## Repository layout

```
src/
├── @orb.yml          # Orb metadata
├── commands/         # upload_report command
├── jobs/             # upload_playwright_reports job
├── executors/        # default Node.js executor (cimg/node)
├── scripts/          # install + upload shell scripts
└── examples/         # basic and advanced usage
.circleci/            # orb build, test, and publish pipeline
```

## Links

- [TestDino Documentation](https://docs.testdino.com)
- [TestDino Website](https://testdino.com)
- [Orb on CircleCI Registry](https://circleci.com/developer/orbs/orb/testdino/testdino)
- [Authoring CircleCI Orbs](https://circleci.com/docs/orb-intro/)

## License

[MIT](./LICENSE)
```

### What I changed vs. the current README
