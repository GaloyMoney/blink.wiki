There is currently a full CI/CD architecture and every PR merged to master can easily being deployed into our server. But this architecture only work with one deployment. 

We need to be able to run several servers concurrently to be able to deploy into different entities.

We also need versioning to handle proper deployment. Currently there is no version. This is also mandatory if we want other communities to deploy on their own.

@JustinC working on this