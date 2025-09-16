#  /roster refresh

This command requests fresh roster data for all alliance members from Marvel Strike Force servers.

**Example Output:**
> <img width="40%" height="40%" alt="image" src="https://github.com/user-attachments/assets/bb71b9d8-8a91-46c3-adc9-743dbd8dc95d" />
> <img width="338" height="607" alt="image" src="https://github.com/user-attachments/assets/bb71b9d8-8a91-46c3-adc9-743dbd8dc95d" />

The above shows the initial run of _**/roster refresh**_, where all rosters found are **NEW**.

**Possible Summary statuses:**
* **NEW** - New data. First run, or recent addition to alliance.
* **OLD** - Old data. No change since last refresh.
* **UPD** - Updated data. Number indicates change.
* **NOT_AVAIL** - Member has not shared their Roster
* **TIMEOUT** - MSF API is not responding. Try later.

_Members with **NOT_AVAIL** are listed separately in the Summary Status. Members with **TIMEOUT** are simply not included._

***

## PLEASE NOTE:
_**/roster refresh**_ typically does NOT need to be explicitly called. MSF RosterBot will automatically call _**/roster refresh**_ if data used for a _**/roster**_ report is older than 24 hours (stale).

When this occurs, the system will display the requested report using the original (stale) data, run _**/roster refresh**_, and then update the graphic with fresh data.

**Example of auto-refresh:**
> <img width="40%" height="40%" alt="image" src="https://github.com/user-attachments/assets/c0cea5d5-b19e-48be-be31-64ef48511e6c" />
> <img width="421" height="544" alt="image" src="https://github.com/user-attachments/assets/c0cea5d5-b19e-48be-be31-64ef48511e6c" />

***

## OPTIONAL ARGS - show_old:
[**show_old**](https://github.com/fatcat4096/MSF2CSV/wiki/OPTIONAL-ARGS-%E2%80%90-show_old) controls how the roster refresh summary is displayed after _**/roster refresh**_ is complete.
