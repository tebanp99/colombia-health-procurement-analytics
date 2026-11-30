# Colombia Health Procurement Analytics

An end-to-end public-data analytics project that examines Colombian health-sector service contracts and connects procurement entities in **SECOP II** with aggregated public-employment information from **SIGEP II**.

The project demonstrates API ingestion, data-quality validation, transformation, dimensional modeling, and business-oriented documentation. It was developed as an educational portfolio project using public data.

## Business question

How can public health-sector service-contract data be structured to support procurement analysis, and what portion of the contracting entities can be supplemented with SIGEP II employment data?

## Key result

The extraction covers **271,483** SECOP II contracts signed from 1 January 2024 through 16 November 2026. Of the **195** distinct contracting-entity NITs in scope, **100** matched a SIGEP II record for September 2026 (**51.3%** coverage of the SECOP entity universe).

This is entity-level matching, not person-level matching. Results that combine the two sources should be interpreted only for the matched entities.

## Scope and filters

- **SECOP II:** service contracts with providers identified by national ID, related to the Health and Social Protection sector or health-related entities; contracts up to COP 1 billion.
- **SIGEP II:** aggregated public-employment records for September 2026, matched to SECOP II by entity NIT.
- **Unit of analysis:** one row per contract in the contracts fact table; one row per entity-period / employment-category record in the employment fact table.

## Project structure

```text
notebooks/
  01_validacion_fuentes.ipynb    Validate official endpoints and NIT coverage
  02_extraccion_limpieza.ipynb   Extract SECOP II and clean contract data
  03_modelado_dimensional.ipynb  Build the analytical star schema
docs/
  validacion_fuentes.md          Endpoint, schema, and coverage evidence
  cruce_secop_sigep.md           Findings and limitations of the NIT match
data/README.md                   Data-access and privacy guidance
```

## Data sources

- [SECOP II — Electronic contracts](https://www.datos.gov.co/resource/jbjy-vk9h.json) (`jbjy-vk9h`)
- [SIGEP II — Public employment characterization](https://www.datos.gov.co/resource/h8rs-jxum.json) (`h8rs-jxum`)

Both sources are accessed through the Colombian Government's open-data portal. The project does not redistribute the original or processed source extracts.

## Reproduce the analysis

1. Create a Python 3.11+ virtual environment.
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Run the notebooks in numerical order from the repository root.

The extraction notebook requests the official APIs and writes local intermediate files. The modeling notebook then generates the star-schema tables locally.

## Data handling and limitations

Raw SECOP II contract records can include direct identifiers. To keep this repository safe for public sharing, raw downloads, processed extracts, contractor dimensions, and generated dashboard files are excluded from version control. The modeling workflow uses a pseudonymous contractor identifier; the original provider document number is not included in the published model.

The SIGEP II source is aggregated by entity and category, so it must not be used to infer information about individuals. The analysis is descriptive and does not establish causality. See [the source-validation notes](docs/validacion_fuentes.md) and [match results](docs/cruce_secop_sigep.md) for data-quality considerations.

## Tools

Python, pandas, NumPy, requests, Jupyter, Power BI, and the Socrata Open Data API.

## License

The repository code and original documentation are available under the [MIT License](LICENSE). Source-data usage is governed by the terms of the respective data publishers.
