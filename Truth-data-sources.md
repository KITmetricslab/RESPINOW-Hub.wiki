In the RespiNow Hub we consider a variety of surveillance data streams from various sources. The following descriptions are also available on [our website](http://respinowhub.de/background.html), along with a lossary to explain terminology.

### Arbeitsgemeinschaft Influenza

The [*Arbeitsgemeinschaft Influenza*](https://influenza.rki.de/Default.aspx) sentinel surveillance system consists of more than 600 general practitioners, who on a voluntary basis provide information on the number of consultations for respiratory infections. Reporting is done directly to RKI either electronically ([SEED-ARE](https://www.rki.de/DE/Content/Institut/OrgEinheiten/Abt3/FG36/SEED.html)) or by fax. We use the **consultation incidence for acute respiratory infections** (ARI; ICD-10 codes J00 – J22, B34.9 and J44.0) per 100,000 inhabitants. This indicator is not specific to one pathogen and thus forms part of syndromic surveillance. Data are in principle available per age group and region (with certain pairs of German states merged), but we currently only use data at the national level.

Further information:

- [Weekly reports](https://influenza.rki.de/Wochenberichte.aspx) by Arbeitsgemeinschaft Influenza (in German).
-   [Bericht zur Epidemiologie der Influenza in Deutschland Saison 2018/19](https://influenza.rki.de/Saisonbericht.aspx), pages 23 and following (in German).
-   [Überwachung von COVID-19 durch Erweiterung der etablierten Surveillance für Atemwegsinfektionen](https://doi.org/10.1007/s00103-021-03303-2) (in German).
- Data as provided in RKI's [GitHub repository](https://github.com/robert-koch-institut/ARE-Konsultationsinzidenz).
- Processed data in the *RepiNowHub* [GitHub repository](https://github.com/KITmetricslab/RESPINOW-Hub/tree/main/data/agi).



### Clinical Virology Network
tba

Further information:

- [Website](https://public.clinical-virology.net/) of the Clinical Virology Network with a dedicated [Dashboard](https://www.arcgis.com/apps/dashboards/b05e54e92c6743bf842442d5728170fe).
- Reesarch paper [Respiratory viruses dynamics and interactions: ten years of surveillance in central Europe](https://link.springer.com/article/10.1186/s12889-022-13555-5).
- Processed data in the *RepiNowHub* [GitHub repository](https://github.com/KITmetricslab/RESPINOW-Hub/tree/main/data/cvn).
</details>

### ICOSARI

Around 70-80 hospitals from a large hospital operator (Helios Kliniken GmbH) report new hospitalizations due to severe acute respiratory infections (SARI). This hospital[sentinel system covers 13 out of 16 German states and 5-6% of all hospitalizations in Germany. SARI is defined according to a set of ICD-10 diagnostic codes (J09 -- J22), meaning that the indicator is syndromic and not specific to one pathogen.

Further information:

- [Weekly reports](https://influenza.rki.de/Wochenberichte.aspx) by Arbeitsgemeinschaft Influenza (in German).
- Buda et al (2017): [Establishing an ICD-10 code based SARI-surveillance in Germany -- description of the system and first results from five recent influenza seasons](https://doi.org/10.1186/s12889-017-4515-1)
-  Goerlitz el al (2021): [Überwachung von COVID-19 durch Erweiterung der etablierten Surveillance für Atemwegsinfektionen](https://doi.org/10.1007/s00103-021-03303-2)
- Data as provided in RKI's [GitHub repository](https://github.com/robert-koch-institut/https://github.com/robert-koch-institut/SARI-Hospitalisierungsinzidenz).
- Processed data in the *RepiNowHub* [GitHub repository](https://github.com/KITmetricslab/RESPINOW-Hub/tree/main/data/survstat).
</details>


### SurvStat

For a large number of communicable diseases, laboratory-confirmed cases are notifiable in Germany. Local health authorities (Gesundheitsämter) receive reports from general practitioners and laboratories, and via state-level administrations (Landesbehöden) forward them to Robert Koch-Institute. The [SurvStat](https://survstat.rki.de/) system aggregates the resulting data. In our platform, data on invasive pneumococcal disease, RSV (only covering the state of Saxony) and seasonal influenza are displayed. Data are available by state and age group (note that we aggregated certain pairs of states so regions agee with the regions of Arbeitsgemeinschaft Influenza).

It should be noted that laboratory analyses are on only performed for a fraction of all patients, meaning that *SurvStat* only covers part of the actual disease incidence. Reporting completeness can vary over time and depends on many aspects, including healthcare seeking behaviour and reimbursement policies.

Further information:

- [SurvStat interface](https://survstat.rki.de/Content/Query/Create.aspx) to create data querys.
- [Documentation of the SurvStat system](https://survstat.rki.de/Content/Instruction/Content.aspx), with information on reporting procedures, disease categories and data quality.
- [Report on the epidemiology of influenza in Germany, Season 2018/19](https://influenza.rki.de/Saisonbericht.aspx) (pages 16 and following).
- Processed data in the *RepiNowHub* [GitHub repository](https://github.com/KITmetricslab/RESPINOW-Hub/tree/main/data/survstat).
</details>

### Virological Surveillance (National Reference Center)

Roughly 20% of the sentinel GP practices participating in Arbeitsgemeinschaft Influenza are equipped to perform nose swabs. They collect samples according to a set of symptoms and an age stratification. Samples are tested for a variety of pathogens, but we only display data on RSV and seasonal influenza.

Further information:

- [Graphical displays](https://influenza.rki.de/Diagrams.aspx?agiRegion=0) on the *Arbeitsgemeinschaft Influenza* website.
-   [Bericht zur Epidemiologie der Influenza in Deutschland Saison 2018/19](https://influenza.rki.de/Saisonbericht.aspx), Pages 26 and following (in German)
-   [Überwachung von COVID-19 durch Erweiterung der etablierten Surveillance für Atemwegsinfektionen](https://doi.org/10.1007/s00103-021-03303-2) (in German)
-   Processed data in the *RespiNowHub* [GitHub repository](https://github.com/KITmetricslab/RESPINOW-Hub/tree/main/data/nrz).