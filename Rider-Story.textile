CMPUT 301 Project Team 5
Use Case Scenario for "Rider"
Keith Mills
Initially Created: October 10th, 2016
*To-do after thinking this through with Eddie's advice. We're going to need a lot of back and forth handshaking to handle Wifi interruptions and the sort. 
Also, should probably have "mini" user classes for potential customers/buyers (Riders and Drivers)

US 01.01.01 and 10.01.01:
| Description | Rider creates ride request between two locations, possibly specifying by geo locations |
| Actors | Main rider user. |
| Goal | Create new ride request to operate on/observe |
| Preconditions | User logged on in mode "Rider" |
| Post conditions | New ride request visible in GUI to use. |
| Basic Flow | Launch app in Rider mode, begin creating new request.
 IF "connected" to WIFI, allow user to specify locations via geo-map or by textual input of addresses
 IF NOT "connected" to WIFI, restrict input to only textual input of addresses. |
| Exceptions | No WIFI, therefore unable to post request. App will attempt to post request once WIFI access has been restored. Notification will be given to user. |

US 01.02.01:
| Description | Rider is able to view current open requests |
| Actors | Main rider user |
| Goal | Check open requests |
| Preconditions | User logged on in mode "Rider" |
| Post conditions | Able to view list of open requests |
| Basic Flow | Launch app in Rider mode, the screen that pops up with display a list of open requests created. If there are no open requests, nothing except the settings and button for making new requests will be shown. |

US 01.03.01:
| Description | Rider wishes to be notified when an open request has been accepted by a Driver |
| Actors | Main rider user and external Driver user|
| Goal | The ability to initiate dialogue/transport with a Driver. |
| Trigger | External Driver user has accepted main Rider user's request |
| Preconditions | Both user's must be logged on, and have an internet connection. The Rider must have made a request visible to the Driver and the Driver must have chosen to accept it. |
| Post conditions | Rider committed to Driver's services; Driver receives confirmation of acceptance. |
| Basic Flow | Rider logs in, creates request
 Posted request is visible to Driver who accepts
 App notifies Rider who chooses to accept the offer from the Driver
 Confirmation is sent to the Driver |
| Exceptions | 1. Rider loses WIFI between seeing notification and accepting. App notifies that they will have to try again once they have WIFI.
 2. Driver does not received confirmation due to lack of WIFI. A timeout by the user will warn them. |

US 01.04.01:
| Description | Rider wishes to cancel request. |
| Actors | Main user Rider |
| Goal | Previously made request is cancelled; I.E. will not see accepted requests from Driver's, nor see the Request on their main page. |
| Trigger | Desire to cancel request. |
| Preconditions | There must be an exiting, open request. |
| Post conditions | Request no longer open, no longer visible to user, potential Driver's notified of cancellation. |
| Basic Flow | User logs on as Rider. Performs actions to cancel an existing open request. Request disappears. App sends information of cancellation to Driver's. |
| Exceptions | No WIFI at time of cancelation. In which case offers from Driver's will be handled by keeping a log of cancelled requests and sending them back a message regarding the cancellation. |

US 01.05.01:
| Description | Main user Rider wants to contact external user Driver via phone or email |
| Actors | Main user Rider and external user Driver |
| Goal | Rider wishes to see Driver's email and phone information |
| Trigger | A normal function of the Request setup procedure. |
| Preconditions | Request created by Rider. Request then accepted by Driver. |
| Post conditions | Driver's info visible for Rider. |
| Basic Flow | When Driver sends acceptance to Request, contact info will be packaged along with it. User will see this info as they are notified of their potential Driver. |
| Exceptions | No info from Driver. Likely solutions are to simply say "N/A" (Default if Driver never filled out contact info) or not allow a Driver to accept requests without valid contact info. |

US 01.06.01:
| Description | Rider wants to see an estimate of travel fee from Driver. |
| Actors | Main user Rider and external user Driver |
| Goal | Rider would see estimate of travel fare. |
| Trigger | Likely the Driver would input a cost as they accept the request. |
| Preconditions | Rider has created a request visible to Driver and Driver is accepting it. |
| Post conditions | When Rider is notified of Driver's acceptance they also see a cost estimate. |
| Basic Flow | Driver begins to accept Rider's request and possibly attaches an estimate cost with acceptance. |
| Exceptions | Driver did not attach a fee: Rider won't see it, will have to phone/email. |

US 01.07.01:
| Description | Request complete. Closing and paying. |
| Actors | Main user Rider and external user Driver |
| Goal | Rider successfully completes request and closes it, paying Driver. |
| Trigger | Travelled to area specified in ride request. |
| Preconditions | Request was open, accepted, confirmed. Rider picked up by Driver and drove to location specified in request. |
| Post conditions | Request no longer visible as open. |
| Basic Flow | Rider accesses open request and declares it complete. |

US 01.08.01:
| Description | Rider picks a Driver from possible list of Drivers. |
| Actors | Main user Rider and external user Driver(s). |
| Goal | Confirm a Driver. |
| Trigger | Request made by user accepted by Driver(s) |
| Preconditions | At least one Driver has had to accept a request. |
| Post conditions | Rider picks a Driver from a possible group Drivers(s). |
| Basic Flow | Rider clicks on open request that has been accepted by at least one Driver. New screen pops up showing request with all accepting Drivers. User is allowed to pick from them based on contact info/price estimates given by their confirmations. |

US 02.01.01:
| Description | Rider sees status of request. |
| Actors | Main user Rider. |
| Goal | Check status of request. |
| Preconditions | Rider has made an open request. |
| Post conditions | Rider checks status of open Request. |
| Basic Flow | User logged on in mode Rider. Sees screen of open requests, listing their status. |

US 08.02.01: 
| Description | Rider wishes to see requests made while offline. |
| Actors | Main user Rider. |
| Goal | See list of requests made while lacking a wifi connection. |
| Hard and fast answer | Store all requests on disk. Completed, cancelled, open, etc. 

US 08.03.01:
| Description | Rider makes a new request while lacking WIFI. |
| Actors | Main user Rider |
| Goal | Request made and pending WIFI connection |
| Trigger | User logged on as Rider, creating request, but with no connection. |
| Preconditions | No WIFI connection |
| Post conditions | Request made, user notified that no wifi means no Driver's will see it. Told that the app will attempt to repost when Wifi is established. |
| Basic Flow | User creates request while not having a WIFI connection. App realizes this and posts notification about no wifi connection. Says it will try to post it again when there is a connection. |
| Exceptions | Lack of WIFI connection goes on for a very long time (1hr or more?), draining battery life. Possible solution would be to send additional notifications asking if the request is necessary or if they can delete it. |