# GitHub Workflow Configuration

## Stage 1 - Main Branch
The GitHub workflow for stage 1 will be triggered on push and pull request events for the main branch of the repositories.

The workflow will execute the following steps:

1. Set up OS matrix to run tests
2. Set up Python versions matrix
3. Install dependencies
4. TBD Run VIPER unit tests
5. TBD: Run component tests
6. Run TestVIPER integration tests
7. Collect test results and code coverage
8. Publish results in testspace (TBD)

## Stage 2 - Feature Branch
The GitHub workflow for stage 2 will be triggered on push and pull request events for the feature branch of the repositories.

The workflow will execute the following steps:

1. Set up OS matrix to run tests
2. Set up Python versions matrix
3. Install dependencies
4. TBD Run VIPER unit tests
5. TBD: Run component tests
6. Run TestVIPER integration tests
7. Collect test results and code coverage
8. Publish results in testspace (TBD)

The results will disappear (to-beconfirmed) from Testspace after branch is deleted.
