# BMI Calculator

> BMI with WHO adult category.

## About

Computes body mass index from metric values and shows the adult category.

## Features

- Metric units
- Shows the adult WHO category

## Tech stack

HTML, CSS, JavaScript. Tests use Python, unittest and Playwright.

## Project structure

```text
bmi-calculator-web/
├── index.html
├── style.css
├── script.js
├── tests/test_app.py
├── requirements.txt
└── results/
```

## How to run

Open `index.html` in a browser.

To run the test:

```bash
pip install -r requirements.txt
playwright install chromium
python -m unittest discover -s tests -v
```

## Results

**Program output**

![Program output - screenshot](results/output-screenshot.png)

<details>
<summary>Test output</summary>

```text
test_app (test_app.AppTest.test_app) ... ok

----------------------------------------------------------------------
Ran 1 test in 0.750s

OK
```

</details>

## License

MIT
