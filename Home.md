Welcome to the silux wiki!
From here, you will find the documentation, examples and links to interesting ressources.

### About silux

Silux is a minimalist frontend framework that uses a virtual DOM approach based on [snabbdom](https://github.com/snabbdom/snabbdom). It implements a [flux architecture](https://facebook.github.io/flux/docs/in-depth-overview/), utilizing stores and actions/intends to manage application state. In contrast to the original architecture, actions can be dispatched to a single store directly. Stores implement a plugin architecture which allows them to be extended with custom functionality through plugins/middlewares.

As a core extension, silux ships a router and a router-plugin that manipulates the browsers history API.

