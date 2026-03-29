# Traffic Analysis Thurgau – Interactive Visualization Dashboard

This project analyzes vehicle traffic data collected from road measurement stations across the Canton of Thurgau, Switzerland.  
Each station records hourly counts of passing vehicles, enabling detailed insights into spatial and temporal differences in road usage.

The goal of this work is to identify traffic hotspots and explore how road usage varies between municipalities, dates, and hours of the day.  
The results are visualized in an interactive web-based dashboard built using Plotly Dash.

---

## Features

- Interactive map visualization of traffic volumes
- Filtering by municipality, year, month, day, and hour
- Two viewing modes:
  - Municipality view: all measured roads within the selected municipality
  - All-view: the busiest road per hour in each municipality
- Line chart for temporal patterns throughout the selected day
- Hover popups displaying detailed measurement information

---

## Repository Structure
```
├─ data/
│  └─ Data1.geojson                # Main dataset used in the visualization
│
├─ paper/
│  ├─ IVI_Tobias_Lauber.docx       # Project report
│  └─ IVI_Tobias_Lauber.pdf        # Project report as PDF
│
├─ IVI_Tobias_Lauber.ipynb         # Final notebook including visualization
├─ Visualization_Before_Feedback   # Visualization before the feedback, needs to be run, while the other .ipynb Kernel is not running.
├─ DataWrangling.ipynb             # Preprocessing and exploration notebook
├─ README.md                       # Project documentation (this file)
└─ requirements.txt                # List of required Python packages
```



---

## Installation

1. Clone or download this repository
2. Install the Python dependencies:

```bash
pip install -r requirements.txt
```

3. Ensure the dataset Data1.geojson is in the data/ folder


## Running the Dashboard

Open the notebook **IVI_Tobias_Lauber.ipynb** and execute all cells.  
The dashboard will automatically start using Dash:

```python
app.run(debug=True, use_reloader=False, open_browser=True)
```

After execution, open the dashboard clicking on the link that is shown below the visualization:

**Default URL:** http://127.0.0.1:8050/

---

## Data Source

The traffic measurement data is provided by the Canton of Thurgau, Switzerland, and made publicly available on the Swiss Open Government Data platform:

https://opendata.swiss/de/dataset/verkehrszahldaten-motorisierter-individualverkehr1

Each record in the dataset represents:

- A specific roadside traffic measurement station
- The number of passing vehicles per hour
- Separate counts for each driving direction (later combined)
- Accurate geographic coordinates derived from GeoJSON station locations
