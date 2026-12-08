# Pipeline tracker

**Your team's deal spreadsheet, as a live board.**

Drop in the shared pipeline sheet, typos and all. Duplicate rows merge, stage names line up, amounts and dates read the same way, and deals that have gone quiet surface on their own.

[Watch the one-minute film](https://youtu.be/nYM2yIagPLo) · [Try it live](https://salcarranza.com/build/pipeline-tracker)

![The board built from the sample sheet: stage funnel, owners, a going-cold banner, five totals and a column per stage](docs/board.png)

## Open it

1. Download [`pipeline-tracker.html`](pipeline-tracker.html).
2. Double-click the file. It opens in your browser: nothing to install, no server, no account.
3. Click **Load sample spreadsheet**, or drop in your own sheet, a CSV or Excel (.xlsx) file.
   From Google Sheets: File > Download > Microsoft Excel or CSV.

Or use the same file online at [salcarranza.com/build/pipeline-tracker](https://salcarranza.com/build/pipeline-tracker).

## What it does

- **Finds your columns.** The header row can sit under a title row, the columns can come in any order, and they can carry the names your team uses: Deal or Opportunity, Owner or Rep, Stage or Status, Amount or Deal Value, Close date or Expected Close, Last touch or Last Contact.
- **Cleans the sheet.** Duplicate rows merge and the most recently touched copy wins. Stage spellings ("quote sent", "Closed-Won", "verbal yes") map onto six stages. Money ($1.2M, 450K, 85,000) and dates (12/15/26, Dec 15, 2026, 15-Dec-2026) read one way. Blank, total and subtotal rows are set aside.
- **Shows its work.** The Source sheet tab marks every fix before you build the board.
- **Builds the board.** Open pipeline, a weighted forecast, won deals, deals closing in the next 30 days, and deals going cold (no touch in more than 14 days). Filter by owner or stage, log a touch, move a deal, and export a clean CSV.

## Your data stays on your computer

The page reads your sheet inside your browser. Nothing is uploaded. The file carries a security policy that blocks the page's own network requests, and everything the page needs, code and fonts included, is inside the file. The clean CSV export puts a `'` in front of any cell that starts with `=`, `+`, `-` or `@`, so a spreadsheet never runs it as a formula.

## Good to know

- Excel files: the first sheet is read. Old `.xls` files and password-protected workbooks are not; save those as CSV.
- Dates written with slashes read month first (12/1/2026 is December 1).
- The sample runs on a fixed date, November 30, 2026, so it matches the film. Your own sheet runs on today's date.
- Try the made-up sheets in [`samples/`](samples/): the film's sheet, a second messy one, and an AI training pipeline as both CSV and Excel. Every company and person in them is invented.

## How it was built

Built with AI, and not from a one-line request. It started from a structured brief: what the board has to show, the messy cases a real team sheet throws at it, and what "done" means. Then came rounds of checking. Tests were written before each change, the tool was run start to finish in a real browser with the sample and with sheets it had never seen, and code and security reviews followed, their fixes tested the same way.

That method is what PossibNow teaches: **Learn AI, Use AI, Build with AI.** See more builds and learn the method at [salcarranza.com/build](https://salcarranza.com/build).

## License

MIT, see [LICENSE](LICENSE). The fonts inside the file are under the SIL Open Font License; see [NOTICE.md](NOTICE.md).

Built by Sal Carranza.
