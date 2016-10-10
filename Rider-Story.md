CMPUT 301 Project Team 5
Use Case Scenario for "Rider"
Keith Mills
October 10th, 2016

US 01.01.01 and 10.01.01:
If connected to internet, allow user to pick between source and destination address by typing in physical addresses, or use the map to pick both locations.
If not connected, you can only pick via text fields for source and destination. 

US 01.02.01:
On main rider screen after login, if user class' ArrayList of open requests has length >0, display them.

US 01.03.01:
When a driver accepts a request the .string() method of the request is changed for the display and a notifcation is triggered depending on volume setting. (Assume droid OS handles a lot of this sound/vibrate)

US 01.04.01:
Rider would click on open request from main rider screen and see list of accepted drivers (if any) they would also have a button to cancel the request. Clicking this would trigger a pop-up with "OK" and "Cancel"

US 01.05.01:
When a driver accepts the request their contact info will be sent over as well via elasticsearch. 
When the rider clicks on the request they will see each accepted driver and the contact info in a list.

US 01.06.01:
See above, driver would estimate fee...?

US 01.07.01:
After a driver and rider have accepted handshaked each other, the request would also have a "complete" button become avaliable. They would click this to complete the request.

US 01.08.01:
After picking from a list of drivers the list of drivers would become grey and unclickable until they accepted. 

US 02.01.01:
For rider, request object would have .toString() method that changes output depending on state.

US 08.02.01: 
Requests stored in app file sorted by active, cancelled, completed, etc.

US 08.03.01:
When offline and request made app will notify that it  can't send request yet. 
When next online app will post request and state that it's online again. 