# Ticketbooth.Contract

<table>
<tbody>
<tr>
<td><a href="#norefundblocks">NoRefundBlocks</a></td>
<td><a href="#seat">Seat</a></td>
</tr>
<tr>
<td><a href="#show">Show</a></td>
<td><a href="#ticket">Ticket</a></td>
</tr>
<tr>
<td><a href="#ticketreleasefee">TicketReleaseFee</a></td>
<td><a href="#venue">Venue</a></td>
</tr>
</tbody>
</table>

### Constructor(smartContractState, seatsBytes, venueName)

Creates a new ticketing contract

| Name | Description |
| ---- | ----------- |
| smartContractState | *Stratis.SmartContracts.ISmartContractState*<br> |
| seatsBytes | *System.Byte[]*<br>The serialized array of seats |
| venueName | *System.String*<br>The venue that hosts the contract |

## Properties

### Tickets

Stores ticket data for the contract

## Methods

### BeginSale(ticketsBytes, showName, organiser, time, endOfSale)

Starts a ticket sale, when no sale is running

| Name | Description |
| ---- | ----------- |
| ticketsBytes | *System.Byte[]*<br>The serialized array of tickets |
| showName | *System.String*<br>Name of the event or performance |
| organiser | *System.String*<br>The organiser or artist |
| time | *System.UInt64*<br>Unix time for the event |
| endOfSale | *System.UInt64*<br>The block at which the sale ends |

### CheckAvailability(seatIdentifierBytes)

Checks the availability of a seat

| Name | Description |
| ---- | ----------- |
| seatIdentifierBytes | *System.Byte[]*<br>The serialized seat identifier |

#### Returns

Whether the seat is available

### EndSale

Called after the ending of a ticket sale to clear the contract ticket data

### OwnsTicket(seatIdentifierBytes, address)

Used to verify whether an address owns a ticket

| Name | Description |
| ---- | ----------- |
| seatIdentifierBytes | *System.Byte[]*<br>The serialized seat identifier |
| address | *Stratis.SmartContracts.Address*<br>The address to verify |

#### Returns

Whether verification is successful

### ReleaseTicket(seatIdentifierBytes)

Requests a refund for a ticket, which will be issued if the no refund block limit is not yet reached

| Name | Description |
| ---- | ----------- |
| seatIdentifierBytes | *System.Byte[]*<br>The serialized seat identifier |

### Reserve(seatIdentifierBytes)

Reserves a ticket for the callers address

| Name | Description |
| ---- | ----------- |
| seatIdentifierBytes | *System.Byte[]*<br>The serialized seat identifier |

#### Returns

Whether the seat was successfully reserved

### SetNoReleaseBlocks(noReleaseBlocks)

Sets the block limit for issuing refunds on purchased tickets

| Name | Description |
| ---- | ----------- |
| noReleaseBlocks | *System.UInt64*<br>The number of blocks before the end of the contract to disallow refunds |

### SetTicketReleaseFee(releaseFee)

Sets the fee to refund a ticket to the contract

| Name | Description |
| ---- | ----------- |
| releaseFee | *System.UInt64*<br>The refund fee |


## NoRefundBlocks

Represents the number of blocks before the end of the contract, where refunds are not allowed

### Count

The number of no refund blocks


## Seat

Identifies a specific seat by number and/or letter

## Show

Stores metadata relating to a specific ticket sale

### EndOfSale

Block at which the sale ends

### Name

Name of the show

### Organiser

Organiser of the show

### Time

Unix time of the show


## Ticket

Represents a ticket for a specific seat

### Address

The ticket owner

### Price

Price of the ticket in CRS sats

### Seat

The seat the ticket is for


## TicketReleaseFee

Represents the fee that is charged if a ticket is released from an address

### Amount

The release fee, in sats


## Venue

Stores metadata about the ticketing contract

### Name

Name of the venue
