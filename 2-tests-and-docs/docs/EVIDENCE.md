# What has been tested

How the program was tested, what came out, and what the tests cannot show. The survey and the comparison with INSTAT's press releases were run on version 0.10.1. The test suite last ran on Windows with Python 3.14.2 and pandas 3.0.6. GitHub also runs it on Windows, Linux and macOS with Python 3.11 and 3.14 on every change.

Commands in this document are run in the `1-program-and-build` folder.

## 1. Real INSTAT files

The program was run over a spread of real files from instat.gov.al. They were downloaded through its own fetcher, one request at a time with a pause between requests, so the test was as gentle on the server as normal use.

148 files were tried: every file on 17 topic pages (118 files) and 30 census tables, 15 `.xls` and 15 `.xlsx` (the census page offers 266 files). Four links, all on the wages page, no longer work (HTTP 404 on INSTAT's own site) and the program says so in plain words. The other 144 files (124 `.xlsx`, 11 old `.xls`, 9 Excel 2003 XML saved as `.xls`) were read without a crash. They held 276 tables with 118,483 observations. In 252 of those tables (91.3 %) none of the program's own checks failed, and 128 of the 144 files (88.9 %) had no table with a failed check. The HTML report, Excel, SQLite and CSV exports worked on every file.

| Topic page | Files | Tables | Flagged | Observations |
|---|---:|---:|---:|---:|
| Census of Population and Housing (sample) | 30 | 52 | 7 | 17,723 |
| Transport, accidents and road vehicles | 16 | 18 | 2 | 5,416 |
| National accounts | 13 | 42 | 0 | 3,104 |
| International trade in goods | 9 | 9 | 0 | 1,304 |
| Consumer price index | 8 | 9 | 0 | 33,091 |
| Employment and unemployment (labour force survey) | 8 | 8 | 0 | 1,160 |
| Migration and migrant integration | 8 | 8 | 0 | 358 |
| Education | 7 | 8 | 3 | 521 |
| Agriculture | 6 | 78 | 6 | 12,878 |
| Energy | 6 | 6 | 2 | 1,216 |
| Harmonised index of consumer prices | 6 | 7 | 0 | 32,898 |
| Births, deaths and marriages | 5 | 5 | 0 | 772 |
| Construction | 5 | 7 | 2 | 1,236 |
| Health | 5 | 7 | 2 | 418 |
| Producer price index | 5 | 5 | 0 | 5,206 |
| Tourism | 5 | 5 | 0 | 1,039 |
| Industrial production | 1 | 1 | 0 | 78 |
| Wages (5 files listed, 4 of them dead links) | 1 | 1 | 0 | 65 |

Flagged means that one of the checks in section 4 failed. A flagged table is marked in the app and in the report as probably read wrongly, with a lower confidence and a warning at the top. It is not hidden.

`tools/survey_baseline.json` keeps how each of these files was read, together with a hash of the file. `python tools/survey.py --check tools/survey_baseline.json` reads the same files again and says whether a change to the program changed a reading.

## 2. Against INSTAT's own figures

The checks of section 4 only show that a table agrees with itself. This compares the program with something independent: the figures that INSTAT's staff wrote into the press release of the same data. `tools/check_published.py` takes ten releases (consumer prices and the harmonised index of September 2026, GDP of the second quarter of 2026 and of 2025, the labour force survey, wages, building permits and births of the second quarter of 2026, foreign trade of September 2026 and accommodation of August 2026). It finds each figure the release states in the program's reading of the Excel tables on the same page, or works it out the way INSTAT does (an annual change from the index, a change in percentage points from two rates), and compares the two at the precision INSTAT published. [PUBLISHED_COMPARISON.md](PUBLISHED_COMPARISON.md) lists every figure with the text it was found in.

149 figures were compared, and none was skipped (the tool says so when it cannot find one).

- 140 are equal after rounding as INSTAT rounds.
- 1 is equal when INSTAT's own rounded levels are used. The fall of the unemployment rate is published as -0.2, which is 8.3 minus 8.5, while the unrounded levels give -0.26.
- 7 are close by design. They are the contributions of product groups to inflation, which the program works out from the published weights without chain-linking. The largest deviation from INSTAT's figure is 0.015 percentage points (Transport), and up to 0.02 is accepted.
- 1 differs, and the difference is in INSTAT's own press release. Its Table 1 gives the Transport index for September 2026 as 112.8, while the Excel table the program reads says 112.92. The Excel table agrees with INSTAT's published annual rate for Transport (12.4 %): 112.92 against 100.42 a year earlier gives 12.45 %, while 112.8 would give 12.3 %. The other twelve divisions agree with Table 1 to rounding.

The comparison also found two defects in the program that none of its own checks could see, because both left every number intact.

- Quarters written as Roman numerals (`II/23`, `I - 22`) were not recognised as periods. Seven real files, among them the wage table, three tables of building permits, births and deaths by prefecture and the quarterly electricity balance, were read as one-year snapshots made of hundreds of one-point series. All seven had passed every check.
- A thousand marker written against the currency (`000Lekë / 000ALL`) was not recognised, so the unit was taken from the title. The value of building permits was read as 15,959,638 buildings instead of ALL 16.0 billion.

Both are fixed, with tests. After the fixes the wage figures (92,150 ALL, +9.8 % on a year) and the building-permit figures (460 permits, +30.7 %, and ALL 16.0 billion, -13.2 %) agree with INSTAT's releases, and the other 141 of the 148 real files read exactly as before.

This does not show that every cell of every table is right. These are the headline figures of ten recent releases and INSTAT publishes about 640 files. The tables on the site can be revised after a release, and a release can contain a slip, so a difference can be on either side. It does show that passing every check is not the same as being right: seven files were wrong and clean. The 91 % of clean tables in section 1 measures consistency, not correctness.

## 3. Layouts the first runs found

The first run showed that the program was merging rows silently in some layouts, and that its duplicate check could not see it in tables without a time axis. After the layout detection was fixed and the check extended, the number of tables with colliding values fell from 40 to 13. The layouts, all taken from real files:

- a breakdown under its parent row whose rows repeat the names above it (census: "Other citizenship" followed by its countries). The program finds where the breakdown ends because its rows add up to the parent;
- group heading rows (Total, Males, Females) with the same age groups under each, as in the labour force survey;
- the same rows twice on one sheet (counts, then shares; production, then consumption);
- an annual block above a quarterly block, with the year written only on the first quarter's row (quarterly GDP, two workbooks);
- periods written once at the top of a group (`T1.2023` above Total, Male, Female);
- quarters written `2017-4` (read as April 2017), codes kept as text beside the names (`B`, `06`, `21`), a row of column numbers (`1 2 2a 3 ...`), and a stray number in a title row that became a one-value table (consumer price index).

Each has a test built from the same pattern in `test_readers.py`.

## 4. What the checks are

The program checks every table it reads. All cells have a value, there are no gaps between periods, there is at most one value per series and period, percentages lie between 0 and 100, the parts add up to the stated total (regions to the national figure, age groups to the total), the consumer price index contributions add up to the headline, and the identities of national accounts and trade hold.

These are consistency checks. They catch most misreadings, because a misread table usually breaks one of them. But a table can pass every check and still be read wrongly, for example with two columns swapped in a way that keeps the sums. The values were compared with INSTAT's published figures only for the headline figures of ten releases (section 2), not cell by cell. And a failed parts-add-up check can also mean that INSTAT's own table does not add up, because of rounding or a missing category.

24 tables still carry a failed check, 29 failed checks in all (15 duplicate observations, 14 parts that do not add up). They are 7 census tables (women by number of children, by urban or rural area, with disabilities, ever-married women, occupied dwellings), 2 tables of building permits, the 6 sheets of the agriculture yearbook, railway accidents and road vehicles by age (2), the two electric power balances, school and university enrolment (3) and the activity of health services (2). [LIMITATIONS.md](LIMITATIONS.md) says what is wrong with each kind.

## 5. Automated tests

There are 1,946 tests. They need no network and no browser, and the whole run takes a minute or two. Together they run 96 % of the program's statements and branches (`python -m pytest --cov`; the floor in `pyproject.toml` is 88 %, which stops the figure from sliding and is not a goal). `ruff` finds nothing in the program, the tools or the tests, `mypy` finds no type problems in the program, and `bandit` reports nothing apart from a few warnings that do not apply, which are marked in the code (the commands are in section 7, the settings in `pyproject.toml`). The tests are in `2-tests-and-docs/tests` and cover:

- the exact recovery, cell by cell and in English and Albanian, of the numbers written into seven synthetic workbooks that imitate INSTAT layouts (consumer prices, labour force survey, national accounts with cover and contents sheets, foreign trade, population with a two-level header, tourism, wages with `..` and `-` markers);
- hostile and broken files (empty, truncated, wrong format, XML entity bombs, oversize parts, too many merged ranges, a header made of 50 asterisks), which end in a message and never in a crash or a hang;
- the web server over real HTTP: who may use it, request limits, every endpoint, every export, bad input, concurrency and shutdown;
- every export, opened in an independent reader (openpyxl for Excel, `sqlite3`, the `csv` module, an HTML parser);
- an Albanian version of every sentence of the interface and the findings, with matching placeholders;
- the part that talks to the internet, against played-back answers: it never connects to a local or private address, not through a redirect or a look-alike host name either, it refuses error pages sent as files and over-large files and pages, retries throttling with a growing pause, remembers files by their content and never reads outside its folder;
- repeated sheets and blocks (a sheet per prefecture, a block per sex), which are combined into one table with every number checked cell by cell, and left apart when their titles, layouts or block names differ;
- the wording of the findings (the highest, the lowest, a change of pattern, a ranking, a gap, the movers), pinned for made-up series whose right sentence is known, with the thresholds at which a sentence appears or disappears.

### Do the tests notice a mistake?

A passing run says little unless the tests would fail when the program is wrong, and "96 % covered" only says that a line ran. So the tests were also measured the other way round. `tools/mutation_test.py` takes a copy of the repository and changes one comparison, arithmetic or boolean operator, one `not` or one number in a module (`>` becomes `>=`, `+` becomes `-`, `30` becomes `31`), then runs the tests. A change that makes a test fail is noticed. One that leaves every test green is a survivor, a place where a wrong program would have passed. The places are a random sample of 22 per module, and the same seed gives the same places.

The first set of tests noticed 43 % of 176 changes in eight modules. It had run the code and checked that nothing crashed, but asserted almost nothing about the consistency checks (1 of 22 changes noticed), the trend and outlier statistics (5 of 22) or the wording of the findings (5 of 22). Tests were then written for the survivors, with the right answer worked out by hand each time. That found eight defects, which are fixed. Among them were the Albanian word `përqindje` not being read as a percentage, an index "same month of the previous year = 100" being read as "previous year = 100", a series that rises by the same step every month being reported as having unusual months, and a value of exactly zero being written `ALL 0.0000`. None of them changes the clean data of the 148 real files.

A fresh sample was drawn later, over eleven modules, before the last round of tests was written. The tests noticed 180 of its 242 changes (74 %), about three in four. The weak places were `analysis/recipes.py` (5 of 22, since covered by value-based tests in `test_recipes.py`), `semantics/interpret.py` (10 of 22) and `excel/layout.py`, the part that finds the table in a sheet (9 of 22). The last two have had no second round of tests. Their real protection is the survey over real files (section 1), which needs the internet and is not part of `pytest`. Read the figures as an order of magnitude: 22 places per module give a margin of roughly 20 points, and a sample is not the whole module.

To repeat it on a module you changed, give the tool a copy of the whole repository, because it rewrites the module in it:

```
python tools/mutation_test.py COPY instatkit/analysis/checks.py --count 22 --seed 7 --out checks.json
```

## 6. The interface

`tools/screenshots.py` starts the program (or the stand-alone `.exe`), drives Edge, Chrome or Chromium like a person, saves the pictures in `2-tests-and-docs/docs/screenshots` and fails on anything the browser reports: console errors, uncaught exceptions, failed requests and Content-Security-Policy violations. The journey opens the demo and every tab, exports the report (which must load nothing from other sites), switches to Albanian in the dark theme, goes to a 390 px wide phone screen (nothing may scroll sideways, and the results have to be in view after a file is opened), opens a file that is not a spreadsheet and presses Stop, after which the program has to end by itself. Given `--xlsx` and `--xls` it also opens real INSTAT files. It exits with code 0 only if all of that worked and the browser reported nothing.

Looking at its pictures found two things no test had noticed: after a file was opened on a phone, the results were below the "Get data" cards instead of in view, and the Quality tab said some sentences twice. Both are fixed.

The repository has no automated accessibility test, nothing was tried with a screen reader and no specialist has audited the page.

The web version is described in [WEB.md](WEB.md). It runs the same browser journey with `python tools/screenshots.py --web site`.

## 7. Reproduce it

```
python -m pip install -e ".[dev]"
python -m pytest --cov                    # section 5
mypy && bandit -q -c pyproject.toml -r instatkit
python tools/survey.py                    # sections 1, 3 and 4: downloads about 150 files from instat.gov.al
python tools/survey.py --census 0         # without the census tables
python tools/check_published.py --out ../2-tests-and-docs/docs/PUBLISHED_COMPARISON.md   # section 2, needs pypdf
python tools/screenshots.py               # section 6; --xlsx FILE and --xls FILE add a real INSTAT file
```

INSTAT publishes about 640 Excel files and 148 were tried here. The results will change as INSTAT changes its files. The way to find out whether the program works on a file you care about is to open it and look at the How it was read tab.
