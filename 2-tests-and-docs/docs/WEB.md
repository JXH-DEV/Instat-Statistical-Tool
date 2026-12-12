# The web version

INSTAT Explorer also runs as a web page with nothing to install. You open the page, drop in an Excel or CSV file and read the results. It is the same Python code and the same page as the local program, running inside the visitor's browser. Files are read in the browser and never sent to a server, because the site is only a set of static files.

## How it works

```
page (app.js)  ->  bridge.js  ->  Web Worker (pyworker.js)  ->  Pyodide: Python 3.14 + numpy + pandas + xlrd
                                                                 runs instatkit.web.embedded.handle()
```

The page asks for `/api/state`, `/export?...` and so on, as it does from a local server. `bridge.js` hands each request to a Web Worker that runs the program's own Python through [Pyodide](https://pyodide.org) and returns the reply. Pyodide, numpy, pandas and xlrd are served from the site itself and checked against pinned hashes when the site is built, so the browser contacts no other server: no CDN and no analytics.

## What it can and cannot do

- It opens uploaded files (`.xlsx`, `.xls`, Excel 2003 XML, `.csv`) and the demos, and offers every tab and every export of the local program: insights, explore, clean data, how it was read (with corrections), quality, and the HTML report, CSV, Excel, SQLite and zip.
- It cannot search or download from instat.gov.al, because a browser does not let a page read another site's files. Download the file from INSTAT's page and upload it. The page says so.
- Nothing is kept between visits. Open files live in the page, and switching the language loads the other language's page, so open files are closed.
- The first visit downloads about 22 MB (the Python interpreter and the libraries), and the browser keeps them afterwards. Starting takes a few seconds. In the tests a file took between 0.1 and 7 seconds to read. The slowest was the agriculture yearbook, 73 tables in 325 KB.
- A very large file can use up the memory a browser gives one tab. The local program is the better tool for those.
- It needs a current Chrome, Edge, Firefox or Safari (module Web Workers and WebAssembly), and it has to be served over http or https. It does not work from a `file://` address.

## Is it the same program?

It is the same code. On 12 real INSTAT files (the wage workbook with Roman-numeral quarters, an old `.xls` census table, the 13-table GDP workbook, consumer prices, labour force, births, building permits, tourism, trade, electricity, a census cross-tabulation and the 73-table agriculture yearbook) the clean data exported by the web version was identical to the local program's, table by table. The only differences come from the system. A CSV written on Windows ends its lines with CR LF and the web version's with LF, and the byte-order mark at the start of the file is dropped by the browser's decoder. The web version has the pandas that Pyodide ships (3.0), and the local program has the one it was installed with.

## Building and hosting it

Run these in the `1-program-and-build` folder:

```
python tools/build_web.py --out site        # needs an internet connection the first time
python -m http.server -d site               # to try it: http://localhost:8000
```

`site` is a folder of static files, about 22 MB, that any web host can serve. Every address in it is relative, so it also works from a sub-folder. The scripts, the style sheets, the worker and the program's package carry the version in their address, so a new release is never mixed with the files of the last one when a host lets browsers keep files for a few minutes.

### On GitHub Pages

`.github/workflows/web.yml` builds the site on every push and pull request, clicks through it in a real browser, and on `main` publishes it at `https://<user>.github.io/<repository>/`. Set the source to **GitHub Actions** once, under Settings, Pages. With the default, "Deploy from a branch", GitHub also turns the README into a page after every push, and until the program is published again, about a minute later, that page is the one people see.

The build downloads Pyodide once into `.web-cache` and refuses anything whose hash differs from the one pinned in `tools/build_web.py` (Pyodide 314.0.7). To move to a newer Pyodide, change the version and the pinned hash together and check the result with `python tools/screenshots.py --web site`. `site/THIRD-PARTY.txt` lists what the site contains and under which licence (Pyodide is MPL-2.0).

## Testing

`python tools/screenshots.py --web site` serves the built site and runs the same journey as for the local program in a real browser: the demo, every tab, Albanian, a phone-sized screen, the exported report and a file that is not a spreadsheet, and real files when you give them. It fails on any console error, failed request or Content-Security-Policy violation, and the workflow above runs it before every publication. The page carries a strict policy of its own (`script-src 'self'`, no inline script or style).
