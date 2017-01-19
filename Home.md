### Project Architecture

![](https://cloud.githubusercontent.com/assets/2547035/20957140/d37f1c44-bc02-11e6-8f04-7b6b5269a2da.png)

#### Proposed Change to Architecture

Rather than having the campaign database accessible by both the conversation API and the management API, the database will be accessible exclusively by the management API, and the conversation API will make requests to the management API periodically to retrieve campaigns.

This removes a dependency between the management API and the conversation API, allowing for schema changes in the campaign database without needing to update the conversation API, assuming that the public management API does not include any backward compatible changes as part of the new version.

### Components

1. [Messenger App](https://github.com/ubyssey/chatbot/wiki/Messenger-App) (Web, iOS, Android, etc)
2. [Conversation API](https://github.com/ubyssey/chatbot/wiki/Conversation-API) (Node.js + Express)
3. [Management API](https://github.com/ubyssey/chatbot/wiki/Management-API) (Node.js + Express)
4. [Management App](https://github.com/ubyssey/chatbot/wiki/Management-APP) (React)
5. [Management Database](https://github.com/ubyssey/chatbot/wiki/Management-Database) (MongoDB)
6. [Campaign Database](https://github.com/ubyssey/chatbot/wiki/Campaign-Database) (MongoDB)