#  /roster refresh

This command requests fresh roster data for all alliance members from Marvel Strike Force servers.

**Example Output:**
> <img width="651" height="1139" alt="image" src="https://github.com/user-attachments/assets/f6588844-a6d3-4575-9287-c37fd275ec7c" />

## OPTIONAL ARGUMENTS:

### **show_old:**
* Remove OLD entries (Default) -- Only show changed entries. Players with OLD data are removed from the Refresh Summary after refresh is complete.
* Show OLD entries -- Refresh Summary includes all player statuses: NEW, OLD, and UPD.
* Show ONLY summary -- Refresh Summary includes ONLY counts of NEW, OLD, and UPD. This option is used for 

**Example of only summary:**
> <img width="606" height="235" alt="image" src="https://github.com/user-attachments/assets/94792539-bcd8-4346-91e0-2c46acb5e1e8" />

**NOTE:** /roster refresh typically does NOT need to be explicitly called. MSF RosterBot will automatically call **/roster refresh** if data used for a **/roster** report is stale.

When this occurs, the system will display the requested report using the original (Stale) data, run **/roster refresh**, and then update the graphic with fresh data.

**Example of auto-refresh:**
> <img width="843" height="1048" alt="image" src="https://github.com/user-attachments/assets/351d7d35-5d6d-4989-8e29-49856e95bdbd" />
