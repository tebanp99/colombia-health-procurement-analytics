# Colombia Health Procurement Analytics

An end-to-end public-data analytics project that examines Colombian health-sector service contracts and connects procurement entities in **SECOP II** with aggregated public-employment information from **SIGEP II**.

The project demonstrates API ingestion, data-quality validation, transformation, dimensional modeling, and business-oriented documentation. It was developed as an educational portfolio project using public data.

## Business question

How can public health-sector service-contract data be structured to support procurement analysis, and what portion of the contracting entities can be supplemented with SIGEP II employment data?

## Key result

The extraction covers **271,483** SECOP II contracts signed from 1 January 2024 through 16 November 2026. Of the **195** distinct contracting-entity NITs in scope, **100** matched a SIGEP II record for September 2026 (**51.3%** coverage of the SECOP entity universe).

<img width="912" height="535" alt="image" src="https://github.com/user-attachments/assets/c5f8ab3d-ab65-4cae-8003-4af055f32589" />

In the analysis of the **SECOP II** and **SIGEP II** databases, several outliers, quality inconsistencies, and limitations in the structure of the information were identified:

* **Contracts with anomalous durations (SECOP II)**: **78 contracts with a calculated negative duration** were detected, as well as **4,032 contracts whose duration cannot be calculated** due to inconsistencies in their dates.
  
* **Erroneous sector classifications (** **dim\_entidad.csv** **)**: Several healthcare institutions are listed under administrative sectors to which they do not belong[2]. For example, the *E.S.E. Hospital Santo Domingo Savio* is assigned to the **“agriculture”** sector, the *Hospital Local Municipio de Los Patios* is listed in the **‘culture’** sector, and military health institutions are registered under the **“defense”** sector.
  
* **Extreme or zero salary values (SIGEP II /** **fact\_empleo\_publico.csv** **)**:
  * Average monthly salaries of **$0** are recorded for staff at various institutions, including the *Nelson Restrepo Martínez Hospital*, the *ESE Sabanalarga Maternal and Child Health Center*, and the *Raúl Orejuela Bueno Hospital*[3].
  * Conversely, atypically high average salaries are observed in lower-complexity facilities, notably the *Ricaurte Health Center* with a monthly average of **$35,756,532** and the *Northern Integrated Health Services Subnetwork* with **$12,274,085**.

* **Unusual Trends in Basic Health Teams (EBS) Contracts**: In 2026, there were **8,857 EBS contracts**, a figure significantly higher than initial projections. Additionally, the volume of EBS contracting showed an unusual variation throughout 2026: it increased by **+63.7%** between January and August 6 (compared to 2025), but fell by **−59.3%** between August 7 and November 16.

* **Lack of coverage and incompatibility between sources**: Only **51.3% (100 out of 195)** of the NITs for healthcare entities in SECOP II could be cross-referenced with records in SIGEP II[5]. Furthermore, the SIGEP II *Public Servants* dataset (endpoint `2jzx-383z`) does not include the **NIT** field, which prevented that specific source from being linked to SECOP II’s hiring data.

<img width="1531" height="607" alt="image" src="https://github.com/user-attachments/assets/7917f66f-6a7f-4020-b44d-717b3e3a2d95" />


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
