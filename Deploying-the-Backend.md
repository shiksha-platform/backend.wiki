Below is the list of activities / pre-requisites the deployer needs to do, to deploy the backend

- [ ] Set up A VM to run the backend service. Optionally a Load Balancer in front of the VM
- [ ] Deployer needs to have their own API or database for all the entities
- [ ] Deployer needs to have a Open ID compatible authentication provider (Kelaycloak, FusionAuth are some Open Source options)
- [ ] Adapters to be written to connect to the backend to the deployer's API or database
- [ ] Once adapters are written, build an image using the provided Dockerfile (TBD : externalise the adapter folder so that deployers an use a pre-built image and mount the adapter folder)
- [ ] Deploy the image in docker
- [ ] Validate if the service is running by calling the /health endpoint (TODO)
