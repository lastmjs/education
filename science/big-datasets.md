# Large open datasets that probably still hide discoveries

*Written 2026-12-11. Numbers are approximate and from memory, current as of mid-2026; check each source before relying on one.*

## Why size alone leaves discoveries behind

A dataset gets searched for the questions its builders had in mind. Anything else is found only if someone goes
looking: a rare object, a pattern across millions of records, a link between two datasets. When the data is
petabytes, almost nobody can afford to look at all of it, so it stays unsearched.

## Proof that this works: discoveries made by searching data that was already public

| Discovery | Dataset | What was done |
|---|---|---|
| ~132,000 new RNA viruses (Serratus, 2022) | NCBI Sequence Read Archive | searched about 5.7 million public sequencing runs for one viral gene |
| "Obelisks", a new class of RNA elements in the human mouth and gut (2024) | public metatranscriptomes | searched existing data for circular RNAs nobody had annotated |
| "Murmurations" of elliptic curves (2022) | LMFDB, a database of number theory objects | a simple statistical model found an oscillating pattern; mathematicians then proved parts of it |
| Gaia BH3, the heaviest stellar black hole known in the Milky Way (2024) | Gaia satellite data | found while checking data for a future release, from a star wobbling around an unseen companion |
| About 10 times more small earthquakes in catalogues | old seismic recordings | neural networks re-read decades of recordings |
| Hundreds of exoplanet candidates | Kepler and TESS light curves | volunteers (Planet Hunters) and machine-learning searches of data already processed by the missions |
| New drug side effects | FDA adverse event reports | data-mining across millions of reports |

## Where to look next

### Biology (probably the richest right now)

- **NCBI Sequence Read Archive (SRA).** Tens of petabytes of raw DNA and RNA reads, mostly searched only for what
  each lab wanted. Logan (2024) assembled almost all of it into contigs, so the sequences can now be searched much
  more cheaply. What could still be in there: unknown viruses, bacteria, gene families, CRISPR systems, enzymes (for
  example ones that break down plastics), and new classes like the obelisks.
- **AlphaFold Protein Structure Database** (about 214 million predicted structures) and **ESM Atlas** (about 600
  million). What's left: protein folds nobody has named, distant evolutionary links that sequence comparison can't
  see, and families with unknown functions.
- **CZ CELLxGENE / Human Cell Atlas** (100+ million single cells). What's left: rare cell types and states, and
  genes whose activity varies across tissues and diseases.
- **UK Biobank** (500,000 people: genomes, imaging, health records) and **All of Us** (US). These need an
  application, but approved researchers get access. What's left: links between genes, scans and disease that no one
  has tested yet.
- **JUMP Cell Painting** (images of cells treated with about 116,000 chemicals and gene changes). What's left:
  unexpected effects of drugs and what unknown compounds do.
- **MGnify, Tara Oceans** (microbes from soil, ocean and gut). What's left: new microbial lineages and metabolic
  pathways.

### Astronomy

- **Vera C. Rubin Observatory (LSST)**, surveying since 2025: about 20 TB a night and millions of alerts a night.
  Nobody looks at most of the alerts. What could be found: new kinds of transients and odd variable stars.
- **Gaia**: positions and motions of about 2 billion stars. What's left: hidden black holes and companions, stellar
  streams, hypervelocity stars.
- **TESS full-frame images**: only the brighter stars are searched systematically. What's left: planets around
  faint stars, single transits, and odd dimming events.
- **Radio surveys** (LOFAR, ASKAP, MeerKAT, CHIME): what's left includes odd radio circles, long-period radio
  transients (found by people looking at old data), and fast radio bursts.
- **SDSS and DESI spectra** (tens of millions): what's left includes rare kinds of stars and galaxies, and odd
  spectra.
- **Breakthrough Listen** (petabytes of radio data): kept for searches for alien signals, but also useful for
  ordinary radio astronomy.

### Physics

- **CERN Open Data** (petabytes of real CMS and ATLAS collisions). Model-free "anomaly detection" searches look for
  anything that doesn't fit the Standard Model, not just predicted signals.
- **LIGO/Virgo/KAGRA open strain data**: what's left includes faint or unusual gravitational-wave signals that the
  standard templates miss.
- **IceCube** neutrino events.

### Earth

- **Landsat and Sentinel archives** (petabytes, free). What's left: changes in land, ice, rivers and buildings that
  no one has measured. Archaeologists have found buried sites in this kind of imagery.
- **ERA5 climate reanalysis** (hourly weather for the whole globe back to 1940). What's left: patterns and
  connections between regions.
- **Seismic archives** (EarthScope/IRIS) and fiber-optic sensing (DAS). What's left: tiny earthquakes, tremor and
  slow slip.
- **Argo ocean floats.**

### Mathematics (fits the lefttosolve and Lean work)

- **LMFDB** (elliptic curves, modular forms, number fields): the murmurations were found here, and similar
  statistical patterns may still be waiting.
- **OEIS** (about 380,000 integer sequences): what's left includes hidden links between sequences and conjectures no
  one has checked (lefttosolve mines exactly this).
- **Knot tables, graph databases (House of Graphs), and Calabi–Yau lists**: what's left are patterns that suggest new
  conjectures, which can then be proved, for example in Lean.

### Medicine and literature

- **MIMIC-IV** (intensive care records; needs a short course to get access), **NHANES** (US national health
  survey), **FAERS** (FDA adverse event reports): what's left includes effects of drugs on other diseases and drug
  interactions.
- **PubMed, arXiv and patents** (tens of millions of papers): "literature-based discovery". Fact A is in one field
  and fact B in another, and nobody has put them together. Don Swanson's 1986 example connected fish oil to
  Raynaud's syndrome this way.

## How to choose one

Good targets have three things:

1. **free access** with no application;
2. **a cheap way in**: a pre-built index, assembly or catalogue, so you don't have to process petabytes;
3. **a check you can run yourself**: a lab can test a protein, a theorem can be proved, a candidate planet can be
   checked against later data.

By those three tests, the best places to start from home are:

- **LMFDB and OEIS** (small, free, and a pattern found there can be proved in Lean);
- **SRA through Logan or Serratus** and **AlphaFold DB** (new biology from a laptop plus cloud queries);
- **TESS, Gaia and Rubin alerts** (a found object can be confirmed by others).
