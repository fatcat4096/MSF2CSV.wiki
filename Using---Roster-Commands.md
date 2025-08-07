# /roster Commands

**/roster** is the *de facto* workhouse for **MSF RosterBot**.

These commands can be used by anyone with access to **MSF RosterBot**. The only requirement is that **MSF RosterBot** knows *which* Alliance you are requesting a **/roster** report for.

To find a valid alliance, **MSF RosterBot** looks for:

1. a Default Alliance assigned to the channel/thread
2. a Default Alliance assigned to your Discord ID
3. any linked Alliances that you added using **/alliance link**

*If no valid alliance can be found, **MSF RosterBot** provides a URL to allow you to link your own roster (which will give you an implicit 'default alliance').*

***

## General Commands
* [**/roster help**](https://github.com/fatcat4096/MSF2CSV/wiki/Using---Roster-Commands) -- Displays all commands in the /roster module
* [**/roster refresh**](https://github.com/fatcat4096/MSF2CSV/wiki/Roster-Refresh) -- Request fresh info. Automatic if data is older than 24 hours

## General Reports
* [**/roster alliance_info**](https://github.com/fatcat4096/MSF2CSV/wiki/Roster-Alliance_Info) - High level alliance overview
* [**/roster analysis**](https://github.com/fatcat4096/MSF2CSV/wiki/Roster-Analysis) - Detailed roster analysis
* [**/roster summary**](https://github.com/fatcat4096/MSF2CSV/wiki/Roster-Summary) - Team Power Summary
* [**/roster teams**](https://github.com/fatcat4096/MSF2CSV/wiki/Roster-Teams) - Meta Teams report
* [**/roster by_char**](https://github.com/fatcat4096/MSF2CSV/wiki/Roster-By_Char) - Ad hoc queries for individual characters
* [**/roster by_trait**](https://github.com/fatcat4096/MSF2CSV/wiki/Roster-By_Trait) - Ad hoc queries for characters by traits

## Raid Reports
* [**/roster chaos**](https://github.com/fatcat4096/MSF2CSV/wiki/Roster-Chaos) - Chaos Raid report
* [**/roster spotlight**](https://github.com/fatcat4096/MSF2CSV/wiki/Roster-Spotlight) - Spotlight Raid report

## Saga and Dark Dimension Reports
* [**/roster profx and profx_low**](https://github.com/fatcat4096/MSF2CSV/wiki/Roster-ProfX) -- Professor X Saga reports
* [**/roster dd8, dd7, dd6, dd5**](https://github.com/fatcat4096/MSF2CSV/wiki/Roster-Dark-Dimension) -- Dark Dimension reports

## Other Reports
* [**/roster all_chars**](https://github.com/fatcat4096/MSF2CSV/wiki/Roster-All_Chars) -- All Characters report
* [**/roster html**](https://github.com/fatcat4096/MSF2CSV/wiki/Roster-HTML) -- Generate tabbed HTML output instead
* [**/roster csv**](https://github.com/fatcat4096/MSF2CSV/wiki/Roster-CSV) -- Generate a CSV file output instead