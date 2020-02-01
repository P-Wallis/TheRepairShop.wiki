**Note: Due to Sean being locked out of his github account, info will appear here only after it can be copied from google docs.**

## Player
* Controls the character that receives the items that need to be repaired.
* Then the item is brought to the station for it to be repaired.
* A progress bar appears above the station.
* An icon appears to indicate to the player that the repair is completed.
* Player then picks up the item and brings it to the "Out" window.
* Some items will need multiple things fixed, which means that they will need to go to multiple stations before the repair is complete.

## NPCs
* Repair Experts
  * Stay at their repair stations.
  * Accepts item from player, if they are not already busy.
  * Alerts player when they are done.
  * New timer starts.
  * Player must take item from them before the timer expires.
  * If they do not, the expert will get upset with the player and will yell at them.
* Customers
  * When a customer “enters the shop” an item will show up in the “In” queue, and they will receive a ticket on when the item will be done by.
  * A customer ticket will pop up from the bottom of the screen and a progress bar will appear in the ticket.
  * The customer will be “back in the shop” when their progress bar completes.
  * If the item is in the “Out” queue then the order is complete, the player is rewarded with 5 stars of reputation and the ticket will go away.
  * Else, a failure sound plays so the player knows that their reward has decreased, one star is deducted from the repair reward and a new progress bar appears in the customer ticket.
  * This can be repeated up to 4 more times, meaning the lowest reward a player can get from completing a repair is 1 star.
