## Ubyssey Messenger Bot

![](https://cloud.githubusercontent.com/assets/2547035/20957140/d37f1c44-bc02-11e6-8f04-7b6b5269a2da.png)

### Components

1. User (Messenger App)
2. Conversation API
3. Management API
4. Management App
5. Management Database
6. Campaign Database

## User (Messenger App)

A user interacts with the Messenger Bot through the Facebook Messenger app. Through the app, they will be able to:

* Sign up to receive updates
* Set and update preferences (notification frequency, demographic info)
* Receive updates from the bot
* Respond to updates to receive more information
* Access a menu that provides access to current news
* Unsubscribe from the service

## Campaign

A campaign is a predefined conversation flow that is delivered to users. The conceptual structure of a campaign resembles that of a directed acyclic graph, where each node represents a message in the conversation. A message node can have multiple edges, each leading to another node, that represent preset responses to the message.

## Management App (React front-end app)

The Management App uses the Management API to provide an interface for administrators to manage chat campaigns

## Campaign Database (MongoDB)

* Stores information related to chat campaigns
* Accessible by both the Conservation and Management APIs

## Management Database (MongoDB)

Stores non-essential information related to the management app, such as user accounts, permissions, settings
