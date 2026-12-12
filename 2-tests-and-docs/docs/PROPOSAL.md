# INSTAT Explorer: a short brief for INSTAT and the institutions that use its data

INSTAT Explorer is an independent project. Nobody at INSTAT or in government has reviewed the program or this text. The numbers below come from [EVIDENCE.md](EVIDENCE.md) and the limits from [LIMITATIONS.md](LIMITATIONS.md).

## The problem

INSTAT publishes about 640 Excel tables, made to be read by people. Titles are stacked in two languages, years are text (` 01-17`), headers run across merged cells, footnotes sit among the data and the census tables are old `.xls` files. Before a student, a journalist, an analyst or a researcher can use a table in a pivot table, R or Python, someone has to clean it by hand, and everyone cleans it a little differently.

## What exists

A free program (MIT licence) that runs on the user's own computer, in English and in Albanian. It reads an INSTAT table and shows how it understood the sheet, so that the reader can check and correct it. It produces one tidy row per number with the original cell reference (`D7`) next to it, runs consistency checks, writes plain-language findings from fixed rules (no AI service, and nothing leaves the computer) and exports a self-contained report, CSV, Excel and SQLite files that name INSTAT as the source.

It needs no account and no administrator rights, runs on an old laptop, works offline except when the user asks it to fetch a file from instat.gov.al, and comes for Windows as a double-click program.

![Findings in plain sentences and charts for a monthly consumer price index (invented demo data)](screenshots/02-insights.png)

The How it was read tab shows the original sheet coloured by what the program decided each part is. This is a real INSTAT census table in the old `.xls` format. Twelve sheets, one per prefecture, were combined into one table.

![A real INSTAT table with the sheet coloured by role](screenshots/14-real-xls-how-it-was-read.png)

## What was tested

- 148 real INSTAT files, 144 of them readable (four links no longer work on INSTAT's site), holding 276 tables. In 91 % of the tables no check failed. The others are marked on screen as probably read wrongly.
- 149 figures from ten INSTAT press releases (consumer prices, GDP, labour force, wages, trade, building permits, births, tourism and more), worked out from the Excel tables and compared with what INSTAT states. 140 are equal after rounding, 1 is equal when INSTAT's rounded levels are used, 7 are close (approximate by design) and 1 differs, in a cell of INSTAT's own table. The comparison also found two reading defects in the program, now fixed, that none of its own checks could see.
- 1,946 automated tests that run 96 % of the program's statements and branches.
- The program driven in a real browser, in both languages, light and dark and at phone width, with no console error, failed request or security-policy violation.
- It is local only, asks for an access token and has no telemetry ([SECURITY_AND_PRIVACY.md](SECURITY_AND_PRIVACY.md)).

## What is still missing

- It was compared with INSTAT's published figures only for the headline figures of ten releases. "No check failed" is not the same as "correct": seven files were wrong and clean until that comparison. Most of INSTAT's 640 files have not been tried.
- Accessibility has not been tested with a screen reader.
- The Windows files are unsigned (the build recipe is in the repository), and everything was tested on Windows only.
- It is for one user at a time and does not replace a statistical database (it does not read PxWeb).

## What would help

1. A test corpus from INSTAT: the files INSTAT cares most about, with the published figures, so that "no check failed" can become "matches the publication", and so that layouts INSTAT is about to change can be tested before they are published.
2. An accessibility audit with assistive technology, if the program is to be recommended to schools and offices.
3. Code signing of the Windows files, so that IT departments can allow them. The build is in this repository (`1-program-and-build/packaging/build_release.py`), and the signing certificate is what is missing.
4. A decision on ownership and naming: who maintains it, whether INSTAT wants to link to it or host it, and the wording that keeps it clear that it is an independent tool. The MIT licence already allows INSTAT to adopt, change and redistribute it.
5. A pilot with a school, a university department and an office that uses INSTAT data, to learn which of the remaining layouts matter.

None of this needs the program to change shape. It is about checking it against the people who know the data best.

## Contact

JXH-DEV, https://github.com/JXH-DEV/Instat-Statistical-Tool
