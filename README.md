# Grey COMSOAL for Assembly Line Balancing with Grey Task Times

This repository contains the Python source code and instance datasets for the paper:
> **"Assembly Line Balancing with Grey Task Times: A Grey COMSOAL Heuristic"**  
> *Journal:* Grey Systems: Theory and Application

## Overview
This code implements a heuristic approach based on Grey Systems Theory to solve Assembly Line Balancing Problems (ALBP) where task processing times are uncertain and represented as grey numbers.

## Repository Contents
- `GreyCOMSOAL_48tasks.json`: The 48-task test instance used for scalability and sensitivity analysis.
- Python implementation scripts for the Grey COMSOAL algorithm and regret-based ranking procedure.
- To run the code properly, ensure that all the following files are located in the **same directory (side by side)**:
- `main_app.py` (The main execution script)
- `grey_comparison.py` (Required module for grey comparison and ranking procedures)
- `grey_number_operation.py` (Required module for grey arithmetic)
- `line_balancing.py`((Required module for entering line balancing data)
- `comsol.py` (the main algorithem)
- `GreyCOMSOAL_48tasks.json` (The 48-task test instance used for scalability and sensitivity analysis)


## Usage
1. Before running the algorithm, ensure you have Python installed along with the required libraries.
2. Ensure you have Python installed.
3. Load the dataset (e.g., `GreyCOMSOAL_48tasks.json`).
4. Run the main script to reproduce the station-task assignments and iteration summaries (e.g., 30 independent iterations).
   
## Manuscript Status
This repository serves as supplemental material to support the manuscript titled:
**"Assembly Line Balancing with Grey Task Times: A Grey COMSOAL Heuristic"**  
*Status:* Currently under peer review at *Grey Systems: Theory and Application*.

*Note:* This code is provided for reproducibility and transparency purposes. Please contact the corresponding author for any inquiries regarding the implementation.
