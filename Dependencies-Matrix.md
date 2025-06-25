# The VIPER core dependencies tree
<img width="812" alt="VIPER_Dependency_tree" src="https://github.com/user-attachments/assets/8b6ac377-703b-438b-8ee9-4c29ba265fff" />


# TestVIPER Stages and their Dependencies
## Stage 1 - Main Branch
TestViper will monitor the health of the components in the main branches of the repositories. Existing integration tests in testviper are executed in this stage and expected to pass.

TBD: should we execute unit and component tests of VIPER components as part of the CI pipeline of TestVIPER?

## Stage 2 - Feature Branch
Feature development is expected to be done in feature branches of one or more components. Components that are not part of the feature develpment are expected to be in their main branch for the integration tests that include the new feature.


