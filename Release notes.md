## v2019.12.09001

The upstream Cookiecutter at tiangolo/full-stack-fastapi-postgresql is a great resource. I'm thankful to @tiangolo and the other maintainers for the work they have done. This release will build on their work with some updates.

In order to avoid conflicts with the versioning system used by tiangolo/full-stack-fastapi-postgresql, I have moved this fork to a calendar versioning system, with a format similar to the [VSCode Python extension](https://github.com/microsoft/vscode-python).

### Features

- Upgrade to Vue CLI 4
  - 006d152
- Configure TSLint to work with Prettier
  - 16bd4d5
- Format web code with Prettier
  - 4d65e74
  - b3f912b
  - 7e054b4
  - 1e2b070
  - db8cc82
  - f13ecc9
  - b520cf5
  - 6f79bd0
- Make Python code Flake8-compliant
  - 505c8f9
  - e7d78ab
  - 764ffd8
  - 0e663cc
- Add Git hooks with pre-commit
  - 4725527
- Improve documentation
  - (numerous commits)
  - Clarify and streamline README
  - Add wiki for more detailed information

### Fixes

- Patch Axios vulnerability reported by npm
  - 63374ed
- Fix Pydantic imports
  - 62eff90
  - addresses tiangolo#84
  - addresses tiangolo#85
  - addresses tiangolo#86
- Fix Pydantic models
  - efb0851
  - addresses tiangolo#43
  - addresses tiangolo#72
- Ignore secrets
  - 5a8deb8
- Create Docker network for production deployment with Docker Swarm
  - a0ee1a3

### Builds

- The [Travis CI builds](https://travis-ci.com/br3ndonland/full-stack-fastapi-postgresql) are currently passing.
- The development environment builds on macOS and Ubuntu with `docker-compose up --build -d`.
- The production Docker Stack builds successfully. Steps used so far for Docker Stack deployment on an Ubuntu server with Docker (environment variables below should be substituted for your setup):

  ```sh
  # Install dependencies (add Docker if not already installed)
  apt-get update
  apt-get install python-pip
  pip install docker-auto-labels

  # Pull and build
  TAG=prod FRONTEND_ENV=production bash ./scripts/build.sh

  # Initialize swarm mode
  docker swarm init --advertise-addr "$SERVER_IP"

  # Deploy
  DOMAIN=${DOMAIN} \
  TRAEFIK_PUBLIC_NETWORK=${TRAEFIK_PUBLIC_NETWORK} \
  TRAEFIK_TAG=${TRAEFIK_TAG} \
  STACK_NAME=${STACK_NAME} \
  TAG=prod \
  bash ./scripts/deploy.sh

  # Inspect
  docker stack ps "$STACK_NAME"
  docker service logs -f "$STACK_NAME"

  # Shut down if no longer needed
  docker stack rm "$STACK_NAME"
  docker network rm "$TRAEFIK_PUBLIC_NETWORK"
  docker system prune -a
  ```

- I haven't yet been able to expose the production stack to the public internet. I need to do some more work on the Traefik configuration to properly handle HTTPS networking.

## 0.4.0

- Fix security on resetting a password. Receive token as body, not query. PR [#34](https://github.com/tiangolo/full-stack-fastapi-postgresql/pull/34).
- Fix security on resetting a password. Receive it as body, not query. PR [#33](https://github.com/tiangolo/full-stack-fastapi-postgresql/pull/33) by [@dmontagu](https://github.com/dmontagu).
- Fix SQLAlchemy class lookup on initialization. PR [#29](https://github.com/tiangolo/full-stack-fastapi-postgresql/pull/29) by [@ebreton](https://github.com/ebreton).
- Fix SQLAlchemy operation errors on database restart. PR [#32](https://github.com/tiangolo/full-stack-fastapi-postgresql/pull/32) by [@ebreton](https://github.com/ebreton).
- Fix locations of scripts in generated README. PR [#19](https://github.com/tiangolo/full-stack-fastapi-postgresql/pull/19) by [@ebreton](https://github.com/ebreton).
- Forward arguments from script to `pytest` inside container. PR [#17](https://github.com/tiangolo/full-stack-fastapi-postgresql/pull/17) by [@ebreton](https://github.com/ebreton).
- Update development scripts.
- Read Alembic configs from env vars. PR <a href="https://github.com/tiangolo/full-stack-fastapi-postgresql/pull/9" target="_blank">#9</a> by <a href="https://github.com/ebreton" target="_blank">@ebreton</a>.
- Create DB Item objects from all Pydantic model's fields.
- Update Jupyter Lab installation and util script/environment variable for local development.

## 0.3.0

- PR <a href="https://github.com/tiangolo/full-stack-fastapi-postgresql/pull/14" target="_blank">#14</a>:

  - Update CRUD utils to use types better.
  - Simplify Pydantic model names, from `UserInCreate` to `UserCreate`, etc.
  - Upgrade packages.
  - Add new generic "Items" models, crud utils, endpoints, and tests. To facilitate re-using them to create new functionality. As they are simple and generic (not like Users), it's easier to copy-paste and adapt them to each use case.
  - Update endpoints/_path operations_ to simplify code and use new utilities, prefix and tags in `include_router`.
  - Update testing utils.
  - Update linting rules, relax vulture to reduce false positives.
  - Update migrations to include new Items.
  - Update project README.md with tips about how to start with backend.

- Upgrade Python to 3.7 as Celery is now compatible too. PR <a href="https://github.com/tiangolo/full-stack-fastapi-postgresql/pull/10" target="_blank">#10</a> by <a href="https://github.com/ebreton" target="_blank">@ebreton</a>.

## 0.2.2

- Fix frontend hijacking /docs in development. Using latest https://github.com/tiangolo/node-frontend with custom Nginx configs in frontend. <a href="https://github.com/tiangolo/full-stack-fastapi-postgresql/pull/6" target="_blank">PR #6</a>.

## 0.2.1

- Fix documentation for _path operation_ to get user by ID. <a href="https://github.com/tiangolo/full-stack-fastapi-postgresql/pull/4" target="_blank">PR #4</a> by <a href="https://github.com/mpclarkson" target="_blank">@mpclarkson</a> in FastAPI.

- Set `/start-reload.sh` as a command override for development by default.

- Update generated README.

## 0.2.0

**<a href="https://github.com/tiangolo/full-stack-fastapi-postgresql/pull/2" target="_blank">PR #2</a>**:

- Simplify and update backend `Dockerfile`s.
- Refactor and simplify backend code, improve naming, imports, modules and "namespaces".
- Improve and simplify Vuex integration with TypeScript accessors.
- Standardize frontend components layout, buttons order, etc.
- Add local development scripts (to develop this project generator itself).
- Add logs to startup modules to detect errors early.
- Improve FastAPI dependency utilities, to simplify and reduce code (to require a superuser).

## 0.1.2

- Fix path operation to update self-user, set parameters as body payload.

## 0.1.1

Several bug fixes since initial publication, including:

- Order of path operations for users.
- Frontend sending login data in the correct format.
- Add https://localhost variants to CORS.
