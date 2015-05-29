# Game Entity

$id (int , Generated value , key)  
$name (string)      
$turn (int , default 0)  
$phase (string , default 'Setup')  
$subPhase (string , default 'PickLeaders')  
$censorIsDone (bool , default FALSE)  
$senateAdjourned (bool , default FALSE)  
$scenario (string)  
$variants (array)  
$eventTable (array)  
$events (array)  
$appealTable (array)  
$landBillsTable (array)  
$unrest (int)  
$treasury (int)  
$initiative (int)  
**_Time-related_**    
$created (datetime)  
$timezone (string)  
$localised (bool , default FALSE)  
_**Relations**_    
$parties (ONE-TO-MANY Party, mappedBy game)  
$decks (ONE-TO-MANY Deck , mappedBy game)  
$legions (ONE-TO-MANY Legion , mappedBy game)  
$fleets (ONE-TO-MANY Fleet , mappedBy game)  
$messages (ONE-TO-MANY Message , mappedBy game)  
_**[FORUM-RELATED]**_    
$currentBidder (ONE-TO-ONE Party)  
$persuasionTarget  (ONE-TO-ONE Senator , Joined name="persuasionTarget_id", referencedColumnName="internalId" , nullable)

# Party Entity
$id (int , Generated value , key)  
$name (string)  
$user_id (int)  
$userName (string)  
$readyToStart (bool , default FALSE)  
$lastUpdate (datetime)  
$assassinationAttempt (bool , default FALSE)  
$assassinationTarget (bool , default FALSE)  
$treasury (int)  
$isDone (bool , default FALSE)  
_**Relations**_    
$game (MANY-TO-ONE Game, inversedBy parties)  
$hand (ONE-TO-ONE Deck, mappedBy: inHand)  
$senators (ONE-TO-ONE Deck, mappedBy: inParty)  
$leader (ONE-TO-ONE Senator, mappedBy: leaderOf , default NULL)  
$messages (MANY-TO-MANY Message , mappedBy: recipients  