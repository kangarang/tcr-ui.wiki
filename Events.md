Events
------

Particular events effectively signal changes in state. The following events are organized by the effects they have on state changes.

#### Registry

```
_Application(bytes32 listingHash, uint deposit, string data)
  -> new Listing in Application stage

_Challenge(bytes32 listingHash, uint deposit, uint pollID, string data)
  -> Application stage -> Voting stage

_NewListingWhitelisted(bytes32 listingHash)
  -> Application stage -or- Voting stage -> Registry stage

_ApplicationRemoved(bytes32 listingHash)
_ListingRemoved(bytes32 listingHash)
  -> remove Listing from view

_RewardClaimed(address voter, uint challengeID, uint reward)
_Deposit(bytes32 listingHash, uint added, uint newTotal)
_Withdrawal(bytes32 listingHash, uint withdrew, uint newTotal)
  -> adjust Listing's deposit accordingly
```

#### PLCR Voting

```
PollCreated(uint voteQuorum, uint commitDuration, uint revealDuration, uint pollID)
  -> new parameterization proposal

VoteCommitted(address voter, uint pollID, uint numTokens)
  -> increase committed numTokens for pollID

VoteRevealed(address voter, uint pollID, uint numTokens, uint choice)
  -> decrease committed numTokens for pollID
  -> increase revealed numTokens for pollID

VotingRightsGranted(address voter, uint numTokens)
VotingRightsWithdrawn(address voter, uint numTokens)
  -> user-specific
```