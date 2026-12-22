# EMB production

Embroidery and transfer jobs for the EMB room, the sales office and the warehouse, replacing the
Google Sheets. Live at https://luke5446.github.io/EMBproductionplanner/ (GitHub Pages, branch main).

## Where the jobs come from
No second Sage feed. The Order tracker's daily Sage paste (`ordertracker_live.sql`, published in
`SOPtracker/data.json`) already carries every live sales order line, the LOGOAPPLICATION /
TEXTAPPLICATION charge lines, the transfer (ID/TX) lines and the free text logo rows. This app reads
that file, ties each marker to its garment lines the way the Order tracker does, and makes **one job
per order per kind** (EMB, Transfer). An order whose reference starts `EMB:` / `DTF:` / `PRINT:`
with no line markers is a job on every garment. A job leaves when Sage shows every garment despatched.

Embroidery-only and DTF works orders raised in the Production Plan (special makes, branded codes)
are read from the planner's `data.json` and the warehouse log and shown in the same queue; their
pick, machine and done marks stay in the planner.

## Tabs
- **Orders** (sales office, each PC with the token): by default only jobs that still need
  something: a logo and a placement, or a works order file uploaded. Filter by the Sage user who
  put the order on. Open a job to type the logo and placement (a branded code the planner knows,
  e.g. EGOCICJ0193XS01, brings its logo, placement and image from the style master), or **Upload
  works order** (the sales office's own WO, PDF/image/xlsx) which goes to `wo/` in this repo and
  marks the job actioned. **EMB WO (Excel)** downloads an editable works order in the embroidery form layout.
- **Pick list** (warehouse): stock is worked out per company and code, oldest promised date
  first, respecting Sage's allocation, then the back-to-back PO, the planner's works order for the
  line or code, a container, else short. Four groups: **Ready to pick in full** (tick jobs, print
  pick lists in bulk; printing = Picking), **Picking**, **Waiting on a production works order**,
  **Waiting on stock**. Bins come from BinFinder's `stock.csv`. Mark each garment picked (or All
  picked); a job with some garments short stays on the list as **Part picked** until the rest is in.
- **EMB queue** (EMB room): every live job, picked first then by due date. Type the stitch count
  per garment (offered to remember against the job's logo, so the next order gets it), choose the
  machine (1 to 4 six heads, 5 single head, DTF twin or single press), mark **Done**.
- **Done**: done jobs awaiting despatch, with undo; shows when a job's transfer stock was written off.
- **Transfer stock** (v0.7): top, **Transfers to write off** for the warehouse: every Transfer job marked
  Done whose transfer codes are *not* on the SO. Tick, **Write off ticked (CSV)** makes
  `Transfer_WriteOff_<TIB|OH>_<n>lines_<date>.csv` in the Sage stock write-off layout (Location HOME,
  Reference1 "Transfer", Reference2 = SO number, kept to 20 characters, category Manual Reduction; both
  editable in Settings), after warning which codes go short for other open orders. Below, **Transfer
  stock needed** for the buyer: every ID/TX code on an open transfer job against Sage free stock and on-PO,
  oldest promised order first, so a shortfall shows what to buy. Jobs with no transfer code are listed for sales.
- **Logos**: the logo memory (name, customer, placement, stitch count); images come in phase 3.
- **Settings**: stitches per minute (900), set-up minutes per product (10), lead time in working
  days (Tibard 10, OH 7). Due date = Sage order date + lead time.

Time estimate = garments x stitches / 900 + 10 min per product, shared over the machine's heads.

## Transfer stock (how ID/TX codes leave Sage)
Every Transfer job (Sage order or Stock EMB job) carries a **Transfer stock** block with one of three modes:
- **On the SO**: the ID/TX codes are lines on the sales order (priced or at £0); Sage takes the stock at
  despatch. Set automatically when the order has transfer lines. "SO short n" flags fewer transfers than garments.
- **Not on the SO: write off at book-in**: the codes are not on the order (bought-in stock item printed
  before it is stock, price included in the garment, or forgotten). Sales (or IT for stock jobs) type the
  codes (Sage list of product-group-53 codes, codes remembered per customer, and any ID/TX number found in
  the Sage free text are offered). The warehouse writes the stock off from the Transfer stock tab once the
  job is Done. The job is remembered until written off, even after Sage shows the order despatched.
- **Pre-printed, no transfer stock**: the garments came in already printed.
A Sage transfer job with no transfer line is flagged **transfer code not on SO** on Orders (even once actioned)
until sales choose a mode; it is not auto-actioned before then. The transfer codes print on the EMB WO (Excel),
the printed WO and the pick list. In-house made garments with transfers stay with the Production Plan's DTF works orders.
To see free stock for codes that are not on any order, the Order tracker's `ordertracker_live.sql` (1 Dec 2026
version) adds STK rows for every product-group-53 code in both companies.

## Marks, the token and PINs
Marks (actioned, picks, machine, done, printed), logos and users are kept in `emb.json` in this
repo, written through the GitHub contents API with a fine-grained token for this repo
(`emb_token` in the browser; **Set up this PC**, or a share link `…/#token=XXXX` which is
removed from the address bar once taken). Everyone can view. Editing needs the token **and** a
PIN sign-in (top right): the EMB manager edits the EMB queue, Logos and Settings; the sales
office edits Orders; the warehouse edits the Pick list; Admin manages users and PINs
(Settings → Users). PINs are SHA-256 hashed like the CRM's. Default PINs on first set-up:
EMB manager 1111, Sales office 2222, Warehouse 3333, Admin 0000 - change them straight away.

## Data model (for the on-prem system)
`jobs[key]`: co, so, kind, cust, logo, place, stitches, colours, notes, actionedAt/By,
wo{path,name,at,by}, printedAt, pickPrintedAt, picks{lineKey:{qty,at,by}}, machine, machineAt,
doneAt/By. `logos[]`: name, acct, cust, place, stitches, stitchesAt, file (phase 3).
Works order files: `wo/<TIB|OH>-<SO>-<kind>-<file name>`. `users[]`: key, name, edits[], pinHash.
Transfer stock (v0.7): `jobs[key].trMode` (so | writeoff | none), `trModeAt/By`, `transfers[]` = {code, desc, qty, at, by}
(typed codes only; SO lines are read from the paste), `trOffAt/By/File` once the write-off file is made.
`tcodes[]` = {co, acct, cust, code, desc, at}: transfer codes remembered per customer.
New logo approval (v0.14): `jobs[key].samples[]` = {id, ref `<TIB|OH>-<SO>-S<n>`, note, art, sentAt/By, stitches, machines, machineAt,
planDay, printedAt, embHold, doneQty, waste, doneLog[], doneAt/By, photo, photoAt, form, formAt/By, signed, signedAt/By,
approvedAt/By, rejectedAt/By, rejectReason}; files in `approvals/<ref>-artwork.png | -photo.jpg | -approval-form.html | -signed.jpg|pdf`.
A library logo made at approval carries `approvedAt`, `approvedForm`, `approvedSO`. Brand images for the form: `brand/`.

## Changelog
- v0.14.2 (22 Dec 2026) Sample WO print embeds the uploaded artwork (read through the GitHub API, so it prints before Pages has published the file) and waits for images before printing.
- v0.14.1 (22 Dec 2026) Luke's testing: EMB queue pill "no pick · new logo"; approval form shows only customer, order number and sales contact; a resample needs a new logo image; rejected samples hidden once one is approved; approval always saves the artwork as a library logo (marked approved in "Use a saved logo") and puts the order back to needs action with the logo on it, so Move to Actioned shows and the New logo approval button drops away.
- v0.14 (22 Dec 2026) **New logo approval.** Orders tab (row button and in the job): *New logo approval* opens a sample comment box with
  an optional digitised-logo upload; *Send logo to EMB* actions the order, marks it waiting for approval and puts a **Sample** row straight in
  the EMB queue (nothing to pick: scrap fabric). The order's own garments are held off the pick list, EMB queue and plan until approved, and
  its EMB due date shows *after approval* (= approval date + lead time). The EMB room prints a sample WO, types the stitch count, picks a
  machine and marks it Done = *sample complete* on the Actioned tab (light yellow row, kept in today's list). Sales then upload the sample
  photo, **Make approval form** (opens to print / save as PDF for the customer, Tibard or Oliver Harvey logo, terms; a copy is saved in
  `approvals/`), upload the signed form and **Mark approved** (refused without the signed form; offers to put the sample artwork on the
  order as its library logo with the sample's stitch count), or **Resample** (reason asked; a new sample row starts again). Orders rows are
  orange while a sample waits and yellow once it is unapproved for 7 days after the sample was finished (Settings: *Chase an unapproved logo
  sample after*) = chase the customer.
- v0.11.1 (18 Dec 2026) Job rows are tinted light red when on hold and light orange when part done (EMB queue, Actioned and Orders tabs).
- v0.11 (18 Dec 2026) **Done needs the job picked first**: the EMB room cannot mark a job done until the warehouse has marked its garments picked (no bypass). **Hold / Release** on a job in the EMB queue or on a machine, with a reason (artwork query, waiting on a replacement...): the job stays on its machine, sorts to the bottom, shows on the tile and the plan chip, and the auto-plan skips it. **Done asks for the quantity**: the box is prefilled with what is left, plus a waste box for damaged garments; a job with garments still to do stays on the machine as *Part done* (`doneQty`, `waste`, `doneLog[]`) and is Done once the whole quantity is through. Undo clears the part-done marks too.
- v0.10.4 (18 Dec 2026) Works order upload removed from the job form (files already on older jobs are still shown). A job needs a logo on it: **Move to Actioned** saves the form (logos, placements, thread colours, notes) and actions in one go, and refuses with no logo (no bypass). Beside the **all products** tick a **same placement on all** select puts every product on one placement.
- v0.10.3 (18 Dec 2026) Job form rebuilt around the logo library: **Add logo** uploads the image and names it (customer name offered) = a library entry with an ID; **Use a saved logo** picks an existing one; then tick which products carry each logo (or all) and pick the **placement per product** from the list for that garment type, or Other. Stored as `jobs[key].logos[] = {logoId,name,parts[],places{base:placement},place,stitches}`. Placement lists per code prefix live in emb.json `places` (Settings > Placement lists; defaults in `PLACES_DEFAULT`).
- v0.10.2 (18 Dec 2026) Logos per product: untick **same logos on every product** on the job form to type each product's logos (a logo carries `parts[]` = the product codes it is on; none = every product). The EMB queue shows a stitch box per logo on that product and times each product by its own logos. The 'whole order' machine select is gone: the EMB room chooses a machine per product.
- v0.10.1 (18 Dec 2026) Move to Actioned only asks when the job has neither a logo typed nor a works order file (one logo or one file is enough; a file is no longer needed for every garment).
- v0.10 (18 Dec 2026) **Several logos per job**: the job form has a row per logo (Add another logo), each with its own placement and, in the EMB queue, its own stitch count; stored as `jobs[key].logos[] = {name,place,logoId,stitches}` (the old `logo/place/logoId` are kept in step; `stitches` on a job is only read when it has no logos). Time uses every logo added up and the set-up per product per logo. **A row per product**: the EMB queue, Plan and Done tabs show one unit per product (stock code without size) of an order, so hats, aprons and t-shirts on one order can go on different machines; marks for a product live under `jobs[key].parts[base] = {machines,machineAt,planDay,doneAt,doneBy}` and a product with no mark follows the job; **whole order** in the EMB queue puts every product on one machine; the job-level `doneAt` (read by the Order tracker) is set once every product is Done. **Move to Actioned button**: the sales rep presses Move to Actioned (Orders row or inside the job); nothing is actioned automatically on a save or upload any more.
- v0.8 (17 Dec 2026) **Plan tab**: machines (1-5, DTF twin/single) by working day, drag a job onto a machine and day (sets `jobs[key].planDay`, and the machine unless the job is split), capacity per machine per day and working days shown in Settings, overloaded days red, jobs planned on a past day carried into today, **Auto-plan** (earliest due first, first day with room; jobs without a stitch count are skipped), Print today. Shutdown days (Settings, default 24 Dec-3 Jan) are not working days. **Logo library**: every logo gets an ID for the customer portals (`TIB-L0001` / `OH-L0001`, `logoSeq` per brand; older rows are given one on the next save), image upload shrunk to 360px and stored as `logos/<id>.png` in this repo (`img`, `imgAt`), add/edit logos on the Logos tab, job saves store `logoId`, ID and image on the job, Excel WO and print. `#so=<SO>` link (used by the Order tracker) opens that order's job. Companion: SOPtracker v2.27 holds Can ship until the job is Done.
- v0.7 (1 Dec 2026) Transfer stock: each Transfer job says how its ID/TX stock leaves Sage (on the SO / write off at book-in / pre-printed); "transfer code not on SO" flag for sales; transfer codes on the WO, print and pick list; new Transfer stock tab with the warehouse's write-off CSV (Sage layout, one file per company, short-stock warning) and the buyer's needs-vs-free-stock list; transfer codes remembered per customer (`tcodes[]`); write-off location and category in Settings. Needs the 1 Dec 2026 `ordertracker_live.sql` for free stock of codes not on orders.
- v0.6 (26 Nov 2026) EMB queue shows every actioned job (not only picked), with tick boxes + Print ticked WOs, machine select or split between machines (stitch count required first; `jobs[key].machines` = {machine id: qty}, old `machine` still read). Flags: Orders shows "promise too soon" when the Sage promise date is inside the EMB lead time; EMB queue flags a promise date changed after actioning (`promisedAt` stored on actioning, OK button updates it). "Upload for all garments" needs the tick. Production Plan special makes with branding and EMB-only stock works orders join the queue / pick list. New Stock EMB tab (after Actioned; area `stock`) for IT to create EMB/transfer jobs on bought-in stock, codes picked from the Sage list; stored in `manual[]`, job key `man|<id>`.
- v0.5 (25 Nov 2026) EMB WO (Excel): the job's works order downloads as an editable .xlsx in the embroidery form layout (ExcelJS from cdnjs; logo image embedded where the app has one) for the sales office to edit and upload back. Only actioned jobs reach the Pick list.
- v0.4 (25 Nov 2026) Actioned tab with Undo; works order files per garment (or one for all with the tick); a job is actioned when every garment has a file, or logo + placement are saved, or Mark actioned is pressed. `jobs[key].wos[]` = {path,name,at,by,lines[]} (an old `wo` is read as covering every garment).
- v0.2 (25 Nov 2026) Orders shows only jobs needing action, sales person filter, works order
  file upload; stitch count moved to the EMB queue and remembered per logo; pick list works out
  stock (oldest promised first, b2b POs, planner WOs, containers), bins from BinFinder, ready list
  with bulk pick-doc print; planner works orders bring logo, placement and image from the style master.
- v0.1 (25 Nov 2026) phase 1: jobs from the Order tracker paste, Orders, EMB WO print, Pick list,
  EMB queue with machine and time estimate, Done, emb.json marks.
