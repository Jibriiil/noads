# Geological hydrogen with GCAM backgrounds (branch `Natural_hydrogen_GCAM`)

This branch extends NOADS with **geological (natural) hydrogen** as a primary resource
of the energy system. Its global production, and the background of the scenarios
(population, GDP, biomass, low-carbon electricity and its emissions), come from
**GCAM 7.1** runs under the **CMIP7 Low** CO2 constraint, instead of the AR6 database.

It was developed during the final-year project of **El Hadji Djibril Diallo**
(Centrale Lyon, Aerospace Engineering/Propulsion 2025-2026) carried out at ISAE-SUPAERO, between the Department of Structural Mechanics and Materials (DMSM), the Department of Aerospace Vehicles Design and Operation (DCAS), and the Institute for Sustainable Aviation (ISA). For the base NOADS (installation, documentation, paper), see the
[main README](../../../../README.md).

## 1. Installation

```bash
git clone https://github.com/jibriiil/noads.git
cd noads
git checkout Natural_hydrogen_GCAM
python -m venv .venv            # Python 3.10 to 3.12
source .venv/bin/activate       # Windows: .venv\Scripts\activate
pip install -e .
```

JAX runs on CPU; no GPU is needed.

## 2. What the branch adds

| Element | Where |
|---|---|
| GCAM background data (7 scenarios, AR6 csv format) | `src/noads/application/gcam_scenarios_data/` |
| Reading of the GCAM data | `get_gcam_input_data()` in `src/noads/application/background_scenario_data.py` |
| `GEOLOGIC_H2` resource and `Geological_extraction` pathway (GAS-H2) | `src/noads/application/base_objects.py` |
| Parameters, resource constraint, pathway control | `src/noads/application/scenario_setup.py` |
| `include_geologic_h2` option | `src/noads/application/examples.py` |
| Run and plot scripts, results | `docs/examples/optimization/geologic_h2/` |

### GCAM background scenarios

| Name | Description |
|---|---|
| `NoGeoH2` | No geological hydrogen (reference) |
| `GeoH2-1`, `GeoH2-2`, `GeoH2-3` | Geological hydrogen at a production cost of 1, 2 and 3 $/kg |
| `GeoH2-LowAlt-1/2/3` | Same costs, with limited alternatives: bioenergy and CCS capped (AR6 C1 10th percentile), no new nuclear |

The runs of the report use `NoGeoH2`, `GeoH2-2` and `GeoH2-LowAlt-2` (2 $/kg).

### Modeling choices for geological hydrogen

- Fair share of the global production allocated to aviation: **8.6 %** (aviation share of
  global oil in 2019).
- Extraction and processing: 0.4 kg CO2e/kg H2 (3.3 g CO2/MJ, Brandt 2023).
- Pipeline compression: 0.0173 MJ of electricity per MJ of H2 (GCAM 7.1).
- Pipeline losses: 1.020, 1.016 and 1.010 MJ of H2 per MJ delivered in 2025, 2035 and 2050
  (GCAM 7.1).
- The `Geological_extraction` share is forced to 0 before the GCAM production starts
  (2030), and in `NoGeoH2`.

## 3. Running the optimizations

The script `docs/examples/optimization/geologic_h2/run_gcam_geoh2.py` runs every
combination of background, fleet (drop-in / breakthrough) and technology scenario:

```bash
python docs/examples/optimization/geologic_h2/run_gcam_geoh2.py
```

It can also be run cell by cell (`#%%`) in VS Code or Jupyter. Edit the lists at the top
to choose the runs:

```python
WORLDS = ["NoGeoH2", "GeoH2-2", "GeoH2-LowAlt-2"]
DROP_IN_ONLY = [True, False]   # True: drop-in, False: breakthrough
TECH_SCENARIOS = [1]           # 0: lower, 1: mid, 2: upper
```

A single run:

```python
from noads.application.examples import single_policy_scenario_optimization

single_policy_scenario_optimization(
    global_scenario_name="GeoH2-2",   # a GCAM scenario (section 2)
    include_geologic_h2=True,         # False for "NoGeoH2"
    aircraft_model="update",
    technology_index=1,               # mid-tech
    drop_in_only=True,                # drop-in fleet
    carbon_budget_percent=3.0,
    low_demand_formulation=False,     # True: low-demand formulation
    preferential_energy=False,        # True: availability formulation
    load_optimum=True,                # reload a saved optimum if it exists
    save_optimum=True,
    plot_optimum=True,
    save_figs=True,
)
```

| Formulation | Options |
|---|---|
| Trend | default |
| Availability | `preferential_energy=True` |
| Low-demand | `low_demand_formulation=True` |

`include_geologic_h2=True` raises a `ValueError` if the background is not a GCAM
scenario. A full optimization takes from tens of minutes to a few hours on a laptop;
with `load_optimum=True`, an existing result is reloaded in seconds.

## 4. Results

The scripts set `NOADS_RESULTS_DIR` to the `geologic_h2` folder, and the update aircraft
model writes in its `update/` subfolder. Each run has its own folder, named:

```
<background>-[DropIn]-[Availability|LowDemand]-<tech>Tech-GCAM7p1-CMIP7Low
e.g. GeoH2-LowAlt-2-DropIn-Availability-midTech-GCAM7p1-CMIP7Low
```

No `DropIn` means breakthrough, and no `Availability`/`LowDemand` means trend.
Each folder contains:

| File | Content |
|---|---|
| `opt_result.json` | Optimum: design variables and outputs |
| `fleet_*.pdf`, `energy_*.pdf`, `conso_*.pdf` | Fleet mix, energy mix, consumption |
| `sankey_*_<year>.html` | Energy flows in 2035, 2045 and 2065 |

Useful keys of `opt_result.json`:

| Key | Unit | Conversion |
|---|---|---|
| `outputs["CO2"]` | g CO2/yr | /1e12 → Mt |
| `outputs["cumulative.CO2"]` | g CO2 | /1e15 → Gt |
| `outputs["rpk"]` | RPK/yr | |
| `outputs["JET-A.<KEROSENE\|BIOFUEL\|E-FUEL>.consumption"]` | MJ/yr | /1e12 → EJ |

## 5. Figures

Run after the optimizations (they reload the saved optima):

| Script | Output folder |
|---|---|
| `plot_compare_dropin_geoh2.py` | `Figures_dropin_gcam_geoh2/` |
| `plot_compare_breaktrough_geoh2.py` | `Figures_breakthrough_gcam_geoh2/` |
| `plot_compare_trends_JetFuel_&_Carriers` | `Figures_dropin&breakthrouh_Trends_JetFuel_Carriers/` |
| `plot_fleet_mix_GeoH2_GCAM.py` | `fleet_mix_gcam_geoh2/` |

## 6. References

- Costa-Alves et al. (2026), *Numerical optimization of aviation decarbonization
  scenarios*, Applied Energy 412, 127631.
- O'Rourke et al., *Energy system implications of naturally occurring hydrogen*
  (GCAM version with geological hydrogen).
- Brandt (2023), *Greenhouse gas intensity of natural hydrogen produced from subsurface
  geologic accumulations*, Joule.
- Diallo (2026), final-year project report, Centrale Lyon - ISAE-SUPAERO.