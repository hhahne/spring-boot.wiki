These ideas need to be refines as features, and then split up in scenarios.
Use BDD type testing to make sure a feature is complete.

TODO:

1. Make sure the http URL in the angular js files are injected. When running app from docker it won't work since docker uses IP 192... instead of localhost, and the url is hardcoded to localhost.
2. Set up a build pipeline (initial build -> acceptance build -> deploy
3. Get stuff deployed to the cloud (for instance cloud foundry or digital ocean)
4. Add more use cases (Upload decks via UI as a file, and store as text files)
6. Jenkins last pipeline (docker build and probably from Jenkins)
7. Jenkins docker deploy after successful build.
8. Check out Kubernetes for advanced Docker compose configuration and also Docker Swarm
10. Set up a spring boot microservice for service discovery, so that no hard wiring is necessary.
11. Set up a bog standard mysql database from docker image, create a database and let stuff be persisted for production profiles (in memory H2 for development)


DONE:
* Get jenkins configuration into git
* Get docker online and build with docker (maven)
* Set up a spring boot microservice for externalised config, fetching all config directly from git.