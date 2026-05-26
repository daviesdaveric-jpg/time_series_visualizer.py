# Page View Time Series Visualizer

A time-series data visualization dashboard that tracks growth patterns and seasonal traffic variations for the freeCodeCamp.org forum using **Pandas**, **Matplotlib**, and **Seaborn**.

## Key Features
* **Percentile-Based Data Cleansing:** Protects visualization accuracy by dynamically stripping out outlier traffic spikes where daily views fall into the top 2.5% or bottom 2.5% percentiles.
* **Temporal Trend Mapping:** Implements precise line graphs tracking multi-year traffic trajectories, allowing developers to spot macro-scale platform expansion.
* **Chronological Grouped Bar Plots:** Group and unstack time-series records to calculate average daily views for each month, maintaining explicit chronological sorting from January to December.
* **Dual Box Plot Distributions:** Constructs structural side-by-side box charts comparing annual longitudinal trends (trend-wise) alongside month-by-month historical seasonal changes (seasonality-wise).

## Project Structure
* `time_series_visualizer.py`: Contains the core implementation methods (`draw_line_plot`, `draw_bar_plot`, and `draw_box_plot`).
* `main.py`: Entry script used to trigger locally stored asset compilation and run programmatic unit tests.
* `test_module.py`: The suite of unit tests required to confirm outputs comply with freeCodeCamp rules.
* `fcc-forum-pageviews.csv`: Time-series dataset hosting date-stamped forum transaction logs.

## Installation & Requirements
This project requires Python 3 and standard data libraries. Install all structural requirements via pip:

```bash
pip install pandas numpy matplotlib seaborn
```

## Usage
To evaluate test parameters and export the final image assets (`line_plot.png`, `bar_plot.png`, and `box_plot.png`), execute the primary runner file:

```bash
python3 main.py
```

## License
This project is open-source software and available under the terms of the MIT License.
