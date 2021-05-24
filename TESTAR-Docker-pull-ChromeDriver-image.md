## TESTAR Docker pull existing ChromeDriver image

Every time changes are made to the TESTAR_dev master branch, github actions workflow allow us to compile TESTAR, build a docker image, and push that docker image to the public Docker Hub repository.

![testar_chrome_image](https://user-images.githubusercontent.com/32359126/119332679-38895d80-bc89-11eb-845b-89ce719107a0.png)

#### TESTAR available images

https://hub.docker.com/u/testartool <br />

https://hub.docker.com/r/testartool/testar-chromedriver <br />

#### TESTAR docker workflow

`TESTAR_dev\.github\workflows` directory contains the `docker.yml` file that executes this process

```
name: Docker Build

on:
  push:
    branches: [ master ]

jobs:
  push_to_registry:
    name: Push TESTAR Docker image to Docker Hub
    runs-on: ubuntu-latest
    steps:
      - name: Check out the TESTAR_dev repo
        uses: actions/checkout@v2
      - name: Set up JDK 1.8
        uses: actions/setup-java@v1
        with:
          java-version: 1.8
      - name: Grant execute permission for gradlew
        run: chmod +x gradlew
      - name: Prepare tar distribution of TESTAR with Gradle
        run: ./gradlew distTar
      - name: Build the testar chromedriver docker image
        run: docker build -t testartool/testar-chromedriver:latest .
      - name: Log in to Docker Hub
        uses: docker/login-action@v1
        with:
          username: ${{ secrets.DOCKER_USER }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      - name: Push TESTAR docker image to Docker Hub
        run: docker push testartool/testar-chromedriver:latest 
```
