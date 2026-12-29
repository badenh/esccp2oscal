# ESCCP OSCAL

Open Security Controls Assessment Language (OSCAL) artifacts for the U.S. Department of Energy / CESER **Energy Sector Cloud Cybersecurity Profile** (December 2026 revision).

> This repository publishes the ESCCP in machine-readable OSCAL form so it can be consumed by assessment tools, GRC platforms, mapping pipelines, and compliance automation.

## Source

Authoritative DOE/CESER publications (December 2026):

- **PDF**: https://www.energy.gov/documents/energy-sector-cloud-cybersecurity-profile-pdf-december-2026
- **Spreadsheet**: https://www.energy.gov/documents/energy-sector-cloud-cybersecurity-profile-spreadsheet-december-2026
- **PNNL website**: https://cloudcybersecurityprofile.pnnl.gov/

The OSCAL artifacts in this repository are a derivative, machine-readable representation of the above. In any conflict, the DOE/CESER publications are authoritative. Published here for convenience and tool interoperability; no modification of the Profile's semantics is intended.

Feedback on the underlying Profile should go to DOE at `C2M2@doe.gov` ("Cloud Profile Feedback" subject line). Issues with the OSCAL representation specifically can be filed against this repository.

## Contents

| File | Purpose |
|------|---------|
| `catalog.json` | OSCAL 1.1.2 **catalog** — all 106 ESCCP subcategories as controls, organized by the 6 NIST CSF 2.0 Functions and 22 Categories. |
| `profile-all.json` | OSCAL 1.1.2 **profile** — include-all selection over the catalog. One profile covers all energy sub-sectors (ESCCP is not sector-tiered). |
| `resolved-catalog.json` | OSCAL 1.1.2 **resolved catalog** — `profile-all.json` applied, suitable for direct consumption without further resolution. |
| `mappings/` | OSCAL control-mapping (DRAFT model) — one `mapping-collection` per target framework; see table below. |
| `mappings/INDEX.json` | Index of mapping files with counts. |

### Catalog hierarchy

```
catalog
└─ group (Function: GV / ID / PR / DE / RS / RC)
   └─ group (Category: GV.OC, GV.RM, ID.AM, …)
      └─ control (Subcategory: GV.OC-01, …)
         ├─ part name=statement                                    — Subcategory Description
         ├─ part name=guidance class=potential-risks               — Potential Risks and Considerations
         ├─ part name=guidance class=example-mitigating-controls   — Example Mitigating Controls
         ├─ part name=guidance class=informative-references-raw    — Informative References (verbatim)
         └─ links[]  rel=related                                   — Informative References (structured)
```

Control IDs are the lowercased DOE identifier, e.g. `gv.oc-01`. The original label is preserved on each control as `props[name=label]`.

### Mappings — 14 target frameworks, 891 cross-references total

| Maps | Framework | File |
|-----:|-----------|------|
| 226 | ISO/IEC 27017:2026 | `mapping-iso-iec-27017-2026.json` |
| 149 | NIST SP 800-53 Rev. 5 | `mapping-nist-sp-800-53-rev-5.json` |
| 112 | CSA Cloud Controls Matrix v4.1 | `mapping-csa-cloud-controls-matrix-v4-1.json` |
| 110 | CRI Cloud Profile v2.0 | `mapping-cri-cloud-profile-v2-0.json` |
|  82 | NIST SP 800-82 Rev. 3 | `mapping-nist-sp-800-82-rev-3.json` |
|  67 | MITRE ATT&CK for ICS v19.2 | `mapping-mitre-att-ck-for-ics-v19-2.json` |
|  65 | CIS Critical Security Controls v8.1 | `mapping-cis-critical-security-controls-v8-1.json` |
|  34 | IEC 62443-3-3:2013 | `mapping-iec-62443-3-3-2013.json` |
|  29 | IEC 62443-4-1:2018 | `mapping-iec-62443-4-1-2018.json` |
|  11 | NIST SP 800-30 Rev. 1 | `mapping-nist-sp-800-30-rev-1-guide-for-conducting-risk-assessments.json` |
|   2 | NIST SP 800-63A-4 | `mapping-nist-sp-800-63a-4.json` |
|   2 | NIST SP 800-63B-4 | `mapping-nist-sp-800-63b-4.json` |
|   1 | NIST SP 800-61 Rev. 3 | `mapping-nist-sp-800-61-rev-3-....json` |
|   1 | NIST SP 800-63C-4 | `mapping-nist-sp-800-63c-4.json` |

All mappings use `relationship = related-to`, reflecting that DOE's "Informative References" column asserts related guidance, not equivalence. No finer-grained relationship (equivalent-to / superset-of / subset-of) is implied.

## Known limitations

- **Mapping layer is DRAFT.** OSCAL's control-mapping model is at draft status (<https://pages.nist.gov/OSCAL/learn/concepts/layer/control/mapping/>). No stable JSON schema has been published in OSCAL 1.1.2; the `mappings/` files follow the current draft structure and may need adjustment when NIST publishes a stable release. Catalog, profile, and resolved catalog are on stable OSCAL 1.1.2.
- **Target-framework hrefs are stubbed** with URN placeholders of the form `urn:esccp-xref:framework:<slug>`. Replace with canonical catalog URIs once the target frameworks publish OSCAL catalogs. Each target resource is tagged `props[name=status] value=unstubbed` for easy detection.
- **No C2M2 crosswalk.** The Dec 2026 ESCCP does not cross-reference the Cybersecurity Capability Maturity Model in its Informative References, despite both programs being administered by CESER. This is a property of the source document, not a conversion gap.
- **No NIST CSF 2.0 crosswalk file.** ESCCP's relationship to CSF 2.0 is **structural** — the Function / Category / Subcategory hierarchy of this catalog **is** the CSF 2.0 structure. No separate referential mapping is required.
- **Resolved catalog is flattened.** Standard resolution flattens the Function→Category two-level nesting into a single level of 22 Category groups. Function lineage is preserved on each category group as `props[name=esccp-function-id]` and `props[name=esccp-function-title]`.

## Validation

Catalog, profile, and resolved catalog validate against the official OSCAL 1.1.2 JSON schemas published by NIST:

```bash
pip install check-jsonschema
curl -LO https://github.com/usnistgov/OSCAL/releases/download/v1.1.2/oscal_catalog_schema.json
curl -LO https://github.com/usnistgov/OSCAL/releases/download/v1.1.2/oscal_profile_schema.json

check-jsonschema --schemafile oscal_catalog_schema.json catalog.json
check-jsonschema --schemafile oscal_catalog_schema.json resolved-catalog.json
check-jsonschema --schemafile oscal_profile_schema.json profile-all.json
```

All three should report `ok -- validation done`.

## Versioning

Artifact `metadata.version` tracks the source-document revision: `2026-12`. Future ESCCP revisions will be published under new version tags.

## Attribution and license

The underlying Energy Sector Cloud Cybersecurity Profile is a work of the U.S. federal government (DOE/CESER), authored in collaboration with industry contributors acknowledged in Appendix F of the PDF. As a work of the U.S. federal government, the source profile is in the public domain in the United States.

The OSCAL derivative artifacts in this repository are created by independent security and compliance engineer Baden Hughes. They are a mechanical transformation of the DOE ESCCP published documentation and add no additional content.

The OSCAL representation in this repository is published to make that work more usable. No endorsement by DOE, CESER, or any contributor is implied.

OSCAL itself is developed by NIST (<https://pages.nist.gov/OSCAL/>).
