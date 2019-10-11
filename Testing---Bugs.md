Bugs accompanied with Cypress tests aim to help contributors reproduce them quickly and eliminate miscommunication between reporters 
and contributors. Contributors need [a very basic understanding about Cypress](https://docs.cypress.io/guides/getting-started/writing-your-first-test.html#Add-a-test-file)
 to get started (less than 20 mins of reading). You can skip the tutorial if you're already familiar with to Cypress

The typical workflow for fixing a bug:

- Create your own branch off the branch **master**
`$ git checkout -b your_branch master`

- Start the app in the testing environment. If you haven't installed any dependency for the app yet, please run `yarn` before proceeding
`$ yarn start:ci`

- Open Cypress dashboard
`$ yarn cy:open`

- On the dashboard, start the bug tests by clicking onto `bug.spec.ts`. You will see no test found because all bug tests are skipped by default. 
Open the `bug.spec.ts` file with a text editor, find your bug with its github issue ID and replace `it.skip` with `it`.
Come back to Cypress dashboard and see how the bug is reproduced.
For example: `it.skip('[636]', ...` => `it('[636]', ()...`