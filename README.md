Real-Time IoT Sensor Analytics Platform
A hands-on TimescaleDB project demonstrating time-series data management, analytics, and optimization using IoT sensor data.
Tech Stack

Database: TimescaleDB Cloud (PostgreSQL)
Language: Python 3
Libraries: psycopg2, pandas, numpy
Platform: Google Colab
Cloud: TimescaleDB Cloud (AWS ap-south-1)

Features

TimescaleDB hypertables for 7,200+ time-series records
Continuous aggregates for real-time hourly analytics
Native compression policy (7-day chunks)
PL/pgSQL anomaly detection function
Query performance analysis with EXPLAIN ANALYSE
Pandas analytics summary with sensor statistics

Project Highlights
FeatureDetailRecords Inserted7,200+ sensor readingsSensors10 sensors across 4 locationsLocationsFactory_A, Factory_B, Warehouse_C, Office_DData PointsTemperature, Humidity, PressureTime Range30 days of historical data
Setup Instructions
1. Create TimescaleDB Cloud Account

Go to console.cloud.timescale.com
Create a free service
Download credentials .env file

2. Open Google Colab

Go to colab.research.google.com
Open TimescaleDB_IoT_Project.ipynb

3. Run Cells in Order
CellDescriptionCell 1Install librariesCell 2Connect to TimescaleDB CloudCell 3Create hypertableCell 4Insert 7,200+ recordsCell 5Create continuous aggregatesCell 6Enable compressionCell 7EXPLAIN ANALYSECell 8PL/pgSQL anomaly detectionCell 9Pandas analytics summary
Key Concepts Demonstrated

Hypertables: TimescaleDB core time-series optimization
Continuous Aggregates: Pre-computed materialized views
Compression: Automatic chunk compression after 7 days
PL/pgSQL: Custom anomaly detection stored function
EXPLAIN ANALYSE: Query execution plan analysis

Author
Chunduru Sree Veda

GitHub: github.com/Ch-vveda2004
Built as part of Tiger Data Database Support Engineer preparation


