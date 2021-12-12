Welcome to the PlanIT_Automation project!

# Setup
Install Cypress in your system first - https://docs.cypress.io/guides/getting-started/installing-cypress#System-requirements

# Install editor of your choice.
I've used Visual Studio Code from - https://code.visualstudio.com/Download

# To Run the tests
From Visual Studio Code editor > Terminal > Type folllowing command to execute ALL tests. 

`./node_modules/.bin/cypress run --headed --spec ".\cypress\integration\Tests\*" --browser firefox --record --key 8db4dba8-6be9-4669-9c03-fbfa9e8e1786 --tag "integration test"`

If you want to execute module specific tests use following flag:

`--spec ".\cypress\integration\Tests\Contact_Tests.js"`
or
`--spec ".\cypress\integration\Tests\Shop_Tests.js"`


Notes:
* Above command will execute all tests on firefox browser. This is commandline way to execute so can be supplied to CI/CD of your choice.
* Execution will be visible on screen. f you need headless execution then just remove" "--headed" from above command.
* Results will be recorded on Cypres Dashboard @ https://dashboard.cypress.io/ (you might need specific account access to view results in dashboard)
* Results will be available on Terminal.
* In case we have more scenarios to cover, the framework would support it. Just define the page elements/objects under Pages folder, define Actions and script your tests as needed.


# Q&A
1. What other possible scenario’s would you suggest for testing the Jupiter Toys application?

Answer. 
      
      1. Login / Logout
      2. Start Shopping feature
      3. Complete E2E Checkout
      4. Empty Cart & Actions
      5. Click Logo, Home to check navigation2
      6. Verify pages content as regression cases.

2. Jupiter Toys is expected to grow and expand its offering into books, tech, and modern art. We are expecting the of tests will grow to a very large number. 1. What approaches could you used to reduce overall execution time? 2. How will your framework cater for this?

Answer.

        - Parallel execution with "--parallel" will be a key to execute multipe tests parallel and minimize execution.
        - Framework has capabilities of catering new tests in appropriate strucure, also will add Tags & TestFilters to ensure categorizing tests
          with appropriate E2E, Smoke, Regression, Validations, etc so it's easy to call them for execution & reference. 
        - Framework has capability to add new tests/files in an appropriate manner so it's easy to use and mantain.

3. Describe when to use a BDD approach to automation and when NOT to use BDD

Answer.


When to use BDD?


       - As per me, BDD should be used for verifying the most important parts of the application using e2e tests. 
       - BDD should also be used to verify the wanted behaviour using integration tests. Sometimes it's valuable to implement BDD with Cucumber for unit tests, 
         but only when the business can benefit from it. 
       - When client or stake holders are none technical and they want to view the test execution result to gain enough confidence on quality, 
         we can use BDD. 
       - In a nutshell, it can be implemented in all the places where the business has reason to have opinions about the behaviour. 

When not to use BDD?

      - When the focus is purely on quality with minimal presentation effort and test execution and results matters for delivery rather gate keepinng.
      - also, when sytem is complex or we are after advance test automation, detailed coding then we should not use BDD.