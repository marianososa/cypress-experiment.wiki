* After migrating to cypress 10, the cucumber preprocessor throws an error related to the stepsDefinitions folder. 
This was solved by adding the following line into the package.json file  
`  "cypress-cucumber-preprocessor": {`
    `"nonGlobalStepDefinitions": true,`
    `"stepDefinitions": "./cypress/e2e"`
  `}`
