# Installing and running it

For a teacher, a lab administrator or an IT department. No server, database, account or administrator rights are needed. Commands that start with `python tools/` or `python packaging/` are run in the `1-program-and-build` folder.

## Ways to run it

- Windows 10 or 11, 64-bit: take `INSTAT-Explorer-<version>-windows.exe` from the Releases page. Python is inside, so nothing else is needed. The first start unpacks about 100 MB into your user folder and takes about a minute.
- Windows, when the `.exe` is blocked or you want the program on a USB stick: take `INSTAT-Explorer-<version>-windows-portable.zip`, unzip the whole folder and open `Start-INSTAT-Explorer.bat`.
- macOS, Linux, or Windows with Python 3.11 or newer (64-bit): run `python -m pip install .` in the `1-program-and-build` folder, then `instat-explorer`. That installs pandas, numpy and xlrd.
- To work on the program: `python -m pip install -e ".[dev]"`.

`instat doctor` checks an installation (in the portable zip, `Check-installation.bat` does the same). Add `--online` to see whether instat.gov.al can be reached. It checks Python and the libraries, that the data folder can be written to, that a demo file can be read, analysed and exported, and that the web server starts and enforces its access link.

Each release has a `SHA256SUMS.txt`. To check a download on Windows, run `Get-FileHash <file> -Algorithm SHA256` and compare the result.

## Where things go

Downloaded files, the download manifest and the exports of `instat process` go to `%LOCALAPPDATA%\INSTAT-Explorer`. In the portable zip that is the `data` folder next to the program, and in a source checkout it is the `data` folder inside the program folder. Set `INSTAT_DATA_DIR` to use another folder. If the data folder cannot be written to (a locked-down PC), a temporary folder is used for that session and the program says so.

The `.exe` unpacks itself into `%LOCALAPPDATA%\Programs\INSTAT-Explorer\<version>`. Set `INSTAT_APP_DIR` to change that, and keep the path short, because Windows refuses paths over 260 characters.

Exports you save from the app go to the browser's download folder. Nothing is installed anywhere else, so removing the program means deleting these folders.

## In a computer lab

- Copy the program to the local disk first, not a network drive.
- The `.exe` and the zip need no administrator rights and no internet. The program goes online only when someone asks it to fetch something from instat.gov.al.
- One computer can serve a whole class: `instat-explorer --share` (or `INSTAT-Explorer.exe serve --share`). The others open the address it prints. It is plain HTTP and anyone with the address can use it, so use a trusted network and read [SECURITY_AND_PRIVACY.md](SECURITY_AND_PRIVACY.md). Windows may ask to allow the program through its firewall on the first run. If it does not, allow the port (8501, or the next free one).
- The Windows files are not code-signed. A policy that only allows signed programs (Smart App Control, AppLocker) will refuse the `.exe` and may refuse the compiled parts of numpy and pandas as well. Ask IT to allow the program folder, or run the program from Python.
- Everything except fetching from instat.gov.al works offline. A file downloaded earlier can be uploaded from disk.

## Running it

```
instat-explorer                  # the app; opens your browser on an address like http://127.0.0.1:8501/?t=...
instat-explorer --no-browser     # print the address only
instat-explorer --port 9000      # the first port to try
instat-explorer --share          # let others on the network use it (see above)
instat search inflation          # find a topic (works offline)
instat files inflation           # list the Excel files on a topic page
instat process table.xlsx --export html,csv,xlsx,sqlite,md,zip --out results
instat inspect table.xlsx        # show how a file is read, without exporting
instat doctor --online
```

Add `--lang sq` (or set `INSTAT_LANG=sq`) for Albanian. Exit codes are 0 for success, 1 when nothing was found or nothing was readable, 2 for a bad argument or a failed download, and 130 when stopped with Ctrl+C. Messages about problems go to the error stream, so redirecting the output keeps only the results.

## Upgrading

Install or unpack the new version. The data folder is kept, and the `.exe` removes older unpacked versions of itself.

## The web version

The web version needs nothing installed. It is a static site of about 22 MB, built with `python tools/build_web.py --out site`, that any web server can host. For a lab or an intranet, copy the folder to a web server; it makes no request to the internet. [WEB.md](WEB.md) describes what it can and cannot do.

## Making the release files

```
python -m pip install build
python packaging/build_release.py --out dist
```

That makes the stand-alone `.exe`, the portable zip, the zip for macOS and Linux, `SHA256SUMS.txt` and `BUILD-INFO.txt`. Windows is needed for the first two. The `.exe` is a small launcher (`packaging/windows/Launcher.cs`, compiled with the compiler that ships with Windows, no SDK needed) that unpacks an embedded Python 3.14 with pandas, numpy, xlrd and the program the first time it runs. The portable zip is the same folder without the unpacking. The embeddable Python is downloaded from python.org, and `--python-sha256` makes the build refuse any other file.

With the same inputs, the wheel, the payload (everything the stand-alone `.exe` unpacks) and the zip for macOS and Linux come out identical byte for byte, whatever folder or day the build runs in. This was checked by building twice in two different folders on Windows and comparing every file. The wheel's metadata file takes the line endings of the system that builds it, so a build on another system should be compared by content, not by hash. `BUILD-INFO.txt` records the hashes and the version of every package, so anyone can build again and compare.

The inputs are this checkout, the embeddable Python and the versions of pandas, numpy and the rest, which are pinned in `packaging/constraints.txt` so that building again next month gives the same files. `--latest` takes the newest versions instead. Either way `BUILD-INFO.txt` lists what went in, so a different hash can always be traced to a different version.

The two `.exe` files do not come out the same. The compiler stamps a time and a GUID into every executable, so the stand-alone `.exe` and the portable zip (which holds a copy of the launcher) differ from build to build in those few bytes and nowhere else. To check the portable zip, compare it with your own build except for `INSTAT-Explorer.exe`.

Nothing is signed. Signing needs a certificate and would be the last step of a release (`signtool sign ...`), after which the checksums are made again.

To test the file as a person would receive it, run the browser check on the `.exe` itself. Use a short folder for `INSTAT_APP_DIR`, because Windows stops at 260 characters and pandas has deep paths:

```
set INSTAT_APP_DIR=C:\instat-app
python tools/screenshots.py --exe dist\INSTAT-Explorer-<version>-windows.exe --out shots --xlsx some-real-file.xlsx
```

It unpacks the program, clicks through every screen in Edge, Chrome or Chromium, ends the program with its own Stop button and exits with code 0 only if the browser reported nothing and the program ended by itself. The pictures it saves show the real file.
