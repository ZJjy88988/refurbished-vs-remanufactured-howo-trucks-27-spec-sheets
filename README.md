---
language: en
tags:
- automotive
- tabular
- procurement
pretty_name: HOWO 371 refurbishment scope in 27 specification sheets
configs:
- config_name: default
  data_files:
  - split: train
    path: howo.csv
---

# Refurbished vs Remanufactured HOWO Trucks: 27 Spec Sheets

**Research by [China Reman Truck Alliance (CRTA)](https://china-usedtruck.com/)** · Version 1.0 · Commercial disclosure: CRTA provides truck sourcing services.

Each row describes a written offer, not a delivered truck. This dataset is for comparing procurement terms. It cannot establish condition, market prices or failure rates.

Does the top package cover every part in the one below it? In all six HOWO tipper comparisons, the middle package promised a new clutch and pressure plate. The top package did not say.

The difference that showed up in all nine comparisons was the frame and rear axle. Both upper tiers already promised a remanufactured engine and gearbox. Moving up from B to C added a new frame and a remanufactured rear axle.

A missing line does not prove the shop skipped the work. It gives you a question to settle before you compare prices.

## Which HOWO package fits your fleet?

| Your situation | First option | What to confirm |
| --- | --- | --- |
| You can price repairs locally | A · Basic | Repair kit contents and remaining work |
| You rely on the seller for the drivetrain | B · Extensive | Serial numbers and test results for both units |
| You need a new frame and a remanufactured axle | C · Reman | Frame documents and axle records tied to this vehicle |
| The paperwork identifies another truck | Pause | Resolve the VIN mismatch before paying |

Start with the work your own shop cannot do. Then compare the written scope of two offers for the same truck layout.

CRTA compared one supplier’s written offers. We did not inspect 27 trucks or measure failure rates. We also offer sourcing services to buyers.

## Refurbished vs remanufactured trucks: what does each package include?

We call the three packages A, B and C. These are labels for this comparison. Other sellers may define the same terms differently.

Read down a column to see what one package covers. Read across a row to see what changes when you upgrade.

| Field | A · Basic | B · Extensive | C · Reman |
| --- | --- | --- | --- |
| Reman engine | 0/9 | 9/9 | 9/9 |
| Reman gearbox | 0/9 | 9/9 | 9/9 |
| New frame | 0/9 | 0/9 | 9/9 |
| Reman rear axle | 0/9 | 0/9 | 9/9 |
| Reman cab | 6/9 | 9/9 | 9/9 |
| Clutch + plate | 6/9 | 6/9 | 0/9 |
| 12R22.5 size | 7/9 | 5/9 | 7/9 |
| Wiring renewal | 3/9 | 3/9 | 9/9 |

Read 0/9 as “no sheet explicitly promises this item”. Each column contains three tractor heads and six tippers. The rows count documents, not parts installed.

## What changes on the particular truck you want?

The cab upgrade depends on the truck family. On an HW76, the basic package lists trim work, roof sealing and paint. On an NX or TX, even the basic offer describes a remanufactured cab. Choose the same truck family and drive layout before comparing the three columns.

## Five details worth checking before you accept the quote

The NX 8×4 tipper shows how an upgrade can settle one question and leave another open. Compare rows 54 and 56.

### NX 8×4 · Four rows from the matching sheets

| Row | B · Extensive | C · Remanufactured |
| --- | --- | --- |
| 40 | Refurbished frame | New frame |
| 43 | AC16 or HC16, service specified | Remanufactured AC16 or HC16 |
| 54 | 12 new tyres, size unspecified | 12 new tyres, 12R22.5 |
| 56 | Replace the clutch and pressure plate | No explicit clutch entry |

Condensed field extracts. Row numbers refer to the original spreadsheets.

1. Clutch and pressure plate. In the NX quote, C upgrades the wiring but drops the clutch line. If replacement depends on wear, agree on the measurement, who approves the work and who pays.

The same clutch pattern holds for all six tipper groups. None of the nine tractor sheets explicitly lists the pair. Mixing tractor and tipper figures would hide the distinction. A tractor operator should ask about clutch wear and the agreed remedy in every package.

2. Tyre size. The NX basic and top offers both say 12R22.5. The middle one promises twelve new tyres without naming the size. A tyre count is not a tyre specification.

3. Wheel rims. On the HW76 6×4 tractor, package A lists ten tyres in row 51. Row 56 repeats those ten and adds ten new rims. The order should say ten tyres and ten rims, not twenty tyres.

4. Brake wear parts. All 18 A and B rear axle descriptions mention replacement friction parts. None of the nine C descriptions repeats that promise. All 27 list ABS. That tells you nothing about measured braking performance.

The UK’s [heavy vehicle brake test guide](https://www.gov.uk/government/publications/the-heavy-vehicle-brake-test-best-practice-guide/the-heavy-vehicle-brake-test-best-practice-guide) explains why preparation and loading matter. Use it to understand the test conditions. The acceptance standard must be agreed for the vehicle and destination involved.

5. Axle model. Twenty-six sheets leave AC16 or HC16 open. One TX 6×4 basic tipper omits both codes. Confirm the axle plate and ratio. A 16,000 kg axle rating does not tell you how much cargo the truck can carry.

## What does the upgrade cost after you match the parts lists?

Compare the cost of satisfying the same written order. Keep the currency, delivery point, date and warranty terms fixed. Add the price of missing work only after the seller confirms it is excluded. Leave any unresolved item open instead of silently entering zero.

In this example the gap starts at US$2,000. If C includes both items, the gap stays at US$2,000. If the seller charges US$450 for the clutch assembly and US$150 for brake parts, it rises to US$2,600.

At US$200 in lost contribution per working day, those two prices require 10 or 13 fewer days off the road to break even. The quotes cannot tell you whether either saving is realistic.

## Is a repaired engine the same as a remanufactured one?

No. A repair kit lists the parts the workshop plans to replace. It does not show which parts the mechanic measured, kept or rejected.

All nine basic offers mention a kit often translated as “four sets”. This is not a cylinder count. Confirm the kit number, contents, quantities and cylinder positions.

Only three of the 27 sheets identify WD615.47.

All three are C-package 6×4 tippers. Another 23 give the Sinotruk name alone, and one has no separate model field. A fleet stocking spares should therefore ask for the engine plate before ordering filters or service kits, even when every offer says 371 hp.

| Part | Ask the workshop for | What the record should tell you |
| --- | --- | --- |
| Liners and pistons | Kit numbers, cylinder positions and clearance checks | Can you match the fitted parts to each cylinder? |
| Crankshaft | Journal dimensions before and after machining, if applicable | Which bearing size matches the finished journal? |
| Cylinder head | Inspection method, leak test conditions and result | Was the head reused, repaired or replaced? |
| Injection system | Part IDs and bench results for any injectors sold as tested | Which units passed and which needed a retest? |
| Turbocharger | Unit ID, inspection notes and applicable clearance limits | Why did the inspector keep or reject this unit? |

For a process comparison, [Caterpillar documents its own core inspection, precleaning and disassembly](https://www.cat.com/en_US/blog/engine-remanufacturing-first-steps.html). Those stages illustrate the records a buyer can ask about. They establish nothing about the workshop behind these HOWO offers.

## Which gearbox will actually arrive?

You cannot tell from the horsepower. Fourteen sheets name HW19712, twelve give only the make and one omits the gearbox model field. All 27 offer ten or twelve speeds.

Before ordering spares, get the gearbox code, gear count and axle ratio on one signed line. Match the code to the gearbox plate. For a remanufactured unit, request the test record and warranty contact.

## Does a new frame justify paying for package C?

Pay for a new frame only if it addresses a risk you have identified on the existing chassis. All 18 refurbished offers specify a reconditioned frame. All nine top offers specify a new one. Neither entry tells you whether the older chassis would pass your inspection.

For a refurbished frame, ask a qualified inspector to document repairs, distortion and mounting points before coating hides surface detail.

For a new frame, ask for the supply record, installation record and a documented link between the original vehicle and the completed chassis. Have the destination registration authority or your import specialist check the paperwork before committing funds.

Does “remanufactured truck” mean the same rear axle across brands?

No.

All nine HOWO package C sheets specify a remanufactured rear axle. In a separate set of three SHACMAN F3000 380 hp 6×4 tractor quotes, row 43 tells a different story. The two lower tiers call for servicing the axle, changing seals and checking the differential. The top tier promises a new HANDE axle.

Before comparing prices, ask each seller to put one sentence in the quote: “The rear axle is [serviced / remanufactured / new], model ___, ratio ___, covered for ___.” Ask for a photo of the axle plate and the matching service record or purchase invoice.

Source: July F3000 380 tractor sheets, cell B43 in each file. These three documents are outside the 27 HOWO sheets. They describe quoted work, not verified deliveries or brand-wide policies.

## What would count as evidence of remanufacturing?

Trace a particular component to its processor and release test. China’s [2021 interim measures for automotive component remanufacturing](https://zfxxgk.ndrc.gov.cn/web/iteminfo.jsp?id=19644) address quality and release testing in Article 17, marking in Article 19 and traceability in Article 22. These provisions concern components. They do not certify a whole truck, a supplier or a shipment in this study.

## How can you check a remanufactured truck before it ships?

Use three checks. Each answers a different question about the truck you are buying.

1. What did you pay for? Ask both sellers to mark each part as included, extra or excluded. If a new clutch appears in B but disappears from C, keep the price difference open until the seller confirms it in writing.

2. Which unit passed the test? Match the engine serial number on the workshop report to a photo taken on the truck. [Volvo Trucks](https://www.volvotrucks.com/en-en/services/parts-accessories.html/1000) describes a final factory test for its own remanufactured parts. For this HOWO, ask the workshop for its own dated results and pass limits. A generic sample report cannot identify your engine.

3. What will leave the yard? Give the inspector the signed parts list and the truck’s VIN. Ask for photos of the fitted parts and a list of any substitutions. The [U.S. International Trade Administration](https://www.trade.gov/special-documents) describes pre-shipment checks that some governments require. Check the scope before relying on a certificate. If it covers quantity and price alone, you still need the workshop test results.

### Does a passing export report include instrument readings?

Not in this example. A May 2026 report for a FAW Jiefang tractor marks all seven manual checks as passed, including the engine bay, chassis and dynamic check. The next section explicitly records an exemption from instrument testing. This separate vehicle is outside the HOWO sample.

If the seller promises measured brake performance, ask for a separate test sheet with the VIN, axle readings and test load. Record missing evidence as pending.

## Which offer would you keep on the shortlist?

Suppose the B seller documents the engine rebuild and the C seller sends only photos. Keep B on the shortlist. Reconsider C when the seller can tie the new frame, axle and test results to the truck you will receive.

If the seller cannot connect the paperwork to the truck, keep the offer pending at any price. A documented repair can be easier to evaluate than a remanufacturing claim with no serial number, test result or warranty contact.

## Buyer FAQ

### Does 371 hp identify the engine?

No. Only three sheets give WD615.47. Match the plate to the parts catalogue before buying spares.

### What should a buyer do if the test sheet is incomplete?

Separate a missing record from a failed test.

If the axle report lacks the truck ID, ask the inspector to connect the report to the vehicle. If a result falls outside the agreed limit, request the repair entry and a fresh test under comparable conditions. Keep both results. A replacement invoice alone cannot show whether the repair solved the problem.

### Can a walkaround replace a loaded brake test?

No. A video can show visible components. A brake report should identify the vehicle, test method, load and results by axle.

For practical templates, see the [workshop job card guide](https://china-usedtruck.com/truck-refurbishment-job-card-evidence-guide/), [HOWO nameplate checks](https://china-usedtruck.com/howo-used-truck-configuration-verification/) and [pre-shipment inspection checklist](https://china-usedtruck.com/used-truck-export-prep-inspection-checklist/).

## How can another buyer reproduce this comparison?

We reviewed 51 HOWO spreadsheets from one supplier. Comparing file fingerprints (SHA-256) left 27 unique files. HW76, NX and TX each had three layouts: 6×4 tractor, 6×4 tipper and 8×4 tipper. Each layout had three packages.

We read the active sheet by field name, classified the Chinese wording and counted repeated entries once per file. Original row numbers are retained in the private audit log. We could not verify issue dates, build records or final contracts. These results cannot predict reliability or represent the whole market.

## Data dictionary and replication

The file howo.csv contains 27 manually coded rows. Group by family, layout and body to obtain nine matched triples. Each includes A (basic refurbishment), B (extensive refurbishment) and C (supplier-designated remanufacturing). Filter to tipper before comparing clutch coverage across six pairs.

Cab, engine, gearbox, frame and rear_axle describe written work. Reman means a claimed remanufacture, Refurb means reconditioning, Repair kit means a parts bundle, and Service denotes maintenance. New means explicitly new. Wiring distinguishes checks from renewal. Brand denotes a make without a specific model code. Yes indicates explicit replacement wording. A not_stated entry means the sheet did not specify the item. It never means a failed inspection.

Only coded observations are included. The SHACMAN comparison and FAW inspection example are outside this data file. No vehicle IDs, customer documents or original supplier files are distributed. Source sheets are private, so readers can recalculate the counts but cannot independently audit the original coding from this download.