Due to the current architecture which lets web clients talk to Firebase services directly, we decided it's end-to-end testing 
done by Cypress. That means all Cypress tests are executed against a dedicated firebase project which is different to development and staging. Hence, you 
notice data in testing are completely different to what you see when developing. In addition, the testing app starts at the port
`localhost:3456` which all tests are run against.

To start the app in the testing mode, use `$ yarn start:ci`. It's only recommended when you write tests or fix bugs that are reported with Cypress tests. For development, please stick to the default app `$ yarn start`  