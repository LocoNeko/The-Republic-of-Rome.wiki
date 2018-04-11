19 Types of proposals :  
* Consuls
* Pontifex Maximus
* Dictator
* Censor
* Prosecutions
* Governors  

**Other business** (_can be proposed in any order, senate can be adjourned anytime_) :  
* Rhodes  
* Concessions
* Land bills
* Commander
* Garrison
* Deploy
* Recall
* Reinforce
* Recall Pontifex
* Priests
* Consul for life (_**Anytime**_ after Consuls elections)  
* Minor  

**Special proposals**:
* Assassin Prosecution  
  
**Not a proposal, but happens during Senate**:  
* Automatic recalls (which are not exactly proposals)  

**Extra status** :
* Unanimous defeat : tells us to solve the way the Presiding Magistrate handles his defeat before proceeding

***

# Mandatory Proposals

## Consuls : 
**Flow** : content -> vote -> agree (consuls agree which consul they are)  
**4 Parameters** : Senator 1, Senator 2, Rome Consul Senator, Field Consul Senator
* Propose a pair  
* The pair is always recorded with SenatorIDs sorted alphabetically, in order to identify (1,2) and (2,1) as equal

> **DECISION**: After successful vote, the 2 senators agree between themselves who will be what, or roll dice if they can't agree (This is not a proposal)  

## Dictator :  
**Flow** : agree (consuls agree to nominate) -> content -> vote (none if consuls agreed) -> appoint (MoH)  
**3 Parameters** : Senator, Appointment, MoH
* First of all, conditions must be fulfilled (3+ active wars OR 1 war of 20+ strength)  
* Both consuls agree to appoint : This is not a normal proposal, the Appointment flag is set to TRUE  
* OR President calls for an election  
* OR Any player with a tribune calls for an election
* The phase should not change before both the president AND players with tribunes have had a chance to propose a dictator  

> **DECISION**: After vote, Dictator appoints MoH (This is not a proposal)  

## Censor :  
**Flow** : content -> vote (or auto)    
**1 Parameter** : Senator
* Must have a prior consul marker  
* May succeed himself  
* Is elected automatically if there is no choice left  
* Temporarily accessible to all senators if no prior consuls present  

## Prosecutions :  
**Flow** : content -> agree (prosecutor) -> vote (+appeal)    
**5 Parameters** : Accused senator, Reason , Prosecutor, Prosecutor accepts (boolean), Popular appeal (boolean)
* Censor is president  
* 2 minor or 1 major  
* Unanimous defeat applies : stepping down means ending prosecutions  
* We **must** remove the "corrupt" flag for all senators at that point, in order to be able to set it again during Governors recalls

***

**Warning : all proposals below are basically optional (Governors elections can be optional if there is provinces but they all already have a governor, in which case, a governor election is a recall)  
This means : always give the opportunity to players other than the HRAO to make proposals.**

***

## Governors :
**3X Parameters** : Senator1, SenatorAccepts1, Province1, Senator2, SenatorAccepts2, Province2, ... , SenatorX, SenatorAcceptsX, ProvinceX
* Recall : There is no such thing as a "recall proposal". A recall is simply a governor proposal for a province that already has a governor, as long as it's not his first term there.
* The SenatorAccepts parameter is only used if the governor is a returning governor AND there is other choices than him. Possible values : 'PENDING' - not yet set , 'NA' - Not applicable (this is not a returning governor) , TRUE - Accepts , FALSE - Refuses

> **DECISION**: Prior to vote, the Senator must consent to the governorship if he is a returning governor AND there is other choices than him.  

## Rhodes :
**No Parameters**  
The chance to make this proposal must be given to every party with a ProposalHow (President, Tribune) but only in the case Event 176 "Rhodian Maritime Alliance/Increased Rhodian Involvement" is in play.

***

# Other Business
Proposals below are optional and can be conducted in any order

### Concessions :
**2X Parameters** : Senator1, Concession1, Senator2, Concession2, ... ,SenatorX, ConcessionX

* Can be grouped
* Can only be proposed once per Senate phase, flip them if rejected
* Land commissioner only if Land Bill is in effect. **Must be removed** at the end of the Senate phase if this condition doesn't apply anymore

### Land bills :
**5 Parameters** : Type, Sponsor, Co-Sponsor, Sponsor accepts, Co-Sponsor accepts.
* Type : groups passing land bills (types 1 , 2 or 3) and repeals (types -2 or -3, there is no repeals of type -1)
* Co-Sponsor : There is no Co-Sponsor for a repeal
* Assassination for land bill is a special option possible only during Land Bill vote.

> **DECISION**: Before vote, Sponsor and Co-Sponsor must accept/reject appointment. In case of a repeal, there is no Co-Sponsor

### Forces :
**6 Parameters** : Legions , Fleets , Disband Regulars , Disband Veterans , Disband Fleets , Disband specific veterans
* Legions : A number of Legions to recruit
* Fleets : A number of Fleets to recruit
* Disband Regulars : A number of regular legions to disband
* Disband Veterans : A number of veteran legions (without loyalty) to disband
* Disband Fleets : A number of fleets to disband
* Disband specific veterans : A list of legion numbers separated by ',' each being a veteran legion loyal to a specific Senator that must be disbanded

### Garrisons :

### Commander:
**5X Parameters** : Commander, Conflict, List of legions, Number of Fleets, Consent
* Commander : SenatorID of the commander
* Conflict : The card ID of an Active, Imminent, Unprosecuted or Inactive Conflict
* List of legions : A number of regular legions, A number of veteran legions, and an optional list of specific veteran legions to send, all separated by ','
* Number of fleets : A number of fleets
* Consent : Whether or not the Commander agrees to be sent without the minimum forces. NULL by default, FALSE|TRUE otherwise

> **DECISION** : The Commander's consent, if applicable. 

### Recall :

### Reinforce :

### Recall Pontifex :

### Priests :

### Consul for life :
**1 Parameter** : Senator

### Deploy :
> **DECISION**: The commander may refuse to go if the force is inadequate. This decision is made before the vote.

***
# Special Proposals  

## Assassin Prosecution :  
_This one is special, it happens on a ad hoc basis_  
**1 Parameter** : Party of the assassin
* Censor is president  
* No prosecutor

## Automatic Recalls :  