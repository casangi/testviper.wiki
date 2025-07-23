# The VIPER core dependencies tree
<img width="812" alt="VIPER_Dependency_tree" src="https://github.com/user-attachments/assets/8b6ac377-703b-438b-8ee9-4c29ba265fff" />


# TestVIPER Stages and their Dependencies
## Main and Feature Branches
TestVIPER will monitor the health of the components in the main branches of the repositories. Existing integration tests in the testviper repository are executed in this stage and expected to pass.

Feature development is expected to happen in feature branches of one or more components. Components that are not part of the feature development are expected to be installed from their main branch when running integration tests that include the new feature.

Staging - feature branches
- Execute unit and component tests of VIPER components on pushes to feature branches 
- Test results and reports are publised to the Allure Reports in the Staging channel.




