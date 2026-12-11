# Thai Water Network เครือข่ายหน่วยงานบริหารจัดการทรัพยากรน้ำและภัยพิบัติของไทย

**Who holds the budget and the legal power for water and disaster management in Thailand, and where do those powers overlap?**

🔗 Live site: **https://kbstudio.space/thai-water-network/**

This repository holds the code and data for an interactive map of the Thai government agencies that manage water, floods and disasters. The map links two years of budget documents (FY2569 and FY2570) to the 152 legal files that give those agencies their powers. It uses the Hat Yai flood of late November 2568 (2025) as its test case.

It was built for a senior thesis in Public Administration at Chulalongkorn University on overlapping authority in Thai water governance (ความซ้ำซ้อนเชิงอำนาจหน้าที่ในการบริหารจัดการทรัพยากรน้ำของไทย).

> Years are Thai Buddhist Era. 2568 = 2025. Fiscal year 2569 runs 1 Oct 2568 – 30 Sep 2569 (Oct 2025 – Sep 2026), so it covers the Hat Yai flood.

---

## The three pages

| Page | What it shows |
|---|---|
| `index.html` | Landing page and a download table for every dataset (JSON and CSV) |
| `network.html` | A network diagram of 53 agencies and hubs, with each agency's budget for FY2569 and FY2570. Links are typed: the integrated water management plan (แผนบูรณาการน้ำ), mission groups, joint projects, subsidies and reserve funds, and a law layer. It also has an agency table, a two-year comparison, and a "how to read this" section |
| `laws.html` | Which agency has which power under which law. Tabs: findings · agency × law matrix · chains of authority · a field tab from an interview with a Hat Yai municipal executive · the instruments read · gaps and how to check them |

The pages are plain HTML, CSS and JavaScript (the network uses a D3 force layout) with no build step. Fonts load from Google Fonts.

## Repository layout

```
index.html        landing page + data downloads
network.html      agency network, budget FY2569/2570
laws.html         law layer, findings, field interview, gaps
data/
  manifest.json                     list of every data file, size and row count
  all-data.json                     everything in one file (main backup)
  network-nodes[-2569].{json,csv}   agencies and hubs, with budget, projects, book/page references
  network-links[-2569].{json,csv}   links in the diagram, by type
  network-compare-2569-2570.*       budget change per agency and per plan target
  network-groups.json               ministry / group codes and display names
  law-file-index.*                  index of the 152 law files (title, edition, year, status, Royal Gazette ref)
  law-instruments.*                 one card per main instrument (gazette, summary, issues)
  law-agency-matrix.*               agency × law, with section numbers and evidence level
  law-hierarchy.*                   state administration act → reorganisation act → ministerial regulations
  law-series.*                      which editions of each law exist, which is newest, which are missing
  law-findings.*                    main findings, including where powers overlap
  law-missing.*                     instruments not yet found, ranked by importance
  law-ocr-errors.*                  examples where OCR misread the text
  law-songkhla-timeline.*           announcements, orders and rules of the Songkhla 2568 emergency
  law-folders.*                     structure of the source law folder
  law-gapfill-2569-12.json          Dec 2569 update: sector laws (water, irrigation, harbour, groundwater …)
  law-gapfill-plans-2569-12.json    Dec 2569 update: national and Songkhla disaster prevention (ปภ.) plans
  law-gapfill-plans-verify-2569-12.json   check of the plan layer against the plan PDFs, with page numbers
```

> ⚠️ **The pages do not read `data/` when they open.** The data is embedded inside each HTML file, and `data/` is an export of the same data for download and reuse. Editing a CSV will not change the website.

## How it was built

```mermaid
flowchart TD
    A["Budget documents<br/>FY2569 Budget Act + FY2570 draft bill"] --> C
    B["152 law files<br/>Royal Gazette PDFs, ministerial regulations"] --> D
    P["Disaster plans<br/>National ปภ. plan 2564–2570, Songkhla provincial plan"] --> D
    I["Field interview<br/>Hat Yai municipal executive, anonymised"] --> E
    C["1 · Extract agencies, budgets, projects<br/>with book and page reference"] --> F
    D["2 · Read the text: OCR, check against page images<br/>record section numbers and evidence level"] --> F
    F["3 · Structured data<br/>nodes · links · agency × law matrix · instruments · findings · gaps"] --> G
    E["4 · Put the interview next to the text<br/>where practice differs from the law"] --> G
    G["5 · Single-file HTML pages<br/>network.html · laws.html · data export"] --> H
    H["6 · Check and fill gaps<br/>FourCorners T-LEX, Krisdika opinions, news"] --> F
    G --> J["Published on kbstudio.space via Vercel"]
```

1. **Budget layer.** Each water and disaster agency was read from the expenditure budget books for two years: FY2569, which covers the flood, and FY2570, from the draft bill. Every figure keeps its book and PDF page reference, so it can be checked.
2. **Law layer.** 152 legal files were collected into one source folder. These are acts, emergency decrees, ministerial regulations that set out each department's duties, rules and announcements. Scanned files were OCR'd and checked against the page images. Laws are amended often, so the newest version of each law is used and older editions are tracked in `law-series`.
3. **Structure.** Everything was turned into a small set of tables: agencies (nodes), relationships (links), an agency × law matrix with the section that gives each power, one card per instrument, findings, and a list of missing items.
4. **Field check.** A phone interview with an executive of a Hat Yai municipality (Nov 2569) was placed next to the legal text. It shows how warnings, command levels and money actually reached the local level during the flood. The interviewee is not named, and some figures are turned into proportions so they can't be identified.
5. **Pages.** The data was embedded into self-contained HTML pages and published at `kbstudio.space/thai-water-network`.
6. **Gap-filling (Dec 2569).** Two layers were added to the law page: sector laws, and the national and Songkhla disaster prevention plans. That added 17 new findings and a gap table with a status column. The plan layer was checked line by line against the plan PDFs.

**Evidence levels** used in the data:

| Code | Meaning |
|---|---|
| ภาพ / image | Read directly from the page image of the official text |
| OCR | From OCR text, not yet checked against the image |
| อนุมาน / inferred | Inferred from the structure of the text, not stated directly |
| `f` | Answer from FourCorners T-LEX |
| `k` | Council of State (Krisdika) opinion or official document online |
| `s` | News report or article |
| `p` | Read from the national or Songkhla ปภ. plan PDF, with page number |

## Limitations

- Budget figures are the amounts set in the Budget Act (or the draft bill for FY2570) before the flood. They are **not** extra emergency allocations or actual spending.
- OCR can misread Thai legal text. Known cases are logged in `law-ocr-errors`.
- 15 instruments are still missing (`law-missing`), including some Songkhla 2568 orders and the water-flow plan (ผังน้ำ) for the Songkhla Lake basin.
- The field tab rests on one anonymised interview. Its numbers come from the interviewee's memory and have not been checked against documents.
- This is a research tool, **not legal advice**. Check the official text before relying on any section.

## Next steps

### 1 · Connect FourCorners T-LEX (MCP) for deeper legal questions

FourCorners T-LEX can be connected to an AI assistant as an MCP server. It answers Thai legal questions with citations. The plan is to work through the open-questions queue at about three questions a day, record each answer with evidence level `f`, and close rows in the gap table. The queue includes:

- Irrigation waterway announcements (ม.5) for canals in Hat Yai, and which section PM Order 10/2568 relies on
- Whether section 31 of the Disaster Prevention and Mitigation Act and the Emergency Decree can apply at the same time
- The legal basis of the Songkhla flood command centre (ศนภ.), and the status of the 2561 Office of the Prime Minister water regulation and NCPO Order 46/2560
- Highways Act 2535 vs. drainage and culverts; Town Planning Act 2562 vs. water-flow plans (ม.74); Land Code ม.8; Local Administration Act ม.122
- Marine and Coastal Act 2558, Dikes and Ditches Act 2505, and the new advance-fund rules after 10 Nov 2568

### 2 · Connect open law data from Hugging Face (Open Law Data Thailand)

Two public datasets could replace a lot of manual PDF reading and OCR:

| Dataset | What it is | Use here |
|---|---|---|
| [`open-law-data-thailand/soc-ratchakitcha`](https://huggingface.co/datasets/open-law-data-thailand/soc-ratchakitcha) | Royal Gazette (ราชกิจจานุเบกษา) from the Secretariat of the Cabinet. Metadata back to 1884, full text 2005–2026 (`openlawdata` subset), NDJSON, CC-BY-4.0 | Find missing announcements and orders, build the Songkhla 2568 timeline from the source, and replace OCR text with clean text |
| [`open-law-data-thailand/ocs-krisdika`](https://huggingface.co/datasets/open-law-data-thailand/ocs-krisdika) | Laws from the Office of the Council of State (กฤษฎีกา), split into sections, with an `is_latest` flag. JSONL by month, CC-BY-4.0 | Automatically check we use the newest version of each law, and pull section text for the agency × law matrix |

Sketch (not yet tested):

```python
# Royal Gazette: stream the full-text subset (the whole dataset is very large)
from datasets import load_dataset

gazette = load_dataset("open-law-data-thailand/soc-ratchakitcha", "openlawdata",
                       split="train", streaming=True)
KEYWORDS = ["ทรัพยากรน้ำ", "ป้องกันและบรรเทาสาธารณภัย", "ชลประทาน", "ผังน้ำ", "สงขลา"]
hits = (d for d in gazette
        if d.get("is_valid") and d.get("method") in {"direct", "font", "redecode"}
        and any(k in (d.get("title") or "") for k in KEYWORDS))

# Krisdika laws: read the JSONL files directly
# (load_dataset can fail because the `sections` schema differs between files)
import json, pathlib
from huggingface_hub import snapshot_download

path = snapshot_download("open-law-data-thailand/ocs-krisdika", repo_type="dataset")
laws = [json.loads(line)
        for f in pathlib.Path(path).rglob("*.jsonl")
        for line in open(f, encoding="utf-8")]
latest = {l["law_code"]: l for l in laws if l.get("is_latest")}
```

Plan:

1. Match each entry in `law-file-index` / `law-series` to a Krisdika `law_code`, and flag any law where we hold an older version.
2. Search the Gazette text for every item in `law-missing`, and add what is found to the index.
3. Re-extract agency powers section by section from clean text, to grow `law-agency-matrix`. Mark these rows with a new evidence level for open data.
4. Check anything used in the thesis against the original PDF on ratchakitcha.soc.go.th. Both datasets say they are not an official legal reference.
5. Credit Open Law Data Thailand (CC-BY-4.0) on the site and here.

### 3 · Make `data/` the source of truth

Move the embedded data out of the HTML so the pages load `data/*.json`. Then an update from T-LEX or the open datasets only touches data files, and the pages update by themselves.

## Run it locally

No install needed. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

## Credits

Built by **Kim** ([@k-b-studio](https://github.com/k-b-studio)) for a PA Workshop senior thesis, Faculty of Political Science, Chulalongkorn University, with Claude (Anthropic) as an AI assistant for data extraction, checking and page building.

Sources: Thai expenditure budget documents FY2569–2570 · Royal Gazette (ratchakitcha.soc.go.th) · Office of the Council of State (krisdika.go.th) · National Disaster Prevention and Mitigation Plan 2564–2570 · Songkhla Provincial DPM Plan (revision 1) · FourCorners T-LEX · news reports · field interview (anonymised).

This repository is a copy of the `static/thai-water-network` folder in the site's main repo. It is updated by hand and may lag behind the live site.
