# Automated Weather ETL Pipeline using Azure Data Factory

## Overview
This project builds an automated ETL pipeline that extracts real-time weather data from the Open-Meteo API, stores raw JSON data in Azure Blob Storage, transforms the nested JSON into structured tabular format, and loads the processed data as CSV.

## Architecture
API → Azure Data Factory → Raw Blob Storage → Data Flow Transformation → Processed Blob Storage

## Technologies Used
- Azure Data Factory
- Azure Blob Storage
- REST API (Open-Meteo)

## Pipeline Workflow

1. Extract weather data from Open-Meteo API
2. Store raw JSON in Blob Storage
3. Transform nested JSON using Mapping Data Flow
4. Load structured CSV to processed container
5. Trigger runs automatically

## Sample Output
See `sample_data/processed_weather.csv`

## Future Improvements
- Parameterized API requests
- Partitioned storage
- Loading into Azure SQL Database