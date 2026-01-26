# The VIPER core dependencies tree
<img width="812" alt="VIPER_Dependency_tree" src="https://github.com/user-attachments/assets/8b6ac377-703b-438b-8ee9-4c29ba265fff" />


# TestVIPER Stages and their Dependencies
## Main Branch
TestVIPER will monitor the health of the components in their `main` branches. Existing integration tests in the testviper repository are executed in this stage and expected to pass.

Feature development is expected to happen in feature branches and merge to the `develop` branch that itself will be merged to `main` at a later stage determined by the development cycle.

TestVIPER will dispatch the execution of integration tests on the event of merges to the `main`
branches of the relevant components.


## Staging - Develop Branch
Feature development happens on feature branches created off the `develop` branch. TestVIPER will
dispatch the execution of integration tests on the event of merges to the `develop` branch of the
relevant components.

New features may need new integration tests or updates to existing ones and this development work will happen in features branches of TestViper. In a similar way, TestVIPER will have a Develop branch (aka Integration branch) to execute the code available in the Develop branches of the components.

- Execute unit and component tests of VIPER components on pushes to the `develop` branches 
- Test results and reports are publised to the Allure Reports in the Staging channel. (TBD).




