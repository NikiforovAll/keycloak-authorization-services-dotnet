# Keycloak + WebApi

## Configure Keycloak

Run docker image locally, as described in the [documentation](https://www.keycloak.org/getting-started/getting-started-docker).

```bash
docker run -p 8080:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:26.8.3 start-dev
```

For Keycloak configuration instructions see: [Keycloak Configuration](/configuration/configuration-keycloak)
