![Rover Telemetry · Streamlit · Plotly · pandas](docs/assets/readme/hero.svg)

<p align="center">
  <a href="#quickstart"><strong>Quickstart</strong></a> &nbsp; · &nbsp;
  <a href="#check-the-panels"><strong>Panel guide</strong></a> &nbsp; · &nbsp;
  <a href="app.py"><strong>Source</strong></a>
</p>

# Rover telemetry dashboard

A Streamlit dashboard for viewing recent rover sensor readings, comparing values with the previous sample and exporting channel history. The repository contains the monitoring interface. Rover firmware is outside its scope.

## Reading a refresh

| Question | Check in the dashboard |
| --- | --- |
| Has a new sample arrived? | Compare the timestamp of the last plotted point across refreshes. |
| What changed since the last reading? | Compare the gauge delta with the two latest samples for that field. |
| Does the export match the plot? | Compare timestamps first. The download and field views fetch data separately. |

The loop waits **10 seconds** between passes. A refresh can display the same measurement more than once when the channel updates less often. [The field reader](app.py) handles MQ2, MQ7, temperature and humidity.

## Quickstart

Run these commands from the repository root on macOS or Linux. In PowerShell, replace the activation line with `.\.venv\Scripts\Activate.ps1`.

### 1. Install dependencies

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt streamlit pandas
```

### 2. Start the app

```bash
python -m streamlit run app.py
```

The command adds the interface and table libraries missing from the dependency list.

Use an authorized test channel. [app.py](app.py) contains the ThingSpeak connection settings and fetches data over the network. Confirm the configured channel belongs to your test environment before launching.

## Check the panels

![Channel data → Gauges & trends → CSV export](docs/assets/readme/workflow.svg)

- **MQ2 and MQ7** — Compare the numeric gauge and its change indicator with the latest plotted samples.
- **Temperature and humidity** — Review the history and check whether missing readings appear as gaps.
- **CSV download** — Use **Download All Data (CSV)** to inspect the retrieved rows. Check timestamps before comparing an export with a refreshing panel.

The refresh loop polls the service. A missing reading can mean the channel is unavailable. Do not interpret missing values as zero or the gauges as calibrated safety alarms.

Created by [Tanuj Jain](https://github.com/TANUJ0751).
