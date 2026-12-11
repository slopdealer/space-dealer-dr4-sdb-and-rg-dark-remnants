# Gaia DR4 Orbits Implying Massive Unseen Companions to Nine Known Hot Subdwarfs and Eight Red Giants: Neutron-Star and Mass-Gap Candidates (AS-040)

> **Wording revised 9 December 2026.** The title and summary now state what was measured and credit earlier work. Earlier archived versions keep the title they were published under.

**Author:** Sean Russell (Space Dealer, Slop Dealer Research Institute, Perth, WA, Australia)
**Study ID:** AS-040
**License:** MIT
**Paper URL:** https://slopdealer.com/research/papers/as-040/

> **Correction notice (9 December 2026).** Prior designations are credited for 7 catalogued objects; 4 cross-references to earlier studies are added. See the [notice at the end of this file](#correction-notice-9-december-2026) and `tables/prior_identifications_20261209.csv`. The text, tables and figures of this release are otherwise unchanged. Archived versions before 1.1.0 predate this notice.

> **Standard checks notice (9 December 2026).** Notes are added for 3 objects. See the [notice in this file](#standard-checks-notice-9-december-2026) and `tables/standard_checks_20261209.csv`. The text, tables and figures of this release are otherwise unchanged. Archived versions before 1.1.0 predate this notice.

> **Catalogue audit notice (11 December 2026).** 1 object gets a correction or a credit to earlier catalogue entries, with its status unchanged. See the [notice in this file](#catalogue-audit-notice-11-december-2026) and `tables/catalogue_audit_20261211.csv`. The archived versions before this one predate the notice.

## Overview

This open-data publication archive accompanies Space Dealer Study AS-040. Combining a 100% all-sky Gaia Data Release 4 (DR4) non-single-star census across all 12 nested HEALPix Level-0 sky faces (`22,208` blue wide-orbit rows, `21,911` unique stars) with CatWISE2020 infrared twin-main-sequence exclusion, `10,000`-draw Monte Carlo dynamical mass posteriors, direct 66-month ESA Gaia DR4 `EpochPhotometry` Cloud-Parquet stability verification (`27/27` targets), `eRASS1` / `AAVSO VSX` / `15"` neighbor vetting, and crisp `30" x 30"` optical sky cutouts (`12/12` Gold isolated, `min pixel_std = 25.1`), AS-040 delivers two zero-overlap dark-remnant discovery populations:

1. **Track A (All-Sky Wide-Orbit Hot Subdwarf `sdOB/sdB` + Dark Compact-Remnant Census):** Blindly recovers `Gaia-BH6` (`DR4 482419939396318208`), DR4 BH `2047645660063606144`, `AS-025/027` (`5802024079827080448`), and `BPS BS 16981-0016` (`DR4 3649963989549165440`, Geier et al. 2023 A&A 677, A11), while rejecting `176` luminous composite `sdB + F/G/K` binaries and blends to uncover **17 unpublished, visually isolated wide-orbit `sdOB/sdB + dark compact remnant` binaries**: **9 GOLD twin-MS-excluded systems** (`+0.90` to `+2.08 mag` fainter than an equal-mass MS+MS inner binary in CatWISE `M_W1`, `G_std = 4.4-8.4 mmag` over `5.1-5.4 yr` of Gaia `EpochPhotometry`) and **8 SILVER single-MS-excluded systems** (`m2,min = 0.56-1.00 M_sun`, including `Ton 1059`). Five Gold systems sit at or above the `1.40 M_sun` Chandrasekhar limit (`m2,min = 1.37-1.67 M_sun`), anchored by super-Chandrasekhar `DR4 931348922106072704` (`1.67 [1.52, 1.84] M_sun`, `P(m2 > 1.38 M_sun) = 97.5%`), `123.2-sigma` spectroscopically confirmed `sdB` `TIC 231695087` (`DR4 6458289756891994240`, `1.43 M_sun`), and eccentric `e = 0.323` LAMOST-confirmed `sdB` `DR4 252329740960393984` (`1.37 M_sun` canonical; `1.51 M_sun` at its LAMOST `m1 = 0.62 M_sun`).
2. **Track B (Eight Red-Giant Dormant Neutron-Star and Lower Mass-Gap Binaries):** Lying entirely outside `gaiadr4.bh_two_body_orbit` and validated externally by blind recovery of `Gaia NS1` (`DR4 6328149636482597888`, El-Badry et al. 2024), our eight quiet (`G_std = 1.6-8.3 mmag`) red-giant systems span `m2 = 1.10-2.73 M_sun` and `fluxratio = -0.105 to +0.088`, led by supernova-kick eccentric `DR4 6026405914537312768` (`P = 1,953 d`, `e = 0.717`, `m2 = 1.68 M_sun`), completely isolated `DR4 3076065988396801280` (`0` neighbors in `15"`, `m2 = 1.435 M_sun`, `fr = -0.028`), eccentric `DR4 2171257911196323968` (`e = 0.444`, `m2 = 2.267 M_sun`, `fr = -0.053`), `DR4 5907550013240849152` (`1.357 M_sun`, `fr = -0.016`), and edge-on `i = 95.25 deg` `DR4 5940660710728553344` (`2.653 M_sun`, transparently noting the inner F+F binary alternative pending blue spectroscopy).

## Repository Contents

- `tables/gold12_sdb_and_rg_dark_remnants.csv`: Curated **Gold 12** portfolio (`7` Track A `sdOB/sdB` + `5` Track B Red Giants) in Sky Atlas schema with `0` overlap against the `156`-ID Published Discovery Registry and `126`-ID `gaiadr4.bh_two_body_orbit` catalog.
- `tables/as040_allsky_sdb_dark_remnants_17.csv`: Complete `18`-row Track A archive (`9` unpublished GOLD + `8` unpublished SILVER + `BPS BS 16981-0016` benchmark clearly flagged) with `10,000`-draw MC posteriors and live 66-month Gaia DR4 `EpochPhotometry` metrics.
- `tables/as040_rg_dormant_ns_massgap_8.csv`: Complete `9`-row Track B archive (`8` uncatalogued red giants + `Gaia NS1` benchmark clearly flagged) with Gaia `nss_masses` / Keplerian MC posteriors, consistent Pecaut & Mamajek (2013) single-MS and twin-MS `fluxratio` predictions, and 66-month Gaia `EpochPhotometry` metrics.
- `tables/as040_allsky_subms_funnel_audit.csv`: Complete `12`-face HEALPix Level-0 selection funnel (`22,208 -> 21,911 -> 224 -> 204 -> 17`) and systematic trap breakdown.
- `figures/fig1_sdb_allsky_dark_remnants_and_ir_exclusion.png`: All-sky Gaia DR4 `SubMS` HR diagram and CatWISE `M_W1` single-MS and twin-MS infrared exclusion proof (`300` DPI).
- `figures/fig2_eccentricity_period_mass_and_rg_dormant_ns.png`: Track A `(P_orb, e)` orbital architecture bridging `BPS BS 16981-0016` to `Gaia-BH6`, paired with the Track B `(m2, fluxratio)` dark-companion plane alongside `Gaia NS1` (`300` DPI).
- `figures/gold12_dark_remnants_cutout_sheet.png`: `12`-panel `30" x 30"` optical sky cutout sheet (`min pixel_std = 25.1`, `300` DPI).
- `verify_as040.py`: Standalone pure-Python-standard-library verification suite (`16/16` checks; zero third-party dependencies).
- `manifest.json`: SHA-256 checksums for all archive files.
- `.zenodo.json`, `CITATION.cff`, `LICENSE`: Zenodo metadata, citation metadata, and MIT License.

## Verification

Run the standalone pure-stdlib verification script from the archive root:

```bash
python3 verify_as040.py
```

Expected output: `SUMMARY: 16/16 PASS`.

## Correction notice (9 December 2026)

An error was found in the automated SIMBAD lookup used across this programme: it could miss existing identifications. Every catalogue object from this study has now been re-checked against SIMBAD within 3 arcseconds. Of the 7 objects with a specific SIMBAD type or at least five references: **7** are catalogued objects for which this study reports a property not listed in SIMBAD; their status is unchanged and the prior designation is credited below. 4 objects presented in this study were also reported in an earlier study of this programme. The text, tables and figures of this release are otherwise unchanged from the original publication. Machine-readable copy: `tables/prior_identifications_20261209.csv`. The corrected object catalogue is at https://slopdealer.com/research/catalog/.

| Gaia DR4 source ID | Name in this study | SIMBAD identifier | SIMBAD type | References | Status and note |
| --- | --- | --- | --- | --- | --- |
| `931348922106072704` | Gaia DR4 931348922106072704 | PG 0812+482 | hot subdwarf | 24 | Status unchanged. |
| `252329740960393984` | LAMOST sdB DR4 252329740960393984 | RL 105 | hot subdwarf | 15 | Status unchanged. |
| `1350113181268869632` | LAMOST sdOB DR4 1350113181268869632 | UCAC4 673-064389 | hot subdwarf | 8 | Status unchanged. |
| `6458289756891994240` | TIC 231695087 (Gaia DR4 6458289756891994240) | EC 21292-5934 | hot subdwarf | 7 | Status unchanged. |
| `6683726955263012864` | Gaia DR4 6683726955263012864 | GALEX J194111.5-462015 | hot subdwarf candidate | 3 | Status unchanged. |
| `4128534564505282816` | Gaia DR4 4128534564505282816 | Gaia DR3 4128534564505282816 | hot subdwarf candidate | 2 | Status unchanged. |
| `5706523278679082752` | Gaia DR4 5706523278679082752 | Gaia DR3 5706523278679082752 | hot subdwarf candidate | 2 | Status unchanged. |

Objects also reported in an earlier study of this programme:

- `252329740960393984`: first reported in AS-014 (https://slopdealer.com/research/papers/as-014/).
- `931348922106072704`: first reported in AS-014 (https://slopdealer.com/research/papers/as-014/).
- `3076065988396801280`: first reported in AS-021 (https://slopdealer.com/research/papers/as-021/).
- `2171257911196323968`: first reported in AS-028 (https://slopdealer.com/research/papers/as-028/).

## Standard checks notice (9 December 2026)

Every catalogue object of this programme has been re-examined with a set of standard astronomical checks: orbit and velocity consistency, lens geometry, contamination of the image by neighbouring sources, and comparison with catalogues published by other groups. 3 objects of this study are affected: for **3** a note is added and the status is unchanged. The text, tables and figures of this release are otherwise unchanged from the original publication. Machine-readable copy: `tables/standard_checks_20261209.csv`. The corrected object catalogue is at https://slopdealer.com/research/catalog/.

| Gaia DR4 source ID | Name in this study | Status | Note |
| --- | --- | --- | --- |
| `1350113181268869632` | LAMOST sdOB DR4 1350113181268869632 | Unchanged: Gold Discovery | The hot subdwarf classification comes from earlier LAMOST studies (ApJ 881, 135, 2019; ApJS 256, 28, 2021); the astrometric orbit fails the published Gaia reliability cut (parallax S/N 11.5 against 20.6 needed). The Gaia orbit does not meet the Halbwachs et al. (2023) reliability cuts, which were set for the previous Gaia release (parallax significance 11.5 against 20.6 needed), so it is a lower-confidence orbit. |
| `5706523278679082752` | Gaia DR4 5706523278679082752 | Unchanged: Gold Discovery | Already listed as a hot subdwarf candidate in A&A 621, A38 (2019); its astrometric orbit fails the published Gaia reliability cut (parallax S/N 9.2 against 12.8 needed). The Gaia orbit does not meet the Halbwachs et al. (2023) reliability cuts, which were set for the previous Gaia release (parallax significance 9.2 against 12.8 needed), so it is a lower-confidence orbit. |
| `6683726955263012864` | Gaia DR4 6683726955263012864 | Unchanged: Gold Discovery | Already listed as a hot subdwarf candidate in A&A 621, A38 (2019); its astrometric orbit narrowly fails the published Gaia reliability cut. The Gaia orbit does not meet the Halbwachs et al. (2023) reliability cuts, which were set for the previous Gaia release (parallax significance 20.2 against 20.5 needed), so it is a lower-confidence orbit. |

## Catalogue audit notice (11 December 2026)

Every published object was checked again against SIMBAD, the Gaia DR3 variability, classification and orbit tables, AAVSO VSX, ASAS-SN, the ZTF and ATLAS variable catalogues, the Multiple Star Catalog, the Washington Double Star Catalog, SB9, Milliquas, the Kepler and TESS eclipsing-binary catalogues, a position sweep of recent VizieR catalogues and Zenodo. 1 object gets a correction or a credit to earlier catalogue entries, with its status unchanged.

Machine-readable copy: `tables/catalogue_audit_20261211.csv`. The corrected object catalogue is at https://slopdealer.com/research/catalog/.

| Gaia DR4 source ID | Name in this study | Status | What the catalogues show |
| --- | --- | --- | --- |
| `931348922106072704` | Gaia DR4 931348922106072704 | Gold Discovery | He et al. (2025, A&A 693, A121) have already confirmed the hot subdwarf spectroscopically (Teff 24,740 K, log g 5.50) and list it as single-lined. Taubenheim (2026, Zenodo doi:10.5281/zenodo.24969465, 8 December 2026) later reported the same massive dark companion independently. |

## Acknowledgements

This work uses public data from the European Space Agency mission Gaia, processed by the Gaia Data Processing and Analysis Consortium (DPAC); the eROSITA all-sky survey (eRASS1) on the Spectrum-Roentgen-Gamma mission; the WISE and NEOWISE missions, with data from the NASA/IPAC Infrared Science Archive; the SIMBAD database and the VizieR catalogue service, operated at CDS, Strasbourg; the AAVSO International Variable Star Index (VSX); the GALEX mission; the LAMOST survey. Earlier designations and papers for individual objects are credited in the tables and notes above.
