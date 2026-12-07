# ST7082CEM-Labs

Practice projects from class for **ST7082CEM Big Data Management and Data Visualisation**, built with PySpark and Jupyter.

Datasets are in `Dataset/`

## Requirements

- Python 3.13
- Java 17 (needed by Spark; set `JAVA_HOME`)

## Setup

```bash
git clone https://github.com/unikrzk911/ST7082CEM-Labs.git ST7082CEM-Labs
cd ST7082CEM-Labs

python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

pip install -r requirements.txt
playwright install chromium   # only needed for PDF export
```

## Run

```bash
jupyter notebook
```

Open a notebook and use **Kernel → Restart & Run All**. The Spark UI link is printed after the session starts.

## Output

Running the notebooks writes to `output/` (git-ignored):

## Troubleshooting

`ConnectionRefusedError [WinError 10061]` from py4j means the kernel holds a dead Java gateway. Restart the kernel and run all cells again.
