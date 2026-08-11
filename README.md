# 11 kWe ORC waste-heat-recovery benchmark

A [ThermoWave](https://github.com/karimialii/ThermoWave) model of a closed
`Pump -> SimpleEvaporator -> SteamTurbine -> SimpleCondenser` loop, checked
against a published, instrumented 11 kWe organic Rankine cycle (ORC) test
rig — R245fa working fluid, plate heat exchangers, screw expander at a
fixed 5000 rpm — built and characterized under the ORCNext project (public
steady-state validation dataset, Table 5).

![Cycle layout](assets/orc11kwe.svg)

**Result:** at both ends of the rig's published operating envelope,
ThermoWave's computed evaporator working-fluid duty lands well inside the
paper's own ±5% heat-balance closure band — −3.3% low-flow/low-temperature,
+1.3% high-flow/high-temperature — against the oil-side duty implied by the
paper's own Table 5:

![Evaporator heat-balance closure: ThermoWave working-fluid duty vs. published oil-side duty, both within the paper's ±5% band](assets/heat_balance_comparison.png)

**Full write-up** (what this benchmark does and deliberately doesn't check,
the two assumed-not-published efficiency numbers, and the full network) is
on Read the Docs:
https://thermowave.readthedocs.io/en/latest/benchmark/orc11kwe/orc11kwe_benchmark.html

## Running it

```bash
pip install thermowave[coolprop]
python orc11kwe_benchmark.py
```

Regenerate the plot in `assets/` (also needs the `plot` extra):

```bash
pip install thermowave[coolprop,plot]
python plot_results.py
```

## License

MIT, see [LICENSE](LICENSE).
