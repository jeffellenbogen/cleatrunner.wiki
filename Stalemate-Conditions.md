Stalemate Conditions to include...

#1 If > 15 seconds since last score change (for any snake),
then flip eggs on all live tracks. Flip means turn off current egg at one end, and turn on at the other.

Implementation
* create variable lastScoreChangeTimeMS to mark each time a scoring event occurs (collison, getting a new egg, hitting an opponent with an egg)
* create checkForStalemate function
* create flipEggsOnLiveTracks function


#2 If round timer > 60 seconds
then round ends. Need to flash the snakes when there is only 10 seconds left in round.
