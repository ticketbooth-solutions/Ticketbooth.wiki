# Ticketbooth

## Introduction

Event venues use ticket distribution platforms such as TicketMaster and StubHub to sell their tickets. These platforms are well established and work with promoters, which bid against one another to get exclusive deals. Platforms like TicketMaster end up charging additional fees to the customer, commonly between 10-15% of the original ticket price. Some of this comes from 'service fees' which are used to pay the venue, for allowing them to sell tickets on their behalf, as they profit from other fees they charge the customer. Resale platforms charge fees to brokers, in some cases up to 50% of the ticket value, further increasing ticket prices to the end customer. 

Artists and event organisers generally do not get a choice in choosing the ticket seller as this is done by venues, many of the larger ones, particuarly in the US and UK, working exclusively with TicketMaster. Elsewhere, different artists have different contracts for selling tickets to their shows. Some artists and event organisers receive fixed payment from promoters, while some have more control over ticket prices to their events. Artists may choose to keep their base ticket prices low, while they are sold through platforms which allow secondary sellers to buy up tickets and sell them at a massively inflated price. This is enabled by the ticket brokerages as their revenue comes from a percentage commission.

All of this means that ticket pricing is not very transparent or fair. Ticketing platforms and marketplaces primary goal, of profiting from the customer, leads them to actively prevent competition in the market. It would seem that the market needs some way to become more transparent, competitve and simpler, which is where smart contracts can help.

## The solution

### Enabling market competition

By creating a smart contract for ticket sales, which anyone can interact with, companies cannot get exclusivity rights to sell or promote an event. This is because any individual can buy a ticket directly from the contract, for the base price. A promoter or ticketing company can build their applications or services to interact with these smart contracts, therefore the barrier to entry into the market is no longer the relationship with the venue.

### Combatting brokers

Brokers offer little to no benefit to the organiser or the venue and they offer no benefit to the customer. Ticket brokerages encourage middlemen to enter the market, with the sole purpose to profit. Event promoters use brokerage platforms to sell more tickets and limit their financial risk, though when there is more competition promoters can choose whether or not to take on this risk. Therefore to combat brokers, the contract need to do two things:

It should not allow resale of tickets for profit - instead it should have a refund policy and/or controlled p2p sale
Tickets need to be assigned to an individual

### Transparency

To make the process transparent, non personally-identifying data that is persisted to the contract should be publicly available, where possible via logs, so that gas is not required. This data would be related to the venue and the sale, so it would include the details about the show, the end of the sale and the contract policies, such as resale or refund policy.

## Vectors of attack

### Buying up tickets to limit availability

A malicious party might decide to buy up tickets to limit the overall availability, with the intention to refund or sell on the tickets at a future time. To combat this, the contract owner should be able to set a ticket release fee, which is charged when ticket ownership is transferred, discouraging any of this activity.

### Third party selling outside the contract

A third party could potentially buy tickets and attempt to sell them outside the contract. This party would hold ownership of the ticket, but give the secret that allows them to enter a venue to their customer. To prevent this, personal-identifying information needs to be included in the transaction to buy the ticket.

The options for this that have been considered are to use a person's name or phone number. Each has its own advantages and disadvantages which comes with it.

| Method       | Advantages           | Disadvantages         |
|--------------|----------------------|-----------------------|
| Name         | Easily verified      | Customer requires ID  |
| Phone number | Unique to individual | Difficult to verify   |


