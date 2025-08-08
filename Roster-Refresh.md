#  /roster refresh

This command requests fresh roster data for all alliance members from Marvel Strike Force servers.

**Example Output:**
> <img width="338" height="607" alt="image" src="https://github.com/user-attachments/assets/bb71b9d8-8a91-46c3-adc9-743dbd8dc95d" />

**Example Output:**
> <img width="270" height="486" alt="image" src="https://github.com/user-attachments/assets/bb71b9d8-8a91-46c3-adc9-743dbd8dc95d" />

**Example Output:**
> <img width="225" height="404" alt="image" src="https://github.com/user-attachments/assets/bb71b9d8-8a91-46c3-adc9-743dbd8dc95d" />

The above shows the initial run of _**/roster refresh**_, where all rosters found are **NEW**.

**Possible Summary statuses:**
* **NEW** - New data. First run, or recent addition to alliance.
* **OLD** - Old data. No change since last refresh.
* **UPD** - Updated data. Number indicates change.
* **NOT_AVAIL** - Member has not shared their Roster
* **TIMEOUT** - MSF API is not responding. Try later.

_Members with **NOT_AVAIL** are listed separately in the Summary Status. Members with **TIMEOUT** are simply not included._

***

## OPTIONAL ARGS - show_old:
* **Remove OLD entries** *(default)* -- Only show changed entries. Players with OLD data are removed from the Refresh Summary after refresh is complete.
* **Show OLD entries** -- Refresh Summary includes all player statuses: NEW, OLD, and UPD.
* **Show ONLY summary** -- Refresh Summary includes ONLY counts of NEW, OLD, and UPD. This option is used for 

**Example of "Remove OLD entries":**
> <img width="366" height="221" alt="image" src="https://github.com/user-attachments/assets/ab395e7c-f9a7-427d-afe3-b3da192b7507" />

**Example of "Show OLD entries":**
> <img width="330" height="584" alt="image" src="https://github.com/user-attachments/assets/ad4ca8f1-7037-42ca-b945-5675c531dd21" />

**Example of "Show ONLY summary":**
> <img width="303" height="118" alt="image" src="https://github.com/user-attachments/assets/94792539-bcd8-4346-91e0-2c46acb5e1e8" />

**NOTE:** /roster refresh typically does NOT need to be explicitly called. MSF RosterBot will automatically call **/roster refresh** if data used for a **/roster** report is stale.

When this occurs, the system will display the requested report using the original (Stale) data, run **/roster refresh**, and then update the graphic with fresh data.

**Example of auto-refresh:**
> <img width="421" height="544" alt="image" src="https://github.com/user-attachments/assets/c0cea5d5-b19e-48be-be31-64ef48511e6c" />
