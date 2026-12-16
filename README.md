# Automating Python Projects with Pip, PyPI & Scripting

A Python automation script that generates timestamped daily log files and fetches external API data using the `requests` library.

## Features

- **Log Generation (`generate_log`)**: Validates input data, creates a dated log file (`log_YYYYMMDD.txt`), writes each log entry on a new line, and returns the generated filename.
- **API Integration (`fetch_data`)**: Uses `requests` to retrieve external data and handle HTTP responses cleanly.

## Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
   cd <repository-folder>
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Usage

Run the main script to generate a log file and fetch sample data:

```bash
python3 generate_log.py
```

## Running Tests

To run the automated test suite:

```bash
pytest
```