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


## Conversation API (Node.js + Express) 

The Conversation API will handle the following:

* Distribute scheduled chat campaigns to users
* Receive webhooks from users and route them to campaigns
* Deliver responses to user messages using the Send API

### Endpoints

**receive-webook** 

`POST /receive`

Receive incoming webhook from Facebook


***

### Components

* **WebhookController** - Receives webhooks and routes them to Campaign, Menu, or Onboarding controller
* **CampaignController**
* **MenuController**
* **OnboardingController**
* **CampaignWorker** - Periodically checks database for new campaigns (using something like node-cron)

## Management API (Node.js + Express) 

The Management API will provide RESTful endpoints to manage chat campaigns

### Routes

****

**campaign-list** `GET /campaigns`

List all campaigns

***

**campaign-detail** `GET /campaigns/{id}`

Get campaign with given id

***

**campaign-analytics** `GET /campaigns/{id}/analytics`

Get analytics for campaign with given id

***

**campaign-create** `POST /campaigns`

Create new campaign

***

**campaign-update** `PATCH /campaigns/{id}`

Update campaign with given id

***

**campaign-delete** `DELETE /campaigns/{id}`

Delete campaign with given id

***

**login** `POST /login`

Attempt to authenticate user

***

**logout** `GET /logout`

Logout current user

***

**profile-detail** `GET /profile`

Get current user

***

**profile-update** ``POST /profile``

Update user information

***

**menu-detail** `GET /menu`

Get current chat menu settings

***

**menu-update** `POST /menu`

Update chat menu settings

***

**onboarding-detail** `GET /onboarding`

Get current chat onboarding settings

***

**onboarding-update** `POST /onboarding`

Update chat onboarding settings

***

## Management App (React front-end app)

The Management App uses the Management API to provide an interface for administrators to manage chat campaigns

## Campaign Database (MongoDB)

* Stores information related to chat campaigns
* Accessible by both the Conservation and Management APIs

## Management Database (MongoDB)

Stores non-essential information related to the management app, such as user accounts, permissions, settings
