# bento-edps: Extended Definition Properties

This is the common repository for defining CRDC Extended Definition Properties
(EDPs) using Model Definition Format ([MDF](https://cbiit.github.io/bento-mdf/mdf.html)) files 
(located in [model-desc](/model-desc)).

EDPs allow for the creation of custom standardized permissible value (PV) sets that can be 
used across CRDC data commons models. These are created to supplement PV sets that are
maintained by [caDSR](https://cadsr.cancer.gov).

EDPs are defined here and processed by the Model Database ([MDB](https://github.com/CBIIT/bento-mdb)) automated update scripts to persist these lists in the MDB. EDP PV sets can be accessed for data validation using the EDP endpoints of the Simple Terminology Service ([STS](https://github.com/CBIIT/bento-sts-fastapi)) at https://sts.cancer.gov/v2.

# Working with EDPs

## How EDPs flow into the MDB

1. EDP definitions are committed to this repo, under [`model-desc`](/model-desc).
2. A daily scheduled check in [bento-mdb](https://github.com/CBIIT/bento-mdb) polls this repo for changes.
3. When a change is detected, bento-mdb generates a changelog that creates or updates the EDP term, its value_set, and all PV terms in the MDB graph:

    `(edp:term)-[:specifies_value_set]->(vs:value_set)-[:has_term]->(pv:term)`

4. That changelog is applied to the CloudOne dev MDB, then to FNL.
5. Once in the MDB, EDP PV sets can be queried for data validation via the EDP endpoints of the Simple Terminology Service (STS) at https://sts.cancer.gov/v2.

## Repository layout

```text
bento-edps/
├── .github/
│   ├── model-test-and-deploy.yml
├── model-desc/
│   └── edps/
│       └── <edp-property-handle>/
│           ├── edp-props.yml
│           └── terms.yml
├── README.md
└── pyproject.toml
```

- **`edps/<property-handle>/edp-props.yml`** declares each EDP itself — its identity (`Term`) and the list of permissible values it currently contains (`Enum`).
- **`edps/<property-handle>/terms.yml`** provides the term definitions
  for the permissible values belonging to that EDP.


## Available EDPs
| EDP Handle         | Origin  |  Code   | Description                       | Terms file                |
|:-------------------|:--------|:--------|:----------------------------------|:--------------------------|
| `uberon_valueset_reference`| CRDC | CRDC001 | UBERON human anatomy terms (and codes) | N/A (direct MDB ingestion) |
| `obib_terms_valueset`  | CRDC   | CRDC0002  | Standardized permissible values (from OBIB) describing biological specimens   | edps/obib_terms_valueset/terms.yml |
| `icdo_terms_valueset` | CRDC | CRDC0003 | Disease Codes from ICDO including ICD-9 and ICD-10 represented as disease processes linked to anatomical locations, process profiles, etiological causes, and output phenotypes. |  |
| `qa_test_valueset`  | CRDC   | CRDC0005  | QA-only test EDP for DATATEAM-595 pipeline verification (not for production)   | `/edps/qa_test_valueset/terms.yml`  |
| `qa_auto_register_valueset`  | CRDC   | CRDC0007  | QA-only EDP for auto-register from bento-edps into MDB (not for production)   | `/edps/qa_auto_register_valueset/terms.yml`  |
| `crdc_study_names` | CRDC | CRDC0008 | Official Study names and abbreviaations for CRDC submissions | `/edps/crdc_study_names/terms.yml` |
| `qa_dedupe_valueset`  | CRDC   | CRDC0099  | QA-only EDP for DATATEAM-789 value_set reuse after auto-register (not for production)   | `/edps/qa_dedupe_valueset/terms.yml`  |
| `ctep_disease_terms` | CRDC | CRDC0010 | Official list of CTEP disease terms from CTEP SDC mapped to MedDRA | `edps/ctep_disease_terms/terms.yml` |
*(Add a row here each time a new EDP is introduced.)*

## EDP definition format
Each EDP is declared as a `PropDefinitions` entry in `edp-props.yml`:
```yaml
Nodes: {}
Relationships: {} 
PropDefinitions:
  <edp_vs_handle>:
    Desc: <human-readable description of what this EDP represents>
    Ext: true            # Required. Marks this property as an EDP.
    Term:                # Required. Identifies the EDP itself.
      Origin: <EDP origin>  # Approved origin authority for the EDP identifier, eg, CRDC (can be anything)
      Code: "<EDP code>" # Unique identifier for this EDP, eg, CRDC0001
      Version: "<version>" # eg, "1"
      Value: <display name for the EDP>
      Definition: <definition of the EDP>
    Enum:                # Required. The current list of permissible values.
      - "<value 1>"
      - "<value 2>"
      ...
```

## Term definitions file format 
Each value in an EDP's Enum list is enriched with metadata in the adjacent `terms.yml` file:

```yaml
Terms:
  <value matching an Enum entry>:
    Origin: <source vocabulary, e.g. OBIB>
    Code: "<source code, e.g. OBIB:0000070>"
    Version: "<source version>"
    Value: <value — should match the Enum entry exactly>
    Definition: "<definition of this term>"
    ...
```

## Referencing an EDP from your model (MDF)
To have a property in your own model's MDF draw its permissible values from an EDP defined here, rather than maintaining the value list yourself, reference the EDP's Term identity (Origin + Code + Version) from your property definition. Sample below. 

```yaml
Handle: Sample
Version: 0.0.0
Nodes:
  program:
    Props:
      - program_name
Relationships: {}
PropDefinitions:
  program_name:
    Desc: |
      The name of the program
    Term:           # the CDE that defines the purpose of this property
      Origin: caDSR      
      Code: 000000
      Value: Program Name
      Version: "1"
    Enum:   # the EDP that defines the permissible value set
      Origin: CRDC      
      Code: CRDC00001
      Value: NCI Program Names
      Version: "1"
 ```
Once wired up, the MDB update pipeline recognizes that the property's value set is EDP-backed and will simply link the property's CDE to the shared EDP value_set in the MDB using a :specifies_value_set relationship. 

## Adding a new EDP

1. Create `model-desc/edps/<property-handle>/`.
2. Add `edp-props.yml` containing exactly one `Ext: true`
   `PropDefinitions` entry.
3. The directory name must match the property handle.
4. Add `terms.yml` containing the definitions for that EDP's Enum values.
5. Increment the EDP version whenever its permissible-value contents change.
6. Open a pull request. Repository validation discovers all EDP packages
   automatically.


## Updating an existing EDP 

- **Adding values:** append to the Enum list (and add a corresponding entry in the terms file). These will be created in the MDB on the next scheduled update.
- **Removing values**: remove from the Enum list. (Note: automatic deletion of removed values from the MDB is not yet implemented — this is tracked separately. Until that lands, removing a value here will stop new references to it but will not retroactively detach it in the MDB.)

## Questions/Issues

For questions about EDP usage in a specific model, or to report a vocabulary that should become an EDP, contact the bento-mdb team or open an issue in this repository for discussion. 
