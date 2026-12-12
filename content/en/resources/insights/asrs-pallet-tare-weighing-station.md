---
title: "Changing AS/RS Pallets: How to Review Tare Weight at an Automatic Weighing Station"
description: "Check gross weight, pallet tare and scale interfaces before changing pallets in an automated warehouse."
summary: "A practical buyer's guide to the weight records and station checks needed when an AS/RS pallet configuration changes."
date: 2026-12-12T08:25:00+08:00
lastmod: 2026-12-12T08:25:00+08:00
author: "BAOHENG"
readingTime: "6 min"
layout: "guide"
show_toc: true
translationKey: "asrs-pallet-tare-weighing-station"
article_schema: true
image: "/images/products/grid-3runner/bh1210-grid-deck-3-runner-1200x1000mm-plastic-pallet-main.jpg"
image_width: 1024
image_height: 768
image_alt: "Catalogue photograph of a blue BH1210 grid three-runner plastic pallet"
image_caption: "BAOHENG catalogue photograph of one pallet; not a scale test or evidence of its weight."
intro: "When a pallet changes, the weight seen at an infeed scale can change even if the goods do not. First establish exactly what the station measures and uses."
---
**Before replacing a pallet, agree the weight definitions and the exact pallet configuration with the warehouse and weighing-system owners.** Check both the complete moving mass against equipment limits and any tare value used to estimate product weight. A nominal pallet weight is not a scale calibration, a batch guarantee or proof that a pallet fits the scale.

The [infeed rejection guide]({{< relref "resources/insights/asrs-pallet-infeed-rejection.md" >}}) covers how to investigate a failed checkpoint. This guide addresses an earlier purchasing decision: how a proposed pallet change can affect weighing records, physical support and the checks agreed before release.

## 1. Identify the actual weighing purpose {#purpose}

Ask the system owner what is measured at each station: the complete palletised unit, an estimated goods weight after subtracting a tare, or another site-defined value. A weight signal might support a maximum-load check, an inventory comparison or another function; ask which value, units and rules the actual installation uses. Do not assume that all stations weigh or use the result in the same way.

[Mecalux describes an example inspection station](https://www.mecalux.de/handbuch-lagerlogistik/paletten/palettenpruefanlage) combining a scale with other checks. This illustrates one possible arrangement, not every AS/RS design. Obtain the site's drawings, scale instructions and approved data definitions.

## 2. Separate total weight from the tare {#definitions}

| Record | What to identify |
| --- | --- |
| Complete unit | Goods, contents, packaging, restraints, intermediate layers and every pallet on the scale. This is relevant when comparing the full moving unit with applicable equipment limits. |
| Tare for a particular calculation | Exactly which non-product items are subtracted, their source and whether the value is measured or assumed. A carrier pallet and packaging may or may not be part of that tare, depending on the defined calculation. |
| Result after tare | What the resulting value represents, the goods identity and the method used. It is only as meaningful as the gross measurement and the chosen tare definition. |
| Pallet configuration | Series, model, drawing revision, reinforcement and inserts. Ask the supplier for applicable weight information and any agreed variation; do not substitute another version's value. |

Illustration only: suppose the same goods weigh 800 kg and the same packaging 10 kg. With a 20 kg pallet, the complete unit is **830 kg**; with a 25 kg pallet, it is **835 kg**. If the system subtracts an old combined pallet-and-packaging tare of 30 kg from the second reading, its estimated goods weight is **805 kg**, not 800 kg. These numbers are hypothetical and ignore weighing uncertainty. This is an arithmetic example, not a product specification or a permitted error.

Do not subtract a tare from the complete unit before a limit check unless the equipment owner's documented rule explicitly requires that particular quantity. A site checking equipment capacity must use the mass basis prescribed for that equipment.

## 3. Account for variation and physical support {#station}

A preset tare can differ from an individual assembly because the actual pallet configuration, packaging or condition differs. [METTLER TOLEDO's checkweighing guidance](https://www.mt.com/gb/en/home/library/know-how/product-inspection/PI-Guides/checkweighing-guide/checkweighing-wiki.html) explains how varying container tare affects estimation of its contents; that discussion concerns package checkweighing, not a performance claim for a particular pallet scale. Ask the scale owner how the principle applies to the site's process and accuracy needs.

Ask the system provider where the pallet is supported and positioned during weighing, whether the full unit is on the weighing section, and how the equipment separates it from adjacent loads or contacts. Compare actual runner contact and orientation with the station drawing. Changes in base geometry may require a review even if tare is unchanged. For the rest of the route, see the [conveyor and shuttle interface guide]({{< relref "resources/insights/specify-pallet-for-conveyors-shuttles.md" >}}).

## 4. Agree verification and responsibility {#verification}

Before an order or a master-data change, the site, scale provider and pallet supplier should agree the candidate configuration, representative pallet and loads, weight references, actual station conditions, observations and acceptance criteria. Include any different pallet versions, packaging arrangements and carrier pallets used in the route. Check that each reading is associated with the correct unit and configured tare. Do not invent a universal tolerance or alter a safety limit to make an exception pass.

If the reading, identification, contact or calculated result is unexpected, hold the unit under site rules and ask the responsible team to investigate. Calibration, verification and any data changes belong to authorised personnel under the applicable equipment and site procedures. Never enter operating equipment or bypass guards or interlocks.

## Prepare an enquiry {#enquiry}

[Contact BAOHENG]({{< relref "contact.md" >}}) with the candidate family, model and configuration; required quantity; how the pallet and packaging are included in the weighing record; the station support drawing and pallet orientation; and the relevant loading and rack conditions. Ask for the applicable drawing and pallet weight information. The site and system provider decide the weighing method, acceptance limits and equipment approval.

## Sources and scope {#sources}

- [Mecalux: automatic pallet inspection station](https://www.mecalux.de/handbuch-lagerlogistik/paletten/palettenpruefanlage): example of an infeed station with weight and other checks.
- [METTLER TOLEDO: Checkweighing Guidance](https://www.mt.com/gb/en/home/library/know-how/product-inspection/PI-Guides/checkweighing-guide/checkweighing-wiki.html), section 12.3: tare variation and estimated contents in package checkweighing.

Sources reviewed 12 December 2026. The calculation is hypothetical; it does not establish scale accuracy, a BAOHENG weight or a legal metrology requirement.
