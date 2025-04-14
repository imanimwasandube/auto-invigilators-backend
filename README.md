# Invigilation Assignment System

A FastAPI-based system for automatically assigning invigilators and venues to exams.

## Features

- Upload a DOCX file with exam schedules (without invigilators and venues)
- Input available invigilators and venues
- Automatically assigns invigilators and venues ensuring no invigilator is overloaded
- Generates a PDF with the complete invigilation schedule
- Handles multiple tables and pages in DOCX files
- Sorts entries by date and time

## Requirements

- Python 3.6+
- FastAPI
- Uvicorn
- Python-multipart
- Python-docx
- PyPDF2
- ReportLab

## Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/auto-invigilators.git
cd auto-invigilators
```

2. Create a virtual environment:
```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. Install the required packages:
```bash
pip install -r requirements.txt
```

## Usage

### Web Interface

1. Start the server:
```bash
python run.py
```

2. Open your browser and go to http://localhost:8000

3. Upload your DOCX file, enter the available invigilators and venues, and click "Generate Invigilation Schedule"

4. The system will automatically generate and download a PDF with the assigned invigilators and venues

### API Usage

The system can also be used programmatically via its API.

#### API Endpoints

- `GET /` - Returns the HTML frontend
- `POST /process` - Processes a DOCX file and returns a PDF with assigned invigilators and venues

#### Using the API with curl

```bash
curl -X POST \
  http://localhost:8000/process \
  -H "Content-Type: multipart/form-data" \
  -F "docx_file=@example_files/2023_2024 Invigilation.docx" \
  -F "invigilators=Dr. John Doe, Dr. Jane Smith, Prof. Alan Turing" \
  -F "venues=D01, B310, B305, B307, B302" \
  --output invigilator_schedule.pdf
```

#### Using the API with Python

```python
import requests

url = "http://localhost:8000/process"

files = {
    "docx_file": open("example_files/2023_2024 Invigilation.docx", "rb")
}

data = {
    "invigilators": "Dr. John Doe, Dr. Jane Smith, Prof. Alan Turing",
    "venues": "D01, B310, B305, B307, B302"
}

response = requests.post(url, files=files, data=data)

if response.status_code == 200:
    with open("invigilator_schedule.pdf", "wb") as f:
        f.write(response.content)
    print("PDF generated successfully")
else:
    print(f"Error: {response.json()['detail']}")
```

#### API Documentation

FastAPI automatically generates interactive API documentation at:
- http://localhost:8000/docs (Swagger UI)
- http://localhost:8000/redoc (ReDoc)

You can use these interfaces to explore and test the API directly in your browser.

## Input Format

- **DOCX File**: Should contain a table with exam schedule (day, time, course)
- **Invigilators**: Comma-separated list of names (e.g., "Dr. John Doe, Dr. Jane Smith")
- **Venues**: Comma-separated list of venue names (e.g., "D01, B310, B305")

## Assignment Logic

- Each exam is assigned two invigilators
- Invigilators are assigned to balance the workload (those with fewer assignments are prioritized)
- Venues are assigned to balance usage (venues with fewer assignments are prioritized)
- The system ensures all requirements are met while balancing the load

### Handling Excess Resources

When there are more invigilators or venues than needed:

- **Excess Invigilators**: The system only assigns two invigilators per exam. If there are more invigilators than needed (2 × number of exams), some may not be assigned to any exam. The system prioritizes fair workload distribution.

- **Excess Venues**: Only one venue is assigned per exam. If there are more venues than the total number of exams, some venues will remain unused. The system tries to balance venue usage.

- **Priority System**: Both invigilators and venues are assigned based on current workload - those with fewer assignments are prioritized for new assignments, ensuring balanced distribution.

## Project Structure

```
auto-invigilators/
├── app/                        # Main application code
│   ├── utils/                 # Utility modules
│   │   ├── docx_processor.py  # DOCX parsing logic
│   │   └── pdf_generator.py   # PDF generation logic
│   ├── templates/             # HTML templates
│   ├── static/                # Static files (CSS, JS)
│   └── main.py                # FastAPI application
├── example_files/             # Example DOCX and PDF files
├── uploads/                   # Temporary upload directory
├── results/                   # Generated PDF results
├── requirements.txt           # Dependencies
├── run.py                     # Application entry point
└── README.md                  # This file
```

## License

MIT 