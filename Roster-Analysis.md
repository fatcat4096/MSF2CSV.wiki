# /roster analysis

This report offers in-depth roster analysis of each alliance member.

**Example Output:**

> <img width="615" height="447" alt="image" src="https://github.com/user-attachments/assets/b0153e69-c49e-4c14-9b11-ed9392358e63" />

The default output includes both Actual views and a Progressive view of the data. 
* **The "Actual" view** represents exact counts of characters at each level/statistic.
* **The "Progressive" view** indicates how many characters have been built _through_ a given state and was a stepping stone to being able to represent a coherent view of historical data and progress.

***

## PLEASE NOTE:
_**/roster refresh**_ typically does NOT need to be explicitly called. MSF RosterBot will automatically call _**/roster refresh**_ if data used for a _**/roster**_ report is older than 24 hours (stale).

When this occurs, the system will display the requested report using the original (stale) data, run _**/roster refresh**_, and then update the graphic with fresh data.

**Example of auto-refresh:**
> <img width="421" height="544" alt="image" src="https://github.com/user-attachments/assets/c0cea5d5-b19e-48be-be31-64ef48511e6c" />

***

## OPTIONAL ARGS - show_old:
This argument controls how the roster refresh summary is displayed after _**/roster refresh**_ is complete. More info can be found [**HERE**](https://github.com/fatcat4096/MSF2CSV/wiki/OPTIONAL-ARGS-%E2%80%90-show_old).
