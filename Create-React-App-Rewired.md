## Update 14/6/2020   
The app is built on top of `create-react-app`, using `react-app-rewired` to add custom scripts to the build. You can see these in `config-overrides.js`, currently just custom service worker behaviour.


***
The platform was originally built on top of create-react-app. Quite quickly we felt the need to eject in order to add a custom loader to support scss (since deprecated in favour of styled-components). Whilst this gives a lot more flexibility it also makes it much harder to apply major version updates to react. 

Currently enzyme testing requires a custom config, and so we will be sticking with an ejected app and manually updating as required.

Note, latest scripts make it easier to allow skip_waiting for service worker (a previous custom implementation) so that could help migration: https://github.com/facebook/create-react-app/issues/5316#issuecomment-496292914