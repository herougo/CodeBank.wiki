### Proposed Repo Architecture for Sanja Group

4 repos (can change the names)

- **codebank**: open-source, main ML repo
- **sanja-codebank**: fork of codebank which is kept private within Sanja's group
- **codebank-experimental**: open-source fork of codebank which contains
  - unrefactored code 
  - non-ML code
  - code involving copyright privacy issues
  - code too unstable/hacky to release on "codebank"
  - code with incomplete interfaces
- **sanja-codebank-experimental**: fork of codebank-experimental which is kept private within Sanja's group

### General way of Contributing Code

- if a standardized interface exists: submit to the appropriate place in codebank or sanja-codebank
- otherwise submit to sanja-experimental-codebank or experimental-codebank in one of the following ways:
  - unsorted folder: requires no refactoring
  - part of the code base: requires adapting to the interface
- eventually, once a standardized interface is figured out for functionality in one of the experimental repos, it can be migrated into codebank or sanja-codebank

### Proposed Workflow

- start of the project
  - list sanja-codebank as one of the requirements
- during the project
  - implement functionality using the Code Bank interfaces
  - optional: regularly submit useful functionality to Code Bank
- end of the project
  - submit useful functionality to Code Bank