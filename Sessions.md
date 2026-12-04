# Sessions

A session is every measurement series you collect in one sitting. Sessions are saved on the Pi under a name, so they are still there after you close the browser or restart the Pi.

> Named sessions and the Session History are in versions after 2.16.4. In 2.16.4 and earlier, measurements are kept only in your browser, and **New Session** clears them.

![Session workspace](images/workspace-session.png)

## Starting and continuing

When you open the **Calibration** workspace, PGenerator+ asks whether to continue the last session or start a new one. A new session is named after the date, the output mode and the connected display. You can change the name before you create it. **Decide later** closes the question without choosing.

**New Session** in the Session workspace saves the current session to the Session History, then starts a new named session with empty charts. It does not change the output or the TV's calibration.

## Session History

**Session History** lists the saved sessions. You can open, rename or delete each one. Opening a session saves the current one first.

## HCFR files

- **Export** saves the measurements for the current signal mode as an HCFR v17 (`.chc`) file, which HCFR can open. Greyscale, saturation and ColorChecker readings are mapped to HCFR's own series.
- **Import** loads an HCFR `.chc` file, including supported older versions. The series appear in the charts, and HCFR's analysis preferences (such as the target gamma) are applied. Existing sessions are not overwritten, and the output settings are never changed by an import.

## Backups and single series

Sessions are included in **System → Export System Settings**. See [System and updates](System-and-Updates#backup--logs).

For a single series, **Export CSV** and **Generate Report** in the Calibration workspace save the readings as a table or as an HTML or PDF report. See [Measuring with a meter](Measuring-with-a-Meter#saving-results).
