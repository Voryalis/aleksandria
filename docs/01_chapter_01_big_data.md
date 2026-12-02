# Chapter 01: Big Data (Pages 4–12)

## 1.1 Introduction to Big Data & the Five Vs (Page 4)
- **Scenario Context:** Daru receives digit scans, sensor readings, and log files, and must assess what arrives, whether it is trustworthy, and what decision it supports before building a model.
- **Definition:** Big Data refers to data whose scale, speed, or complexity requires specialised ways to collect, store, process, or analyse it.
- **The Five Vs Framework:**
  - **Volume** (*How much data is there?*): Millions of archived scans require substantial storage and processing time.
  - **Velocity** (*How quickly does it arrive or need action?*): Clipped-image alerts are needed while the parcel is still at the scanner.
  - **Variety** (*What forms does it take?*): Images, label tables, and device logs require different handling.
  - **Veracity** (*Can we trust it?*): A well-formed row can still contain an incorrect digit label.
  - **Value** (*What useful decision does it support?*): Early detection of clipped scans enables staff to rescan parcels in time.
- **Data Formats:**
  - *Structured data:* Fixed schema (e.g., table with scan ID, writer ID, checked label).
  - *Semi-structured data:* Keys or tags with flexible record shapes (e.g., JSON logs with optional error fields).
  - *Unstructured data:* Meaning encoded in raw pixels or audio samples (e.g., scan images), even if associated metadata is structured.
- **Quick Check:** A service with ample storage that falls behind new readings faces pressure on **Velocity**.
- **Source:** IBM, *What is Big Data?*

## 1.2 Big Data Technologies (Page 5)
- **Core Premise:** No single product solves all five Vs; tools are chosen for the specific job of storing, processing, streaming, or serving.
- **Technology Landscape:**
  - *Store very large files:* Distributed file system (HDFS, cloud object storage) splits files into blocks and replicates copies across machines.
  - *Store flexible, fast-changing records:* NoSQL databases (Redis, MongoDB, Cassandra, Neo4j) using key-value, document, wide-column, or graph models for JSON device logs.
  - *Answer reporting questions:* Data warehouse (BigQuery, Snowflake, Amazon Redshift) using cleaned, structured tables and *schema on write* (e.g., clip rate by scanner and day).
  - *Keep raw data in any format:* Data lake (object storage with open formats like Parquet) using *schema on read* for raw images, logs, and operator notes.
  - *Process huge data in parallel:* Distributed batch/parallel engines (Hadoop MapReduce, Apache Spark) splitting work across machines (e.g., nightly scan summaries).
  - *React to events as they arrive:* Event streaming (Apache Kafka, Apache Flink) publishing events to a log for continuous consumption (e.g., live clip alerts).
  - *Rent capacity:* Cloud computing (AWS, Microsoft Azure, Google Cloud) for elastic storage and compute scaling.
- **Three Key Ideas:**
  1. *Scale out:* Add many ordinary machines instead of one large machine, accepting coordination overhead (replicas, failures, stragglers).
  2. *Match the store to the question:* Warehouses answer known reporting questions; lakes preserve raw options but require documentation to avoid becoming a "data swamp".
  3. *Tools change, jobs stay:* Identify the job (store, process, stream, serve) before selecting a tool.
- **Quick Check:** Keeping every raw scan image in its original format for later reprocessing fits a **data lake**.
- **Sources:** Apache Hadoop HDFS, Apache Spark, Apache Kafka.

## 1.3 Preparing the Scan Archive (Page 6)
- **Preparation Checklist (before data splitting):**
  - *Validate:* Check type, range, and shape rules (label is integer `0–9`; scan is `28 × 28` pixels).
  - *Clean:* Resolve or flag duplicates, missing values, and errors (keep one exact copy; check missing labels against originals or hold for review).
  - *Transform:* Convert valid records to required representation (divide 8-bit pixel values by `255` to scale to `[0, 1]`).
  - *Document:* Log scan ID, checks performed, and rescan/exclusion decisions.
- **Validation vs. Verification:** Automated validation catches out-of-range values (e.g., label `12`), whereas verifying that a plausible `5` is actually a `5` requires checking the source image. Clipped images should be rescanned rather than padded with empty pixels, which alters digit shape.
- **Processing Mode Alignment:**
  - *Batch processing:* Scheduled jobs over grouped records (e.g., yesterday's scan summary).
  - *Stream processing:* Continuous handling of arriving events (e.g., immediate clip alerts).
- **Quick Check:** Duplicate scan IDs with identical pixels and labels require keeping **one copy**; near-identical scans must be grouped into the same split to prevent data leakage.
- **Practice Link:** Activity A.

## 1.4 Pipelines and Analytics (Page 7)
- **Five-Stage Pipeline:**
  1. *01 Ingest:* Collect scans, events, and logs.
  2. *02 Store:* Keep raw and prepared data.
  3. *03 Process:* Validate, clean, and transform.
  4. *04 Analyse:* Summarise, model, and test.
  5. *05 Serve:* Dashboards, alerts, and reports.
- **ETL vs. ELT:**
  - *ETL (Extract, Transform, Load):* Cleans and reshapes records before storage (warehouse pattern).
  - *ELT (Extract, Load, Transform):* Lands raw data first and transforms inside the platform as needed.
  - *Lab Hybrid Approach:* Validated rows enter the training table while untouched originals remain in the archive for reprocessing.
- **Batch vs. Stream Comparison:**
  - *Batch:* Large stored sets on a schedule; minutes-to-hours delay; suited for reports, audits, retraining; main risk is late results.
  - *Stream:* Events one by one or in small windows; milliseconds-to-seconds delay; suited for alerts, fraud checks, live monitoring; main risk is late, duplicate, or out-of-order events.
  - *Combined Architecture:* Stream raises urgent alerts; nightly batch recomputes accurate totals after late events arrive.
- **Pipeline Monitoring Dimensions:**
  - *Freshness:* Did data arrive on time?
  - *Completeness:* Is row count near usual volume with key fields populated?
  - *Validity:* Do types, ranges, and shapes conform to rules?
  - *Drift:* Has a source changed format, units, or typical values?
- **Quick Check:** Zero rows loaded from scanner C without an error message is caught by a **completeness** check.

## 1.5 Reading the Evidence & Handling Personal Information (Page 8)
- **Representativeness:** Collect across diverse writers, writing styles, and scan conditions; hold out entire writers when evaluating generalisation to new people.
- **Four Types of Analysis:**
  - *Descriptive ("What happened?"):* Daily clipped-scan counts.
  - *Diagnostic ("Why might it have happened?"):* Checking whether a spike followed a scanner-setting change.
  - *Predictive ("What is likely next?"):* Identifying scans likely to need rescanning.
  - *Prescriptive ("What should we do?"):* Prioritising which cases staff review first given limited time.
- **Charting Guidance:** Use line charts for time-ordered data and bar charts to compare counts; label axes and units; compare rates (not raw counts) when group sizes differ.
- **Handling Personal Information:**
  - Collect only task-necessary fields (*data minimisation*); replace names with writer IDs in training tables.
  - Restrict access to raw scans, document retention periods, and apply encryption and access controls.
- **Quick Check:** Scanner A clipping 4/20 images (`20%`) vs. Scanner B clipping 8/100 (`8%`) shows why **rates** reverse the impression given by raw counts.
- **Source:** NIST AI Risk Management Framework.

## 1.6 Analysis and Visualisation (Page 9)
- **Summary Measures Before Plotting:**
  - *Mean:* Sum divided by count (sensitive to extreme outliers).
  - *Median:* Middle value when sorted (resistant to outliers, hides extremes).
  - *Rate or share:* Count divided by total (essential for unequal group sizes).
  - *Correlation:* Strength/direction of co-movement from `−1` to `+1` (does not imply causation).
  - *Worked Example:* Parcel wait times `2, 3, 3, 4, 48` s yield mean `12 s` vs. median `3 s`; report both and investigate the `48 s` outlier.
- **Chart Selection Guide:**
  - Change over time → *Line chart* (clip rate per day).
  - Group comparison → *Bar chart* (clip rate by scanner).
  - Value distribution → *Histogram* (scan handling times).
  - Relationship between two variables → *Scatter plot* (image darkness vs. misread rate).
  - Two-category combination → *Heatmap* (confusion matrix).
  - Live monitoring → *Dashboard* (live alerts and rescan queue).
- **Charts That Mislead:**
  - Bar charts with non-zero baselines.
  - Raw count comparisons across unequal group sizes.
  - Cherry-picked time windows or missing units, labels, and sources.
  - Summary statistics hiding distribution shape (*Anscombe's quartet*, 1973).
- **Quick Check:** A bar chart comparing `96` and `99` rescans with a vertical axis starting at `95` visually exaggerates a `~3%` difference into a `4×` height difference.
- **Common Tools:** Spreadsheets, Python (`pandas`, `matplotlib`), R, Tableau, Power BI.

## 1.7 Big Data Use Cases (Page 10)
- **Cross-Sector Comparison:**
  - *Healthcare:* Medical images, patient records, wearables → Variety, Veracity → Earlier detection & treatment planning → Risk: sensitive personal data, wrong/missing labels.
  - *Finance:* Card payments, account logs → Velocity, Volume → Real-time fraud flagging → Risk: false alarms blocking customers vs. missed fraud losses.
  - *Retail & Media:* Purchases, clicks, viewing history → Volume, Variety → Recommendations, demand forecasts → Risk: intrusive profiling, feedback loops.
  - *Transport & Logistics:* GPS traces, sensor/scan events → Velocity, Variety → Route planning, delay prediction, parcel routing → Risk: sensor gaps, late/out-of-order events.
  - *Cities & Utilities:* Traffic sensors, smart meters, open data → Volume, Veracity → Congestion control, energy demand planning → Risk: surveillance concerns, coverage gaps.
- **Framework for Reading a Use Case:** Decision supported, hardest V (batch vs. stream), analysis type, and cost of errors.
- **Worked Example (Card Payment):** Sub-second approval requires stream processing for Velocity; uncertain scores trigger secondary verification (analogous to the lab's `< 0.80` probability escalation rule).
- **Quick Check:** A hospital worrying about incorrect diagnosis labels faces pressure primarily on **Veracity**.
- **Further Reading:** IBM, *What is Big Data?*

## 1.8 Ethics and Privacy (Page 11)
- **Six Privacy Principles (with Lab Practice):**
  1. *Lawful, fair, transparent:* Legal basis (e.g., consent) and clear notice to writers.
  2. *Purpose limitation:* Scans used only for digit classification, not writer tracking.
  3. *Data minimisation:* Writer IDs replace full names.
  4. *Accuracy:* Labels verified against original scans.
  5. *Storage limitation:* Documented retention period and deletion policy.
  6. *Security and accountability:* Restricted access to originals and audit logs.
- **Pseudonymisation vs. Anonymisation:**
  - *Pseudonymisation:* Replaces direct identifiers with codes; re-identification remains possible via key tables or combined attributes, so data remain personal data.
  - *Anonymisation:* Permanently removes re-identification possibility; difficult to achieve because combined fields (postcode, birth year, handwriting style) can single out individuals.
- **Fairness and Accountability:**
  - Look for bias at the source (unrepresentative samples, wrong labels, historical patterns).
  - Disaggregate metrics by group (`96%` overall can mask `98%` vs. `91%` across groups).
  - Document system scope, data, and limitations.
  - Maintain human-in-the-loop review with authority to override uncertain or consequential decisions.
- **Regulatory Context:** EU GDPR (Regulation (EU) 2016/679) grants access, correction, and erasure rights (noted as educational context, not legal advice).
- **Quick Check:** Replacing names with codes backed by a separate mapping file is **pseudonymisation**, not anonymisation.
- **Sources:** GDPR (Regulation (EU) 2016/679), NIST AI Risk Management Framework.

## 1.9 Chapter Summary (Page 12)
- **Synthesis:** Establishes why data scale, arrival rate, format, trustworthiness, and usefulness must be addressed before modelling.
- **Key Takeaways:**
  - Dataset quality requires label, format, image-quality, and duplicate checks.
  - Tool selection follows job requirements (warehouse for structured reporting, lake for raw multi-format storage).
  - Batch and stream processing complement each other under active pipeline monitoring.
  - Summary measures and charts require baseline, rate, and distribution checks.
  - Every use case balances the hardest V against error costs.
  - Personal data must be minimised, protected, and evaluated across groups.
  - Representative writer/condition coverage provides the evidence base for Chapters 2–4.
