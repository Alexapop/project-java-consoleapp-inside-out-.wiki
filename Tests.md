The project includes tests to verify the main application behaviour, including domain entities, use cases, repository operations, and console interactions.
The tests are written with JUnit 5 and executed with Maven. JaCoCo is used to measure code coverage.
Test results: 
- Total tests: 17
- Failures: 0
- Errors: 0
- Instruction coverage: 72%
- Build status: BUILD SUCCESS
The tests cover operations such as
:
- Creating and authenticating a password
- Adding, modifying, listing, filtering, and deleting moments
- Console input and output
- Empty-result scenarios

Run the tests with:
`mvn test`

<img width="1621" height="602" alt="tests" src="https://github.com/user-attachments/assets/493a9633-a828-4a15-9ffd-94389fc910c1" />

<img width="647" height="541" alt="testing-test-explorer-vs" src="https://github.com/user-attachments/assets/06ef33c0-ec1d-40b4-ae14-8a1092936eb3" />

<img width="1392" height="312" alt="coverage-tests" src="https://github.com/user-attachments/assets/10b39583-d790-47ec-80d0-9a5f4b339256" />
