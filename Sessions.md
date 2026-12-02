# Sessions

The **Session** workspace saves and loads measurement sessions.

![Session workspace](images/workspace-session.png)

- **New Session** clears every chart and series so you can start clean. It does not change the output or the TV's calibration.
- **Export** saves the measurements for the current signal mode as an HCFR v17 (`.chc`) file, which HCFR can open. Greyscale, saturation and ColorChecker readings are mapped to HCFR's own series.
- **Import** loads an HCFR `.chc` file, including supported older versions. The series appear in the charts, and HCFR's analysis preferences (such as the target gamma) are applied. Existing sessions are not overwritten, and the output settings are never changed by an import.

Measurements are also kept in your browser between visits, separately for each series. Use **Export** to keep a copy or to move measurements to another computer.

For a single series, **Export CSV** and **Generate Report** in the Calibration workspace save the readings as a table or as an HTML or PDF report. See [Measuring with a meter](Measuring-with-a-Meter#saving-results).
