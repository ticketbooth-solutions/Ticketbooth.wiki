# Ticketbooth

## Introduction

Event venues use ticket sales and distribution platforms to sell their tickets. Many of these platforms have gained a bad reputation over their lifetime, due to the massive fees that they charge to the customer. These platforms work exclusively with a venue, offering their services in return for charging extensive fees that are passed on to the customer.

## Background

For sports events and concerts, ticketing platforms work with promoters, which bid against one another to get exclusive deals <sub>(1)</sub> to sell tickets. These platforms pay organisers to sell their tickets, then end up charging additional fees to the customer. In the case of TicketMaster, these fees come in the form of service fees, facility charges, delivery fees, handling fees and many others and TicketMaster takes a profit <sub>(2)</sub> from this.

Artists do not usually get a choice in choosing the ticket seller as this is done by organisers and venues, which can push up attendance fees significantly to their concerts. Elsewhere, different artists have different contracts with the venues for selling tickets to their shows. Some artists receive fixed payment from promoters, while some have more control over ticket prices to their events. Artists may choose to keep their base ticket prices low, while they are sold through platforms which allow secondary sellers to buy up tickets and sell them at a massively inflated price. This is enabled by the ticket brokerages as their revenue comes from a percentage commission.

A study by the US Government Accountability Office <sub>(3)</sub>, concluded that primary and secondary ticket sales companies charge fees on average 27% and 31% of the base ticket sales price when it comes to ticketing for concerts and sports events. It is important to note that this is the fees of the platform and additional fees might be charged by brokers.

All of this means that ticket pricing is not very transparent or fair. Ticketing platforms and marketplaces primary goal, of profiting from the customer, leads them to actively prevent competition in the market. It would seem that the market needs some way to become more transparent, competitive and simpler, which is where smart contracts can help.

## Ticketing platforms

### TicketMaster

TicketMaster is a ticketing platform operating worldwide, that sells tickets exclusively for venues and provides the ability to relist tickets on to their resale platform. TicketMaster fees vary significantly, though they charge many different fees depending on the event. Their booking fees are typically around 14% though they have many additional, hidden charges. Relisting tickets on their platform has a fee, as does taking out refund cover. TicketMaster have commonly been known to take up to 42% extra <sub>(4)</sub> on the price of a ticket and in some cases even more.

TicketMaster offers worldwide shipping and creates seating plans for large venues. They mostly work with large theatre companies, sporting venues and arenas.

### Eventbrite

Eventbrite is a ticketing platform that operates worldwide. They have pricing policies per country, charging service fees of anywhere up to 9% + a fixed fee per ticket. Eventbrite fees are not refundable except for exceptional circumstances.

They have different plans, offering worldwide shipping, integration with marketing platforms, sale through Facebook and their ticketing app. Organisers can take on higher booking fees to integrate with additional services they provide, such as creating seating plans.

### StubHub

StubHub is an international ticket brokerage which allows individuals to list tickets. Their fees are variable, with a buyer and sellers fee that is different depending on the event, time and location. StubHub buyers and sellers fee seem to average around 10-15% each.

Brokers can list tickets on StubHub without a price cap. Therefore, for brokers to make a profit, the customer ends up paying the base price of the ticket, along with the buyer and seller fee and whatever additional fee the broker decides to add.

### TicketSource

TicketSource is a ticketing platform that operates in the UK, USA and EU. TicketSource charge booking fees, of either 4.5% or 7%, depending on the payment processing method. Additional fees are charged by TicketSource, which can include a refund cover fee, where refunds are handed out in exceptional circumstances and mobile/postal ticket delivery fees.

TicketSource offers integration of marketing tools to enable venues to promote events, along with a seating plan designer and front of house reports.

## The solution

### Enabling market competition

By creating a smart contract for ticket sales, which anyone can interact with, companies cannot get exclusivity rights to sell or promote an event. This is because any individual can buy a ticket directly from the contract, for the base price. A promoter or ticketing company can build their applications or services to interact with these smart contracts, therefore the barrier to entry into the market is no longer the relationship with the venue.

### Combatting brokers

Brokers offer little to no benefit to the organiser or the venue and they offer no benefit to the customer. Ticket brokerages encourage middlemen to enter the market, with the sole purpose to profit. Event promoters use brokerage platforms to sell more tickets and limit their financial risk, though when there is more competition promoters can choose whether or not to take on this risk. Therefore, to combat brokers, the contract needs to do two things:

* It should not allow resale of tickets for profit - instead it should have a refund policy and/or controlled p2p sale.
* Tickets could be tied to identity, by including a customer name in the ticket sale.

### Transparency

To make the process transparent, non personally-identifying data that is persisted to the contract should be publicly available, where possible via logs, so that gas is not required to access it. This data would be related to the venue and the sale, so it would include the details about the show, the end of the sale and the contract policies, such as resale or refund policy.

## Vectors of attack

### Buying up tickets to limit availability

A malicious party might decide to buy up tickets to limit the overall availability, with the intention to refund or sell on the tickets at a future time. To combat this, the contract owner should be able to set a ticket release fee, which is charged when ticket ownership is transferred, discouraging any of this activity. It should also be possible to set a limit for the latest block a ticket can be sold.

### Third party selling outside the contract

A third party could potentially buy tickets and attempt to sell them outside the contract. This party would hold ownership of the ticket, but give the secret that allows them to enter a venue to their customer. To prevent this, personal-identifying information could be included in the transaction to buy the ticket, which can be verified on entry.

The options for this that have been considered are to use a person's name or phone number. Each has its own advantages and disadvantages which comes with it.

| Method       | Advantages           | Disadvantages         |
|--------------|----------------------|-----------------------|
| Name         | Easily verified      | Customer requires ID  |
| Phone number | Unique to individual | Difficult to verify   |

Using a name and requiring ID on the door is something that some venues currently do. It is a strategy that works already, and there would not be any issues with encouraging the adoption of ID checks at venues which have this policy in place.

The add this into the contract, a field would be added to Ticket to represent the customer name, which would be set when a seat is reserved. On the contract, a method could be called which returns the customer name, if called by a whitelisted address.

## References

1. [TickPick, How the ticket industry works](https://www.tickpick.com/blog/ticket-industry-ticket-resale-ticketmaster/)
2. [Ticketmaster, How are ticket prices and fees determined](https://help.ticketmaster.com/s/article/How-are-ticket-prices-and-fees-determined?language=en_US)
3. [US Government Accountability Office, Event ticket sales](https://www.gao.gov/products/GAO-18-347)
4. [The Sun, TicketMaster ticket resale fees](https://www.thesun.co.uk/money/8853790/ticketmaster-ticket-resale-system-fees/)

