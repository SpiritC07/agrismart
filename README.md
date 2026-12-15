# AgriSmart — browser dashboard (expanded demo dataset)

## Run
1. Extract this ZIP.
2. Open the `agrismart_simple` folder in VS Code.
3. Install the Live Server extension by Ritwick Dey.
4. Right-click `web/index.html` and choose **Open with Live Server**.
5. Keep `web` and `data` as sibling folders.

## Interactive behaviour
- Interpolation method changes the suggested configuration and itemized hardware plan.
- Soil type filters the dataset KPIs, chart and recent observation table.
- The expanded dataset contains 2,500 synthetic demo rows derived from the supplied 100 historical rows.
- The untouched original input is preserved as `data/agriculture_original_100.csv`.

## Important data integrity note
The expanded rows are NOT 2,500 new field measurements. They are synthetic UI/demo records generated from the original sensor rows with small bounded variations. Soil labels are randomly assigned for demonstrating filters and are not verified soil tests. Do not use these expanded records for scientific conclusions, model training, agronomic decisions or claims about field performance. Use the original 100 rows for source-backed analysis and validate soil types through field sampling.

## Hardware and pricing
The hardware plan retains the source project's ESP32, capacitive or FDR/TDR moisture probes, LoRa SX1276, BME280, DS18B20, flow meter, pressure sensor, normally-closed 12 V valves, solar option and IP65 enclosure. Additional listed wiring/regulation parts are planning assumptions. Pump and drip-line/filter entries are optional and are not specified as mandatory components in the source project. All item prices are broad indicative planning ranges in INR, not live supplier quotations. The original project reference budgets remain visible; check current quotations and electrical/hydraulic requirements before procurement.

## Limitations
- Browser-only; no C++ server or compiler is required.
- No live ESP32/MQTT connection and no pump/valve actuation.
- Method-to-hardware mappings are engineering suggestions, not experimentally validated optima.
- Research percentages shown are retained from the original dashboard and are not prototype test results or guaranteed savings.
- Chart.js is loaded from a CDN, so the chart requires internet access. Other dashboard functions run locally through Live Server.
