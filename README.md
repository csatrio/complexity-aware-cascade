
# Complexity Aware Cascade

Data repository for the paper: **Complexity Aware Cascade Architecture for Improving User Satisfaction in Conversational AI**

## Overview

This repository contains:
- Jupyter notebook for data processing and analysis (`data_processing.ipynb`)
- Survey response data (`survey_response.csv`)
- Processed SERVQUAL data (`appendix_a1_complete_servqual_jcr_data.csv`)

All data files are kept in the same directory as the notebook for convenience.

## Installation

1. **Clone the repository**
	```bash
	git clone <repo-url>
	cd complexity-aware-cascade
	```

2. **Install Python dependencies**
   
	It is recommended to use a virtual environment:
	```bash
	python3 -m venv venv
	source venv/bin/activate
	pip install -r requirements.txt
	```

	The required packages are:
	- pandas
	- matplotlib
	- tabulate
	- scipy
	- seaborn
	- scikit-posthocs

## Usage

1. **Open the Jupyter notebook**
   
	If you do not have Jupyter installed, you can install it with:
	```bash
	pip install notebook
	```

	Then, start Jupyter:
	```bash
	jupyter notebook
	```

2. **Run the notebook**
	- Open `data_processing.ipynb` in your browser.
	- Run the cells sequentially to process and analyze the data.
	- The notebook expects the CSV files (`survey_response.csv` and `appendix_a1_complete_servqual_jcr_data.csv`) to be in the same directory.

## Data Files

- `survey_response.csv`: Raw survey responses collected from participants.
- `appendix_a1_complete_servqual_jcr_data.csv`: Processed SERVQUAL scores and related metrics.

Both files are placed beside the notebook for easy access and reproducibility.

## Additional Notes

- The analysis uses the SERVQUAL framework to evaluate user satisfaction with different chatbot configurations.
- You can modify or extend the notebook for your own analysis.
- For questions or contributions, please open an issue or pull request.

---
© 2025 csatrio. See LICENSE for details.
