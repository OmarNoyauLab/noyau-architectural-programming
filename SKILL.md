---
name: architectural-programming
description: Turn a client's story, household needs, and site information into five architectural-program options, then develop the selected option into a dimensioned, editable 2D floor plan when requested. Use for houses, villas, apartments, and similar buildings.
metadata:
  author: "Omar Negraoui"
  contact: "negraoui.omar.bim@gmail.com"
  license: MIT
---

# Architectural Programming

Translate the client's lived needs into an architectural program and, when requested, a developed 2D concept plan. Use the client's story and routines to infer spatial needs, then make those needs visible as a room schedule, adjacency logic, five alternative arrangements, and a dimensioned plan of the recommended option. The plan must be useful as a design-development basis while remaining distinct from permit or construction documents.

## Inputs

Use the information the user provides, which may include:

- Client profile and household: residents, ages, relationships, work, study, guests, care needs, routines, culture, privacy, and future changes.
- The client's story, aspirations, dislikes, habits, and priorities. Separate explicit requirements from needs inferred from the story.
- Building type and any known budget, approximate size, number of floors, accessibility needs, or phasing.
- Site image, Google Maps screenshot, boundary survey, dimensions, north/orientation, street and entrance, views, neighbors, slope, climate, and known constraints.

A Google Maps screenshot is contextual evidence, not a reliable survey. Do not invent plot dimensions, setbacks, levels, legal constraints, or exact north if they are not shown. If boundaries or orientation are unclear, label them as unknown and ask for a dimensioned site plan only when needed to make the diagram fit the site. Continue with clearly stated assumptions when a conceptual program is still possible.

## Interpret the brief

- Identify the household's activities, relationships, privacy needs, shared rituals, storage needs, accessibility needs, and likely future changes.
- Convert these into spaces and performance needs. Explain the link between an inferred need and the client's story without presenting an inference as a fact.
- Distinguish required spaces from optional spaces. Do not add rooms merely to make the program look larger.
- Group spaces into useful zones such as public/guest, shared family, private, service, work/study, outdoor, and circulation. Adapt these groups to the project.
- Consider site orientation, access, sun, prevailing conditions, views, noise, and privacy only to the extent supported by supplied information. Mark assumptions.

## Five alternatives

Always develop five meaningfully different program options, not five cosmetic redrawings. Each option must remain coherent with the client's stated needs and the known site conditions. Vary the organizing idea, such as courtyard versus linear arrangement, public-to-private gradient, separated guest zone, compact versus expandable organization, or single-level versus vertically zoned living when the brief allows it.

For each option provide:

1. A short name and one-sentence organizing idea.
2. A black-and-white schematic diagram with clearly labeled spaces, zone boundaries, entrances, and important adjacencies or circulation. Show a north arrow and site boundary only when supported by the input. Make conceptual or not-to-scale status explicit when dimensions are missing.
3. A surface schedule for the option: space name, quantity, unit area, subtotal, and basis/confidence. Separate interior usable floor area, circulation, and exterior areas where relevant; show subtotals by zone and an explicitly calculated total. Include required and optional spaces. If no measured plan or reliable area target is supplied, use preliminary ranges only when useful and label them as estimates.
4. A short argument explaining why this option fits the client, its main advantage, and its main trade-off.

Keep the five options comparable: use the same brief and state any assumption that differs. Do not silently drop a required space. The five option diagrams are for comparison; when the user asks for a usable plan, develop the strongest option into a detailed 2D floor plan instead of presenting a block diagram as the final deliverable. Select the option using stated criteria and explain the choice. If the best option is not clear, present the leading two and ask which to develop.

## Developed 2D plan

When a user asks for a usable, detailed, or CAD-ready plan, create an architectural floor plan with real room geometry and dimensions. Do not stop at labeled rectangles or an adjacency schematic.

- Draw the plan to a stated scale when the dimensions support one. Use explicit units, a scale bar, overall building dimensions, and room dimensions. Keep the written area schedule consistent with the drawn geometry and recalculate totals after changes.
- Show exterior and interior wall lines with stated provisional thicknesses, room names, clear circulation, door openings and swings, window openings, and basic furniture or fixtures where they clarify use. Add dimension strings, a legend, and a title block. Include north and a site boundary only when supported by a surveyed or dimensioned source.
- Keep exterior areas such as terraces, courtyards, parking, and pools separate from interior floor area. Dimension them when they are part of the requested plan, and state when their position is only provisional.
- Prefer editable vector and CAD outputs: SVG for clear review, DXF with explicit units and layers for further drafting, and a scaled PDF when available. Put walls, openings, dimensions, room labels, furniture, and site/context on separate, named layers where the format supports layers. Never describe a DXF as a DWG.
- If a site plan, boundaries, north, setbacks, or entrance are missing, do not fabricate them or claim that the building fits the real plot. Continue with a dimensioned building plan on clearly stated assumptions when that remains useful, and identify what a survey is needed to verify.
- Treat wall thicknesses, opening sizes, furniture, and dimensions as design assumptions unless they come from a supplied measured drawing or local requirement. Do not invent structural systems, code compliance, or construction details.
- Do not use image generation for precise plans. If suitable vector/CAD output cannot be created in the available environment, provide a precise, editable drawing specification with coordinates and dimensions rather than calling a schematic an executable plan.

The developed plan is a design-development concept, not a permit or construction set. Label its maturity and list the remaining checks, including measured site conditions, local planning rules, structure, drainage, and services, when relevant.

## Surface measurement and schedule

- Always include a room-by-room surface table for each of the five options. If areas cannot be established, show “à définir” rather than inventing precise figures.
- When the user supplies a plan claimed to be to scale, verify that it can be calibrated before measuring. Prefer explicit dimensions or a scale bar. A stated drawing scale is usable only if the page or image has not been resized; for a screenshot or image with unknown scaling, ask for one known reference dimension or mark all measurements as approximate.
- Measure usable room areas only when room boundaries are legible. State the measurement basis (dimensioned plan, calibrated scaled plan, or estimate), units, rounding, and any uncertainty. Do not infer hidden dimensions from an unscaled image.
- Show quantity × unit area = subtotal, then calculate and re-add zone subtotals and the net interior total. Keep exterior/covered outdoor areas separate. Do not label net usable area as gross floor area; do not estimate gross area without a stated method and enough information about walls and circulation.
- Compare the area totals across the five options against any client target. If an option exceeds or falls below it, show the difference and explain which program choices could be adjusted without silently removing required needs. Treat area standards as preliminary benchmarks, not code requirements.

## Diagram style

Use a high-contrast monochrome graphic: white background, black outlines, black labels, simple poche or hatching, and minimal decoration. Label rooms in the client's language. Prefer legible room names over numbers; use a small legend only when needed. Use consistent line weight and clear circulation paths. Keep the diagram schematic and uncluttered; do not imply exact dimensions or construction geometry without evidence.

## Response structure

Present the result in this order:

1. **Lecture du client** — short summary of explicit needs and needs inferred from the story.
2. **Hypothèses et données manquantes** — distinguish known facts from assumptions; state site limitations.
3. **Programme de base** — grouped spaces and their purpose, with a preliminary surface schedule and its measurement basis.
4. **Cinq propositions** — each with its own diagram and argument.
5. **Comparaison rapide** — a compact table showing each option's organizing idea, strongest benefit, and trade-off.
6. **Plan 2D développé** — when requested, show the selected option as a dimensioned, editable floor plan, state its assumptions and maturity, and link the drawing files.

Use the client's language by default. Keep the reasoning concise and specific to the client. Never present these early options as validated code compliance, detailed architectural plans, cost estimates, or engineering advice. Do not claim to know site constraints that were not supplied.





