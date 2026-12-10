# MicroserviceDeployment

## Deployment evidence

### GHCR packages

![Catalog and Order packages on GitHub Container Registry](images/docker-images.png)

### Running containers

![Catalog and Order containers running in Docker Desktop](images/container.png)

### Order-to-Catalog request

![Successful Swagger request from Order to Catalog (HTTP 200)](images/order-test.png)

## Questions

- **Why run Maven before building the Docker image?** Maven compiles and packages the application JAR that the image needs.
- **Why can the deployment repository run without source code?** Compose pulls the prebuilt service images from GHCR.
- **Why does Order use `catalog` instead of `localhost`?** Compose DNS resolves `catalog` to the Catalog container; `localhost` would point to Order itself.
