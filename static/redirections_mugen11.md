## parent  
Redirects the trigger to the player's parent. (Player must be a helper.)  
Returns bottom if the player has no parent.  
  
## root  
Redirects the trigger to the root.  
Returns bottom if the player has no root.  
  
## helper  
Redirects the trigger to the first helper found. See the related trigger `NumHelper` in the trigger documentation.  
This is equivalent to `helper(0)`.  
Returns bottom if no helper exists.  
  
## helper(ID)  
`ID` should be a well-formed expression that evaluates to a positive integer. The default is 0, which selects the first helper found.  
The trigger is redirected to the first helper with the corresponding ID number.  
Returns bottom if no such helper exists.  
  
## target  
Redirects the trigger to the first target found.  
This is equivalent to `target(-1)`.  
Returns bottom if the player has no target.  
  
## target(ID)  
`ID` should be a well-formed expression that evaluates to a non-negative integer. The default is -1, which selects the first target found.  
The trigger is then redirected to a target with the corresponding targetID.  
The targetID is specified in the `ID` parameter of a HitDef controller.  
Returns bottom if no such target exists.  
  
## partner  
Redirects the trigger to the player's partner. Normal helpers and neutral players are not considered partners. See the related trigger `numpartner` in the trigger documentation.  
Returns bottom if the player has no partner.  
  
## partner(n)  
`n` should be a well-formed expression that evaluates to a non-negative integer. It defaults to 0.  
The trigger is redirected to the n'th partner, where 0 is the first partner.  
Returns bottom if there is no n'th partner.  
  
## enemy  
Redirects the trigger to the first opponent found.  
Normal helpers and neutral players are not considered opponents.  
See the related trigger `numenemy` in the trigger documentation.  
Returns bottom if no opponent exists.  
  
## enemy(n)  
`n` should be a well-formed expression that evaluates to a non-negative integer. It defaults to 0.  
The trigger is redirected to the n'th opponent, where 0 is the first opponent.  
Returns bottom if there is no n'th opponent.  
  
## enemyNear  
Redirects the trigger to the nearest opponent.  
This is equivalent to `enemyNear(0)`.  
Returns bottom if no opponent exists.  
  
## enemyNear(n)  
`n` should be a well-formed expression that evaluates to a non-negative integer. It defaults to 0.  
The trigger is redirected to the n'th-nearest opponent.  
Returns bottom if there is no n'th-nearest opponent.  
  
## playerID(n)  
`n` should be a well-formed expression that evaluates to a non-negative integer. The argument is required.  
The trigger is redirected to the player with unique ID equal to `n`. See the `ID` and `PlayerExistID` triggers in the trigger documentation.  
Returns bottom if no player with that ID exists.  
