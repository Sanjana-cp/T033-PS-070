# Hostel Room Allotment and Mess Billing Engine

**Team T033 | Problem Statement PS-070**

## Overview

The Hostel Room Allotment and Mess Billing Engine is a command-driven Python application that automates hostel room allocation, room management, mess billing, payment tracking, and student settlements.

## Key Features

- Priority-based hostel room allotment
- Room allocation with reservation and eligibility rules
- Room changes, temporary vacancies, and waitlist management
- Security deposit and rent calculations
- Monthly mess billing, leave rebates, and guest meal charges
- Due tracking and late payment penalties
- Student vacating and deposit settlement
- CSV-based input and report generation

## Tech Stack

- Python 3.10+
- CSV
- Python Standard Library
- Git and GitHub

## Project Structure

```text
T033-PS-070/
├── main.py
├── command_processor.py
├── load_sample.py
├── reporting_engine.py
├── models/
├── engines/
├── utils/
├── csv_io/
├── commands/
├── tests/
├── docs/
├── data/
│   ├── input/
│   └── output/
└── requirements.txt
```

## Getting Started

1. Clone the repository.
2. Install the dependencies:

```bash
pip install -r requirements.txt
```

3. Run the application:

```bash
python main.py
```

## Input Data

The application uses CSV files for student applications, hostel details, room information, and other required records. Commands are supplied through the command input file.

## Generated Reports

The application generates the following reports in `data/output/`:

- `allotment.csv`
- `bills.csv`
- `dues.csv`
- `occupancy.csv`
- `settlements.csv`

## Project Documentation

[View Design Document and Demo Video](https://drive.google.com/drive/folders/1G2A_AqjmDScRJIZv0_M5uI5e5GTsKyPp?usp=drive_link)

## Team

**Team T033**
**Problem Statement: PS-070**

