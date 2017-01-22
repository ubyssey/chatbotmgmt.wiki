# Introduction
This page is an overview of the candidate technology stacks for implementing various components of the chatbot, and an analysis of the strengths and weaknesses of each.

# Language Considerations
The Ubyssey's current tools are implemented largely in Python and JavaScript; as such, it will be advantageous to select a stack based around one of these languages, barring a compelling reason to use an alternate language. In particular, the flexibility for developers from other areas of the Ubyssey to understand and contribute to the chatbot application, as well as migrate to the project following turnover, will improve the maintainability and longevity of the application.

## Portability of Utilities
When selecting a language, we should bear in mind portability of utility classes; in particular, if we select a uniform language across all components of the project, utility classes, particularly for modelling and (de)serializing campaign data.

# Conversation API
This Conversation API is likely to be the highest use component of the application, as it will be involved in every interaction with a user. Bearing this in mind, performance is as critical concern in selecting a stack for implementing it. An attractive paradigm for this component is therefore an [event loop](https://en.wikipedia.org/wiki/Event_loop), allowing for nonblocking I/O, and allowing for a single worker process to potentially scale to many thousands of concurrent conversations.

The Conversation API will interact with the Facebook Messenger API through incoming and outgoing HTTP requests.

The obvious candidates, given the above considerations, and the language constraints, are node.js, or an asyncio-based Python solution. Let us examine each more carefully.

## Node.js
Node.js has been proven to scale to many thousands of concurrent connections, and has a large body of available open-source modules written around asynchronous I/O. As well, it has the Express framework, a proven base for running event loop-based HTTP servers.

The most prominent disadvantage to this stack is the JavaScript language itself, and as this application will be exclusively server-side, there is little advantage to using JavaScript to support execution of server code on the client beyond utility classes.

JavaScript is a subtle language with a small standard library, requiring great discipline to program effectively for. Additionally, its weak IDE support precludes programs written in it from being easily refactored.

## Python
Since Python 3.4, the standard library has included a module called `asyncio` for managing asynchronous I/O and running event loops. The library represents a set of primitives for programming asynchronously, and a pluggable interface for the underlying event loop management library, providing flexibility to change the event loop used in the future. There is currently [a Python interface](https://github.com/saghul/pyuv) for the `libuv` library that backs node.js, making the core of node.js's performance accessible in Python.

A disadvantage of Python is that it is not backed by the wealth of asynchronous libraries available for node.js; however, there is an [asynchronous MongoDB driver](https://github.com/mongodb/motor) and an [asynchronous HTTP client/server library](https://github.com/KeepSafe/aiohttp) available today for Python; both appear to be well-maintained.

Python has proper IDE support in the form of [PyCharm](https://www.jetbrains.com/pycharm/) (free for students), providing an advantage over JavaScript in the form of developer support. Python also has more robust language features, notably including class-based inheritance, which is generally more approachable than JavaScript's prototypical inheritance.

# Management API
The Management API will expose simple REST endpoints over HTTP, and will be lower-traffic than the Conversation API, as it will not be necessarily involved in each conversation. As such, it does not have many special design considerations. It therefore makes sense to implement the Management API with either Django or node.js/express, whichever is preferred by the group.

# Management Application
The Management Application must be written in HTML/CSS/JavaScript as it will run in a web browser. In this case, it makes sense to stick with the existing tech stack used on client-side applications at the Ubyssey, React/SASS, for continuity between projects, and the stack's battle-tested nature.