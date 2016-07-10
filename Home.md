### Parties Plugin Documentation

* $this->inParty($player) - Detects if player is in a party and returns true/false
* $this->isPartyLeader($player) - Detects if player is party leader and returns true/false
* $this->createParty($player) - Creates a party for the player
* $this->disbandParty($player) - Disbands player's party
* $this->leaveParty($player) - Leaves party as the player
* $this->invitePlayer($p1, $p2) - Sends and invite from $p1 to $p2
* $this->kickPlayer($p1, $p2) - Kicks $p2 from $p1's party
* $this->acceptedParty($p1, $p2) - After $p1 accepts $p2's party request
* $this->partyCount($p) - Counts all players in $p's party
* $this->getPartyMembers($p) - Returns an array of each player in $p's party


### How to get all players in a player's party
		foreach($this->getServer()->getOnlinePlayers() as $pl){
                        $this->parties = $this->getServer()->getPluginManager()->getPlugin("Parties");
			if($this->parties->inParty($pl) == true){
				if($this->parties->parties[$pl->getName()] == $p->getName()){
					//YOUR CODE HERE
				}
			}
		}
