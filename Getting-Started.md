# Project structure

ECARF source code is organised as a Maven parent project with a number of child modules:
* **ecarf-ccvm** This module contains the code that runs on the coordinator node and is build as a runnable Java jar.
* **ecarf-evm** This module contains the code that runs on the processing nodes and is build as a runnable Java jar.
* **ecarf-core** This module contains common code that is shared between both ecarf-ccvm and ecarf-evm Maven projects and is included as a library jar in both.

# Building the code

Run the following commands to clone and build the overall project:

```bash
git clone https://github.com/omerio/ecarf.git
cd ecarf	
mvn clean install
```