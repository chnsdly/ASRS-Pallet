---
title: "AS/RS Pallet Support: How Does an Off-Centre Position Affect Rail Contact?"
description: "Review pallet position, support-rail contact and allowable placement variation before accepting a plastic pallet for automated storage."
summary: "Map actual bearing areas against rack rails and evaluate how a shifted pallet changes available contact in a simplified example."
date: 2026-12-02T12:03:00+08:00
lastmod: 2026-12-02T12:03:00+08:00
author: "BAOHENG"
readingTime: "7 min"
layout: "guide"
show_toc: true
translationKey: "asrs-pallet-support-position-rail-contact"
article_schema: true
image: "/images/resources/insights/asrs-pallet-support-position-rail-contact.webp"
image_width: 1536
image_height: 865
image_alt: "Illustration of an empty blue grid pallet beside a table with an unmarked drawing sheet"
image_caption: "AI-generated illustration based on a BAOHENG product reference; not a rail-support test, actual warehouse or model drawing."
intro: "A pallet may span two rails when centred yet have different contact at each rail when its placement shifts. Start with the actual bearing areas."
---
**Check the pallet's actual bearing surfaces against both rails over the positioning range approved for the installation.** A nominal pallet width and clear rail gap can identify a question, but they do not establish the required contact, load capacity or safe placement. The pallet, rack and automation providers must review the real geometry and agree the acceptance criteria.

This guide focuses on support contact when placement changes. For comparing load ratings and supporting test evidence, use [Plastic Pallet Rack Load: How to Compare Ratings]({{< relref "resources/insights/rack-load-is-not-a-single-number.md" >}}). The [complete unit-load guide]({{< relref "resources/insights/asrs-pallet-unit-load-dimensions.md" >}}) addresses a different issue: the goods and packaging extending beyond the pallet.

## 1. Establish which surfaces actually carry the pallet {#geometry}

Identify the exact pallet **family, model, configuration and drawing revision**. On an underside drawing, mark the continuous or interrupted bearing areas, runners, ribs and openings. On the rack or shuttle drawing, mark the rail top surfaces, inside and outside edges, height, support direction and any approved support accessories. Use a reference side and a single coordinate direction on both drawings.

The **clear rail gap** is the distance between facing inner rail edges. It differs from rail centre spacing and from the distance between outer edges. Rail width is not necessarily the width that contacts a particular pallet: ribs, recesses, cut-outs, tapered surfaces or an edge outside the load-bearing area may reduce the effective contact. Measure actual relevant points and document the drawing revision and measurement method.

HSE's [Pallet safety guidance](https://www.hse.gov.uk/pubns/pm15.pdf), fourth edition, page 3, says the drive-in racking span and support must match the pallet and account for an off-centre position. Its example is specific to that racking context; it is not a universal minimum contact for every automated storage system.

## 2. Describe the allowed position, not just the centred position {#placement}

Ask the system provider for the agreed placement envelope and how it is defined: nominal position, lateral and longitudinal variation, skew or rotation where relevant, and the reference points used. Compare both ends and all intended contact areas in each relevant position, including the edge of the approved envelope. Ask which variations can occur together; do not simply add tolerances unless the responsible engineer specifies that method.

| Item to share | Why the reviewer needs it |
| --- | --- |
| Pallet underside and orientation | Shows the actual intended bearing areas and which edge meets each support |
| Installed rail geometry | Shows the clear gap, rail top width, contact location and relevant deviations |
| Placement envelope | Shows the intended centre, possible translation and rotation at the storage location |
| Load and environment | Links support review to mass and distribution, temperature and dwell time |
| Transfer and retrieval | Identifies whether support changes as the load is placed on or removed from the rails |

If the real rail or bearing surface is stepped, interrupted or curved, a simple rectangular overlap cannot establish its support. Ask the system provider and pallet supplier to evaluate the actual contact and tolerances.

## 3. A geometric example: what changes after a shift? {#example}

The following is **illustrative arithmetic only**. It is not a pallet specification, recommended rail width, placement tolerance or safe contact requirement.

Imagine a continuous, flat bearing strip spanning 1200 mm across the support direction. Two flat rail tops each occupy 50 mm: on a drawing coordinate they are at 0–50 mm and 1150–1200 mm. A centred strip extends from 0 to 1200 mm, so its projected overlap with each rail is 50 mm. The clear gap between the inner rail edges is 1100 mm.

If the strip translates 20 mm to the right, without rotation, it extends from 20 to 1220 mm. The left projected overlap is 50 − 20 = **30 mm**; the right projected overlap remains **50 mm** because the strip still covers the entire right rail top. The extra 20 mm projects beyond that rail's outer edge; it does not create more than 50 mm of rail-top overlap. A 20 mm shift in the opposite direction reverses the two results.

| Assumed position | Left projected overlap | Right projected overlap |
| --- | --- | --- |
| Centred, 0–1200 mm | 50 mm | 50 mm |
| Shifted right, 20–1220 mm | 30 mm | 50 mm |

This is a one-dimensional projection with continuous, flat contact surfaces, fixed rails and no rotation or dimensional variation. It does not show the real bearing features, contact pressure, deformation, capacity or minimum acceptable support. A real pallet's top-deck width is not automatically the width of its bearing surface. Obtain the project-specific contact requirements and calculation or assessment from the responsible engineers.

## 4. Check the loaded route and the handover {#review}

Record the payload and contact pattern, complete unit mass, centre-of-gravity information when needed, temperature and maximum loaded storage duration. Compare these conditions with the pallet supplier's evidence and the rack provider's requirements. A drawing overlap is only a geometric screening result; it cannot prove adequate pallet strength, stiffness or support capacity.

At placement and retrieval, identify what supports the pallet before, during and after transfer from the crane, shuttle or fork mechanism. Ask the system provider to define permitted positioning variations and any representative trials, including sample identity, load, movements, observations and acceptance criteria. Do not enter operating equipment or bypass guards or interlocks; follow the site's approved access and isolation procedures. If an unexpected contact, instability or placement issue is observed, hold the affected unit under site rules and refer it for review.

A sample that passes one centred placement does not establish the full positioning range or every load condition. Use the [conveyor and shuttle interface guide]({{< relref "resources/insights/specify-pallet-for-conveyors-shuttles.md" >}}) for transfers and the [sample acceptance guide]({{< relref "resources/insights/asrs-pallet-sample-testing-checklist.md" >}}) for the wider review.

## 5. Prepare a support review request {#enquiry}

[Contact BAOHENG]({{< relref "contact.md" >}}) with the candidate pallet family and model, quantity, marked underside and rail drawings, contact locations, intended orientation, load pattern and operating conditions. Ask the rack or system provider to supply the placement envelope and project acceptance criteria. BAOHENG can discuss candidate configurations and available documentation; final placement and system approval remain with the responsible parties.

## Sources and scope {#sources}

- [HSE, Pallet safety, PM15, fourth edition](https://www.hse.gov.uk/pubns/pm15.pdf), pages 3 and 5: rack compatibility, offset support in drive-in racking and dynamic stresses in storage and retrieval warehouses.
- [Interlake Mecalux, drive-in pallet racking](https://www.interlakemecalux.com/warehouse-racking/drive-in-pallet-racking): an example of pallet storage on support rails.

Sources reviewed 2 December 2026. The numerical example is an editorial geometric illustration, not a model-specific test, engineering acceptance criterion or universal support limit.
