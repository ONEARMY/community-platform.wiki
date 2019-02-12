The initial project was setup with typescript and a fairly strict/opinionated set of typings. It was realised that this had the potential to alienate some devs or make it difficult for those without much ts knowledge to be quickly productive so where we currently stand is:

1. The project will use typescript, to understand the benefits simply type 'why typescript' into google. By retaining typescript we can still enable both ts and js developers, whilst the converse would not be true.

2. We've relaxed the rules and default severity warnings. If there is still a specific convention that keeps annoying you then let us know and we can likely add it to the list if no strong justification.

3. The project is still open to people who would prefer not to use it. To understand the disadvantages type 'why not typescript' into google. You will see various jsx files throughout the project. 

4. When using typescript try to implement well, avoid `any` types where not necessary. If you are confused with terminology, best practice or use then the default contact person should be `@chrismclarke` who would be happy to help you.

## Troubleshooting ESLint
Note, if you are using vscode and are having eslint issues (because a few files use js), you will want to enable the following user settings:
```
"eslint.options": {
    "parserOptions": {
      "ecmaVersion": 6,
      "sourceType": "module",
      "ecmaFeatures": {
        "jsx": true,
        "modules": true
      }
    }
  }
```