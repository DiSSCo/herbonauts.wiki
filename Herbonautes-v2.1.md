# Herbonauts V2.1 road map
The code initially shared here is Les Herbonautes v2.1 <br>
### First release (end of August 2018)

Debugging :
* Issues on export
* Issues on zooming in the viewer

Functionality formerly using Google tools will be using equivalent open source tools (Leaflet, OpenTopo and OpenStreetMap)<br>

The v2.1 will be opening the use of the code by allowing the system to start without the ReColNat infrastructure background (V2 was linked to it for batch setting and for the exports)

***

### Second release (mid-September 2018) 
This release will include the newly developed functionalities: 

Functionality will be developed to better detect and use specimens already treated in a previous mission:
* During constitution of a batch  of specimen for a new mission, a table showing the amount of specimens allready used in another mission, and the questions being asked for it will be displayed
* For each mission with common specimen, exclusion of these will be possible from the new mission
* Limit of specimen importation will not take the already imported ones into account
* image handover script will be adapted to check if specimen images have already be processed to lower calculation. If images has been archived, the image will be restored, if the process image is available it will be reused.
* This functionality will as well include functionality to ease the reuse of specimen, allowing to select specimen out from a previous mission (i.e. a first mission being held to fill in just the country, in order to sort the specimens from a specific country and get them further transcribed in another mission)

further new functionalities planed:
* Allow deletion of a referential entry if not being used
* Task completion of the mission will be based on the completed specimen count rather than on contribution count, facilitating the mission design
* Within the mapping application, a tool to help evaluate distance between two point on a map will be provided
* To allow design of a mission based on Zoological specimen, possibility to have several images for the same specimen, displayed at the same time, will be set (zoological specimens labels being often imaged separately from the specimen itself, and the specimens being imaged under different angles)
* Add notifications: send a notification to users when a new message is posted in the mission discussion. Send a notification to users when a new message is posted on a specimen they already transcribed (settings in profile to get ride of both).
