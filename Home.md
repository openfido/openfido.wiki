**Deployment Process Overview**

Continuous Deployment is configured to automate deployment to both the Staging and Production OpenFIDO environments for all backend services and the front end client application.


**To deploy to Staging** simply merge code into the master branch.

**To deploy to Production** create a tag off of the master branch and push.


Note that the following checks are performed by the CI process prior to environment deployments. If any of these fail no deployment will be performed.
* Linting
* Unit Tests
* Code Coverage Check
