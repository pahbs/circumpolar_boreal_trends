# TCC reference: to-do list for possible IPY-5 activities

Tree canopy cover (TCC) reference work that could support a contribution to the Fifth International Polar Year
(IPY-5, 2032–33). The code and review sets are in `pahbs/tcc-reference`. Licensed commercial chips (NextView)
are never committed there.

Context: IPY-5's first call for international contributions closes **28 Feb 2027, 23:59 GMT**. A contribution
needs partners in at least three countries.

## Baseline for IPY ideas: Inuit research strategy

Every idea on this list is checked against these, starting at planning:

- **National Inuit Strategy on Research (NISR)**, Inuit Tapiriit Kanatami (ITK), 2018, with its implementation
  plan. Five priority areas:
  1. advance Inuit governance in research;
  2. enhance the ethical conduct of research;
  3. align funding with Inuit research priorities;
  4. ensure Inuit access, ownership and control over data and information;
  5. build capacity in Inuit Nunangat research.
- **Circumpolar Inuit Protocols for Equitable and Ethical Engagement**, Inuit Circumpolar Council (ICC), 2022.
  The circumpolar counterpart: ICC describes them as the terms on which Inuit expect to be engaged in all work
  affecting their homelands (Alaska, Canada, Greenland, Chukotka).

## To do

- [ ] **Adopt the Inuit research strategy as the baseline for IPY ideas.**
  - Read the NISR, its implementation plan and the ICC protocols in full; write down what each one means for
    this work: who sets priorities, who governs the data, who is funded, what is shared back, and in what form.
  - For each item on this list, note how it meets the five NISR priority areas, or where it falls short.
  - Find out which review sites are in Inuit Nunangat or other Inuit homelands. The ecotone there is mainly in
    Nunavik, Nunatsiavut, the Inuvialuit Settlement Region and northwest Alaska.
  - Many review sites lie in the homelands of other peoples, such as Gwich'in, Dene, Sámi and Indigenous
    peoples of Siberia. Find the equivalent research frameworks for those regions; the Inuit strategy is the
    starting model, not a substitute for them.
  - Fold the results into the "Indigenous or research-relevant sites" item below and into any concept note.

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
- [ ] **Where are the sites associated with the stories of change?** Find the places named in documented
  stories of environmental change, and compare them with the review sites.
  - For each story: location (coordinates or the place named), what change is described (trees, shrubs, fire,
    thaw, snow), the period it covers, and who holds and governs the story.
  - Overlay them on the review sites; list stories with no review site nearby as candidate new sites (feeds
    the "Indigenous or research-relevant sites" item).
  - Only map locations that the knowledge holders agree to share, and at the precision they agree to (see
    the baseline above).
  - Leads to check (not yet confirmed as the source meant):
    - NSIDC, *What Once Was Snow: Stories of Arctic Change, Adaptation, and Resilience* (2025).
    - Travers-Smith et al. 2026: forest and shrub expansion along four treeline transects in the Northwest
      Territories, using historic and modern imagery.
    - Community-based mapping such as the Gwich'in mapping project (NWT CIMP 110), and community booklets from
      NASA ABoVE (e.g. Sahtu).
- [ ] **Historical declassified imagery at every review site**, so detailed tree-cover change can be
  documented the same way across the whole circumpolar region.
  - Why: each review site then has a 1960s–80s view (CORONA, HEXAGON) next to the recent summer and snow-on
    VHR chips. Reviewing them against the same protocol gives site-level change over about 60 years that can
    be compared between regions, not separate one-off case studies.
  - Extend the declass search (`historical/declass_search.ipynb`, now Taymyr only) to all review sites; record
    for each site which collections, years and stereo pairs exist.
  - Order scanning for frames USGS has not yet scanned.
  - Orthorectify frames and cut chips on the same extent and grid as the recent chips (`chips/<set>/`); make
    DSMs from stereo pairs where the ecotone trees are sparse enough to show.
  - Review the historical chips with the same tree / canopy-cover definitions as the recent ones, and record
    change per site (trees gained, lost, denser, taller).
  - The declassified images are public domain, so chips and results can be committed and shared, unlike the
    commercial chips.

- [ ] **Think about how to incorporate real-time prediction capabilities.** Open questions to settle first:
  - What is predicted, and when?
    - Now-casting: tree cover / height at the review sites refreshed as new imagery arrives (HLS,
      Sentinel-2, commercial VHR, ICESat-2 passes).
    - Change alerts: fire, cutting, thaw, or loss of trees flagged soon after they happen.
    - Short-term forecasts: e.g. recovery after fire, or where the ecotone is likely to change next.
  - How the reference data feed it: review chips as training and test data; new predictions that disagree with
    the reference, or with the last prediction, go to the review queue (reviewers check the cases the model is
    least sure of).
  - Where it runs: MAAP / DPS jobs triggered by new acquisitions, and the existing review maps (TiTiler mosaics)
    to show the results.
  - Who it serves: researchers, and communities at the review sites, who could get timely, local information
    and send observations back (on the terms in the baseline above).
  - What IPY-5 adds: during 2032–33 the same predictions could run across the whole circumpolar network of
    sites, checked against coordinated field and airborne campaigns.

- [ ] **Write to Congress asking for dedicated IPY-5 funds for NASA, NOAA and NSF.**
  - Who to write to: your own Senators and Representative, and the House and Senate Appropriations
    subcommittees on Commerce, Justice, Science (CJS), which fund all three agencies.
  - What to ask for: money set aside for IPY-5 in each agency, starting with the ramp-up years before 2032,
    because coordinated campaigns, satellite validation and partnerships take years to set up.
  - What to point to: the National Academies workshop proceedings on U.S. engagement in IPY-5 (2026), the
    IARPC Arctic Research Plan 2027–2031 (due early 2027), the international Coordination Office opening in
    Tromsø in 2027, and what other countries are already committing.
  - Give concrete examples of what the money would buy: a circumpolar ecotone baseline, validation of
    satellite products in the high north, and partnerships with communities on their terms.
  - Consider joining or coordinating with organised efforts (e.g. AGU, ARCUS, US-SCAR advocacy) so the letter
    is one of many saying the same thing.
  - If you would be writing in any official or work capacity, check your employer's rules on contacting
    Congress first; writing as a private citizen on your own time is the simpler route.

## Ideas from the IPY-5 discussion (not yet agreed)

- A shared tree / canopy-cover definition and review protocol that other groups could adopt, so a circumpolar
  2032–33 baseline is consistent.
- Ways for early-career researchers to take part: each could lead a region's reference set.
- A short concept note for the Feb 2027 call ("circumpolar ecotone baseline, 2032–33, with a 60-year look
  back").
