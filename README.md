# TestDino
## testdino-circleci-orb

**Language:** Shell (100%)

A CircleCI orb for integrating TestDino with your Playwright test workflow. This orb simplifies uploading Playwright test reports with configurable attachment options.

### Features

- Upload Playwright test reports to TestDino
- Flexible attachment options (images, videos, HTML, traces, files)
- Support for custom report paths
- Verbose logging option
- Support for custom API endpoints
- Simple integration with existing CircleCI workflows

### Quick Start

```yaml
version: 2.1

orbs:
  testdino: testdino/testdino@1.0.0

workflows:
  test-workflow:
    jobs:
      - test:
          context: testdino-credentials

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
```

### Documentation

For comprehensive documentation and usage examples, see [src/README.md](./src/README.md)

### Links

- [TestDino Documentation](https://docs.testdino.com)
- [TestDino Website](https://testdino.com)
- [CircleCI Orb Documentation](https://circleci.com/docs/2.0/orb-intro/)
