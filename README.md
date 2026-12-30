# PATH FILE SOURCE
import io
import os
import re
import subprocess
import sys
import traceback
from pathlib import Path
from urllib.parse import urljoin

# ---------- auto-install missing packages into THIS Python ----------
for package, module in [("requests", "requests"),
                        ("pandas", "pandas"),
                        ("beautifulsoup4", "bs4")]:
    try:
        __import__(module)
    except ImportError:
        print(f"Installing {package} ...")
        subprocess.check_call([sys.executable, "-m", "pip", "install", "-q", package])

import pandas as pd
import requests
from bs4 import BeautifulSoup

try:
    SCRIPT_DIR = Path(__file__).resolve().parent
except NameError:
    SCRIPT_DIR = Path.cwd()

BASE_URL = "https://nwdp.nwic.gov.in"
DATASET_URL = BASE_URL + "/en/dataset/rainfall-manual-daily-karnataka"
OPEN_FOLDER_AFTER_SAVE = True

def clean_text(value):
    return re.sub(r"\s+", " ", str(value)).strip().casefold()

def main():
    session = requests.Session()
    session.headers.update({"User-Agent": "Mozilla/5.0"})

    # ----------------------------------------------------------
    # STEP 1: USER INPUTS
    # ----------------------------------------------------------
    print("NATIONAL WATER DATA PORTAL - RAINFALL DATA")
    start_year = int(input("Enter starting year: "))
    end_year = int(input("Enter ending year: "))
    location_input = input("Enter Location Name: ").strip()
    district_input = input("Enter District Name: ").strip()

    if start_year > end_year:
        raise ValueError("Starting year cannot exceed ending year.")

    # ----------------------------------------------------------
    # STEP 2: NWDP DATASET PAGE
    # ----------------------------------------------------------
    response = session.get(DATASET_URL, timeout=60)
    response.raise_for_status()
    soup = BeautifulSoup(response.text, "html.parser")

    # ----------------------------------------------------------
    # STEP 3: IDENTIFY YEAR-WISE CSV RESOURCES
    # ----------------------------------------------------------
    found = {}
    for a in soup.find_all("a", href=True):
        title = a.get_text(" ", strip=True)
        href = a["href"]
        match = re.search(r"Rainfall Manual Daily Karnataka\s+(\d{4})\s+To\s+(\d{4})",
                          title, re.I)
        if match and "/resource/" in href:
            first_year, last_year = int(match.group(1)), int(match.group(2))
            if first_year <= end_year and last_year >= start_year:
                url = urljoin(BASE_URL, href)
                found[url] = {"title": title, "start": first_year,
                              "end": last_year, "url": url}

    resources = sorted(found.values(), key=lambda x: x["start"])

    covered_years = set()
    for r in resources:
        covered_years.update(range(max(r["start"], start_year), min(r["end"], end_year) + 1))

    if not resources:
        print("\nNO DATA DOWNLOADED")
        print("No year-wise resources on the portal cover the selected years.")
        return

    print("\nMatching portal resources:")
    for r in resources:
        print(" ", r["title"])

    # ----------------------------------------------------------
    # STEP 4: FIND THE CSV DOWNLOAD LINK
    # ----------------------------------------------------------
    def get_csv_url(resource_url):
        page = session.get(resource_url, timeout=60)
        page.raise_for_status()
        rsoup = BeautifulSoup(page.text, "html.parser")

        for a in rsoup.find_all("a", href=True):
            href = urljoin(resource_url, a["href"])
            if "/download/" in href and ".csv" in href.lower():
                return href

        m = re.search(r"/resource/([a-f0-9-]+)", resource_url, re.I)
        if m:
            api = session.get(BASE_URL + "/api/3/action/resource_show",
                              params={"id": m.group(1)}, timeout=60)
            if api.ok and api.json().get("success"):
                return api.json()["result"]["url"]

        raise RuntimeError("CSV download link not found: " + resource_url)

    # ----------------------------------------------------------
    # STEP 5: DOWNLOAD AND FILTER RAINFALL DATA
    # ----------------------------------------------------------
    all_data = []
    date_col = None
    seen_locations = set()

    for r in resources:
        print("\nDownloading:", r["title"])
        try:
            csv_url = get_csv_url(r["url"])
            csv_response = session.get(csv_url, timeout=300)
            csv_response.raise_for_status()
        except Exception as e:
            print(f"  FAILED: {e}")
            continue

        try:
            df = pd.read_csv(io.BytesIO(csv_response.content), low_memory=False)
        except UnicodeDecodeError:
            df = pd.read_csv(io.BytesIO(csv_response.content), low_memory=False,
                             encoding="latin-1")

        df.columns = df.columns.astype(str).str.strip()
        print("Downloaded rows:", len(df))

        columns = {c.strip().casefold(): c for c in df.columns}
        location_col = columns.get("location name")
        district_col = columns.get("district")
        this_date_col = next((columns[c] for c in
                              ["monitoring date", "date", "observation date",
                               "data acquisition time"] if c in columns), None)

        if not location_col or not district_col or not this_date_col:
            print("  Required location, district or date column not found. "
                  "Columns:", list(df.columns))
            continue
        date_col = this_date_col

        for pair in df[[location_col, district_col]].drop_duplicates().itertuples(index=False):
            seen_locations.add((str(pair[0]).strip(), str(pair[1]).strip()))

        df[date_col] = pd.to_datetime(df[date_col], errors="coerce", dayfirst=True)
        df = df[(df[date_col].dt.year >= start_year) & (df[date_col].dt.year <= end_year)]
        df = df[df[location_col].astype(str).map(clean_text) == clean_text(location_input)]
        df = df[df[district_col].astype(str).map(clean_text) == clean_text(district_input)]

        print("Matching records:", len(df))
        if not df.empty:
            all_data.append(df)

    # ----------------------------------------------------------
    # STEP 6: COMBINE ALL MATCHING RECORDS
    # ----------------------------------------------------------
    if not all_data:
        print("\n===================================")
        print("NO DATA DOWNLOADED")
        print("===================================")
        print(f"No records found for {location_input}, {district_input} "
              f"between {start_year} and {end_year}.")
        if seen_locations:
            import difflib
            names = sorted({s[0] for s in seen_locations})
            close = difflib.get_close_matches(location_input, names, n=8, cutoff=0.5)
            if close:
                print("\nDid you mean one of these locations?")
                for n in close:
                    dists = sorted({s[1] for s in seen_locations if s[0] == n})
                    print(f"  {n}  (district: {', '.join(dists)})")
        return

    final_df = pd.concat(all_data, ignore_index=True)
    final_df = final_df.sort_values(by=date_col).drop_duplicates()
    year_counts = final_df[date_col].dt.year.value_counts().to_dict()
    final_df[date_col] = final_df[date_col].dt.strftime("%d-%m-%Y")

    # ----------------------------------------------------------
    # STEP 7: EXPORT FINAL CSV (saved on disk, no browser download)
    # ----------------------------------------------------------
    safe = lambda s: re.sub(r"[^A-Za-z0-9_-]+", "_", s).strip("_")
    filename = f"Rainfall_{safe(location_input)}_{safe(district_input)}_{start_year}_{end_year}.csv"
    output_file = SCRIPT_DIR / filename
    try:
        final_df.to_csv(output_file, index=False, encoding="utf-8-sig")
    except PermissionError:
        print(f"\nCould not save {filename}. Close it in Excel and run again.")
        return

    print("\n===================================")
    print("DATA DOWNLOADED SUCCESSFULLY")
    print("===================================")
    print("Location:", location_input)
    print("District:", district_input)
    print("Period:", start_year, "-", end_year)
    print("Total records:", len(final_df))
    print("Saved to:", output_file)

    print("\nYEAR-WISE DATA STATUS")
    print("-----------------------------------")
    missing = []
    for y in range(start_year, end_year + 1):
        n = year_counts.get(y, 0)
        if n > 0:
            print(f"  {y}: data available ({n} records)")
        elif y not in covered_years:
            print(f"  {y}: NOT AVAILABLE - the official site has no file covering this year")
            missing.append(y)
        else:
            print(f"  {y}: NOT RECORDED - data for this year is not recorded "
                  f"on the official site for this location/district")
            missing.append(y)
    if missing:
        print("\nNOTE: No data is recorded on the official site for: "
              + ", ".join(map(str, missing)))

    print("\nFirst 10 records:")
    print(final_df.head(10).to_string())

    if OPEN_FOLDER_AFTER_SAVE:
        try:
            if sys.platform.startswith("win"):
                subprocess.Popen(["explorer", "/select,", str(output_file)])
            elif sys.platform == "darwin":
                subprocess.Popen(["open", "-R", str(output_file)])
            else:
                subprocess.Popen(["xdg-open", str(output_file.parent)])
        except Exception as e:
            print(f"(Could not open the folder automatically: {e})")

if __name__ == "__main__":
    try:
        main()
    except Exception:
        print("\nERROR:")
        traceback.print_exc()
annual maxima
import calendar
import os
import re
import subprocess
import sys
import traceback
import warnings
from datetime import datetime
from pathlib import Path

# ---------- auto-install missing packages into THIS Python ----------
for package, module in [("pandas", "pandas"), ("numpy", "numpy")]:
    try:
        __import__(module)
    except ImportError:
        print(f"Installing {package} ...")
        subprocess.check_call([sys.executable, "-m", "pip", "install", "-q", package])

import numpy as np
import pandas as pd

warnings.filterwarnings("ignore")

# ==========================================
# SETTINGS (nothing to edit for a new location or number of years)
# ==========================================
try:
    BASE_DIR = Path(__file__).resolve().parent
except NameError:
    BASE_DIR = Path.cwd()

SEARCH_DIRS = [BASE_DIR, BASE_DIR / "data", Path.home() / "Downloads",
               Path.home() / "Downloads" / "NWDP_Rainfall"]

# Written by the NWDP download script: the path of the file it saved last
MARKER = Path.home() / "Downloads" / "NWDP_Rainfall" / "latest_download.txt"

# Optional: force one file, e.g. INPUT_FILE = Path(r"C:\...\Rainfall_yelwala_mysuru_1995_2025.csv")
# Leave as None to use the latest downloaded rainfall CSV automatically.
INPUT_FILE = None

OPEN_FOLDER_AFTER_SAVE = True

DATE_OPTIONS = ["monitoring date", "date", "observation date", "data acquisition time"]
SKIP_PREFIXES = ("annual_maxima", "annual_maximum", "gumbel_results",
                 "rainfall_intensity", "idf_")

def norm(s):
    return re.sub(r"\s+", " ", str(s)).strip().casefold()

def safe(s):
    return re.sub(r"[^A-Za-z0-9_-]+", "_", str(s)).strip("_")

def file_time(p: Path):
    """Latest of modified and creation time, so copied or moved files still count as new."""
    st = p.stat()
    return max(st.st_mtime, st.st_ctime)

def read_csv_safely(path: Path) -> pd.DataFrame:
    for enc in ("utf-8", "utf-8-sig", "latin-1"):
        try:
            df = pd.read_csv(path, low_memory=False, encoding=enc)
            df.columns = df.columns.astype(str).str.strip()
            return df
        except UnicodeDecodeError:
            continue
    raise ValueError("Could not decode file")

def find_columns(df):
    # STEP 2: availability report check
    if "Year" in df.columns and "Status" in df.columns:
        raise ValueError("Availability report (no daily rainfall values)")
    # STEP 3: date column
    date_col = next((c for c in df.columns if c.casefold() in DATE_OPTIONS), None)
    if date_col is None:
        raise ValueError("Date column not found")
    # STEP 4: rainfall column
    rain_cols = [c for c in df.columns
                 if "rainfall" in c.casefold() or "precipitation" in c.casefold()]
    if not rain_cols:
        raise ValueError("Rainfall column not found")
    rain_col = max(rain_cols, key=lambda c: pd.to_numeric(df[c], errors="coerce").notna().sum())
    return date_col, rain_col

def place_columns(df):
    cols = {norm(c): c for c in df.columns}
    loc = cols.get("location name") or next((cols[k] for k in cols if "location" in k), None)
    dist = cols.get("district") or next((cols[k] for k in cols if "district" in k), None)
    return loc, dist

def period_from_name(path: Path):
    """Downloaded files are named Rainfall_<Location>_<District>_<start>_<end>.csv"""
    m = re.search(r"(?<!\d)(1[89]\d{2}|20\d{2})_(1[89]\d{2}|20\d{2})(?!\d)", path.stem)
    if m:
        a, b = int(m.group(1)), int(m.group(2))
        if a <= b:
            return a, b
    return None

def newest_csv_files():
    if INPUT_FILE:
        return [Path(INPUT_FILE)]
    seen, files = set(), []
    for d in SEARCH_DIRS:
        if d.is_dir():
            for p in d.glob("*.csv"):
                key = p.resolve()
                if key not in seen and not p.name.lower().startswith(SKIP_PREFIXES):
                    seen.add(key)
                    files.append(p)
    files.sort(key=file_time, reverse=True)

    # the file the NWDP script saved last goes first, unless a newer CSV appeared after it
    try:
        if files and MARKER.is_file():
            last = Path(MARKER.read_text(encoding="utf-8").strip())
            if last.is_file() and MARKER.stat().st_mtime >= file_time(files[0]) - 1:
                files = [last] + [p for p in files if p.resolve() != last.resolve()]
    except OSError:
        pass
    return files

def annual_maximum(df, date_col, rain_col, first_year, last_year):
    """STEP 6: one row for EVERY year first_year..last_year."""
    rows = []
    for year in range(first_year, last_year + 1):
        yearly = df[df["Year"] == year]
        days = 366 if calendar.isleap(year) else 365
        daily = yearly.groupby(yearly[date_col].dt.normalize())[rain_col].max().dropna()

        if daily.empty:
            maximum, max_date = np.nan, "Not Available"
        else:
            maximum = float(daily.max())
            max_date = daily.idxmax().strftime("%d-%m-%Y")

        available = len(daily)
        if available == 0:
            status = "No Data"
        elif maximum == 0:
            status = "All zero - check data"
        elif available == days:
            status = "Complete"
        else:
            status = "Incomplete"

        rows.append({
            "Year": year,
            "Annual Maximum Rainfall (mm)": maximum,
            "Date of Maximum": max_date,
            "Days in Year": days,
            "Available Days": available,
            "Missing Days": max(0, days - available),
            "Status": status,
        })
    return pd.DataFrame(rows)

def open_location(file_path: Path):
    try:
        if sys.platform.startswith("win"):
            subprocess.Popen(["explorer", "/select,", str(file_path)])
        elif sys.platform == "darwin":
            subprocess.Popen(["open", "-R", str(file_path)])
        else:
            subprocess.Popen(["xdg-open", str(file_path.parent)])
    except Exception as e:
        print(f"(Could not open the folder automatically: {e})")

def main():
    print("Searching: " + ", ".join(str(d) for d in SEARCH_DIRS if d.is_dir()))
    files = newest_csv_files()
    if not files:
        print("\nNo CSV files found. Download a rainfall CSV first (for example with the NWDP script).")
        return

    # ---------- STEP 1: choose the PRESENT download in the background ----------
    chosen, df, date_col, rain_col, all_dates = None, None, None, None, None
    for path in files:
        try:
            raw = read_csv_safely(path)
            date_col, rain_col = find_columns(raw)
            df = raw.copy()
            # STEP 5: clean data
            df[date_col] = pd.to_datetime(df[date_col], errors="coerce", dayfirst=True)
            df[rain_col] = pd.to_numeric(df[rain_col], errors="coerce")
            all_dates = df[date_col].dropna()
            if all_dates.empty:
                raise ValueError("No valid dates")
            df = df.dropna(subset=[date_col, rain_col])
            df = df[df[rain_col] >= 0].copy()
            if df.empty:
                raise ValueError("No valid rainfall data")
            df["Year"] = df[date_col].dt.year
        except Exception as e:
            print(f"  SKIPPED  {path.name}: {e}")
            continue
        chosen = path
        break

    if chosen is None:
        print("\nNo valid daily rainfall CSV found in the search folders.")
        return

    # ---------- every year of the download ----------
    first_year, last_year = int(all_dates.dt.year.min()), int(all_dates.dt.year.max())
    named = period_from_name(chosen)
    if named:
        first_year, last_year = min(first_year, named[0]), max(last_year, named[1])

    print(f"\nUsing the PRESENT download : {chosen.name}")
    print(f"Downloaded / modified at   : {datetime.fromtimestamp(file_time(chosen)):%d-%m-%Y %H:%M:%S}")
    print(f"Daily records              : {len(df)}")
    print(f"Period in the download     : {first_year} to {last_year}  ({last_year - first_year + 1} years)")

    # ---------- location(s) inside the file ----------
    loc_col, dist_col = place_columns(df)
    if loc_col is not None:
        keys = [loc_col] + ([dist_col] if dist_col else [])
        groups = [(k if isinstance(k, tuple) else (k,), g)
                  for k, g in df.groupby(keys, dropna=False, sort=True)]
    else:
        groups = [((), df)]

    def label(key):
        return ", ".join(str(k).strip() for k in key) if key else chosen.stem

    results = [(key, annual_maximum(g, date_col, rain_col, first_year, last_year))
               for key, g in groups]

    # ---------- STEP 7: export ONE CSV (Year + Annual Maximum Rainfall) ----------
    multi = len(results) > 1
    frames = []
    for key, r in results:
        t = r[["Year", "Annual Maximum Rainfall (mm)"]].copy()
        if multi:
            if len(key) > 1:
                t.insert(0, "District", str(key[1]).strip())
            if len(key) > 0:
                t.insert(0, "Location", str(key[0]).strip())
        frames.append(t)
    table = pd.concat(frames, ignore_index=True)

    if multi:
        name, place = safe(chosen.stem), f"{len(results)} locations in the file"
    else:
        key = results[0][0]
        name = "_".join(safe(k) for k in key) if key else safe(chosen.stem)
        place = label(key)

    output_file = BASE_DIR / f"Annual_Maxima_{name}.csv"
    try:
        table.to_csv(output_file, index=False, encoding="utf-8-sig")   # utf-8-sig so Excel opens it correctly
    except PermissionError:
        output_file = BASE_DIR / f"Annual_Maxima_{name}_{datetime.now():%Y%m%d_%H%M%S}.csv"
        table.to_csv(output_file, index=False, encoding="utf-8-sig")
        print("\n(The earlier CSV is open in Excel, so a new file was saved instead. "
              "Close it before the next run to overwrite the same file.)")

    # ---------- show results ----------
    print("\n===================================")
    print("ANNUAL MAXIMUM RAINFALL RESULTS")
    print("===================================")
    print(f"Location   : {place}")
    print(f"Input file : {chosen.name}")
    print(f"Saved to   : {output_file}")
    for key, r in results:
        have = int(r["Annual Maximum Rainfall (mm)"].notna().sum())
        print(f"\n--- {label(key)}: {r['Year'].min()} to {r['Year'].max()}  "
              f"({len(r)} years, {have} with data) ---")
        show = r[["Year", "Annual Maximum Rainfall (mm)", "Date of Maximum",
                  "Available Days", "Status"]]
        print(show.to_string(index=False))
        missing = r.loc[r["Status"] == "No Data", "Year"].tolist()
        zero = r.loc[r["Status"] == "All zero - check data", "Year"].tolist()
        if missing:
            print("No data recorded in the download for: " + ", ".join(map(str, missing)))
        if zero:
            print("Every recorded value is 0 mm in: " + ", ".join(map(str, zero))
                  + "  (station may not have reported - check before using)")

    print("\nCSV file generated successfully!")
    if OPEN_FOLDER_AFTER_SAVE:
        print("Opening the folder where the file is saved ...")
        open_location(output_file)

if __name__ == "__main__":
    try:
        main()
    except Exception:
        print("\nERROR:")
        traceback.print_exc()

XT 
import io
import math
import re
import sys
import traceback
import warnings
from pathlib import Path

import pandas as pd

warnings.filterwarnings("ignore", category=UserWarning)

# ====== SETTINGS ======
try:
    BASE_DIR = Path(__file__).resolve().parent
except NameError:
    BASE_DIR = Path.cwd()

SEARCH_DIRS = [BASE_DIR, BASE_DIR / "data", Path.home() / "Downloads"]

# Optional: force one file, e.g. INPUT_FILE = Path(r"C:\Users\bhagy\OneDrive\Desktop\@123\Annual_Maxima.csv")
INPUT_FILE = None

# Edit this list if you want different return periods
return_periods = [2, 5, 10, 25, 50, 100]

# ====== TABLES 7.3 and 7.4 ======
YN_30 = [0.5362, 0.5371, 0.5380, 0.5388, 0.5396, 0.5402, 0.5410, 0.5418, 0.5424, 0.5430]
SN_30 = [1.1124, 1.1159, 1.1193, 1.1226, 1.1255, 1.1285, 1.1313, 1.1339, 1.1363, 1.1388]
YN = {30 + i: v for i, v in enumerate(YN_30)}
SN = {30 + i: v for i, v in enumerate(SN_30)}

def load_ams(csv_path: Path) -> pd.Series:
    raw = csv_path.read_bytes()
    try:
        text = raw.decode("utf-8-sig")
    except UnicodeDecodeError:
        text = raw.decode("latin-1")
    lines = text.splitlines()
    if len(lines) < 3:
        raise ValueError("file too short")

    date_pat = re.compile(
        r'^\s*"?(\d{4}[-/]\d{1,2}[-/]\d{1,2}|\d{1,2}[-/.]\d{1,2}[-/.]\d{4}|(19|20)\d{2})"?\s*[,;\t]'
        r'|[,;\t]\s*"?(\d{4}[-/]\d{1,2}[-/]\d{1,2}|\d{1,2}[-/.]\d{1,2}[-/.]\d{4})')
    first_data = next((i for i, l in enumerate(lines) if date_pat.search(l)), None)
    if first_data is None:
        raise ValueError("no date/year values found - not a rainfall file")

    j = first_data - 1
    while j > 0 and not lines[j].strip():
        j -= 1
    header_idx = max(j, 0)

    sep = max([",", ";", "\t", "|"], key=lines[header_idx].count)
    df = pd.read_csv(io.StringIO("\n".join(lines[header_idx:])), sep=sep,
                     engine="python", on_bad_lines="skip")
    df.columns = [str(c).strip() for c in df.columns]
    df = df.dropna(how="all")
    low = {c: c.lower() for c in df.columns}

    year, year_col = None, None
    for c in df.columns:
        if not pd.api.types.is_numeric_dtype(df[c]):
            for dayfirst in (True, False):
                p = pd.to_datetime(df[c], errors="coerce", dayfirst=dayfirst)
                if p.notna().mean() > 0.8:
                    year, year_col = p.dt.year, c
                    break
        if year is not None:
            break
    if year is None:
        for c in df.columns:
            if low[c] in ("year", "yr", "years", "yyyy"):
                s = pd.to_numeric(df[c], errors="coerce")
                if s.notna().mean() > 0.8:
                    year, year_col = s, c
                    break
    if year is None:
        raise ValueError("no date/year column. Columns: " + str(list(df.columns)))

    rain_words = ("rain", "prec", "prcp", "ppt", "rf", "depth", "value")
    skip_words = ("lat", "lon", "station", "id", "code", "sno", "s.no", "sl", "index", "elev")
    skip_exact = ("month", "mon", "mo", "mm", "day", "dy", "dd", "d", "doy")
    numeric = []
    for c in df.columns:
        if c == year_col or low[c] in skip_exact:
            continue
        is_rain = any(w in low[c] for w in rain_words)
        if not is_rain and any(w in low[c] for w in skip_words):
            continue
        if pd.to_numeric(df[c], errors="coerce").notna().mean() > 0.5:
            numeric.append(c)
    if not numeric:
        raise ValueError("no rainfall column. Columns: " + str(list(df.columns)))
    rain_cols = [c for c in numeric if any(w in low[c] for w in rain_words)]
    if not rain_cols and len(numeric) > 1:
        raise ValueError("no rainfall-named column. Columns: " + str(list(df.columns)))

    n_years = pd.Series(year).dropna().nunique()
    if len(df) <= 1.5 * n_years and len(numeric) >= 2:
        rain_cols = [c for c in numeric if not any(k in low[c] for k in ("total", "annual", "sum", "mean"))]
        vals = df[rain_cols].apply(pd.to_numeric, errors="coerce")
        vals = vals.where(vals >= 0).max(axis=1)
    else:
        val_col = rain_cols[0] if rain_cols else numeric[0]
        vals = pd.to_numeric(df[val_col], errors="coerce")
        vals = vals.where(vals >= 0)

    data = pd.DataFrame({"Year": year, "X": vals}).dropna()
    if data.empty:
        raise ValueError("no valid rainfall rows")
    data["Year"] = data["Year"].astype(int)
    return data.groupby("Year")["X"].max().sort_index()

def candidate_files():
    if INPUT_FILE:
        return [Path(INPUT_FILE)]
    seen, files = set(), []
    for d in SEARCH_DIRS:
        if d.is_dir():
            for p in d.glob("*.csv"):
                if p.resolve() not in seen and not p.name.startswith("Gumbel_Results"):
                    seen.add(p.resolve())
                    files.append(p)

    def priority(p):
        n = p.name.lower()
        likely = n.startswith("annual_maxima") or n.startswith("rainfall_")
        return (0 if likely else 1, -p.stat().st_mtime)
    return sorted(files, key=priority)

def main():
    # ---------- STEP 1: load data ----------
    ams, csv_path = None, None
    for p in candidate_files():
        try:
            ams = load_ams(p)
            csv_path = p
            break
        except Exception as e:
            print(f"  SKIPPED  {p.name}: {e}")

    if ams is None:
        print("\nNo valid rainfall CSV found. Put Annual_Maxima.csv next to this "
              "script, or set INPUT_FILE at the top.")
        return

    N = len(ams)
    xbar = float(ams.mean())
    sigma = float(ams.std(ddof=1))

    print(f"\nUsing file: {csv_path}")

    print("\n" + "=" * 40)
    print("ANNUAL MAXIMUM SERIES")
    print("=" * 40)
    print(f"{'Year':>6} {'Annual Max (mm)':>18}")
    for y, x in ams.items():
        print(f"{y:>6} {x:>18.2f}")

    # ---------- STEP 2: Yn and Sn ----------
    if N in YN:
        yn, sn = YN[N], SN[N]
        src = "Tables 7.3 and 7.4"
    else:
        print(f"\nN = {N} is not in your table (it has N = 30 to 39 only).")
        print("Enter the Yn and Sn values for this N from your textbook.")
        while True:
            try:
                yn = float(input("  Yn = "))
                sn = float(input("  Sn = "))
                break
            except ValueError:
                print("  Please enter numbers only.")
        src = "entered manually"

    print("\n" + "=" * 40)
    print("RESULT")
    print("=" * 40)
    print(f"Annual maximum series : {ams.index[0]} - {ams.index[-1]}")
    print(f"Sample size N         = {N}")
    print(f"Mean (x-bar)          = {xbar:.3f} mm")
    print(f"Std deviation (n-1)   = {sigma:.4f} mm")
    print(f"Yn                    = {yn:.4f}   ({src})")
    print(f"Sn                    = {sn:.4f}   ({src})")
    print("=" * 40)

    # ---------- STEP 3: XT for each return period ----------
    print("\nFormulas:  Yt = -ln[ln(T/(T-1))]   K = (Yt - Yn)/Sn   XT = x-bar + K * SD")
    line = "-" * 80
    print("\n" + line)
    print(f"{'T (years)':>10}{'Yt':>12}{'x-bar (mm)':>14}{'K':>10}{'SD n-1 (mm)':>16}{'XT (mm)':>16}")
    print(line)
    for T in return_periods:
        yt = -math.log(math.log(T / (T - 1)))
        k = (yt - yn) / sn
        xt = xbar + k * sigma
        print(f"{T:>10}{yt:>12.4f}{xbar:>14.3f}{k:>10.4f}{sigma:>16.4f}{xt:>16.2f}")
    print(line)
    print("\nCALCULATION COMPLETE")

if __name__ == "__main__":
    try:
        main()
    except Exception:
        print("\nERROR:")
        traceback.print_exc()
    if sys.stdin and sys.stdin.isatty():
        input("\nPress Enter to close ...")
YN AND SN
import io
import re
import warnings
from pathlib import Path

import pandas as pd

warnings.filterwarnings("ignore", category=UserWarning)

# ====== SETTINGS ======
try:
    BASE_DIR = Path(__file__).resolve().parent
except NameError:
    BASE_DIR = Path.cwd()

# Folders searched, in order
SEARCH_DIRS = [BASE_DIR, BASE_DIR / "data", Path.home() / "Downloads"]

# Optional: force one file, e.g. INPUT_FILE = Path(r"C:\Users\bhagy\OneDrive\Desktop\@123\Annual_Maxima.csv")
INPUT_FILE = None

# If your N is outside the table below, type the textbook values here:
YN_MANUAL = None   # e.g. 0.5436
SN_MANUAL = None   # e.g. 1.1458

# ====== TABLES 7.3 and 7.4 ======
AUTHOR = "K. Subramanya"
BOOK = "Engineering Hydrology, 4th Edition"
PAGE = ""

YN_30 = [0.5362, 0.5371, 0.5380, 0.5388, 0.5396, 0.5402, 0.5410, 0.5418, 0.5424, 0.5430]
SN_30 = [1.1124, 1.1159, 1.1193, 1.1226, 1.1255, 1.1285, 1.1313, 1.1339, 1.1363, 1.1388]
YN = {30 + i: v for i, v in enumerate(YN_30)}
SN = {30 + i: v for i, v in enumerate(SN_30)}

def source_line(table_no):
    s = f"Source: {AUTHOR}, {BOOK}, Table {table_no}"
    return s + (f", {PAGE}" if PAGE else "")

# ===================== Read one file -> annual maximum series =====================
def load_ams(csv_path: Path) -> pd.Series:
    raw = csv_path.read_bytes()
    try:
        text = raw.decode("utf-8-sig")
    except UnicodeDecodeError:
        text = raw.decode("latin-1")
    lines = text.splitlines()
    if len(lines) < 3:
        raise ValueError("file too short")

    date_pat = re.compile(
        r'^\s*"?(\d{4}[-/]\d{1,2}[-/]\d{1,2}|\d{1,2}[-/.]\d{1,2}[-/.]\d{4}|(19|20)\d{2})"?\s*[,;\t]'
        r'|[,;\t]\s*"?(\d{4}[-/]\d{1,2}[-/]\d{1,2}|\d{1,2}[-/.]\d{1,2}[-/.]\d{4})')
    first_data = next((i for i, l in enumerate(lines) if date_pat.search(l)), None)
    if first_data is None:
        raise ValueError("no date/year values found - not a rainfall file")

    j = first_data - 1
    while j > 0 and not lines[j].strip():
        j -= 1
    header_idx = max(j, 0)

    sep = max([",", ";", "\t", "|"], key=lines[header_idx].count)
    df = pd.read_csv(io.StringIO("\n".join(lines[header_idx:])), sep=sep,
                     engine="python", on_bad_lines="skip")
    df.columns = [str(c).strip() for c in df.columns]
    df = df.dropna(how="all")
    low = {c: c.lower() for c in df.columns}

    # year of every row
    year, year_col = None, None
    for c in df.columns:
        if not pd.api.types.is_numeric_dtype(df[c]):
            for dayfirst in (True, False):
                p = pd.to_datetime(df[c], errors="coerce", dayfirst=dayfirst)
                if p.notna().mean() > 0.8:
                    year, year_col = p.dt.year, c
                    break
        if year is not None:
            break
    if year is None:
        for c in df.columns:
            if low[c] in ("year", "yr", "years", "yyyy"):
                s = pd.to_numeric(df[c], errors="coerce")
                if s.notna().mean() > 0.8:
                    year, year_col = s, c
                    break
    if year is None:
        raise ValueError("no date/year column. Columns: " + str(list(df.columns)))

    # rainfall column(s)
    rain_words = ("rain", "prec", "prcp", "ppt", "rf", "depth", "value")
    skip_words = ("lat", "lon", "station", "id", "code", "sno", "s.no", "sl", "index", "elev")
    skip_exact = ("month", "mon", "mo", "mm", "day", "dy", "dd", "d", "doy")
    numeric = []
    for c in df.columns:
        if c == year_col or low[c] in skip_exact:
            continue
        is_rain = any(w in low[c] for w in rain_words)
        if not is_rain and any(w in low[c] for w in skip_words):
            continue
        if pd.to_numeric(df[c], errors="coerce").notna().mean() > 0.5:
            numeric.append(c)
    if not numeric:
        raise ValueError("no rainfall column. Columns: " + str(list(df.columns)))
    rain_cols = [c for c in numeric if any(w in low[c] for w in rain_words)]
    if not rain_cols and len(numeric) > 1:
        raise ValueError("no rainfall-named column. Columns: " + str(list(df.columns)))

    n_years = pd.Series(year).dropna().nunique()
    if len(df) <= 1.5 * n_years and len(numeric) >= 2:
        rain_cols = [c for c in numeric if not any(k in low[c] for k in ("total", "annual", "sum", "mean"))]
        vals = df[rain_cols].apply(pd.to_numeric, errors="coerce")
        vals = vals.where(vals >= 0).max(axis=1)
    else:
        val_col = rain_cols[0] if rain_cols else numeric[0]
        vals = pd.to_numeric(df[val_col], errors="coerce")
        vals = vals.where(vals >= 0)

    data = pd.DataFrame({"Year": year, "X": vals}).dropna()
    if data.empty:
        raise ValueError("no valid rainfall rows")
    data["Year"] = data["Year"].astype(int)
    return data.groupby("Year")["X"].max().sort_index()

# ===================== Choose the file =====================
def candidate_files():
    if INPUT_FILE:
        return [Path(INPUT_FILE)]
    seen, files = set(), []
    for d in SEARCH_DIRS:
        if d.is_dir():
            for p in d.glob("*.csv"):
                if p.resolve() not in seen and not p.name.startswith("Gumbel_Results"):
                    seen.add(p.resolve())
                    files.append(p)

    def priority(p):
        n = p.name.lower()
        likely = n.startswith("annual_maxima") or n.startswith("rainfall_")
        return (0 if likely else 1, -p.stat().st_mtime)
    return sorted(files, key=priority)

ams, csv_path = None, None
files = candidate_files()
if not files:
    raise SystemExit("No CSV files found in: " + ", ".join(map(str, SEARCH_DIRS)))

for p in files:
    try:
        ams = load_ams(p)
        csv_path = p
        break
    except Exception as e:
        print(f"  SKIPPED  {p.name}: {e}")

if ams is None:
    raise SystemExit("\nNo valid rainfall CSV found. Put your Annual_Maxima.csv or the "
                     "downloaded Rainfall_*.csv next to this script, or set INPUT_FILE.")

print(f"\nUsing file: {csv_path}")

N = len(ams)
mean = float(ams.mean())
sd = float(ams.std(ddof=1)) if N > 1 else float("nan")

# ===================== Annual maximum series =====================
print("\n" + "=" * 40)
print("ANNUAL MAXIMUM SERIES")
print("=" * 40)
print(f"{'Year':>6} {'Annual Max (mm)':>18}")
for y, x in ams.items():
    print(f"{y:>6} {x:>18.2f}")

# ===================== Result (up to Yn and Sn) =====================
if YN_MANUAL is not None and SN_MANUAL is not None:
    yn, sn, src = YN_MANUAL, SN_MANUAL, "entered manually"
elif N in YN:
    yn, sn, src = YN[N], SN[N], "Tables 7.3 and 7.4"
else:
    yn = sn = None

print("\n" + "=" * 40)
print("RESULT")
print("=" * 40)
print(f"Annual maximum series : {ams.index[0]} - {ams.index[-1]}")
print(f"Sample size N         = {N}")
print(f"Mean                  = {mean:.4f} mm")
print(f"Std deviation (n-1)   = {sd:.4f} mm")

if yn is not None:
    print(f"Yn                    = {yn:.4f}   ({src})")
    print(f"Sn                    = {sn:.4f}   ({src})")
    print(f"Source                : {source_line('7.3')} and Table 7.4")
else:
    print(f"\nN = {N} is not in your table (it has N = 30 to 39 only).")
    print("Type the textbook values into YN_MANUAL and SN_MANUAL at the top.")
print("=" * 40)
YT AND K
import io
import math
import re
import warnings
from pathlib import Path

import pandas as pd

warnings.filterwarnings("ignore", category=UserWarning)

# ====== SETTINGS ======
try:
    BASE_DIR = Path(__file__).resolve().parent
except NameError:
    BASE_DIR = Path.cwd()

SEARCH_DIRS = [BASE_DIR, BASE_DIR / "data", Path.home() / "Downloads"]

# Optional: force one file, e.g. INPUT_FILE = Path(r"C:\Users\bhagy\OneDrive\Desktop\@123\Annual_Maxima.csv")
INPUT_FILE = None

# ====== TABLES 7.3 and 7.4 ======
AUTHOR = "K. Subramanya"
BOOK = "Engineering Hydrology, 4th Edition"
YN_30 = [0.5362, 0.5371, 0.5380, 0.5388, 0.5396, 0.5402, 0.5410, 0.5418, 0.5424, 0.5430]
SN_30 = [1.1124, 1.1159, 1.1193, 1.1226, 1.1255, 1.1285, 1.1313, 1.1339, 1.1363, 1.1388]
YN = {30 + i: v for i, v in enumerate(YN_30)}
SN = {30 + i: v for i, v in enumerate(SN_30)}

# ===================== Read one file -> annual maximum series =====================
def load_ams(csv_path: Path) -> pd.Series:
    raw = csv_path.read_bytes()
    try:
        text = raw.decode("utf-8-sig")
    except UnicodeDecodeError:
        text = raw.decode("latin-1")
    lines = text.splitlines()
    if len(lines) < 3:
        raise ValueError("file too short")

    date_pat = re.compile(
        r'^\s*"?(\d{4}[-/]\d{1,2}[-/]\d{1,2}|\d{1,2}[-/.]\d{1,2}[-/.]\d{4}|(19|20)\d{2})"?\s*[,;\t]'
        r'|[,;\t]\s*"?(\d{4}[-/]\d{1,2}[-/]\d{1,2}|\d{1,2}[-/.]\d{1,2}[-/.]\d{4})')
    first_data = next((i for i, l in enumerate(lines) if date_pat.search(l)), None)
    if first_data is None:
        raise ValueError("no date/year values found - not a rainfall file")

    j = first_data - 1
    while j > 0 and not lines[j].strip():
        j -= 1
    header_idx = max(j, 0)

    sep = max([",", ";", "\t", "|"], key=lines[header_idx].count)
    df = pd.read_csv(io.StringIO("\n".join(lines[header_idx:])), sep=sep,
                     engine="python", on_bad_lines="skip")
    df.columns = [str(c).strip() for c in df.columns]
    df = df.dropna(how="all")
    low = {c: c.lower() for c in df.columns}

    year, year_col = None, None
    for c in df.columns:
        if not pd.api.types.is_numeric_dtype(df[c]):
            for dayfirst in (True, False):
                p = pd.to_datetime(df[c], errors="coerce", dayfirst=dayfirst)
                if p.notna().mean() > 0.8:
                    year, year_col = p.dt.year, c
                    break
        if year is not None:
            break
    if year is None:
        for c in df.columns:
            if low[c] in ("year", "yr", "years", "yyyy"):
                s = pd.to_numeric(df[c], errors="coerce")
                if s.notna().mean() > 0.8:
                    year, year_col = s, c
                    break
    if year is None:
        raise ValueError("no date/year column. Columns: " + str(list(df.columns)))

    rain_words = ("rain", "prec", "prcp", "ppt", "rf", "depth", "value")
    skip_words = ("lat", "lon", "station", "id", "code", "sno", "s.no", "sl", "index", "elev")
    skip_exact = ("month", "mon", "mo", "mm", "day", "dy", "dd", "d", "doy")
    numeric = []
    for c in df.columns:
        if c == year_col or low[c] in skip_exact:
            continue
        is_rain = any(w in low[c] for w in rain_words)
        if not is_rain and any(w in low[c] for w in skip_words):
            continue
        if pd.to_numeric(df[c], errors="coerce").notna().mean() > 0.5:
            numeric.append(c)
    if not numeric:
        raise ValueError("no rainfall column. Columns: " + str(list(df.columns)))
    rain_cols = [c for c in numeric if any(w in low[c] for w in rain_words)]
    if not rain_cols and len(numeric) > 1:
        raise ValueError("no rainfall-named column. Columns: " + str(list(df.columns)))

    n_years = pd.Series(year).dropna().nunique()
    if len(df) <= 1.5 * n_years and len(numeric) >= 2:
        rain_cols = [c for c in numeric if not any(k in low[c] for k in ("total", "annual", "sum", "mean"))]
        vals = df[rain_cols].apply(pd.to_numeric, errors="coerce")
        vals = vals.where(vals >= 0).max(axis=1)
    else:
        val_col = rain_cols[0] if rain_cols else numeric[0]
        vals = pd.to_numeric(df[val_col], errors="coerce")
        vals = vals.where(vals >= 0)

    data = pd.DataFrame({"Year": year, "X": vals}).dropna()
    if data.empty:
        raise ValueError("no valid rainfall rows")
    data["Year"] = data["Year"].astype(int)
    return data.groupby("Year")["X"].max().sort_index()

def candidate_files():
    if INPUT_FILE:
        return [Path(INPUT_FILE)]
    seen, files = set(), []
    for d in SEARCH_DIRS:
        if d.is_dir():
            for p in d.glob("*.csv"):
                if p.resolve() not in seen and not p.name.startswith("Gumbel_Results"):
                    seen.add(p.resolve())
                    files.append(p)

    def priority(p):
        n = p.name.lower()
        likely = n.startswith("annual_maxima") or n.startswith("rainfall_")
        return (0 if likely else 1, -p.stat().st_mtime)
    return sorted(files, key=priority)

# ===================== STEP 1: annual maxima, N, Yn, Sn =====================
ams, csv_path = None, None
for p in candidate_files():
    try:
        ams = load_ams(p)
        csv_path = p
        break
    except Exception as e:
        print(f"  SKIPPED  {p.name}: {e}")

if ams is None:
    raise SystemExit("\nNo valid rainfall CSV found. Put Annual_Maxima.csv next to this "
                     "script, or set INPUT_FILE.")

N = len(ams)
mean = float(ams.mean())
sd = float(ams.std(ddof=1)) if N > 1 else float("nan")

print(f"\nUsing file: {csv_path}")
print("\n" + "=" * 40)
print("ANNUAL MAXIMUM SERIES")
print("=" * 40)
print(f"{'Year':>6} {'Annual Max (mm)':>18}")
for y, x in ams.items():
    print(f"{y:>6} {x:>18.2f}")

if N in YN:
    yn, sn = YN[N], SN[N]
    src = f"Tables 7.3 and 7.4 ({AUTHOR}, {BOOK})"
else:
    print(f"\nN = {N} is not in your table (it has N = 30 to 39 only).")
    print("Enter the Yn and Sn values for this N from your textbook.")
    while True:
        try:
            yn = float(input("  Yn = "))
            sn = float(input("  Sn = "))
            break
        except ValueError:
            print("  Please enter numbers only.")
    src = "entered manually"

print("\n" + "=" * 40)
print("RESULT")
print("=" * 40)
print(f"Annual maximum series : {ams.index[0]} - {ams.index[-1]}")
print(f"Sample size N         = {N}")
print(f"Mean                  = {mean:.4f} mm")
print(f"Std deviation (n-1)   = {sd:.4f} mm")
print(f"Yn                    = {yn:.4f}")
print(f"Sn                    = {sn:.4f}")
print(f"Source                : {src}")
print("=" * 40)

# ===================== STEP 2: return periods -> Yt and K =====================
while True:
    text = input("\nEnter return periods T in years, separated by commas "
                 "(e.g. 2, 5, 10, 25, 50, 100, 200): ")
    try:
        periods = [float(t) for t in text.replace(" ", ",").split(",") if t.strip()]
    except ValueError:
        print("Please enter numbers only.")
        continue
    if not periods:
        print("Please enter at least one value.")
        continue
    if any(T <= 1 for T in periods):
        print("T must be greater than 1 year.")
        continue
    break

print(f"\nYn = {yn:.4f}   Sn = {sn:.4f}\n")
print("-" * 38)
print(f"{'T (years)':>10}{'Yt':>14}{'K':>14}")
print("-" * 38)
for T in periods:
    yt = -math.log(math.log(T / (T - 1)))   # Yt = -[ln ln (T/(T-1))]
    k = (yt - yn) / sn                       # K = (Yt - Yn) / Sn
    T_show = int(T) if T == int(T) else T
    print(f"{T_show:>10}{yt:>14.4f}{k:>14.4f}")
print("-" * 38)

PT
import io
import math
import re
import sys
import traceback
import warnings
from pathlib import Path

import pandas as pd

warnings.filterwarnings("ignore", category=UserWarning)

# ====== SETTINGS ======
try:
    BASE_DIR = Path(__file__).resolve().parent
except NameError:
    BASE_DIR = Path.cwd()

SEARCH_DIRS = [BASE_DIR, BASE_DIR / "data", Path.home() / "Downloads"]

# Optional: force one file, e.g. INPUT_FILE = Path(r"C:\Users\bhagy\OneDrive\Desktop\@123\Annual_Maxima.csv")
INPUT_FILE = None

return_periods = [2, 5, 10, 25, 50, 100]   # return periods chosen earlier
FACTOR_24HR = 1.0                          # P24 = XT. (Use 1.13 only if your syllabus says so)

# Used if you just press Enter at the durations question
DEFAULT_DURATIONS = "5, 10, 15, 30, 60, 120, 360, 720, 1440"

# ====== TABLES 7.3 and 7.4 ======
YN_30 = [0.5362, 0.5371, 0.5380, 0.5388, 0.5396, 0.5402, 0.5410, 0.5418, 0.5424, 0.5430]
SN_30 = [1.1124, 1.1159, 1.1193, 1.1226, 1.1255, 1.1285, 1.1313, 1.1339, 1.1363, 1.1388]
YN = {30 + i: v for i, v in enumerate(YN_30)}
SN = {30 + i: v for i, v in enumerate(SN_30)}

def load_ams(csv_path: Path) -> pd.Series:
    raw = csv_path.read_bytes()
    try:
        text = raw.decode("utf-8-sig")
    except UnicodeDecodeError:
        text = raw.decode("latin-1")
    lines = text.splitlines()
    if len(lines) < 3:
        raise ValueError("file too short")

    date_pat = re.compile(
        r'^\s*"?(\d{4}[-/]\d{1,2}[-/]\d{1,2}|\d{1,2}[-/.]\d{1,2}[-/.]\d{4}|(19|20)\d{2})"?\s*[,;\t]'
        r'|[,;\t]\s*"?(\d{4}[-/]\d{1,2}[-/]\d{1,2}|\d{1,2}[-/.]\d{1,2}[-/.]\d{4})')
    first_data = next((i for i, l in enumerate(lines) if date_pat.search(l)), None)
    if first_data is None:
        raise ValueError("no date/year values found - not a rainfall file")

    j = first_data - 1
    while j > 0 and not lines[j].strip():
        j -= 1
    header_idx = max(j, 0)

    sep = max([",", ";", "\t", "|"], key=lines[header_idx].count)
    df = pd.read_csv(io.StringIO("\n".join(lines[header_idx:])), sep=sep,
                     engine="python", on_bad_lines="skip")
    df.columns = [str(c).strip() for c in df.columns]
    df = df.dropna(how="all")
    low = {c: c.lower() for c in df.columns}

    year, year_col = None, None
    for c in df.columns:
        if not pd.api.types.is_numeric_dtype(df[c]):
            for dayfirst in (True, False):
                p = pd.to_datetime(df[c], errors="coerce", dayfirst=dayfirst)
                if p.notna().mean() > 0.8:
                    year, year_col = p.dt.year, c
                    break
        if year is not None:
            break
    if year is None:
        for c in df.columns:
            if low[c] in ("year", "yr", "years", "yyyy"):
                s = pd.to_numeric(df[c], errors="coerce")
                if s.notna().mean() > 0.8:
                    year, year_col = s, c
                    break
    if year is None:
        raise ValueError("no date/year column. Columns: " + str(list(df.columns)))

    rain_words = ("rain", "prec", "prcp", "ppt", "rf", "depth", "value")
    skip_words = ("lat", "lon", "station", "id", "code", "sno", "s.no", "sl", "index", "elev")
    skip_exact = ("month", "mon", "mo", "mm", "day", "dy", "dd", "d", "doy")
    numeric = []
    for c in df.columns:
        if c == year_col or low[c] in skip_exact:
            continue
        is_rain = any(w in low[c] for w in rain_words)
        if not is_rain and any(w in low[c] for w in skip_words):
            continue
        if pd.to_numeric(df[c], errors="coerce").notna().mean() > 0.5:
            numeric.append(c)
    if not numeric:
        raise ValueError("no rainfall column. Columns: " + str(list(df.columns)))
    rain_cols = [c for c in numeric if any(w in low[c] for w in rain_words)]
    if not rain_cols and len(numeric) > 1:
        raise ValueError("no rainfall-named column. Columns: " + str(list(df.columns)))

    n_years = pd.Series(year).dropna().nunique()
    if len(df) <= 1.5 * n_years and len(numeric) >= 2:
        rain_cols = [c for c in numeric if not any(k in low[c] for k in ("total", "annual", "sum", "mean"))]
        vals = df[rain_cols].apply(pd.to_numeric, errors="coerce")
        vals = vals.where(vals >= 0).max(axis=1)
    else:
        val_col = rain_cols[0] if rain_cols else numeric[0]
        vals = pd.to_numeric(df[val_col], errors="coerce")
        vals = vals.where(vals >= 0)

    data = pd.DataFrame({"Year": year, "X": vals}).dropna()
    if data.empty:
        raise ValueError("no valid rainfall rows")
    data["Year"] = data["Year"].astype(int)
    return data.groupby("Year")["X"].max().sort_index()

def candidate_files():
    if INPUT_FILE:
        return [Path(INPUT_FILE)]
    seen, files = set(), []
    for d in SEARCH_DIRS:
        if d.is_dir():
            for p in d.glob("*.csv"):
                if p.resolve() not in seen and not p.name.startswith("Gumbel_Results"):
                    seen.add(p.resolve())
                    files.append(p)

    def priority(p):
        nm = p.name.lower()
        likely = nm.startswith("annual_maxima") or nm.startswith("rainfall_")
        return (0 if likely else 1, -p.stat().st_mtime)
    return sorted(files, key=priority)

def ask_durations():
    while True:
        text = input("\nEnter durations t in minutes, separated by commas\n"
                     f"(press Enter to use: {DEFAULT_DURATIONS}): ").strip()
        if not text:
            text = DEFAULT_DURATIONS
        try:
            t_list = [float(v) for v in text.replace(" ", ",").split(",") if v.strip()]
        except ValueError:
            print("Please enter numbers only.")
            continue
        if not t_list:
            print("Please enter at least one value.")
            continue
        if any(t <= 0 for t in t_list):
            print("Durations must be greater than 0.")
            continue
        return t_list

def main():
    # ---------- load data ----------
    ams, csv_path = None, None
    for p in candidate_files():
        try:
            ams = load_ams(p)
            csv_path = p
            break
        except Exception as e:
            print(f"  SKIPPED  {p.name}: {e}")
    if ams is None:
        print("\nNo valid rainfall CSV found. Put Annual_Maxima.csv next to this "
              "script, or set INPUT_FILE at the top.")
        return

    N = len(ams)
    xbar = float(ams.mean())
    sigma = float(ams.std(ddof=1))

    if N in YN:
        yn, sn, src = YN[N], SN[N], "Tables 7.3 and 7.4"
    else:
        print(f"\nN = {N} is not in your table (it has N = 30 to 39 only).")
        print("Enter the Yn and Sn values for this N from your textbook.")
        while True:
            try:
                yn = float(input("  Yn = "))
                sn = float(input("  Sn = "))
                break
            except ValueError:
                print("  Please enter numbers only.")
        src = "entered manually"

    print(f"\nUsing file: {csv_path}")
    print("=" * 70)
    print(f"Annual maximum series : {ams.index[0]} - {ams.index[-1]}")
    print(f"N = {N}   Mean = {xbar:.3f} mm   SD(n-1) = {sigma:.4f} mm")
    print(f"Yn = {yn:.4f}   Sn = {sn:.4f}   ({src})")
    print(f"P24 factor = {FACTOR_24HR}")
    print("=" * 70)

    t_list = ask_durations()
    t_labels = [str(int(t)) if t == int(t) else str(t) for t in t_list]

    print("\nFormulas:  Yt = -ln[ln(T/(T-1))]   K = (Yt - Yn)/Sn   XT = x-bar + K * SD")
    print("           P24 = XT * factor   Pt = P24 * (t/24)^(1/3)   i = Pt / t")

    for T in return_periods:
        yt = -math.log(math.log(T / (T - 1)))   # Yt = -[ln ln (T/(T-1))]
        k = (yt - yn) / sn                       # K = (Yt - Yn) / Sn
        xt = xbar + k * sigma                    # XT = x-bar + K * SD(n-1)
        p24 = xt * FACTOR_24HR                   # XT taken as P24

        pt_row, i_row = [], []
        for t_min in t_list:
            t_hr = t_min / 60                    # minutes -> hours
            pt = p24 * (t_hr / 24) ** (1 / 3)    # Pt = P24 (t/24)^(1/3)
            pt_row.append(f"{pt:.3f}")
            i_row.append(f"{pt / t_hr:.3f}")     # i = Pt / t (mm/hr)

        table = pd.DataFrame([pt_row, i_row],
                             index=["Pt (mm)", "i (mm/hr)"], columns=t_labels)
        table.columns.name = "t (min)"
        print("\n" + "=" * 70)
        print(f"T = {T} years   Yt = {yt:.4f}   K = {k:.4f}   XT = P24 = {p24:.3f} mm")
        print("=" * 70)
        print(table.to_string())

    print("\nCALCULATION COMPLETE")

if __name__ == "__main__":
    try:
        main()
    except Exception:
        print("\nERROR:")
        traceback.print_exc()
    if sys.stdin and sys.stdin.isatty():
        input("\nPress Enter to close ...")
K,X,A,N

import io
import math
import re
import sys
import traceback
import warnings
from pathlib import Path

import numpy as np
import pandas as pd

warnings.filterwarnings("ignore", category=UserWarning)

# ====== SETTINGS ======
try:
    BASE_DIR = Path(__file__).resolve().parent
except NameError:
    BASE_DIR = Path.cwd()

SEARCH_DIRS = [BASE_DIR, BASE_DIR / "data", Path.home() / "Downloads"]

# Optional: force one file, e.g. INPUT_FILE = Path(r"C:\Users\bhagy\OneDrive\Desktop\@123\Annual_Maxima.csv")
INPUT_FILE = None

return_periods = [2, 5, 10, 25, 50, 100]                 # return periods
t_list = [5, 10, 15, 30, 60, 120, 360, 720, 1440]        # durations (min)
FACTOR_24HR = 1.0                                        # P24 = XT
INTENSITY_UNIT = "mm/min"                                # use "mm/hr" to match your notebook pages

# ====== TABLES 7.3 and 7.4 ======
YN_30 = [0.5362, 0.5371, 0.5380, 0.5388, 0.5396, 0.5402, 0.5410, 0.5418, 0.5424, 0.5430]
SN_30 = [1.1124, 1.1159, 1.1193, 1.1226, 1.1255, 1.1285, 1.1313, 1.1339, 1.1363, 1.1388]
YN = {30 + i: v for i, v in enumerate(YN_30)}
SN = {30 + i: v for i, v in enumerate(SN_30)}

def load_ams(csv_path: Path) -> pd.Series:
    raw = csv_path.read_bytes()
    try:
        text = raw.decode("utf-8-sig")
    except UnicodeDecodeError:
        text = raw.decode("latin-1")
    lines = text.splitlines()
    if len(lines) < 3:
        raise ValueError("file too short")

    date_pat = re.compile(
        r'^\s*"?(\d{4}[-/]\d{1,2}[-/]\d{1,2}|\d{1,2}[-/.]\d{1,2}[-/.]\d{4}|(19|20)\d{2})"?\s*[,;\t]'
        r'|[,;\t]\s*"?(\d{4}[-/]\d{1,2}[-/]\d{1,2}|\d{1,2}[-/.]\d{1,2}[-/.]\d{4})')
    first_data = next((i for i, l in enumerate(lines) if date_pat.search(l)), None)
    if first_data is None:
        raise ValueError("no date/year values found - not a rainfall file")

    j = first_data - 1
    while j > 0 and not lines[j].strip():
        j -= 1
    header_idx = max(j, 0)

    sep = max([",", ";", "\t", "|"], key=lines[header_idx].count)
    df = pd.read_csv(io.StringIO("\n".join(lines[header_idx:])), sep=sep,
                     engine="python", on_bad_lines="skip")
    df.columns = [str(c).strip() for c in df.columns]
    df = df.dropna(how="all")
    low = {c: c.lower() for c in df.columns}

    year, year_col = None, None
    for c in df.columns:
        if not pd.api.types.is_numeric_dtype(df[c]):
            for dayfirst in (True, False):
                p = pd.to_datetime(df[c], errors="coerce", dayfirst=dayfirst)
                if p.notna().mean() > 0.8:
                    year, year_col = p.dt.year, c
                    break
        if year is not None:
            break
    if year is None:
        for c in df.columns:
            if low[c] in ("year", "yr", "years", "yyyy"):
                s = pd.to_numeric(df[c], errors="coerce")
                if s.notna().mean() > 0.8:
                    year, year_col = s, c
                    break
    if year is None:
        raise ValueError("no date/year column. Columns: " + str(list(df.columns)))

    rain_words = ("rain", "prec", "prcp", "ppt", "rf", "depth", "value")
    skip_words = ("lat", "lon", "station", "id", "code", "sno", "s.no", "sl", "index", "elev")
    skip_exact = ("month", "mon", "mo", "mm", "day", "dy", "dd", "d", "doy")
    numeric = []
    for c in df.columns:
        if c == year_col or low[c] in skip_exact:
            continue
        is_rain = any(w in low[c] for w in rain_words)
        if not is_rain and any(w in low[c] for w in skip_words):
            continue
        if pd.to_numeric(df[c], errors="coerce").notna().mean() > 0.5:
            numeric.append(c)
    if not numeric:
        raise ValueError("no rainfall column. Columns: " + str(list(df.columns)))
    rain_cols = [c for c in numeric if any(w in low[c] for w in rain_words)]
    if not rain_cols and len(numeric) > 1:
        raise ValueError("no rainfall-named column. Columns: " + str(list(df.columns)))

    n_years = pd.Series(year).dropna().nunique()
    if len(df) <= 1.5 * n_years and len(numeric) >= 2:
        rain_cols = [c for c in numeric if not any(k in low[c] for k in ("total", "annual", "sum", "mean"))]
        vals = df[rain_cols].apply(pd.to_numeric, errors="coerce")
        vals = vals.where(vals >= 0).max(axis=1)
    else:
        val_col = rain_cols[0] if rain_cols else numeric[0]
        vals = pd.to_numeric(df[val_col], errors="coerce")
        vals = vals.where(vals >= 0)

    data = pd.DataFrame({"Year": year, "X": vals}).dropna()
    if data.empty:
        raise ValueError("no valid rainfall rows")
    data["Year"] = data["Year"].astype(int)
    return data.groupby("Year")["X"].max().sort_index()

def candidate_files():
    if INPUT_FILE:
        return [Path(INPUT_FILE)]
    seen, files = set(), []
    for d in SEARCH_DIRS:
        if d.is_dir():
            for p in d.glob("*.csv"):
                if p.resolve() not in seen and not p.name.startswith("Gumbel_Results"):
                    seen.add(p.resolve())
                    files.append(p)

    def priority(p):
        nm = p.name.lower()
        likely = nm.startswith("annual_maxima") or nm.startswith("rainfall_")
        return (0 if likely else 1, -p.stat().st_mtime)
    return sorted(files, key=priority)

def main():
    # ---------- load data ----------
    ams, csv_path = None, None
    for p in candidate_files():
        try:
            ams = load_ams(p)
            csv_path = p
            break
        except Exception as e:
            print(f"  SKIPPED  {p.name}: {e}")
    if ams is None:
        print("\nNo valid rainfall CSV found. Put Annual_Maxima.csv next to this "
              "script, or set INPUT_FILE at the top.")
        return

    N = len(ams)
    xbar = float(ams.mean())
    sigma = float(ams.std(ddof=1))

    if N in YN:
        yn, sn, src = YN[N], SN[N], "Tables 7.3 and 7.4"
    else:
        print(f"\nN = {N} is not in your table (it has N = 30 to 39 only).")
        print("Enter the Yn and Sn values for this N from your textbook.")
        while True:
            try:
                yn = float(input("  Yn = "))
                sn = float(input("  Sn = "))
                break
            except ValueError:
                print("  Please enter numbers only.")
        src = "entered manually"

    print(f"\nUsing file: {csv_path}")
    print("=" * 78)
    print(f"Annual maximum series : {ams.index[0]} - {ams.index[-1]}")
    print(f"N = {N}   Mean = {xbar:.3f} mm   SD(n-1) = {sigma:.4f} mm")
    print(f"Yn = {yn:.4f}   Sn = {sn:.4f}   ({src})")
    print("=" * 78)

    ln = math.log
    unit_factor = 60 if INTENSITY_UNIT == "mm/hr" else 1
    tl = sorted(t_list)

    # ---------- i values of the IDF curve ----------
    idf, xt_of, yt_of, kf_of = {}, {}, {}, {}
    print("\nRETURN PERIOD RESULTS (XT = P24)")
    print("-" * 60)
    print(f"{'T (yr)':>8}{'Yt':>12}{'K (freq)':>12}{'XT = P24 (mm)':>18}")
    for T in return_periods:
        yt = -ln(ln(T / (T - 1)))
        k_f = (yt - yn) / sn
        p24 = (xbar + k_f * sigma) * FACTOR_24HR
        xt_of[T], yt_of[T], kf_of[T] = p24, yt, k_f
        idf[T] = [unit_factor * p24 * (t / 1440) ** (1 / 3) / t for t in tl]
        print(f"{T:>8}{yt:>12.4f}{k_f:>12.4f}{p24:>18.3f}")

    t1, t2 = tl[0], tl[-1]
    mid = len(tl) // 2

    # ============ STEP 1 : n for every return period (a = 0) ============
    a = 0
    print("\n" + "=" * 78)
    print(f"STEP 1: exponent n (a = {a}, i in {INTENSITY_UNIT}, t in min)")
    print("=" * 78)
    h1 = f"n ({t1:g}-{t2:g} min)"
    h2 = f"n check ({tl[mid-1]:g}-{tl[mid]:g})"
    print(f"{'T (yr)':>7}{h1:>20}{h2:>22}{'n regression':>16}")
    n_two_point = []
    for T in return_periods:
        i = idf[T]
        n_a = ln(i[0] / i[-1]) / ln(t2 / t1)
        n_b = ln(i[mid - 1] / i[mid]) / ln(tl[mid] / tl[mid - 1])
        n_r = -np.polyfit(np.log(tl), np.log(i), 1)[0]
        n_two_point.append(n_a)
        print(f"{T:>7}{n_a:>20.4f}{n_b:>22.4f}{n_r:>16.4f}")
    n = float(np.mean(n_two_point))
    print(f"\n n (mean) = {n:.4f}")

    # ============ STEP 2 : CT = i x t^n ============
    print("\n" + "=" * 78)
    print("STEP 2: CT = i x t^n (should be the same for every duration)")
    print("=" * 78)
    c1, c2, c3 = f"CT at {t1:g} min", f"CT at {tl[mid]:g} min", f"CT at {t2:g} min"
    print(f"{'T (yr)':>7}{c1:>18}{c2:>18}{c3:>18}{'CT (mean)':>14}")
    CT = {}
    for T in return_periods:
        cts = [i_v * t ** n for i_v, t in zip(idf[T], tl)]
        CT[T] = float(np.mean(cts))
        print(f"{T:>7}{cts[0]:>18.3f}{cts[mid]:>18.3f}{cts[-1]:>18.3f}{CT[T]:>14.3f}")

    # ============ STEP 3 : x and K ============
    print("\n" + "=" * 78)
    print("STEP 3: x and K for pairs of return periods   (CT = K T^x)")
    print("=" * 78)
    print(f"{'pair of T':>12}{'x':>12}{'K':>14}")
    for Ta_, Tb_ in zip(return_periods[:-1], return_periods[1:]):
        x_p = ln(CT[Tb_] / CT[Ta_]) / ln(Tb_ / Ta_)
        K_p = CT[Ta_] / Ta_ ** x_p
        print(f"{f'{Ta_} -> {Tb_}':>12}{x_p:>12.4f}{K_p:>14.2f}")

    Ta, Tb = return_periods[0], return_periods[-1]
    x_two = ln(CT[Tb] / CT[Ta]) / ln(Tb / Ta)
    K_two = CT[Ta] / Ta ** x_two
    slope, intercept = np.polyfit(np.log(return_periods),
                                  [ln(CT[T]) for T in return_periods], 1)
    x_reg, K_reg = float(slope), math.exp(intercept)

    def max_error(K, x, periods=None):
        worst = 0
        for T in (periods or return_periods):
            for i_v, t in zip(idf[T], tl):
                worst = max(worst, abs(K * T ** x / t ** n - i_v) / i_v * 100)
        return worst

    # ============ FINAL CONSTANTS (both methods) ============
    print("\n" + "=" * 78)
    print(f"FINAL CONSTANTS  i = K T^x / (t + a)^n  (t in min, i in {INTENSITY_UNIT})")
    print("=" * 78)
    print(f"{'Method':<34}{'K':>10}{'x':>9}{'a':>5}{'n':>9}{'max error':>13}")
    print(f"{f'Two points (T = {Ta} and {Tb})':<34}{K_two:>10.2f}{x_two:>9.4f}{a:>5}{n:>9.4f}{max_error(K_two, x_two):>12.1f}%")
    print(f"{'Regression (ln CT vs ln T)':<34}{K_reg:>10.2f}{x_reg:>9.4f}{a:>5}{n:>9.4f}{max_error(K_reg, x_reg):>12.1f}%")
    print("\nEquation (regression):")
    print(f"  i = {K_reg:.2f} x T^{x_reg:.4f} / t^{n:.4f}")

    # ============ LAST: CONSTANTS OF EACH RETURN PERIOD ============
    print("\n" + "=" * 100)
    print("FINAL SUMMARY: CONSTANTS FOR EACH RETURN PERIOD")
    print(f"(t in min, i in {INTENSITY_UNIT};  for one T:  i = CT / (t + a)^n,  CT = K T^x)")
    print("=" * 100)
    print(f"{'T (yr)':>7}{'Yt':>9}{'K freq':>9}{'XT (mm)':>10}{'CT':>11}"
          f"{'K':>10}{'x':>9}{'a':>5}{'n':>9}{'max error':>12}")
    print("-" * 100)
    for T in return_periods:
        K_T = CT[T] / T ** x_reg          # K for this return period (CT = K T^x)
        err = max_error(CT[T], 0, [T])    # error of i = CT / t^n for this T
        print(f"{T:>7}{yt_of[T]:>9.4f}{kf_of[T]:>9.4f}{xt_of[T]:>10.3f}{CT[T]:>11.3f}"
              f"{K_T:>10.2f}{x_reg:>9.4f}{a:>5}{n:>9.4f}{err:>11.1f}%")
    print("-" * 100)
    print("Equation for each return period:")
    for T in return_periods:
        print(f"  T = {T:>3} yr :  i = {CT[T]:.3f} / t^{n:.4f}")
    print(f"\nOverall equation :  i = {K_reg:.2f} x T^{x_reg:.4f} / t^{n:.4f}")
    print("=" * 100)
    print("\nCALCULATION COMPLETE")

if __name__ == "__main__":
    try:
        main()
    except Exception:
        print("\nERROR:")
        traceback.print_exc()
    if sys.stdin and sys.stdin.isatty():
        input("\nPress Enter to close ...")
        
TC AND I INTENSITY
# ===== Rainfall Intensity Calculator (VS Code / local Python) =====
#   i = K * T^x / (tc + a)^n        (i in mm/hr)
#
#   Source folder = the folder where THIS script is saved (e.g. @123).
#   The tc Excel file is picked automatically from that folder (file name / location
#   name does not matter). The script reads the calculated Tc_hr value from it
#   (label in one cell, value in the cell to its right).
#   Results are saved automatically to an Excel file in the same folder.
#
# Install once in the VS Code terminal:
#   pip install pandas openpyxl xlrd pyxlsb odfpy

import os
import re
import sys
import pandas as pd
from datetime import datetime

# Source folder = folder where this script is saved
TC_FOLDER = os.path.dirname(os.path.abspath(__file__))

# Unit in which tc goes into the formula.  "min" = tc (hr) x 60 is used (as in your IDF
# constants K, x, a, n).  Change to "hr" only if your K, a, n were fitted with tc in hours.
FORMULA_TC_UNIT = "min"

K_DEF, X_DEF, A_DEF, N_DEF = 361.7, 0.178, 0.0, 0.667      # IDF constants
KIRPICH_COEF = 0.01947
EXCEL_EXT = (".xlsx", ".xlsm", ".xlsb", ".xls", ".ods")
TABLE_EXT = EXCEL_EXT + (".csv",)
RESULT_FILE = "rainfall_intensity_results.xlsx"

# label names (letters/digits only, lower case) searched in the Excel file
HR_KEYS = {"tchr", "tchrs", "tchour", "tchours", "timeofconcentrationhr"}
MIN_KEYS = {"tcmin", "tcmins", "tcminute", "tcminutes", "timeofconcentrationmin"}
L_KEYS = {"lm", "length", "lengthm", "flowlength"}
S_KEYS = {"s", "slope", "slopemm"}

# ------------------------------------------------------------------ helpers
def ask(prompt, default=None):
    s = input(prompt + (f" [{default}]" if default is not None else "") + ": ").strip()
    return s if s else (str(default) if default is not None else "")

def ask_float(prompt, default):
    while True:
        try:
            return float(ask(prompt, default))
        except ValueError:
            print("  Please enter a number.")

def norm(s):
    return re.sub(r"[^a-z0-9]", "", str(s).lower())

def read_grids(path):
    """Return {sheet name: DataFrame} with no header, so labels and values are plain cells."""
    ext = os.path.splitext(path)[1].lower()
    if ext in EXCEL_EXT:
        engine = {".xlsb": "pyxlsb", ".xls": "xlrd", ".ods": "odf"}.get(ext, "openpyxl")
        return pd.read_excel(path, engine=engine, header=None, sheet_name=None)
    try:
        return {"csv": pd.read_csv(path, header=None, nrows=300)}
    except UnicodeDecodeError:
        return {"csv": pd.read_csv(path, header=None, nrows=300, encoding="latin-1")}

def find_value(grids, keys):
    """Find a label cell (any sheet, any column) and return the first number to its right."""
    for sheet, df in grids.items():
        vals = df.iloc[:300, :80].values.tolist()
        for row in vals:
            for c, cell in enumerate(row):
                if isinstance(cell, str) and norm(cell) in keys:
                    for v in row[c + 1:]:
                        num = pd.to_numeric(v, errors="coerce")
                        if pd.notna(num):
                            return float(num), sheet
    return None, None

def tc_file_info(path):
    try:
        grids = read_grids(path)
    except Exception:
        return None
    hr, sh = find_value(grids, HR_KEYS)
    mn, _ = find_value(grids, MIN_KEYS)
    L, _ = find_value(grids, L_KEYS)
    S, _ = find_value(grids, S_KEYS)
    if hr is None and mn is None and not (L and S):
        return None
    return {"hr": hr, "min": mn, "L": L, "S": S, "sheet": sh}

def pick_file_from_folder():
    print(f"Source folder: {TC_FOLDER}")
    found = []
    for f in os.listdir(TC_FOLDER):
        p = os.path.join(TC_FOLDER, f)
        if (os.path.isfile(p) and f.lower().endswith(TABLE_EXT)
                and not f.startswith("~$") and not f.startswith("rainfall_intensity_results")):
            info = tc_file_info(p)
            if info:
                found.append((p, info))
    if not found:
        sys.exit(f"No tc file (with a Tc_hr value) found in:\n  {TC_FOLDER}\n"
                 "Keep the tc Excel file in this same folder and close it before running.")
    found.sort(key=lambda t: os.path.getmtime(t[0]), reverse=True)
    if len(found) == 1:
        chosen = found[0]
    else:
        print("tc files found (newest first):")
        for i, (p, _) in enumerate(found, 1):
            print(f"   {i}) {os.path.basename(p)}")
        pick = ask("Choose file number (Enter = newest)", 1)
        chosen = found[int(pick) - 1] if pick.isdigit() and 0 < int(pick) <= len(found) else found[0]
    return chosen

# ------------------------------------------------------------------ STEP 1
def get_tc():
    print("STEP 1 : TIME OF CONCENTRATION (tc)")
    print("-" * 64)
    path, info = pick_file_from_folder()
    print(f"Using tc file: {os.path.basename(path)}")

    if info["hr"] is not None:
        tc_hr = info["hr"]
        note = "Tc_hr read from the file"
    elif info["min"] is not None:
        tc_hr = info["min"] / 60
        note = "Tc_min read from the file (converted to hr)"
    else:
        L, S = info["L"], info["S"]
        tc_min = KIRPICH_COEF * L ** 0.77 * S ** -0.385
        tc_hr = tc_min / 60
        note = f"Kirpich from L = {L:g} m, S = {S:g}"
        print("Tc not found in the file, so it is calculated by Kirpich.")

    print(f"\n Tc (calculated in Excel) = {tc_hr:.6f} hr   [{note}]")
    print(f" Tc in minutes            = {tc_hr:.6f} x 60 = {tc_hr * 60:.3f} min")

    if FORMULA_TC_UNIT.lower().startswith("h"):
        return tc_hr, f"{note}; used in HOURS", "hr"
    return tc_hr * 60, f"{note}; hr x 60 = min", "min"

# ------------------------------------------------------------------ SAVE TO EXCEL
def save_excel(rows, K, x, a, n, tc, unit, tc_note):
    """Save the results to an Excel file in the source folder (no question asked)."""
    results = pd.DataFrame(rows)
    inputs = pd.DataFrame({
        "Term": ["K", "x", "a", "n", f"tc ({unit})", "tc source"],
        "Value": [K, x, a, n, round(tc, 3), tc_note],
    })
    out = os.path.join(TC_FOLDER, RESULT_FILE)
    try:
        writer = pd.ExcelWriter(out, engine="openpyxl")
    except PermissionError:
        out = os.path.join(TC_FOLDER, "rainfall_intensity_results_" + datetime.now().strftime("%H%M%S") + ".xlsx")
        writer = pd.ExcelWriter(out, engine="openpyxl")
    with writer:
        results.to_excel(writer, sheet_name="Results", index=False)
        inputs.to_excel(writer, sheet_name="Inputs", index=False)
        for ws in writer.book.worksheets:
            for col in ws.columns:
                width = max(len(str(c.value)) if c.value is not None else 0 for c in col)
                ws.column_dimensions[col[0].column_letter].width = width + 3
    print(f"\nResults saved to Excel: {out}")

# ------------------------------------------------------------------ MAIN
def main():
    line = "=" * 64
    print(line)
    print(" RAINFALL INTENSITY   i = K * T^x / (tc + a)^n   (mm/hr)")
    print(line + "\n")

    tc, tc_note, unit = get_tc()

    print("\n" + "-" * 64)
    print("STEP 2 : IDF CONSTANTS (linear regression on the IDF curve)")
    print("-" * 64)
    print("Press Enter to keep the default values.")
    K = ask_float("  K", K_DEF)
    x = ask_float("  x", X_DEF)
    a = ask_float("  a", A_DEF)
    n = ask_float("  n", N_DEF)

    print("\n" + "-" * 64)
    print("STEP 3 : RETURN PERIOD")
    print("-" * 64)
    raw = ask("Enter return period(s) in years, e.g. 2,5,10,25,50,100 (one value is also OK)", 10)
    try:
        periods = [float(p) for p in raw.replace(" ", ",").split(",") if p]
    except ValueError:
        sys.exit("Invalid return period input.")

    print("\n" + line + "\n FORMULA\n" + line)
    print("            K * T^x")
    print(f"     i = ------------      (i in mm/hr, tc in {unit})")
    print("          (tc + a)^n")

    print("\n" + line + "\n VALUE OF EACH TERM\n" + line)
    print(f" K  = {K:g}        -> linear regression (IDF curve)")
    print(f" x  = {x:g}      -> linear regression (IDF curve)")
    print(f" a  = {a:g}          -> fitted constant (IDF curve)")
    print(f" n  = {n:g}      -> fitted exponent (IDF curve)")
    print(f" tc = {tc:.3f} {unit} -> {tc_note}")
    print(" T  = user input (return period, years)")

    rows = []
    den = (tc + a) ** n
    for T in periods:
        num = K * T ** x
        i = num / den
        rows.append({"T (years)": T, f"tc ({unit})": round(tc, 3), "i (mm/hr)": round(i, 3)})
        print("\n" + line + f"\n RETURN PERIOD T = {T:g} years\n" + line)
        print(" Values fitted in the formula:")
        print(f"            {K:g} x {T:g}^{x:g}")
        print("     i = ----------------------")
        print(f"          ({tc:.3f} + {a:g})^{n:g}")
        print(f"\n     T^x      = {T ** x:.4f}")
        print(f"     K x T^x  = {num:.3f}")
        print(f"     (tc+a)^n = {den:.4f}")
        print(f"\n     >>>  i ({T:g} yr) = {i:.3f} mm/hr")

    if len(rows) > 1:
        print("\n" + line + "\n SUMMARY\n" + line)
        print(pd.DataFrame(rows).to_string(index=False))

    save_excel(rows, K, x, a, n, tc, unit, tc_note)

if __name__ == "__main__":
    main()
IDF 
import io
import math
import os
import re
import subprocess
import sys
import traceback
import warnings
from datetime import datetime
from pathlib import Path

# ---------- auto-install missing packages into THIS Python ----------
for package, module in [("pandas", "pandas"), ("numpy", "numpy"), ("openpyxl", "openpyxl")]:
    try:
        __import__(module)
    except ImportError:
        print(f"Installing {package} ...")
        subprocess.check_call([sys.executable, "-m", "pip", "install", "-q", package])

import numpy as np
import pandas as pd
from openpyxl import Workbook
from openpyxl.chart import Reference, ScatterChart, Series
from openpyxl.chart.axis import ChartLines
from openpyxl.styles import Alignment, Font, PatternFill
from openpyxl.utils import get_column_letter
from openpyxl.workbook.properties import CalcProperties

warnings.filterwarnings("ignore", category=UserWarning)

# ====== SETTINGS ======
try:
    BASE_DIR = Path(__file__).resolve().parent
except NameError:
    BASE_DIR = Path.cwd()

SEARCH_DIRS = [BASE_DIR, BASE_DIR / "data", Path.home() / "Downloads"]

# Optional: force one file, e.g. INPUT_FILE = Path(r"C:\Users\bhagy\OneDrive\Desktop\@123\Annual_Maxima.csv")
INPUT_FILE = None

OUTPUT_XLSX = BASE_DIR / "IDF_Curves.xlsx"
OPEN_EXCEL_AFTER_SAVE = True

return_periods = [2, 5, 10, 25, 50, 100]
DURATIONS = [5, 10, 15, 20, 30, 45, 60, 90, 120, 180, 240, 360, 480, 600, 720, 960, 1200, 1440]
FACTOR_24HR = 1.0                     # P24 = XT
INTENSITY_UNIT = "mm/hr"              # "mm/hr" or "mm/min"

COLORS = {2: "E6B422", 5: "F07030", 10: "B0203C", 25: "5A5A9A", 50: "1A8CC0", 100: "10A050"}
FALLBACK_COLORS = ["7F7F7F", "8C564B", "17BECF", "BCBD22", "E377C2"]

# ====== TABLES 7.3 and 7.4 (used when N = 30 to 39) ======
YN_30 = [0.5362, 0.5371, 0.5380, 0.5388, 0.5396, 0.5402, 0.5410, 0.5418, 0.5424, 0.5430]
SN_30 = [1.1124, 1.1159, 1.1193, 1.1226, 1.1255, 1.1285, 1.1313, 1.1339, 1.1363, 1.1388]
YN = {30 + i: v for i, v in enumerate(YN_30)}
SN = {30 + i: v for i, v in enumerate(SN_30)}

def gumbel_yn_sn(N):
    """Yn and Sn for ANY N: mean and SD (n-1) of the reduced variates y_i = -ln(-ln(i/(N+1)))."""
    i = np.arange(1, N + 1)
    y = -np.log(-np.log(i / (N + 1.0)))
    return float(y.mean()), float(y.std(ddof=1))

def load_ams(csv_path: Path) -> pd.Series:
    raw = csv_path.read_bytes()
    try:
        text = raw.decode("utf-8-sig")
    except UnicodeDecodeError:
        text = raw.decode("latin-1")
    lines = text.splitlines()
    if len(lines) < 3:
        raise ValueError("file too short")

    date_pat = re.compile(
        r'^\s*"?(\d{4}[-/]\d{1,2}[-/]\d{1,2}|\d{1,2}[-/.]\d{1,2}[-/.]\d{4}|(19|20)\d{2})"?\s*[,;\t]'
        r'|[,;\t]\s*"?(\d{4}[-/]\d{1,2}[-/]\d{1,2}|\d{1,2}[-/.]\d{1,2}[-/.]\d{4})')
    first_data = next((i for i, l in enumerate(lines) if date_pat.search(l)), None)
    if first_data is None:
        raise ValueError("no date/year values found - not a rainfall file")

    j = first_data - 1
    while j > 0 and not lines[j].strip():
        j -= 1
    header_idx = max(j, 0)

    sep = max([",", ";", "\t", "|"], key=lines[header_idx].count)
    df = pd.read_csv(io.StringIO("\n".join(lines[header_idx:])), sep=sep,
                     engine="python", on_bad_lines="skip")
    df.columns = [str(c).strip() for c in df.columns]
    df = df.dropna(how="all")
    low = {c: c.lower() for c in df.columns}

    year, year_col = None, None
    for c in df.columns:
        if not pd.api.types.is_numeric_dtype(df[c]):
            for dayfirst in (True, False):
                p = pd.to_datetime(df[c], errors="coerce", dayfirst=dayfirst)
                if p.notna().mean() > 0.8:
                    year, year_col = p.dt.year, c
                    break
        if year is not None:
            break
    if year is None:
        for c in df.columns:
            if low[c] in ("year", "yr", "years", "yyyy"):
                s = pd.to_numeric(df[c], errors="coerce")
                if s.notna().mean() > 0.8:
                    year, year_col = s, c
                    break
    if year is None:
        raise ValueError("no date/year column. Columns: " + str(list(df.columns)))

    rain_words = ("rain", "prec", "prcp", "ppt", "rf", "depth", "value")
    skip_words = ("lat", "lon", "station", "id", "code", "sno", "s.no", "sl", "index", "elev")
    skip_exact = ("month", "mon", "mo", "mm", "day", "dy", "dd", "d", "doy")
    numeric = []
    for c in df.columns:
        if c == year_col or low[c] in skip_exact:
            continue
        is_rain = any(w in low[c] for w in rain_words)
        if not is_rain and any(w in low[c] for w in skip_words):
            continue
        if pd.to_numeric(df[c], errors="coerce").notna().mean() > 0.5:
            numeric.append(c)
    if not numeric:
        raise ValueError("no rainfall column. Columns: " + str(list(df.columns)))
    rain_cols = [c for c in numeric if any(w in low[c] for w in rain_words)]
    if not rain_cols and len(numeric) > 1:
        raise ValueError("no rainfall-named column. Columns: " + str(list(df.columns)))

    n_years = pd.Series(year).dropna().nunique()
    if len(df) <= 1.5 * n_years and len(numeric) >= 2:
        rain_cols = [c for c in numeric if not any(k in low[c] for k in ("total", "annual", "sum", "mean"))]
        vals = df[rain_cols].apply(pd.to_numeric, errors="coerce")
        vals = vals.where(vals >= 0).max(axis=1)
    else:
        val_col = rain_cols[0] if rain_cols else numeric[0]
        vals = pd.to_numeric(df[val_col], errors="coerce")
        vals = vals.where(vals >= 0)

    data = pd.DataFrame({"Year": year, "X": vals}).dropna()
    if data.empty:
        raise ValueError("no valid rainfall rows")
    data["Year"] = data["Year"].astype(int)
    return data.groupby("Year")["X"].max().sort_index()

def candidate_files():
    if INPUT_FILE:
        return [Path(INPUT_FILE)]
    seen, files = set(), []
    for d in SEARCH_DIRS:
        if d.is_dir():
            for p in d.glob("*.csv"):
                if p.resolve() not in seen and not p.name.startswith(("Gumbel_Results", "rainfall_intensity")):
                    seen.add(p.resolve())
                    files.append(p)

    def priority(p):
        nm = p.name.lower()
        likely = nm.startswith("annual_maxima") or nm.startswith("rainfall_")
        return (0 if likely else 1, -p.stat().st_mtime)
    return sorted(files, key=priority)

def open_file(path: Path):
    try:
        if sys.platform.startswith("win"):
            os.startfile(str(path))
        elif sys.platform == "darwin":
            subprocess.Popen(["open", str(path)])
        else:
            subprocess.Popen(["xdg-open", str(path)])
    except Exception as e:
        print(f"(Could not open Excel automatically: {e})")

def make_semilog_chart(ws_idf, n_rows, title, y_min, y_max, x_max, anchor, ws_out):
    """Semi-log IDF chart: x (time) linear, y (intensity) log scale."""
    ch = ScatterChart()
    ch.title = title
    ch.style = 2
    ch.scatterStyle = "lineMarker"
    ch.width, ch.height = 28, 14
    ch.x_axis.title = "Time (min)"
    ch.y_axis.title = f"Intensity ({INTENSITY_UNIT})"
    ch.x_axis.delete = False
    ch.y_axis.delete = False
    ch.x_axis.majorGridlines = ChartLines()
    ch.y_axis.majorGridlines = ChartLines()
    ch.x_axis.number_format = "General"
    ch.y_axis.number_format = "General"
    ch.x_axis.crosses = "min"
    ch.y_axis.crosses = "min"
    ch.legend.position = "r"

    # x axis: linear
    ch.x_axis.scaling.min = 0
    ch.x_axis.scaling.max = x_max
    ch.x_axis.majorUnit = 120
    # y axis: log
    ch.y_axis.scaling.logBase = 10
    ch.y_axis.scaling.min = y_min
    ch.y_axis.scaling.max = y_max

    xref = Reference(ws_idf, min_col=1, min_row=2, max_row=n_rows + 1)
    for j in reversed(range(len(return_periods))):      # 100yr first -> top of legend
        T = return_periods[j]
        yref = Reference(ws_idf, min_col=2 + j, min_row=2, max_row=n_rows + 1)
        s = Series(yref, xref, title=f"{T}yr")
        color = COLORS.get(T, FALLBACK_COLORS[j % len(FALLBACK_COLORS)])
        s.smooth = True
        s.graphicalProperties.line.solidFill = color
        s.graphicalProperties.line.width = 28000
        s.marker.symbol = "circle"
        s.marker.size = 5
        s.marker.graphicalProperties.solidFill = color
        s.marker.graphicalProperties.line.solidFill = color
        ch.series.append(s)
    ws_out.add_chart(ch, anchor)

def main():
    # ---------- load data ----------
    ams, csv_path = None, None
    for p in candidate_files():
        try:
            ams = load_ams(p)
            csv_path = p
            break
        except Exception as e:
            print(f"  SKIPPED  {p.name}: {e}")
    if ams is None:
        print("\nNo valid rainfall CSV found. Put Annual_Maxima.csv next to this "
              "script, or set INPUT_FILE at the top.")
        return

    N = len(ams)
    if N < 2:
        print(f"\nOnly {N} year of data found in {csv_path.name}. At least 2 years are needed.")
        return
    xbar = float(ams.mean())
    sigma = float(ams.std(ddof=1))

    # ---------- Yn and Sn: textbook table if available, otherwise calculated (no questions) ----------
    if N in YN:
        yn, sn, src = YN[N], SN[N], "Tables 7.3 and 7.4"
    else:
        yn, sn = gumbel_yn_sn(N)
        src = f"calculated for N = {N} (Gumbel reduced mean / SD)"

    print(f"\nUsing file: {csv_path}")
    print("=" * 90)
    print(f"Annual maximum series : {ams.index[0]} - {ams.index[-1]}")
    print(f"N = {N}   Mean = {xbar:.3f} mm   SD(n-1) = {sigma:.4f} mm")
    print(f"Yn = {yn:.4f}   Sn = {sn:.4f}   ({src})")
    if N < 30:
        print(f"WARNING: only {N} years of data. Gumbel results from so few years are unreliable.")
        print("         If this is not the file you meant, set INPUT_FILE at the top of the script.")
    print("=" * 90)

    tl = sorted(set(DURATIONS))
    unit = 60 if INTENSITY_UNIT == "mm/hr" else 1

    ln = math.log
    p24_of = {}
    print("\nRETURN PERIOD RESULTS (XT = P24)")
    print("-" * 60)
    print(f"{'T (yr)':>8}{'Yt':>12}{'K (freq)':>12}{'XT = P24 (mm)':>18}")
    for T in return_periods:
        yt = -ln(ln(T / (T - 1)))
        k = (yt - yn) / sn
        p24_of[T] = (xbar + k * sigma) * FACTOR_24HR
        print(f"{T:>8}{yt:>12.4f}{k:>12.4f}{p24_of[T]:>18.3f}")

    def i_val(T, t):
        return unit * p24_of[T] * (t / 1440) ** (1 / 3) / t

    print(f"\nIDF VALUES  (i in {INTENSITY_UNIT}),  Pt = P24 (t/1440)^(1/3)")
    print("-" * 90)
    print(f"{'t (min)':>8}" + "".join(f"{f'T={T}':>12}" for T in return_periods))
    print("-" * 90)
    for t in tl:
        print(f"{t:>8g}" + "".join(f"{i_val(T, t):>12.3f}" for T in return_periods))
    print("-" * 90)

    all_i = [i_val(T, t) for T in return_periods for t in tl]
    if min(all_i) <= 0:
        print("\nSome intensities are zero or negative (the data are too few or too variable), "
              "so the chart cannot be drawn. Check the input file.")
        return
    y_min = 10 ** math.floor(math.log10(min(all_i)))
    y_max = 10 ** math.ceil(math.log10(max(all_i)))

    # ---------- Excel workbook ----------
    wb = Workbook()
    wb.calculation = CalcProperties(fullCalcOnLoad=True)
    head_fill = PatternFill("solid", fgColor="1F4E78")
    head_font = Font(bold=True, color="FFFFFF")

    def style_header(ws, row, ncols):
        for c in range(1, ncols + 1):
            cell = ws.cell(row=row, column=c)
            cell.font, cell.fill = head_font, head_fill
            cell.alignment = Alignment(horizontal="center", wrap_text=True)

    wp = wb.active
    wp.title = "Parameters"
    wp.append(["Parameter", "Value", "Note"])
    wp.append(["N (years)", N, f"Annual maxima {ams.index[0]} - {ams.index[-1]}"])
    wp.append(["Mean (mm)", xbar, "Average of annual maxima"])
    wp.append(["Std deviation (mm)", sigma, "Sample std deviation (n-1)"])
    wp.append(["Yn", yn, src])
    wp.append(["Sn", sn, src])
    wp.append(["P24 factor", FACTOR_24HR, "P24 = XT x factor"])
    wp.append(["Unit factor", unit, f"i in {INTENSITY_UNIT} (60 for mm/hr, 1 for mm/min)"])
    style_header(wp, 1, 3)
    wp.cell(10, 1, "Yt = -LN(LN(T/(T-1)))     K = (Yt - Yn)/Sn     XT = (Mean + K x SD) x factor")
    wp.cell(10, 1).font = Font(italic=True)
    for c, h in enumerate(["T (years)", "Yt", "K", "XT = P24 (mm)"], start=1):
        wp.cell(11, c, h)
    style_header(wp, 11, 4)
    for j, T in enumerate(return_periods):
        r = 12 + j
        wp.cell(r, 1, T)
        wp.cell(r, 2, f"=-LN(LN(A{r}/(A{r}-1)))")
        wp.cell(r, 3, f"=(B{r}-$B$5)/$B$6")
        wp.cell(r, 4, f"=($B$3+C{r}*$B$4)*$B$7")
        for c in (2, 3):
            wp.cell(r, c).number_format = "0.0000"
        wp.cell(r, 4).number_format = "0.000"
    for c, w in zip("ABCD", (22, 14, 44, 16)):
        wp.column_dimensions[c].width = w

    wi = wb.create_sheet("IDF")
    wi.append(["t (min)"] + [f"{T}yr" for T in return_periods])
    style_header(wi, 1, 1 + len(return_periods))
    for r, t in enumerate(tl, start=2):
        wi.cell(r, 1, t)
        for j in range(len(return_periods)):
            wi.cell(r, 2 + j, f"=Parameters!$B$8*Parameters!$D${12 + j}*(A{r}/1440)^(1/3)/A{r}")
            wi.cell(r, 2 + j).number_format = "0.000"
    wi.cell(len(tl) + 3, 1, f"i = Pt / t   with   Pt = P24 x (t/1440)^(1/3)   (i in {INTENSITY_UNIT}, t in min)")
    wi.cell(len(tl) + 3, 1).font = Font(italic=True)
    for c in range(1, len(return_periods) + 2):
        wi.column_dimensions[get_column_letter(c)].width = 13
    wi.freeze_panes = "B2"

    # ---------- only the semi-log chart ----------
    wc = wb.create_sheet("Charts")
    make_semilog_chart(wi, len(tl), "IDF Curves - semi-log scale (x linear, y log)",
                       y_min, y_max, 1440, "A1", wc)
    wb.active = wb.sheetnames.index("Charts")

    out = OUTPUT_XLSX
    try:
        wb.save(out)
    except PermissionError:
        out = BASE_DIR / f"IDF_Curves_{datetime.now():%Y%m%d_%H%M%S}.xlsx"
        wb.save(out)
        print("\n(IDF_Curves.xlsx is open in Excel, so a new file was saved instead.)")

    print("\n" + "=" * 90)
    print("EXCEL FILE CREATED")
    print("=" * 90)
    print(f"Saved to : {out}")
    print("Sheets   : Parameters (Yt, K, XT), IDF (table), Charts (semi-log)")

    if OPEN_EXCEL_AFTER_SAVE:
        print("\nOpening the Excel file ...")
        open_file(out)
    print("\nCALCULATION COMPLETE")

if __name__ == "__main__":
    try:
        main()
    except Exception:
        print("\nERROR:")
        traceback.print_exc()

