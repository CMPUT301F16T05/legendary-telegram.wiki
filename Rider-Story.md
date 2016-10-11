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
When a driver accepts the request their contact info will be sent over as well via elasticsearch. 
When the rider clicks on the request they will see each accepted driver and the contact info in a list.
| Description | Main user Rider wants to contact external user Driver via phone or email |
| Actors | <list of actors involved> |
| Goal | <what do the actors expect to get out of this?> |
| Trigger | <what action initiates this use case?> |
| Preconditions | <what actions must have HAD to have happened prior to this taking place?> |
| Post conditions | <what is the desired effect that this use case has?> |
| Basic Flow | <list of steps that occur in this use case, taken by actors> |
| Exceptions | <things that could go wrong, HOW you will handle it> |
| Related | <optional: list of related artifacts> |

US 01.06.01:
See above, driver would estimate fee...?
| Description | <brief description> |
| Actors | <list of actors involved> |
| Goal | <what do the actors expect to get out of this?> |
| Trigger | <what action initiates this use case?> |
| Preconditions | <what actions must have HAD to have happened prior to this taking place?> |
| Post conditions | <what is the desired effect that this use case has?> |
| Basic Flow | <list of steps that occur in this use case, taken by actors> |
| Exceptions | <things that could go wrong, HOW you will handle it> |
| Related | <optional: list of related artifacts> |

US 01.07.01:
After a driver and rider have accepted handshaked each other, the request would also have a "complete" button become avaliable. They would click this to complete the request.
| Description | <brief description> |
| Actors | <list of actors involved> |
| Goal | <what do the actors expect to get out of this?> |
| Trigger | <what action initiates this use case?> |
| Preconditions | <what actions must have HAD to have happened prior to this taking place?> |
| Post conditions | <what is the desired effect that this use case has?> |
| Basic Flow | <list of steps that occur in this use case, taken by actors> |
| Exceptions | <things that could go wrong, HOW you will handle it> |
| Related | <optional: list of related artifacts> |

US 01.08.01:
After picking from a list of drivers the list of drivers would become grey and unclickable until they accepted. 
| Description | <brief description> |
| Actors | <list of actors involved> |
| Goal | <what do the actors expect to get out of this?> |
| Trigger | <what action initiates this use case?> |
| Preconditions | <what actions must have HAD to have happened prior to this taking place?> |
| Post conditions | <what is the desired effect that this use case has?> |
| Basic Flow | <list of steps that occur in this use case, taken by actors> |
| Exceptions | <things that could go wrong, HOW you will handle it> |
| Related | <optional: list of related artifacts> |

US 02.01.01:
For rider, request object would have .toString() method that changes output depending on state.
| Description | <brief description> |
| Actors | <list of actors involved> |
| Goal | <what do the actors expect to get out of this?> |
| Trigger | <what action initiates this use case?> |
| Preconditions | <what actions must have HAD to have happened prior to this taking place?> |
| Post conditions | <what is the desired effect that this use case has?> |
| Basic Flow | <list of steps that occur in this use case, taken by actors> |
| Exceptions | <things that could go wrong, HOW you will handle it> |
| Related | <optional: list of related artifacts> |

US 08.02.01: 
Requests stored in app file sorted by active, cancelled, completed, etc.
| Description | <brief description> |
| Actors | <list of actors involved> |
| Goal | <what do the actors expect to get out of this?> |
| Trigger | <what action initiates this use case?> |
| Preconditions | <what actions must have HAD to have happened prior to this taking place?> |
| Post conditions | <what is the desired effect that this use case has?> |
| Basic Flow | <list of steps that occur in this use case, taken by actors> |
| Exceptions | <things that could go wrong, HOW you will handle it> |
| Related | <optional: list of related artifacts> |

US 08.03.01:
When offline and request made app will notify that it  can't send request yet. 
When next online app will post request and state that it's online again. 
| Description | <brief description> |
| Actors | <list of actors involved> |
| Goal | <what do the actors expect to get out of this?> |
| Trigger | <what action initiates this use case?> |
| Preconditions | <what actions must have HAD to have happened prior to this taking place?> |
| Post conditions | <what is the desired effect that this use case has?> |
| Basic Flow | <list of steps that occur in this use case, taken by actors> |
| Exceptions | <things that could go wrong, HOW you will handle it> |
| Related | <optional: list of related artifacts> |