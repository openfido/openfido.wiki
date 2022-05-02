This page will cover the deployment process and the technical aspects far more in-depth, including how to deploy individual modules without redeploying the entire application. 

This is the initial write-up, and should be later edited for clarity of process. Also, always remember: Keep your repository with lf normalization! If your on a mac or linux, you already use lf and are fine. If developing on windows, use a .gitattributes file and set the core to run all files as lf, and not crlf, otherwise you may run in to issues. (Links to resources on how to do this will be included later. Words of wisdom from a fellow windows user.)

# Ecosystem

You will need to have the following accounts and applications installed for modular deployments:
1. You need either an admin or full-access AWS account with the openfido-prod organization (or openfido-stage for staging). 
2. You need to have docker installed on your workstation.
3. You need access to pgadmin and the AWS rdbms (relational database management system). With future updates, this requirement will be removed.
4. You need to install and configure the AWS CLI tool.
5. You need to clone the master branch of this repository.
6. You (currently) need to request the variable's definitions list for terraform.  With future updates, this requirement will be removed. One of your fellow developers should have it. 
7. You need to have terraform installed on your system.
8. You need an id_rsa ssh key configured and working with github. For consistency and standards, do not modify this to the other formats! 

# Terraform  

**IMPORTANT**  

Reach out to Jimmy or Duncan to get the correct token for the service you are redeploying!! Otherwise, this process will get MUCH more complicated.

1. Navigate with your CLI to the service in the prod folder you want to redeploy. (E.G. terraform\enviroments\prod\services\ecs_app)(WARNING: SES is currently not controlled entirely by us, and therefore you should not touch it!) 
2. Make sure to include the variables file provided to you securely. This file should never be committed to github, and will eventually be phased out before production release!
3. If you haven't already, configure your AWS profile with `aws configure --profile openfido-stage` and make sure you have your aws id key and secret key handy! backend.tf specifies the profile used for the modular deployment. Currently, the production deployment still uses staging credentials due to hardcoded rules that need to be sniffed out, as well as there being no terraform-remote-state s3 bucket.
4. Run `terraform init` from your command line
5. Run `terraform plan`, see if there were changes in the variables and confirm if they are necessary. Otherwise, don't alter them!
6. (A) Run `terraform apply` (for minor configuration updates).  
   (B) Run `terraform destroy` (for major updates) then run `terraform apply`  

# Docker

Change to the docker directory in the repo.

1. Build the docker image  
```
    export DOCKER_BUILDKIT=1
    export COMPOSE_DOCKER_CLI_BUILD=1

    cp openfido-auth-service/.env.example .auth-env

    touch .worker-env
    touch openfido-auth-service/.env

    # Build the docker image, using the SSH private key you use for github
    docker-compose build --build-arg SSH_PRIVATE_KEY="$(cat ~/.ssh/id_rsa)"
```
2. Run `docker images`, and under repository, copy the image name you need. Then, sign in to the account you need to update the docker image (either openfido-prod or openfido-stage). Go to the ecr (Elastic Container Registry) and copy the URI for the container you are rebuilding. You will need to use the original full URI and also modify it for the next step. The modified URI is the original URI with everything after the `/` removed. (e.g. `<censored>.amazonaws.com`)
3. Request an example makefile from another developer, or build your own.
```
.PHONY: ecr-validation
ecr-validation:
	@echo "validaton aws ecr credentidals"
	aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <paste_modified_URI_here>


.PHONY: push-app
push-app:
	docker image tag <image_repository_name_here> <paste_URI_here>:latest
	docker push <paste_URI_here>:latest
```
4. Run `make`, and after successful validation, run `make push-app`. For other services, use the correct designator (e.g. `push-auth` for auth).

# AWS

(In production accounts, you will need to manually update the task definitions for each service).
1. Navigate to the ECS cluster on AWS and select the service task you want to update (e.g. openfido-prod-app-service)
2. Click update (top right corner)
3. Make sure the task definition has the right family (e.g. openfido-prod-app-task) and is on the latest revision
4. Continue with defaults for all the next steps, and then deploy the update after reviewing it. 

(IF CHANGING THE API TOKEN, WE NEED TO MANUALLY UPDATE THE TASK DEFINITION OF THAT SERVICE AGAIN)  

**IMPORTANT**  

BEFORE CONTINUING: confirm the number of keys in the database for your service, in the application and the applicationsystempermission tables. Note their names and Ids, and how many are in each. It is VERY sensitive, and replacing them will need to be done in the correct order! BE EXACT! If your not sure, don't touch them, and reach out to Jimmy or Duncan. 
 
5. If, for any reason, the token is invalid and needed to be changed, we need to connect to the openfido-prod-db-tunnel (located in ec2, select the instances tab on the left) (Reach out to Duncan or Jimmy for the .pem file, otherwise you cannot access it!)
6. Give the token to docker to read the ecr `$(aws ecr get-login --no-include-email --region us-east-1)`
7. Run the image `docker run -it <paste_URI_here> sh` (the same URI from before!)
8. In the docker container, you need to export the database URI `export SQLALCHEMY_DATABASE_URI=<insert_db_url_here>`. Reach out to Jimmy or Duncan for the url. 
9. In the container, invoke the necessary command for the service. (E.G. `invoke create-application-key -n "react client" -p REACT_CLIENT`) Refer to [here](https://github.com/slacgismo/openfido/blob/master/terraform/provisioning.md) for more information. Copy the token, and update the task definition of the service with the new token.
10. Make sure the token is updated in the correct areas it is used. E.G.
* In the database, update the application and applicationsystempermission entries.
* In the openfido client config, update the prod (or stage) api token. 
* Since this example is for the app service, we will also need to redeploy the react client. Just push the update to master and update the tag. (This will be changed in the future)

The application should be successfully deployed at this point. If not... debug!


