# TCC reference: to-do list for possible IPY-5 activities

Tree canopy cover (TCC) reference work that could support a contribution to the Fifth International Polar Year
(IPY-5, 2032–33). The code and review sets are in `pahbs/tcc-reference`. Licensed commercial chips (NextView)
are never committed there.

Context: IPY-5's first call for international contributions closes **28 Feb 2027, 23:59 GMT**. A contribution
needs partners in at least three countries.

## To do

- [ ] **Snow-on reference chips (March–April, commercial VHR)** to match the summer chips we already have at
  the review sites.
  - Why: with snow on the ground, crowns and shadows of sparse ecotone trees stand out, and long late-winter
    shadows show tree height. A snow-on chip and a summer chip of the same place give two independent views
    for each review.
  - List the sites and chip footprints that already have summer chips.
  - Search the commercial archive (CSDA / NextView WorldView) for March–April scenes over those footprints:
    snow cover on the ground, little cloud, near-nadir view, sun elevation recorded.
  - Cut chips with the same extent, grid and resolution as the summer chips; record acquisition date, sensor,
    sun elevation and view angle for each.
  - Where the archive has no March–April scene, list the site for a tasking request.
  - Licensed: keep chips and set files out of the repo (`chips/*`, `data/vhr-*.json`, `data/wv-*.json` are
    already in `.gitignore`).
- [ ] **Ask about Indigenous or research-relevant sites to add to the review sites.** Who to ask: northern
  communities and organisations, and research groups with long-term plots or stations in the taiga–tundra
  ecotone. Agree on data terms (ownership, access, CARE principles) before any community observations are
  collected.

## Ideas from the IPY-5 discussion (not yet agreed)

- Historical imagery (`historical/`): CORONA/HEXAGON (1960–84) chips and DSMs at the same review sites, for a
  roughly 60-year look back.
- A shared tree / canopy-cover definition and review protocol that other groups could adopt, so a circumpolar
  2032–33 baseline is consistent.
- Ways for early-career researchers to take part: each could lead a region's reference set.
- A short concept note for the Feb 2027 call ("circumpolar ecotone baseline, 2032–33, with a 60-year look
  back").
