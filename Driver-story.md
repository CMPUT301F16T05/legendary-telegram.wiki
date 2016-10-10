all tests should be done with controlled test users and jobs

Design questions:

	real time updating for job list?

	if not, then what interval to use (suggest 30-60 seconds)

	acks are a guaranteed interrupt, should it proc a refresh as well?

D1: view list of all available jobs and their details

	check that the fields loaded in the list match the test jobs

D2: filter by text in name/description

	set filter to a specific keyword and check length of list

D3: filter by start and/or end location

	set filter to a specific location and check length of list

D4: show whether I have accepted something

	mark job with ID that is user, field should return a certain flag

D5: show whether someone else has accepted something 

	mark job with ID that is not user, field should return a certain flag

D6: show that a rider has accepted my offer and give me an ack for the ack

	present dialogue and click button somehow

D7: hide all other listings once job is accepted

	mark job as acked, verify list is length of one

D8: provide option to mark as complete or cancelled

	mark job as acked, verify existence of two extra buttons

D9: mark as complete

	remove job from list, process payment, refresh list 

D10: cancel job

	remove job from list, do not process payment, refresh list

D11: refresh list with all options

	request list update

D12: OFFLINE refresh fail

	notify user, try pull again after set interval, do not display more failure to user, notify when connected

D13: OFFLINE push fail, job still available when reconnected

	notify user, try pull again after set interval, do not display more failure to user, notify when connected

D14: OFFINE push fail, job not available

	notify user, try pull again after set interval, do not display more failure to user, notify when connected