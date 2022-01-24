Tellormon is used to monitor and maintain the
quality of Tellor oracle data feeds across multiple Tellor networks.
This document contains the initial design.

## Background

Blockchain smart contracts generally do not have access to off-chain data (e.g. internet API endpoints).
The Tellor oracle network provides a mechanism to write reliable data onto the block-chain for use by smart contracts.

Key attributes of the Tellor network include:

- A `Query` defines a request for data.
- Data can have an arbitrary data type (e.g. integer, float, string, bool, complex data structure) 
- A `Reporter` responds to a Query by writing the requested data on-chain. 
- Reporters receive crypto-economic incentives to report honestly and are punished for reporting bad data through a `Dispute` mechanism.
- Data is associated with time using a `DataPoint`, which consists of a data `Value` and a `TimeStamp`.
- A `DataSource` is an object that fetches the current off-chain value of the data for a Query.  It is often used by a Reporter to get the value to write on-chain.

The main purpose of the Tellormon software is to monitor and maintain the quality of Tellor oracle data feeds.

## Requirements

The Tellormon application should:

- Allow the user to choose the Tellor network to monitor
  - Currently TellorX on eth or Rinkeby or TellorFlex on polygon or mumbai
- Show new Tellor network events in real-time, including:
  - New query data submissions.
  - Other events TBD (e.g. tips, votes, disputes).
- Show the reporter sync schedule
  - including the the current *suggested query* for the next reporter submission 

For each data feed, Tellormon should:
 
- Retrieve/display a list of the most recent on-chain DataPoints.  
  - Default to a fixed number of points (e.g. 10)
- Fetch/display the most recent on-chain value, and it's age.
- Fetch/display the current off-chain value using a DataSource.
- Display statistics regarding the most recent on-chain value.
  - For numeric feeds, display the value change and % change.
- Allow a user to choose an on-chain DataPoint and Dispute it's value
- Provide an Alert mechanism
  - Define the conditions that would generate an Alert, and allow user to customize.
  - Provide a mechanism for delivering the alert to the user.

## Future Features

- Vote/Dispute monitor
  - List the current open votes/disputes
  - Show relevant dates/deadlines for each
  - Show current vote counts
- Reporter interface
  - Allow user to submit a value to the oracle

## Design Overview

Tellormon will be a cross-platform front-end for an instance of the 
[`telliot_core.TelliotCore`](https://github.com/tellor-io/telliot-core) application running in the background.
The `TelliotCore` application is a single-threaded Asynchrnous I/O application built using Python's
[asyncio library](https://docs.python.org/3/library/asyncio.html).

Tellormon will have both a command line interface (CLI) and graphical user interface (GUI).

Once Tellormon starts, the user will be required to connect to a Tellor network.  In the GUI, a `File->Connect to Network` 
menu item will open a main docked window showing overall information about the connected network.  

Users will have access to a list of data feeds available on the network and can choose to `Monitor` a data feed.
In the GUI, the `Monitor Data Feed` action will open a child window (docked) that will display information about that feed.
Users will be able to `Set an Alert` on the datafeed, choose an on-chain DataPoint from the feed, and submit a Dispute on a 
DataPoint from the feed.
