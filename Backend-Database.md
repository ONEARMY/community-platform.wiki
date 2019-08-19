### Update - 2019-08-19
A number of changes are planned, additional documentation required to include:
- Endpoints - what they are, how to use them, and how to add more
- Clients - what they are, how to use them, and how to add more
- Schema, indexes and version control
- Data CRUD API and default flow patterns

### Update - 2019-07-12
Dexie has now been added to the project as a simple wrapper around local indexeddb. This provides an additional way to save data offline beyond firestore's own offline sync. It is currently used with the map module to bypass firestore when initially retrieving the list of all map pins, instead pulling from a different api endpoint, caching locally and subscribing to updates.

# Main
Firebase has been the backend of choice since the start of dev as it enabled us to get up and moving very quickly. Firestore is their preferred database (realtime more expensive/less flexible unless streaming large numbers of records). More discussion on this on the v4-website-dev slack channel (December 28th 2018)

We want to avoid being locked into this ecosystem forever, and so will plan to implement our own permissions microservice to handle who can access what in the database (instead of using firebase permissions) - this was discussed on slack

We have had interest from a community member to implement a separate graph database which in the future could link to a recommendations system.

A discussion has been started around this topic here:
https://github.com/OneArmyWorld/onearmy/issues/429

Current suggestion from Chris would be possibly to focus on a middle layer such as prisma, which could then be attached to either mongodb, mysql or postgresql dbs and provide a graphql interface (e.g. apollo). Challenge will be to also support offline-first capabilities, alternatives could include couch/pouchdb or aws appsync as a full solution or tortoisedb which can pair with mongo. 