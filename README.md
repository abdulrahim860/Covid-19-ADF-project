# COVID-19 Azure Data Factory Project

## 📚 Table of Contents

- [🦠 Project overview](#-project-overview)
- [📂 Project structure](#-project-structure)
- [🏗️ Architecture and data flow](#️-architecture-and-data-flow)
- [📊 Data model and analytics](#-data-model-and-analytics)
- [▶️ Typical workflow](#️-typical-workflow)
- [📋 Prerequisites](#-prerequisites)
- [🔧 Key configuration values](#-key-configuration-values)
- [🔁 Pipeline pattern](#-pipeline-pattern)

---

## 🦠 Project overview

This project is an Azure-based end-to-end COVID-19 data engineering solution. It uses Azure Data Factory to ingest, transform, process, validate, store, and visualize pandemic data from multiple public and lookup sources.

The pipeline processes:

- Confirmed COVID-19 cases and deaths
- Hospital admissions
- COVID-19 testing data
- Country-level population by age
- Country lookup and response information
- Date dimension data

The repository demonstrates practical data engineering concepts including:

- Azure Data Factory pipelines
- HTTP and Blob Storage ingestion
- Copy and Lookup activities
- Triggers and conditional processing
- Mapping Data Flows
- Databricks PySpark transformations
- Azure SQL database loading
- Scheduled pipeline execution
- Dashboard-ready analytical datasets

---

## 📂 Project structure

```text
Covid-19-ADF-project/
├── dashboard/
│   └── covid - 19 dashboard.lvdash.json
├── data/
│   ├── lookup_data/
│   │   ├── country_response.csv
│   │   └── dim_date.csv
│   └── raw_data/
│       ├── ecde/
│       │   ├── cases_deaths.csv
│       │   ├── country_response.csv
│       │   ├── hospital_admissions.csv
│       │   ├── testing.csv
│       │   └── config/
│       │       └── ecdc_file_list.json
│       └── population/
│           └── population_by_age.tsv
├── dataflow/
│   ├── df_transform_cases_deaths.json
│   └── df_transform_hospital_admissions.json
├── dataset/
│   ├── ds_country_lookup.json
│   ├── ds_dim_date_lookup.json
│   ├── ds_ecdc_raw_csv_http.json
│   ├── ds_ecdc_raw_csv_dl.json
│   ├── ds_population_raw_gz.json
│   └── ds_processed_*.json
├── factory/
│   └── covid-reporting-adf-rahim.json
├── linkedService/
│   ├── ls_ablob_covidreportingdl.json
│   ├── ls_ablob_covidreportingsa.json
│   ├── ls_db_covid_cluster.json
│   ├── ls_http_opendata_ecdc_europa_eu.json
│   └── ls_sql_covid_db.json
├── pipeline/
│   ├── pl_ingest_ecdc_data.json
│   ├── pl_ingest_population_data.json
│   ├── pl_process_cases_and_deaths_data.json
│   ├── pl_process_hospital_admissions_data.json
│   ├── pl_process_population_data.json
│   ├── pl_execute_population_pipelines.json
│   ├── pl_sqlize_cases_and_deaths_data.json
│   ├── pl_sqlize_hospital_admissions_daily_data.json
│   └── pl_sqlize_testing.json
├── screenshots/
├── trigger/
│   ├── tr_ingest_ecdc_data.json
│   ├── tr_population_data_arrived.json
│   ├── tr_process_cases_and_deaths_data.json
│   ├── tr_process_hospital_admission_data.json
│   ├── tr_sqlize_cases_and_deaths_data.json
│   └── tr_sqlize_hospital_admissions_data.json
├── transform/
│   └── transform_population_data.ipynb
├── visualization_chart/
├── publish_config.json
└── README.md
```

---

## 🏗️ Architecture and data flow

![COVID-19 Azure Solution Architecture](asset/covid%2019%20arch%20diag.png)

### 1. Source ingestion

The project ingests data from:

- ECDC public HTTP endpoints
- Azure Blob Storage

The ECDC ingestion pipeline reads a JSON file list and uses a `ForEach` activity to copy all configured source datasets into Azure Data Lake Storage.

### 2. Population ingestion

The population pipeline validates the source file, checks for the expected 13 columns, copies the data to Azure Data Lake Storage, and deletes the processed source file after successful ingestion.

Validation prevents malformed or unexpected files from entering the processing stage.

### 3. Data processing

Azure Mapping Data Flows perform transformations for:

- Cases and deaths
- Hospital admissions

The population data is transformed using an Azure Databricks PySpark notebook. The notebook:

- Reads population TSV data
- Splits country codes and age groups
- Filters the data to 2019
- Removes non-numeric characters
- Pivots values by age group
- Joins population data with country lookup data
- Writes the processed output to Azure Data Lake Storage

### 4. Azure SQL loading

Processed datasets are loaded into an Azure SQL database.

SQL loading pipelines handle:

- Cases and deaths
- Daily hospital admissions
- COVID-19 testing

The SQL tables provide structured datasets for reporting and dashboard creation.

### 5. Visualization

The dashboard and visualization assets present insights including:

- Confirmed cases by country
- COVID-19 deaths by country
- New cases over time
- Population by country
- Average testing rates
- Total tests performed
- Hospital occupancy by country
- Hospital occupancy over time
- Weekly ICU occupancy

---

## 📊 Data model and analytics

The analytical datasets combine epidemiological, demographic, and healthcare metrics.

### Cases and deaths

Processed fields may include:

- Country
- Country code
- Reported date
- New confirmed cases
- Confirmed cases
- New deaths
- Total deaths
- Population

### Hospital admissions

The hospital dataset supports analysis of:

- Daily hospital admissions
- Weekly hospital admissions
- Daily ICU admissions
- Weekly ICU admissions
- Hospital occupancy
- ICU occupancy
- Country-level trends
- Time-based trends

### Testing

Testing analytics include:

- Total tests performed
- Testing rates
- Country-level testing comparisons
- Testing trends over time

### Population

The population dataset is grouped into age categories:

- 0–14
- 15–24
- 25–49
- 50–64
- 65–79
- 80+

---

## ▶️ Typical workflow

1. **Import the project into Azure Data Factory**

   Import or link the factory JSON resources, including pipelines, datasets, linked services, and triggers.

2. **Configure linked services**

   Update Azure Storage, HTTP, Azure SQL, and Databricks linked services with your credentials and resource names.

3. **Review pipeline datasets**

   Confirm source paths, sink paths, filenames, and database table names.

4. **Run the ingestion pipelines**

   Execute:

   - `pl_ingest_ecdc_data`
   - `pl_ingest_population_data`

5. **Run transformation pipelines**

   Execute the cases/deaths, hospital admissions, and population processing pipelines.

6. **Run Databricks population transformation**

   Import `transform_population_data.ipynb` into Azure Databricks and configure access to ADLS.

7. **Load processed data into Azure SQL**

   Run the SQL loading pipelines to prepare reporting tables.

8. **Open or import the dashboard**

   Use the JSON dashboard definition or the stored chart assets for reporting.

---

## 📋 Prerequisites

To run this project, you will need:

- An Azure subscription
- Azure Data Factory
- Azure Data Lake Storage Gen2
- Azure Blob Storage
- Azure SQL Database
- Azure Databricks

---

## 🔧 Key configuration values

The project uses Azure Storage and SQL resources with values similar to:

```text
Data Lake account: covidreportingdlrahim
Containers:
- raw
- processed
- lookup
```

Example ADLS paths used in the transformation notebook:

```text
abfss://raw@covidreportingdlrahim.dfs.core.windows.net/population
abfss://lookup@covidreportingdlrahim.dfs.core.windows.net/dim_country
abfss://processed@covidreportingdlrahim.dfs.core.windows.net/population
```

Update these values to match your Azure resources before running the pipeline.

---

## 🔁 Pipeline pattern

The project follows a repeatable batch-processing pattern:

1. **Ingest**
   - Retrieve source data
   - Copy data into Azure Data Lake Storage
   - Validate file availability and structure

2. **Process**
   - Transform and standardize values
   - Pivot or reshape datasets
   - Join lookup and reference data

3. **Load**
   - Store processed output in ADLS
   - Load analytical tables into Azure SQL

4. **Report**
   - Query SQL datasets
   - Generate dashboards and visualizations
   - Analyze trends by country and time period