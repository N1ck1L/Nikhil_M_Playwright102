# Playwright 101 — Selenium Playground (TestMu AI / LambdaTest)

Python + Playwright + pytest automation of the TestMu AI Selenium Playground
(https://www.testmuai.com/selenium-playground/), executed on the TestMu AI
(formerly LambdaTest) cloud grid across 2 browser/OS combinations in parallel.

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

## Capturing results for submission

After a run, open the TestMu AI Automation Dashboard to find the Test Session
IDs and confirm video recording, network logs, console logs, and
per-step screenshots were captured (all enabled via `LT:Options` in
`utils/lambdatest_capabilities.py`).

## Notes

- The Input Form Submit page uses native HTML5 `required`-field validation
  rather than a custom on-page error banner, so the empty-submit assertion
  checks the browser's constraint-validation state/message instead of a
  literal "Please fill in the fields" string (which never appears in the DOM).
