# Known limitations

What the program does not do well, or at all. [EVIDENCE.md](EVIDENCE.md) has the measurements behind it.

## Tables it flags or reads imperfectly

Of the 276 tables in the 148 real files that were tried, 24 fail one of the program's checks. They are shown with a warning and a low confidence. The causes seen so far:

- Rows whose names repeat under several parents, with no total to tell them apart (the electric power balance, school and university enrolment, railway accidents, the activity of health services). Two or more rows get the same name, so their values collide. The How it was read tab shows it, and a correction there can fix it.
- A parts-add-up check that fails although the file is read as written (the agriculture yearbook, building permits, several census tables). Either the categories overlap, a subtotal is listed as a category, or INSTAT's own figures do not add up. The program cannot tell which.
- Cross-tabulations with a header more than two levels deep (census tables of women by number of children, by disability). The breakdowns get generic names (`category`, `category_2`). The values are right, the names are not always meaningful.

## Other limits of the reading

- The checks are consistency checks. A table can pass all of them and still be read wrongly: seven real files did, until the headline figures of INSTAT's press releases were compared with the tables ([PUBLISHED_COMPARISON.md](PUBLISHED_COMPARISON.md): 149 figures from ten releases agree, with one difference that is in INSTAT's own table). That is a sample of headline figures, not a check of every cell of the 640 files.
- A footnote in the middle of a table is recognised when it starts like one (`(*)`, `*`, `Note`, `Burimi`). A note written as a plain sentence is taken for a heading.
- Nested breakdowns are found by their sums. A breakdown whose rows do not add up to the row above it is kept apart by name only.
- INSTAT's statistical database (PxWeb) is not supported, and neither are `.xlsb`, `.ods` or PDF.
- Inflation contributions are approximate: they use the published weights and ignore chain-linking.
- The findings come from fixed rules. They describe what the numbers did, never why, and the "possible context" next to an unusual month is a short list of known events, not an explanation. Check anything you plan to publish against INSTAT's own publication.
- Some weak spots of those rules were found by trying odd series and have not been changed:
  - a series with two regimes (a long flat stretch, then a long stretch of small steady changes) can report the first step of the second regime as unusually large, although it is small;
  - a smooth series with a kink can be called seasonal when the gap between its best and worst month is only about 1 %;
  - a trend over a few months is also stated per year, which can give very large figures (hundreds of percent) that mean little;
  - a figure that falls exactly halfway between two roundings is rounded to the even digit (6.25 is written 6.2);
  - a percentage written in brackets, `(5%)`, is text, not a number.

## The program and its surroundings

- The web version ([WEB.md](WEB.md)) cannot search or download from instat.gov.al, because browsers do not let a page read another site's files, so files have to be uploaded. Open files are lost when the page is closed or the language is switched, and a very large file can use up the memory of a browser tab.
- 1,946 tests pass and cover 96 % of the statements and branches, but running a line is not checking it. When one operator or number is changed at a time ([EVIDENCE.md](EVIDENCE.md), section 5), the tests notice about three changes in four, but only 9 of 22 in `excel/layout.py` (the part that finds the table in a sheet) and 10 of 22 in `semantics/interpret.py` (titles, units, measures). Their real protection is `tools/survey.py` over the 148 real files. It needs the internet for the first download (after that, `--offline --check tools/survey_baseline.json` compares every file with how it was read before) and is not part of the test run. The wording of the findings is pinned by tests for a few dozen made-up series, not for every shape a real series can take.
- On every change GitHub runs the tests on Windows, Linux and macOS with Python 3.11 and 3.14 (`.github/workflows/ci.yml`) and clicks through the program in a browser on Linux. By hand it has only been tried on Windows. Python 3.12 and 3.13 are not in that matrix. The `.exe` and the zips are still built by hand (`packaging/build_release.py`); the workflows build and try the wheel and the web version, but publish no release.
- It is a local application, not a multi-user service. `--share` lets a class use one computer's copy over plain HTTP (see [SECURITY_AND_PRIVACY.md](SECURITY_AND_PRIVACY.md)). There are no accounts, no saved sessions and no history, and open files are lost when the program stops.
- There is no automated accessibility test, and the page has not been tried with a screen reader or audited by a specialist.
- The Windows `.exe` and the portable zip are not code-signed. They are built from this repository (`1-program-and-build/packaging/build_release.py`), and a fix in the source reaches them only with the next release build.
- Files are limited to 50 MB, 20,000 rows by 1,024 columns per sheet and 1,000,000 observations per table. INSTAT's files are far below this, and larger ones are cut short with a warning.
- Category names follow the language switch when the file has both languages or the built-in glossary knows the word. Anything else stays as INSTAT wrote it.

## What would make it better, in this order

1. A test corpus from INSTAT, with the figures checked against the published tables, to turn "no check failed" into "correct".
2. An accessibility audit with assistive technology.
3. A code-signing certificate for the Windows files (the build itself is in `1-program-and-build/packaging`).
4. Handling of the remaining layouts in the first list above (a correction made by hand in the app already works for most of them).
5. Optionally, saving the open files between sessions and reading from PxWeb.
