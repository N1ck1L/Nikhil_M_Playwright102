# Playwright 102 — Selenium Playground (TestMu AI / LambdaTest / HyperExecute)

Python + Playwright + pytest automation of the TestMu AI Selenium Playground
(https://www.testmuai.com/selenium-playground/), executed on the TestMu AI
(formerly LambdaTest) cloud grid, orchestrated in parallel across multiple
browser/OS combinations on the **HyperExecute** cloud grid (see
[hyperexecute.yaml](hyperexecute.yaml)).

## Scenarios covered

1. **Simple Form Demo** — enters a message, clicks "Get Checked Value", and
   validates the same message is echoed back under "Your Message:".
2. **Drag & Drop Sliders** — drags the "Default value 15" slider to 95 and
   validates the displayed range value.
3. **Input Form Submit** — submits the form empty (asserts native HTML5
   validation blocks it), then fills every required field (selecting
   "United States" from the Country dropdown by visible text) and validates
   the success message.

## Project structure

```
conftest.py                      # LambdaTest connection fixtures (capability matrix, page fixture)
hyperexecute.yaml                # HyperExecute job config (matrix, secrets, cache, artifacts)
.github/workflows/hyperexecute.yml  # Optional: trigger HyperExecute from GitHub Actions
pytest.ini                       # pytest configuration
requirements.txt                 # Python dependencies
.env.example                     # credential template (copy to .env)
utils/
  lambdatest_capabilities.py     # builds the LT:Options capabilities payload
pages/
  selenium_playground_page.py    # navigation (Page Object Model)
  simple_form_page.py
  slider_page.py
  input_form_page.py
tests/
  test_simple_form_demo.py       # Scenario 1
  test_drag_drop_slider.py       # Scenario 2
  test_input_form_submit.py      # Scenario 3
```

## Locator strategies used

At least 3 distinct locator strategies are used across the Page Objects:
- **Role-based**: `get_by_role("link", name=...)` for navigation.
- **Placeholder-based**: `get_by_placeholder("Please enter your Message")`.
- **CSS id / attribute selectors**: `#message`, `#showInput`, `#name`,
  `select[name='country']`, etc.
- **XPath**: locating the "Default value 15" slider by its visible label text.

## Setup

1. Create and activate a virtual environment, then install dependencies:
   ```powershell
   python -m venv venv
   .\venv\Scripts\pip install -r requirements.txt
   ```
2. Copy `.env.example` to `.env` and fill in your real TestMu AI credentials
   (Automation Dashboard → Access Key, top-right):
   ```
   LT_USERNAME=your_testmuai_username
   LT_ACCESS_KEY=your_testmuai_access_key
   ```

## Running the tests

Run all 3 scenarios across both browser/OS combinations **in parallel** with
pytest-xdist (each test is parametrized over the capability matrix defined in
`conftest.py`, so 3 scenarios × 2 combos = 6 parallel sessions):

```powershell
.\venv\Scripts\python.exe -m pytest -n 2 -v
```

Run a single scenario:
```powershell
.\venv\Scripts\python.exe -m pytest tests/test_simple_form_demo.py -v
```

## Browser/OS combinations

Defined in `CAPABILITY_MATRIX` in [conftest.py](conftest.py):
- Chrome, latest, Windows 10
- Microsoft Edge, latest, Windows 10

Both combinations use real, CDP-based browsers. Playwright's bundled
`pw-firefox` build was tried but dropped: its "Juggler" remote protocol is
version-sensitive between the local Playwright client (1.64.0) and
LambdaTest's grid-side bundled Firefox build, which caused every `pw-firefox`
session to be torn down immediately after connecting
(`TargetClosedError: Browser.new_context: Target page, context or browser
has been closed`), regardless of using the correct `firefox.connect()` call.

To add or change combinations, edit `CAPABILITY_MATRIX`.

## Running the tests on HyperExecute

[hyperexecute.yaml](hyperexecute.yaml) runs the same 3 scenarios on
LambdaTest's **HyperExecute** cloud grid using Matrix mode, so install,
dependency resolution, and the actual browser automation all happen on
HyperExecute's remote VMs instead of your machine.

Matrix:

| `matrix.os` (HyperExecute VM) | `matrix.browser` → LambdaTest capability |
|---|---|
| `win`   | `chrome` → `chrome-win10`, `edge` → `edge-win10` |
| `linux` | `chrome` → `chrome-win10`, `edge` → `edge-win10` |

This spins up **4 parallel VMs** (`win`+`chrome`, `win`+`edge`, `linux`+`chrome`,
`linux`+`edge`), satisfying "at least 2 different browser/OS combinations run in
parallel" twice over: 2 different HyperExecute host OSes, each exercising 2
different LambdaTest browser/OS combinations on the cloud grid.

`matrixEnvPrefix: true` exposes each matrix value as `HE_ENV_<key>` (e.g.
`HE_ENV_browser`). [conftest.py](conftest.py) reads `HE_ENV_browser` to filter
`CAPABILITY_MATRIX` down to the single browser that VM/task should exercise;
if the variable isn't set (a plain local `pytest` run), it falls back to
running the full matrix, so no behavior changes for local/dev runs.

### 1. Secret Management

`LT_USERNAME` / `LT_ACCESS_KEY` are referenced in `hyperexecute.yaml` as:
```yaml
env:
  LT_USERNAME: ${{.secrets.LT_USERNAME}}
  LT_ACCESS_KEY: ${{.secrets.LT_ACCESS_KEY}}
```
The actual values are never stored in the YAML or committed to git — add them
once in the HyperExecute Dashboard under **Organization Settings → Secrets →
Add Secret**, using the exact names `LT_USERNAME` and `LT_ACCESS_KEY`.

### 2. Injecting environment variables

`SIMPLE_FORM_MESSAGE` is injected via the `env:` block and read in
[tests/test_simple_form_demo.py](tests/test_simple_form_demo.py) via
`os.environ.get("SIMPLE_FORM_MESSAGE", "Welcome to TestMu AI")` — change the
value in the YAML (or override it per-run) to change the message typed into
the Simple Form Demo without touching test code.

### 3. Pre steps and dependency caching

```yaml
cacheKey: '{{ checksum "requirements.txt" }}'
cacheDirectories:
  - .pip-cache
pre:
  - python -m pip install --upgrade pip
  - pip install -r requirements.txt --cache-dir .pip-cache
  - playwright install --with-deps chromium
```
The pip download cache is keyed off a checksum of `requirements.txt`, so
repeat runs with unchanged dependencies skip re-downloading packages.

### 4. Post steps (optional)

```yaml
post:
  - echo "Completed ${matrix.browser} tests on ${matrix.os}"
```

### 5. Artifacts management

```yaml
uploadArtefacts:
  - name: JUnitReports
    path:
      - reports/**
mergeArtifacts: true
```
Each task writes a JUnit XML report to `reports/junit-<os>-<browser>.xml`
(`pytest --junitxml=...`); HyperExecute uploads these and merges all 4 tasks'
artifacts into a single downloadable archive from the job's dashboard page.
Per-session video, network, console, and screenshot capture (TestMu AI side)
remain enabled via `LT:Options` in `utils/lambdatest_capabilities.py`.

### Triggering a run

Locally, with the HyperExecute CLI (see LambdaTest docs for your OS's binary):
```powershell
.\hyperexecute.exe --user "$env:LT_USERNAME" --key "$env:LT_ACCESS_KEY" --config hyperexecute.yaml
```

Optionally via GitHub Actions ([.github/workflows/hyperexecute.yml](.github/workflows/hyperexecute.yml)):
add `LT_USERNAME` and `LT_ACCESS_KEY` as repository secrets
(**Settings → Secrets and variables → Actions**), then push to `main` or run
the workflow manually from the **Actions** tab.

## Capturing results for submission

After a run, open the TestMu AI Automation Dashboard to find the Test Session
IDs and confirm video recording, network logs, console logs, and
per-step screenshots were captured (all enabled via `LT:Options` in
`utils/lambdatest_capabilities.py`). For HyperExecute runs, also open the
HyperExecute job dashboard to show the 4 parallel tasks and the merged
artifacts download.

## Notes

- The Input Form Submit page uses native HTML5 `required`-field validation
  rather than a custom on-page error banner, so the empty-submit assertion
  checks the browser's constraint-validation state/message instead of a
  literal "Please fill in the fields" string (which never appears in the DOM).
