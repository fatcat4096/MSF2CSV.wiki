This argument controls whether historical information should be included for a given report.

## Special Cases

[**/roster alliance_info**](https://github.com/fatcat4096/MSF2CSV/wiki/Roster-Alliance_Info) and [**/roster analysis**](https://github.com/fatcat4096/MSF2CSV/wiki/Roster-Analysis)
* These two commands offer limited selections: **Compare vs Oldest Entry** and **Choose Date...**
* **Compare vs Oldest Entry** -- Automatically uses the oldest date possible for comparison.
* **Choose Date..** -- Prompts to allow selection of a specific historical entry. If none selected after 30 seconds, MSF RosterBot automatically uses the oldest date possible for comparison.

[**/roster by_char:**](https://github.com/fatcat4096/MSF2CSV/wiki/Roster-By_Char)
* This report automatically includes historical data if only a single character is selected. 
* Will honor the request for a specific date if a **"Choose Date"** option is selected
* Will honor the request for a specific date and placement if more than one character is selected

## Standard Options

* **<u>No History</u>** *(default)* -- This shows the report with no historical data included. This option is mainly included for use with **defaults: Save Defaults**

### History Below
<u>**History Below**</u> makes most sense when requesting reports which will be wider, i.e. returning more than 5 toons or a report that is split by Strike Teams or Left/Right sides of a raid.

**Example of <u>"History Below"</u> output:**
> <img width="50%" height="50%" alt="image" src="https://github.com/user-attachments/assets/c32b220a-c366-4611-bea9-5e5ef7848980" />
**Command used:** _/roster profx section:Shadow King: X-Treme (T20 Global Hero) history:History Below, Use Oldest_

* <u>**History Below, Use Oldest**</u> -- This includes History information BELOW the requested info and provides a comparison against the oldest entries in your cached data.  
* <u>**History Below, Choose Date**</u> -- This includes History information BELOW the requested info and prompts the user to select a specific date to compare against. If no date is selected within 30 seconds, the RosterBot automatically runs the report vs the oldest entry available

### History on Right
<u>**History on Right**</u> makes most sense when requesting reports which will be narrower, returning 5 toons or less.

**Example of "<u>History on Right</u>" output:**
> <img width="50%" height="50%" alt="image" src="https://github.com/user-attachments/assets/510a288f-9cc1-4019-a6e9-95342eba5acc" />
**Command used:** _/roster spotlight section:Uncanny Avengers history:History on Right, Use Oldest_

* <u>**History on Right, Use Oldest**</u> -- This includes History information on the RIGHT SIDE of the requested info and provides a comparison against the oldest entries in your cached data.  
* <u>**History on Right, Choose Date**</u> -- This includes History information on the RIGHT SIDE of the requested info and prompts the user to select a specific date to compare against. If no date is selected within 30 seconds, the RosterBot automatically runs the report vs the oldest entry available.

### Inline History
<u>**Inline History**</u> makes most sense when requesting information for a few, specific players; as such, it automatically prompts for the players to include in the report. It displays the historical data directly beneath the current data.

**Example of <u>"Inline History"</u> output:**
> <img width="50%" height="50%" alt="image" src="https://github.com/user-attachments/assets/e6a616d9-8a87-4dfd-90a2-cba094ec062c" />
**Command used:** _/roster profx section:All Sections history:Inline History, Choose Players, Use Oldest_

* <u>**Inline History, Choose Players, Use Oldest**</u> -- Prompts for players to include and automatically uses the oldest date. 
* <u>**Inline History, Choose Players and Date**</u> -- Prompts for players, and then for a specific date to compare against. If no date is selected within 30 seconds, the RosterBot automatically runs the report vs the oldest entry available.
