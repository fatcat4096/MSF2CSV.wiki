This argument controls how the roster refresh summary is displayed after _**/roster refresh**_ is complete.

***

* <u>**Remove OLD entries**</u> *(default)* -- Only show changed entries. Players with OLD data are removed from the Refresh Summary after refresh is complete.

**Example of "Remove OLD entries":**
> <img width="40%" height="40%" alt="image" src="https://github.com/user-attachments/assets/ab395e7c-f9a7-427d-afe3-b3da192b7507" />
**Command used:** _/roster refresh show_old:Remove OLD entries_

***

* <u>**Show OLD entries**</u> -- Refresh Summary includes all player statuses: NEW, OLD, and UPD (updated).

**Example of "Show OLD entries":**
> <img width="40%" height="40%" alt="image" src="https://github.com/user-attachments/assets/ad4ca8f1-7037-42ca-b945-5675c531dd21" /><BR>
**Command used:** _/roster refresh show_old:Show OLD entries_

***

* <u>**Show ONLY summary**</u> -- Refresh Summary includes ONLY counts of NEW, OLD, and UPD (updated).

_(This option is used by automatic refresh requests, prompted when **/roster** commands are used on cached data older than 24 hours.)_

**Example of "Show ONLY summary":**
> <img width="40%" height="40%" alt="image" src="https://github.com/user-attachments/assets/94792539-bcd8-4346-91e0-2c46acb5e1e8" />
**Command used:** _/roster refresh show_old:Show ONLY summary_
