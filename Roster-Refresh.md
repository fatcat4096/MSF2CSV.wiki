#  /roster refresh

This command requests fresh roster data for all alliance members from Marvel Strike Force servers.

**Example Output:**
> <img width="332" height="609" alt="image" src="https://github.com/user-attachments/assets/35d6be5a-9091-4c6b-b8bb-5e56a498f964" />

## OPTIONAL ARGUMENTS:

### **show_old:**
 * Remove OLD entries (Default) -- Only show changed entries. Players with OLD data are removed from the Refresh Summary after refresh is complete.
 * Show OLD entries -- Refresh Summary includes all player statuses: NEW, OLD, and UPD.
 * Show ONLY summary -- Refresh Summary includes ONLY counts of NEW, OLD, and UPD. This option is used for 

**Example of only summary:**
> <img width="296" height="149" alt="image" src="https://github.com/user-attachments/assets/d9bbe65f-306f-40f5-ae31-7d79dd60913e" />

**NOTE:** /roster refresh typically does NOT need to be explicitly called. MSF RosterBot will automatically call **/roster refresh** if data used for a **/roster** report is stale.

When this occurs, the system will display the requested report using the original (Stale) data, run **/roster refresh**, and then update the graphic with fresh data.

**Example of auto-refresh:**
<img width="428" height="549" alt="image" src="https://github.com/user-attachments/assets/4954eead-c1b4-4149-9ee1-89e580685e69" />
