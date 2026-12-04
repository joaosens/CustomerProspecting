# Lead Prospecting & Domain Enrichment Pipeline

## Overview
An automated B2B lead generation and intelligence enrichment pipeline designed to extract local professional profiles via Google Places API (leveraged via Serper.dev), cross-validate online presence, and evaluate digital maturity through WHOIS registry querying. The tool filters social aggregation platforms from sovereign domains, calculating domain age and rating statistics to score commercial lead qualification viability.

## Tech Stack
- **Runtime:** Python 3.10+
- **HTTP Client:** `requests`
- **OSINT & Network Protocols:** `python-whois`
- **External APIs:** Serper.dev Places API (Google Maps Scraping & Search Engine API)
- **Environment & Configuration:** `python-dotenv`
- **Data Storage:** Standardized RFC 4180 CSV with Excel-compatible UTF-8 BOM encoding

## Architecture & Features

### 1. Data Ingestion & Place Discovery
- Queries Serper.dev Places API endpoint with parameterized location and commercial niche keywords.
- Extracts high-value merchant parameters: business name, formatted address, telephone, ratings, aggregate review counts, and listed website URLs.

### 2. URL Sanitization & Domain Parsing
- Sanitizes URL payloads, removing protocol prefixes (`http://`, `https://`), subdomains (`www`), and routing paths.
- Categorizes URLs against known platform hubs (e.g., Doctoralia, Instagram, Linktree, Dietbox) to differentiate between sovereign web assets and third-party hosted profiles.

### 3. WHOIS Domain Maturity Assessment
- Performs automated WHOIS queries on extracted first-party domains.
- Normalizes WHOIS creation timestamps across varying registrar schemas.
- Calculates asset age in years/months to infer technical and commercial maturity.

### 4. Lead Scoring & Qualification Logic
- Classifies leads into commercial buckets (e.g., Unclaimed Web Asset, High-Intent Third-Party Dependent, Established Legacy Domain).
- Provides sales teams with context for outbound cold outreach (e.g., selling custom web engineering vs. search engine optimization services).

### 5. Fault-Tolerant File Handling
- Pre-allocates and initializes the CSV schema using UTF-8-SIG to ensure seamless opening within spreadsheet engines (e.g., Microsoft Excel).
- Handles Windows/POSIX permission locks proactively.

## Getting Started

### Prerequisites
- Python 3.10 or higher installed.
- An active API key from [Serper.dev](https://serper.dev).

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/customer-prospecting.git
   cd customer-prospecting
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install requests python-whois python-dotenv
   ```

4. Configure environment variables in a `.env` file at the root directory:
   ```env
   API_KEY=your_serper_api_key_here
   ```

### Usage
Run the extraction script:
```bash
python prospect.py
```
Output data will be generated in the root directory under `leads_<query>_completo.csv`.