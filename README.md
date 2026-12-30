# TestDino CircleCI Orb (deprecated)

> [!WARNING]
> This orb no longer works. The `tdpw upload` command it runs is retired, so the `upload_report` step fails. Use the [`@testdino/playwright`](https://www.npmjs.com/package/@testdino/playwright) reporter, which streams results while your tests run. If you need to send results after the run, see [Send a finished report](https://docs.testdino.com/cli/testdino-playwright-nodejs#send-a-finished-report).

## Switch to the reporter

1. Install the reporter:

   ```bash
   npm install --save-dev @testdino/playwright
   ```

2. Add it to your Playwright config, next to the reporters you already use:

   ```typescript
   // playwright.config.ts
   import { defineConfig } from '@playwright/test';

   export default defineConfig({
     reporter: [
       ['html', { open: 'never' }],
       ['@testdino/playwright', { token: process.env.TESTDINO_TOKEN }],
     ],
   });
   ```

3. In `.circleci/config.yml`, delete the `testdino/upload_report` step and the `testdino` entry under `orbs`.
4. Keep the `TESTDINO_TOKEN` environment variable. The reporter reads the same name.

If you use parallel containers, see the [CircleCI guide](https://docs.testdino.com/guides/playwright-circle-ci-cli#parallelism) to group them into one run.

## Links

- [CircleCI guide](https://docs.testdino.com/guides/playwright-circle-ci-cli)
- [Working example](https://github.com/testdino-hq/TestDino-Example/tree/main/playwright/circleci)
- [Support](mailto:support@testdino.com)

## License

[MIT](./LICENSE)
