# Hi, I'm Fatima Shiraz 👋

**Student in Kuala Lumpur, Malaysia. Open to internships in data, automation and software.**

I like turning repetitive work into small, tested tools: reading data from websites and PDFs, cleaning messy spreadsheets, building dashboards and connecting apps with n8n.

- 🛠️ I work mostly with **Python, Pandas, n8n, Power BI and Excel**
- 🔍 I check results with a second script or known answers, and I write the limits and mistakes in each README
- 🤖 In my AI projects, the AI reads and writes text, and plain code does the maths and the checks
- 📫 fatimashiraz53@gmail.com · [LinkedIn](https://www.linkedin.com/in/fatima-shiraz-703632300/)

## Projects

| Project | What it does | Tech |
|---|---|---|
| [Support Ticket Router](https://github.com/FatimaShiraz05/support-ticket-router) · [**live demo**](https://fatima-ticket-router.streamlit.app) | Sends a bank customer's message to the right team, flags urgent cases and asks a person when it is not sure. On 3,080 test messages it routed 95% on its own, and 99% of those reached the right team | Python · scikit-learn · ONNX embeddings · Streamlit |
| [Ask Your Data](https://github.com/FatimaShiraz05/ask-your-data-sql) · [**live demo**](https://fatima-ask-your-data.streamlit.app) | Questions about a shop in plain English. A local AI model writes the SQL, code checks it, and the database does the maths. 25 of 27 answers were right, and it said "Not sure" to 3 questions | Python · SQL · Ollama · Streamlit |
| [KL Grocery Price Tracker](https://github.com/FatimaShiraz05/kl-price-tracker) · [**live demo**](https://kl-price-tracker.streamlit.app) | Uses official PriceCatcher data (363k price records, 180 KL shops) to show which grocery prices are rising and which shops are cheapest. Produces an Excel report and a Streamlit dashboard, with every number checked by an independent script | Python · Pandas · Streamlit · Open data |
| [Power BI Branch Sales](https://github.com/FatimaShiraz05/powerbi-branch-sales) | One-page dashboard for a shop with three branches: sales, targets, growth and the branch that needs attention. 40 results checked against a separate Python calculation | Power BI · DAX · Power Query |
| [Multi-Store Sales Report](https://github.com/FatimaShiraz05/multistore-sales-report) · [**live demo**](https://multistore-sales-report.streamlit.app) | Combines Shopify, Daraz and WooCommerce exports into one clean Excel report with KPIs and charts. Every row it cannot trust is listed with the file, row number and reason | Python · Pandas · XlsxWriter |
| [Quotes & Authors Scraper](https://github.com/FatimaShiraz05/quotes-scraper) · [**live demo**](https://fatima-quotes-scraper.streamlit.app) | Scrapes a practice site politely (pagination + detail pages) and delivers a styled multi-sheet Excel file plus CSV/JSON | Python · Requests · BeautifulSoup · Pandas |
| [Customer Review Triage](https://github.com/FatimaShiraz05/ollama-n8n-review-triage) · [**live demo**](https://fatimashiraz05.github.io/ollama-n8n-review-triage/) | n8n workflow that sends each customer review to a local AI model and returns sentiment, category, urgency and a reply draft. Runs on a laptop CPU, with no API cost, and customer data stays on the machine | n8n · Ollama · Gemma 3 |
| [Invoice and SST Checker](https://github.com/FatimaShiraz05/invoice-sst-checker) · [**live demo**](https://invoice-sst-checker.streamlit.app) | Reads PDF invoices into one Excel file and finds wrong sums, wrong Malaysian SST and invoices sent twice, before they are paid | Python · pdfplumber · Pandas · Streamlit |
| [Pharmacy Expiry Alert](https://github.com/FatimaShiraz05/pharmacy-expiry-alert) | Reads a pharmacy's stock list and makes an Excel report of expired and soon-to-expire batches, the money at risk and which batch to sell first. Rows it cannot trust are listed with the reason | Python · Pandas · openpyxl |
| [Tuition Fees & Attendance Check](https://github.com/FatimaShiraz05/tuition-fees-attendance-sql) | Monthly check for a tuition centre: who has not paid, who paid too much and who keeps missing class, with a follow-up list. The maths is in plain SQL, money is kept in sen so totals are exact | SQL · SQLite · Python |
| [Workshop Service Reminder](https://github.com/FatimaShiraz05/workshop-service-reminder) · [**live demo**](https://fatimashiraz05.github.io/workshop-service-reminder/) | One offline page for a car workshop: paste the service records and see which cars are overdue or due soon by date or mileage, with reminder text to copy. Nothing is uploaded | JavaScript · HTML · CSS |
| [Lead Qualifier](https://github.com/FatimaShiraz05/n8n-lead-qualifier) · [**live demo**](https://fatimashiraz05.github.io/n8n-lead-qualifier/) | n8n workflow that sorts contact-form messages into hot, warm, cold and junk, with the reasons and a reply draft to check | n8n · Ollama · Prompt Engineering · JavaScript |
| [Store Policy Chatbot](https://github.com/FatimaShiraz05/store-policy-chatbot) · [**live demo**](https://store-policy-chatbot.streamlit.app) | Understands questions in English, Malay and Roman Urdu and answers only from the shop's own policies, with the source. Says "I don't know" instead of guessing | Python · Streamlit |
| [csvclean](https://github.com/FatimaShiraz05/csvclean-cpp) | Command-line tool that removes duplicates and broken rows from big CSV files and reports every removed row. 1 million rows in 1.6 seconds on a laptop | C++17 · CMake |
| [Clinic no-show report](https://github.com/FatimaShiraz05/clinic-no-show-report) | Python tool that reads a clinic appointment CSV and makes a 6-sheet Excel report of no-show rate and fees lost by doctor and weekday, repeat no-show patients and a call list of upcoming bookings | Python |
| [Restaurant stock and waste check](https://github.com/FatimaShiraz05/restaurant-stock-waste-sql) | SQLite and SQL tool that reads ingredients, purchases, recipes, sales, waste and a stock count for one week and shows expected vs counted stock, waste cost and missing stock cost per ingredient | Python · SQL |
| [Tenancy renewal and rent tracker page](https://github.com/FatimaShiraz05/tenancy-renewal-tracker) · [**live demo**](https://fatimashiraz05.github.io/tenancy-renewal-tracker/) | One-file offline web page where a property agent pastes tenancy and payment CSVs and sees tenancies ending soon, rent in arrears and reminder text to copy | JavaScript · HTML · CSS |
| [Laundry uncollected orders n8n workflow](https://github.com/FatimaShiraz05/laundry-uncollected-n8n) | n8n workflow for a laundry shop that reads the order list every morning and writes a CSV of orders ready but not collected, with storage fee, amount to collect and reminder text; the same code also runs with node | - |
| [Construction cost vs budget Excel](https://github.com/FatimaShiraz05/construction-cost-budget) | Python tool that reads a renovation job's budget and cost CSVs and makes an Excel workbook with live SUMIFS formulas showing paid, invoiced, PO, forecast and remaining per work item, with OVER and WATCH flags | Python |
| [AWS staff claims pipeline](https://github.com/FatimaShiraz05/aws-staff-claims-pipeline) | Serverless AWS pipeline (S3, Lambda, DynamoDB, SAM template) that checks staff claims CSVs against a company policy, saves each claim once and writes a report back to S3 | Python |
| [Dynamics 365 lead sync](https://github.com/FatimaShiraz05/dynamics365-lead-sync) | Python tool that cleans website enquiries (email, Malaysian mobile, dates, duplicates) and creates or updates leads in Dynamics 365 through the Dataverse Web API with OAuth, retries and a dry run | Python |
| [n8n overdue invoice chaser](https://github.com/FatimaShiraz05/n8n-invoice-chaser) | 9-node n8n workflow that every weekday sends each customer one reminder email for all unpaid invoices (soon, first, second, final), marks them only after sending, and saves a summary for the accounts team | - |
| [Power Automate Desktop sales merge](https://github.com/FatimaShiraz05/pad-sales-merge) | Power Automate Desktop flow that reads each branch's daily sales CSV from an inbox folder, counts receipts and totals sales per branch and for the chain, writes one summary.csv and moves each file to done so nothing is counted twice | Python |

## Skills

**Main:** Python · Web Scraping · Data Extraction · Pandas · Data Analysis · Microsoft Excel · Process Automation · n8n · Power BI · Streamlit · Prompt Engineering · Microsoft Dynamics 365 · Copilot Studio

**Also:** C++ · SDLC · Power Automate · Firebase · Figma · Android Studio

---
Demo projects use fictional sample data. Two use open data: KL Grocery Price Tracker (data.gov.my) and Support Ticket Router (Banking77).
