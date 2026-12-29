# Polish Trade Fairs Scraper

**Note:** This repository contains only the description and screenshots. The source code is private; I'm happy to show it on request.

A command-line tool that collects trade fair calendars and exhibitor lists from exhibition centres in Poland and exports them to CSV files ready to import into Google Sheets.

It was built for lead research: find upcoming fairs, see who exhibits at each of them, and keep every record traceable to its source.

## Contents

[What it does](#what-it-does) · [Screenshots](#screenshots) · [Installation](#installation) · [Usage](#usage) · [Output](#output) · [Covered centres](#covered-exhibition-centres) · [Configuration](#configuration) · [Project structure](#project-structure) · [Troubleshooting](#troubleshooting)

## What it does

```mermaid
flowchart LR
    A[config/hale.csv] --> B[Fair calendars]
    B --> C[Fair websites]
    C --> D[Exhibitor lists]
    B --> E[Fair series]
    B --> F[Review queue]
    D --> G[CSV files in wynik/]
    E --> G
    F --> G
```

1. **Fair calendars** — reads the event calendar of each exhibition centre (special adapters or a generic parser). Only fairs in the next 12 months are kept; finished fairs are skipped.
2. **Fair websites** — finds the official website of every fair (for example `liftexpo.pl`) from the adapter, the event description or an external link on the organizer's event page. If it is not certain, the field stays empty.
3. **Exhibitors** — collects exhibitor lists only from the fair's own website, trying JSON → HTML → Playwright (JavaScript pages) → PDF.
4. **Series** — groups editions into fair series and detects frequency (yearly, twice a year, every two years, irregular).
5. **Review queue** — duplicates and uncertain records go to `do_przegladu.csv` for manual checking.

The tool never invents data: missing information is an empty field, and every record has a source URL and a check date.

## Screenshots

The program's console messages are in Polish.

### Command-line options

![Command-line help](docs/screenshots/help.png)

### Configuration check (`--mode test`)

![Test mode output](docs/screenshots/test-mode.png)

### Loading exhibition centres (`--mode hale`)

![List of exhibition centres](docs/screenshots/centres.png)

## Responsible scraping

- Checks `robots.txt` before fetching a page.
- Pauses 1.5 s between requests and caches downloaded pages for 24 hours.
- Uses its own User-Agent.
- Does not bypass logins, captchas or blocks. Pages it cannot read are marked `wymaga ręcznej pracy` (needs manual work) instead.
- Collects business data only, no private data.

Please respect each website's terms of use, and check the data protection rules that apply to your use of exhibitor contact data before storing or sharing it.

## Requirements

- Python 3.8 or later
- Packages from `requirements.txt` (`requests`, `beautifulsoup4`, `pandas`, `lxml`, `pdfplumber`, `playwright`, `chardet`, `urllib3`)
- Optional, for JavaScript-based catalogues: Playwright with Chromium

## Installation

```bash
pip install -r requirements.txt

# optional: JavaScript-rendered exhibitor lists
playwright install chromium
```

## Usage

Run the full cycle:

```bash
python main.py
```

Run a single stage:

```bash
python main.py --mode hale        # load the list of exhibition centres only
python main.py --mode targi       # collect fair calendars
python main.py --mode wystawcy    # collect exhibitors
python main.py --mode serie       # compute fair series
python main.py --mode test        # test mode
```

Limit the run to one exhibition centre (use its `id_hali` from `config/hale.csv`):

```bash
python main.py --hala ptak-warsaw-expo
```

Inspect one fair or one page without saving anything (debugging):

```bash
python main.py --inspect liftexpo            # part of a fair id or name from Targi_kalendarz.csv
python main.py --inspect https://liftexpo.pl
```

## Output

Results are written to `wynik/`:

| File | Content |
|---|---|
| `hale.csv` | Exhibition centres |
| `Targi_kalendarz.csv` | Fair calendar for the next 12 months, with a `status` column |
| `firmy.csv` | Exhibitor companies |
| `udzialy.csv` | Which company exhibits at which fair (hall, stand) |
| `Serie_targow.csv` | Fair series |
| `do_przegladu.csv` | Records for manual review (overwritten on every run) |
| `raport.txt` | Summary with counts only |

Fair `status` values:

- `aktywne` — exhibitor list collected;
- `brak katalogu` — the page was read, but it has no exhibitor list;
- `wymaga ręcznej pracy` — the page cannot be read automatically (robots.txt, 403/429, network error or JavaScript-loaded list).

Rules for all files: dates are `YYYY-MM-DD`, one fact per column, empty field instead of a guess, source and check date on every record.

Raw downloaded pages (HTML, JSON, PDF) are cached in `raw/` and errors are logged to `logs/bledy.txt`. Both folders, and `wynik/`, are ignored by git because they contain third-party data.

### CSV columns

| File | Columns |
|---|---|
| `hale.csv` | `id_hali`, `nazwa`, `miasto`, `województwo`, `adres`, `strona_www`, `url_kalendarza_targow`, `organizator_lub_zarzadca`, `typ_strony`, `uwagi` |
| `Targi_kalendarz.csv` | `id_targu`, `nazwa`, `edycja`, `organizator`, `miasto`, `obiekt`, `id_hali`, `id_serii`, `data_od`, `data_do`, `branza_glowna`, `strona_www`, `domena`, `typ_katalogu`, `url_podstrony_organizatora`, `status`, `zrodlo`, `data_sprawdzenia` |
| `firmy.csv` | `nazwa`, `nip`, `www`, `domena`, `email`, `telefon`, `miasto`, `branza`, `data_sprawdzenia`, `zrodlo` |
| `udzialy.csv` | `firma`, `targ`, `hala`, `stoisko`, `data_sprawdzenia`, `zrodlo` |
| `Serie_targow.csv` | `id_serii`, `nazwa_serii`, `organizator`, `czestotliwosc`, `liczba_edycji_w_roku`, `ostatnia_edycja`, `kolejna_edycja` |
| `do_przegladu.csv` | `id_targu`, `nazwa`, `organizator`, `data_od`, `powod`, `zrodlo` |

### Import into Google Sheets

1. Open the target spreadsheet.
2. **File → Import → Upload** and choose a file from `wynik/`.
3. Make sure the sheet names match, and do not change the column order.

## Covered exhibition centres

The 22 entries in `config/hale.csv`. Being listed does not guarantee that data can be collected: some sites block automated access or need JavaScript.

| Centre | City | ID for `--hala` |
|---|---|---|
| Ptak Warsaw Expo | Nadarzyn | `ptak-warsaw-expo` |
| EXPO XXI | Warszawa | `expo-xxi-warszawa` |
| Międzynarodowe Targi Poznańskie | Poznań | `mtp-poznan` |
| Targi Kielce | Kielce | `targi-kielce` |
| AmberExpo | Gdańsk | `amberexpo-gdansk` |
| Międzynarodowe Centrum Kongresowe | Katowice | `mck-katowice` |
| Expo Silesia | Sosnowiec | `expo-silesia-sosnowiec` |
| EXPO Kraków | Kraków | `expo-krakow` |
| Targi Lublin | Lublin | `targi-lublin` |
| Targi Toruńskie | Toruń | `targi-torun` |
| Expo Arena Ostróda | Ostróda | `targi-ostroda` |
| Pawilon MTP | Poznań | `targi-poznan-pawilon` |
| Ptak Fair Poland | Nadarzyn | `ptak-fair-poland` |
| G2A Arena | Rzeszów | `g2a-arena-rzeszow` |
| Targi Szczecin | Szczecin | `targi-szczecin` |
| Spodek Katowice | Katowice | `targi-katowice-spodek` |
| MTL Łódź | Łódź | `mtl-lodz` |
| Targi Bydgoszcz | Bydgoszcz | `targi-bydgoszcz` |
| Targi Olsztyn | Olsztyn | `targi-olsztyn` |
| Targi Białystok | Białystok | `targi-bialystok` |
| Targi Opole | Opole | `targi-opole` |
| Targi Wrocław | Wrocław | `targi-wroclaw` |

## Industries

Fairs are classified into 17 categories: Budownictwo i architektura, Wnętrza i meble, Przemysł i maszyny, Energetyka i OZE, Rolnictwo i ogrodnictwo, Spożywcza i gastronomia, HoReCa i turystyka, Beauty i wellness, Medycyna i farmacja, Motoryzacja i transport, Logistyka i opakowania, IT i technologie, Marketing i handel, Moda i tekstylia, Dom i styl życia, Bezpieczeństwo i obrona, Inne.

## Configuration

### Add an exhibition centre

Add a row to `config/hale.csv`:

| Column | Meaning |
|---|---|
| `id_hali` | lowercase id without Polish characters, e.g. `expo-wroclaw` |
| `nazwa`, `miasto`, `województwo`, `adres` | name and location |
| `strona_www` | main website URL |
| `url_kalendarza_targow` | calendar URL, if different |
| `organizator_lub_zarzadca` | organizer or operator |
| `typ_strony` | `statyczna`, `JavaScript` or `PDF` |
| `uwagi` | optional notes |

The repository ships with 22 exhibition centres.

### Add an industry

Add an entry to `config/branze.json`: `"Industry name": ["keyword1", "keyword2"]`. Keywords are matched against fair names. The file contains 17 industries.

### Add an adapter

1. Create a file in `src/adapters/`, e.g. `my_hall_adapter.py`.
2. Inherit from `BaseAdapter` and implement `can_handle()` and `scrape()`.
3. Register it in `rejestracja_adapterow()` in `main.py`.

Existing adapters: Ptak Warsaw Expo, Warsaw Expo catalogues, EXPO XXI, AmberExpo, plus generic JSON, HTML, PDF and Playwright adapters.

## Project structure

```text
.
├── main.py                 # entry point
├── requirements.txt
├── docs/screenshots/       # images used in this README
├── config/
│   ├── hale.csv            # exhibition centres (edit here)
│   └── branze.json         # industries and keywords
├── src/
│   ├── config_loader.py    # configuration loading
│   ├── targi_scraper.py    # fair calendar scraper
│   ├── strony_targow.py    # finds each fair's own website
│   ├── wystawcy_scraper.py # exhibitor scraper
│   ├── serie_manager.py    # fair series logic
│   ├── exporters.py        # CSV export
│   ├── data_models.py      # data models
│   ├── utils.py            # helpers
│   └── adapters/           # site-specific and generic adapters
├── raw/                    # cached raw pages (not committed)
├── wynik/                  # output CSV files (not committed)
└── logs/                   # error log (not committed)
```

## Troubleshooting

| Problem | Solution |
|---|---|
| Module import error | `pip install -r requirements.txt` |
| `pdfplumber` missing | `pip install pdfplumber` |
| Page does not load (JavaScript) | `pip install playwright && playwright install chromium` |
| Empty result for a centre | See the HALE section of `wynik/raport.txt`; check the URL in `config/hale.csv`; add a special adapter if needed |
| Fair marked `wymaga ręcznej pracy` | See the TARGI section of `wynik/raport.txt` and `logs/bledy.txt` |
