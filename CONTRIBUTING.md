# Contributing to Upwind

If something looks wrong in the atlas, include the place or monitor, the year,
and the layer you were viewing in your [bug report](https://github.com/apandya55/Upwind/issues/new?template=bug_report.yml).
For a problem in the local workspace, add the command or steps that reproduce it.
Use a small sample without private sensor records if the report needs an input
file. See the [code of conduct](CODE_OF_CONDUCT.md).

## Local checks

Follow the [quick start](README.md#quick-start) to install dependencies. Generate
a small test release for the national API tests and run the backend suite from the
repo root:

```sh
.venv/bin/python scripts/create_test_release.py --output-root .local/backend-test-data
UPWIND_NATIONAL_RELEASE_DIR=.local/backend-test-data/release \
  UPWIND_OSM_ROADS_DIR=.local/backend-test-data/context/osm_roads/raw \
  .venv/bin/python -m pytest backend/tests
```

For frontend changes, build the app and run the browser tests. Playwright starts
its own API and Vite servers.

```sh
cd frontend
npm run build
npx playwright install chromium
npm run test:e2e
```

## Pull requests

Commit related changes together. Use a short subject that names the change,
such as `Handle missing monitor years`. Add a body if the reason would be hard
to reconstruct from the diff.

In the pull request, describe what changed and list the checks you ran. Include
a screenshot for a visible change. When changing a model or data transform,
include a test and say which sources, assumptions, or coverage rules changed.
Keep monitor readings, place estimates, and reported emissions separate.
Leave unsupported estimates blank.

Contributions are licensed under [Apache 2.0](LICENSE).
