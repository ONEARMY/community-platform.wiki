Currently we are using the in-built tools for authentication through firebase (with user email/password enabled for sign-up and log in).

Moving forward it's likely that we will want a system that can be used across multiple sites, enabling community members to leverage tools beyond those that we create. There's a number of examples for how to create an identity provider to do this and integrate into different platforms, however more help and research is required.

A few links for starting points include:

[Keycloak](https://www.keycloak.org/)   
[Gluu](https://www.gluu.org/)   
[Ory](https://www.ory.sh/)   
[Auth0](https://auth0.com/)

An example of a platform that does what we are aiming for is:   
[Fairkom](fairkom.eu)

A possible tutorial using Ory can also be found [here](https://www.ory.sh/run-oauth2-server-open-source-api-security/)

An interesting implementation is Patreon, who don't centralise auth but allow 'connecting' to pull certain info:
https://www.patreon.com/apps/featured
https://www.patreon.com/portal/start/oauth-explained