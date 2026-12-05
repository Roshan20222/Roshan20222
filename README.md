<h1>Roshan Pandey</h1><p><strong>Data engineering and analytics</strong> · Kathmandu, Nepal</p><p>I’m an engineering student looking for my first data engineering or analyst role. My recent work ranges from reconciling stock holdings against bank statements to finding gaps in Nepali-language research datasets.</p><p>
  <a href="https://roshan20222.github.io/roshan-pandey-portfolio/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/roshan-pandey24/">LinkedIn</a> ·
  <a href="mailto:pandeyroshan2021@outlook.com">Email me</a>
</p><h2>Stock Portfolio Analytics</h2><p>Given two consecutive bank statements, what changed in a portfolio, and do the numbers still match the bank’s records? I built a pipeline in <strong>SQL, Python, dbt Core, and DuckDB</strong> to answer both questions.</p><ul>
  <li><strong>Model the holdings.</strong> I combined CSV statements and JSON updates into holdings by account and security, with separate tables for securities and currencies.</li>
  <li><strong>Reconstruct portfolio history.</strong> I compared share quantities across statements to infer purchases, sales, and closed positions. Reprocessing an unchanged statement added zero duplicate history rows.</li>
  <li><strong>Reconcile the report.</strong> I calculated unrealized gains for each holding and checked dates, costs, and market values against the source statement. The report keeps CAD and USD gains separate.</li>
  <li><strong>Test each build.</strong> GitHub Actions runs the build and 50 data quality tests, including checks for duplicate holdings, missing reference data, and discrepancies in report totals.</li>
</ul><h2>E-Commerce Admin Dashboard</h2><p>I built a sales dashboard with interactive charts and tools for managing orders and products. Admins, editors, and viewers have different permissions. The app uses React, TypeScript, Firebase, and Recharts. <a href="https://roshan20222.github.io/ecommerce-admin-dashboard/">Explore the live dashboard →</a></p><h2>Research experience</h2><h3>NLP Research Intern · NAAMII</h3>
<p><em>Nepal Applied Mathematics and Informatics Institute · January–April 2025</em></p>
<p>I curated Nepali-language datasets for sentiment analysis, speech synthesis, and machine translation. I worked with researchers to document gaps in coverage and proposed benchmarks for evaluating low-resource language models.</p><h3>Undergraduate Researcher · Kathmandu Engineering College</h3>
<p><em>Tribhuvan University · January 2024–December 2025</em></p>
<p>I built the image pipeline for a robotic sorting system. I collected images, annotated them in CVAT, augmented the dataset, trained a YOLO object detector, and integrated detection on a Raspberry Pi.</p><h2>Technical skills</h2><ul>
  <li><strong>Data engineering:</strong> SQL, Python, dbt Core, DuckDB, PostgreSQL, MySQL, dimensional modeling, incremental loads, and snapshots</li>
  <li><strong>Data quality and automation:</strong> reconciliation, data testing, Git, and GitHub Actions</li>
  <li><strong>Analysis and reporting:</strong> pandas, NumPy, Jupyter, Matplotlib, Power BI, exploratory data analysis, and visualization</li>
</ul><h2>Education</h2><p><strong>Bachelor of Electronics, Communication and Information Engineering</strong><br>
Kathmandu Engineering College, Institute of Engineering, Tribhuvan University<br>
Expected February 2027</p>
