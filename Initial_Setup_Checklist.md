# Initial Setup Checklist — Patient Readmission Risk & Hospital Ops Analytics

## A. Databricks Free Edition

- [ ] Sign up for Databricks Free Edition at databricks.com (personal/individual account)
- [ ] Confirm workspace is serverless and Unity Catalog is enabled by default
- [ ] Create a new Catalog (e.g., `healthcare_de_project`)
- [ ] Create three schemas under it: `bronze`, `silver`, `gold`
- [ ] Create a Unity Catalog Volume under the `bronze` schema (e.g., `bronze.raw_files`) — this is where Synthea CSVs will land
- [ ] Familiarize yourself with Free Edition compute/job quota limits (check current limits in the workspace UI, since they can change)

## B. Synthea Setup (Local Machine)

- [ ] Install Java (JDK 11+) — required to run Synthea
- [ ] Clone the Synthea repo: `git clone https://github.com/synthetichealth/synthea.git`
- [ ] Build it: `./gradlew build check test` (first run takes a while)
- [ ] Do a small test run: `./run_synthea -p 100 Massachusetts` to confirm output and inspect the CSV structure before committing to a larger population
- [ ] Configure `synthea.properties` to export CSV (not just FHIR) — set `exporter.csv.export = true`
- [ ] Decide on population size for v1 (recommend starting at 5,000)

## C. Local-to-Databricks Upload Path

- [ ] Decide upload method: manual upload via Databricks UI (fine for v1), or the Databricks CLI (`databricks fs cp`) for repeatability
- [ ] Install Databricks CLI locally if you want scripted uploads: `pip install databricks-cli` (or the newer `databricks` unified CLI)
- [ ] Set up a personal access token in Databricks for CLI authentication

## D. Version Control & Project Structure

- [ ] Create a GitHub repo for the project (notebooks, DLT pipeline code, README, architecture diagram)
- [ ] Set up a basic folder structure: `/bronze`, `/silver`, `/gold`, `/dlt_pipelines`, `/dashboards`, `/docs`
- [ ] Add a `.gitignore` for any local Synthea output you don't want committed (raw data can be large)

## E. Documentation Scaffolding

- [ ] Start the README now, even empty — add sections for Architecture, Data Model, Data Quality Rules, and Assumptions, and fill them in as you build (not at the end)
- [ ] Sketch the star schema (fact/dimension tables) on paper or in a tool like dbdiagram.io before writing any DDL

---

Once this setup is done, Week 1 (Synthea generation → Bronze ingestion) can start immediately.
