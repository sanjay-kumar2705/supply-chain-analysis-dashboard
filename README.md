<h1 align="center">Supply Chain Delivery Performance Analysis</h1>
<p align="center">Late deliveries and profitability analysis using Python, machine learning and Power BI.</p>

<h2>Objectives</h2>
<ul>
  <li>Measure delivery performance by region, shipping mode, segment and time</li>
  <li>Examine how delays relate to order profit</li>
  <li>Find the main drivers of late deliveries</li>
  <li>Predict which orders are at risk of arriving late</li>
</ul>

<h2>Dataset</h2>
<ul>
  <li>DataCo Supply Chain dataset: 180,519 rows, 53 columns</li>
  <li>Orders from January 2015 to January 2018</li>
  <li>Cleaned data: 172,765 rows (canceled shipments removed), 27 columns</li>
  <li>Each row is an order item</li>
</ul>

<h2>Tools</h2>
<ul>
  <li>Python: pandas, NumPy, Matplotlib, Seaborn</li>
  <li>Machine learning: scikit-learn, imbalanced-learn (SMOTE)</li>
  <li>Power BI for the dashboard</li>
</ul>

<h2>Workflow</h2>
<ul>
  <li>Cleaned the data and removed personal and unused columns</li>
  <li>Added delay, processing time, order date and profitability features</li>
  <li>Explored profitability, bottlenecks, root causes and time trends</li>
  <li>Trained a Random Forest classifier to predict late delivery risk</li>
  <li>Built an interactive Power BI dashboard</li>
</ul>

<h2>Key Findings</h2>
<ul>
  <li>57.3% of order items are flagged as late delivery risk</li>
  <li>First Class (100%) and Second Class (79.8%) have far higher late rates than Standard Class (39.8%)</li>
  <li>Total sales of about $35.2M and net profit of about $3.8M</li>
  <li>18.7% of order items made a loss</li>
  <li>Average profit per item stays fairly similar across delay durations (about $20 to $23)</li>
</ul>

<h2>Model Performance (Random Forest, test set)</h2>
<table>
  <tr><th>Accuracy</th><th>Precision (late)</th><th>Recall (late)</th><th>F1 (late)</th></tr>
  <tr><td>74%</td><td>79%</td><td>75%</td><td>77%</td></tr>
</table>

<h2>Dashboard</h2>
<ul>
  <li>KPIs: sales, profit, margin, orders, late delivery rate, shipping days, loss rate</li>
  <li>Charts: monthly trend, delivery status, region, shipping mode, department</li>
  <li>Filters: year, region, department, segment, shipping mode, delivery status</li>
</ul>

<h2>Recommendations</h2>
<ul>
  <li>Review the delivery promises for First Class and Second Class shipping</li>
  <li>Use the model to flag high-risk orders before they ship</li>
  <li>Investigate loss-making items by product, region and discount</li>
</ul>

<h2>How to Run</h2>
<ol>
  <li>Clone this repository.</li>
  <li>Download <code>DataCoSupplyChainDataset.csv</code> (not included because of its size) and place it in the project folder.</li>
  <li>Install the libraries: <code>pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn jupyter</code></li>
  <li>Run <code>Supply_Chain_Analysis.ipynb</code>.</li>
  <li>Open <code>Supply_Chain_Dashboard.pbix</code> in Power BI Desktop.</li>
</ol>

<h2>Files</h2>
<ul>
  <li><code>Supply_Chain_Analysis.ipynb</code>: cleaning, analysis and model</li>
  <li><code>Supply_Chain_Dashboard.pbix</code>: Power BI dashboard</li>
  <li><code>README.md</code>: project overview</li>
</ul>
