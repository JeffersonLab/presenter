# presenter [![CI](https://github.com/JeffersonLab/presenter/actions/workflows/ci.yaml/badge.svg)](https://github.com/JeffersonLab/presenter/actions/workflows/ci.yaml) [![Docker](https://img.shields.io/docker/v/jeffersonlab/presenter?sort=semver&label=DockerHub)](https://hub.docker.com/r/jeffersonlab/presenter)
A [Jakarta EE 10](https://en.wikipedia.org/wiki/Jakarta_EE) web application for Program Deputy (PD) presentations at Jefferson Lab.

![Screenshot](https://github.com/JeffersonLab/presenter/raw/main/Screenshot.png?raw=true "Screenshot")

---
- [Overview](https://github.com/JeffersonLab/presenter#overview)
- [Quick Start with Compose](https://github.com/JeffersonLab/presenter#quick-start-with-compose)
- [Install](https://github.com/JeffersonLab/presenter#install)
- [Configure](https://github.com/JeffersonLab/presenter#configure)
- [Build](https://github.com/JeffersonLab/presenter#build)
- [Develop](https://github.com/JeffersonLab/presenter#develop) 
- [Release](https://github.com/JeffersonLab/presenter#release)
- [Deploy](https://github.com/JeffersonLab/presenter#deploy)
- [See Also](https://github.com/JeffersonLab/presenter#see-also)
---

## Overview
The JLab presenter app assists crew chiefs in documenting and program deputies reporting on shift activity.  The app tightly integrates with other JLab apps to report downtime ([DTM](https://github.com/JeffersonLab/dtm)), system readiness ([SRM](https://github.com/JeffersonLab/srm)), schedules ([Calendar](https://github.com/JeffersonLab/calendar)), time accounting ([BTM](https://github.com/JeffersonLab/btm)), geographical task hazards ([Workmap](https://github.com/JeffersonLab/workmap)), and even the [weather](https://github.com/JeffersonLab/weather).  The [resize](https://github.com/JeffersonLab/resize) app ensures images are reasonably sized.

## Quick Start with Compose
1. Grab project
```
git clone https://github.com/JeffersonLab/presenter
cd presenter
```
2. Launch [Compose](https://github.com/docker/compose)
```
docker compose up
```
3. Navigate to page
```
http://localhost:8080/presenter
```

**Note**: Login with demo username "jdoe" and password "password".  Other demo accounts, all with password "password": "user1" (no special role), "user2" (Program Deputy, role `pd`), and "user3" (Crew Chief, role `cc`).  "jdoe" has `presenter-admin`, which may edit every kind of presentation.

### Ports
The containers publish these ports on the host, listening only on its local address (127.0.0.1), so other computers can't reach the demo database, accounts, and management consoles.  To use them from another computer, forward them over SSH, such as `ssh -N -L 8443:localhost:8443 -L 8081:localhost:8081 <host>` for the app and Keycloak.  If another project already uses some of them, or you run a second copy of the demo, set other ports in a `.env` file next to `compose.yaml`, which Compose reads, or in the environment:

| Variable                           | Default | Port of                   |
|------------------------------------|---------|---------------------------|
| PRESENTER_HTTPS_PORT               | 8443    | app (HTTPS)               |
| PRESENTER_HTTP_PORT                | 8080    | app (HTTP)                |
| PRESENTER_MANAGEMENT_PORT          | 9990    | Wildfly management        |
| PRESENTER_KEYCLOAK_PORT            | 8081    | Keycloak                  |
| PRESENTER_KEYCLOAK_MANAGEMENT_PORT | 9991    | Keycloak management       |
| PRESENTER_ORACLE_PORT              | 1521    | Oracle                    |
| PRESENTER_ORACLE_EM_PORT           | 5500    | Oracle Enterprise Manager |
| PRESENTER_PUPPET_PORT              | 3000    | Puppet Show               |
| PRESENTER_RESIZE_PORT              | 8082    | resize                    |

The app and Keycloak are set up for the ports you choose, so log in at `https://localhost:<PRESENTER_HTTPS_PORT>/presenter`.

Compose names the containers, network, and images after the project's directory, such as `presenter-oracle-1`, so a copy in another directory, such as a git worktree, gets its own.

**See**: [Docker Compose Strategy](https://gist.github.com/slominskir/a7da801e8259f5974c978f9c3091d52c)

## Install
This application requires a Java 17+ JVM and standard library to run, plus a Jakarta EE 10 application server (developed with Wildfly).

1. Install service [dependencies](https://github.com/JeffersonLab/presenter/blob/main/deps.yaml)
2. Download [Wildfly 37.0.1](https://www.wildfly.org/downloads/)
3. [Configure](https://github.com/JeffersonLab/presenter#configure) Wildfly and start it
4. Download [presenter.war](https://github.com/JeffersonLab/presenter/releases) and deploy it to Wildfly
5. Navigate your web browser to [localhost:8080/presenter](http://localhost:8080/presenter)

## Configure

### Configtime
Wildfly must be pre-configured before the first deployment of the app.  The [wildfly bash scripts](https://github.com/JeffersonLab/wildfly#configure) can be used to accomplish this.  See the [Dockerfile](https://github.com/JeffersonLab/presenter/blob/main/Dockerfile) for an example.

### Runtime
Uses a subset of the [Smoothness Environment Variables](https://github.com/JeffersonLab/smoothness#global-runtime) including:
 - BACKEND_SERVER_URL
 - FRONTEND_SERVER_URL
 - PUPPET_SHOW_SERVER_URL
 
 The following application specific envs are also used:

| Name                              | Description                                                                                                                                                                                                                                                                      |
|-----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| CALENDAR_URL                      | ATLis SAM Calendar URL                                                                                                                                                                                                                                                           |
| BTM_URL                           | Beam time mananger URL                                                                                                                                                                                                                                                           |
| DTM_URL                           | Down time manager URL                                                                                                                                                                                                                                                            |
| POWER_URL                         | Power meters URL                                                                                                                                                                                                                                                                 |
| RESIZE_URL                        | ImageMagick resize service URL                                                                                                                                                                                                                                                   |
| SRM_URL                           | System readiness manager URL                                                                                                                                                                                                                                                     |
| WEATHER_URL                       | Weather app URL                                                                                                                                                                                                                                                                  |
| WHITEBOARD_URL                    | Whiteboard app URL                                                                                                                                                                                                                                                               |
| WORKMAP_URL                       | ATLis Workmap URL                                                                                                                                                                                                                                                                |
| LOGBOOK_SERVER                    | Logbook server host name, without scheme, such as `logbook.example.com`.  "Send to elog" and the scheduled daily and weekly entries post to `https://<LOGBOOK_SERVER>/incoming`, and fail if it is not set.  The Docker image leaves it unset.                                   |
| LOGBOOK_DEBUG                     | Use string "true" to send entries to the `TLOG` logbook, without tags, instead of the presentation's logbooks.                                                                                                                                                                   |
| ONSITE_WHITELIST_PATTERN          | Regex pattern pf IP addresses to match to ignore forced auth prompt to view content.  If not set, then no forced prompt is made.                                                                                                                                                 |
| ONSITE_WHITELIST_LOCAL            | Use string "true" to ensure localhost (127.0.0.1) users aren't forced into login to view content.  Note: The built-in cron-like facility of Wildfly to fetch HTML version of presentation to submit to the elog daily requires this to be `true` if you're going to restrict IPs |

**See**: Docker [config](https://github.com/JeffersonLab/presenter/blob/main/compose.yaml) example.

### Database
The application requires an Oracle 19+ database with the following [schema](https://github.com/JeffersonLab/presenter/tree/main/container/oracle/initdb.d) installed.   The application server hosting the app must also be configured with a JNDI datasource.

## Build
This project is built with [Java 21](https://adoptium.net/) (compiled to Java 17 bytecode), and uses the [Gradle 9](https://gradle.org/) build tool to automatically download dependencies and build the project from source:

```
git clone https://github.com/JeffersonLab/presenter
cd presenter
gradlew build
```
**Note**: If you do not already have Gradle installed, it will be installed automatically by the wrapper script included in the source

**Note for JLab On-Site Users**: Jefferson Lab has an intercepting [proxy](https://gist.github.com/slominskir/92c25a033db93a90184a5994e71d0b78)

## Develop
In order to iterate rapidly when making changes it's often useful to run the app directly on the local workstation, perhaps leveraging an IDE.  In this scenario run the service dependencies with:
```
docker compose -f deps.yaml up
```
**Note**: The local install of Wildfly should be [configured](https://github.com/JeffersonLab/presenter#configure) to proxy connections to services via localhost and therefore the environment variables should contain:
```
KEYCLOAK_BACKEND_SERVER_URL=http://localhost:8081
FRONTEND_SERVER_URL=https://localhost:8443
```
Further, the local DataSource must also leverage localhost port forwarding so the `standalone.xml` connection-url field should be: `jdbc:oracle:thin:@//localhost:1521/xepdb1`.  These are the default [ports](#ports); use yours if you set others.

The [wildfly-lib.sh](https://github.com/JeffersonLab/wildfly/blob/main/scripts/wildfly-lib.sh) setup functions can be used to set up a local instance of Wildfly, as the [Dockerfile](https://github.com/JeffersonLab/presenter/blob/main/Dockerfile) does.

## Release
1. Bump the version number in the VERSION file and commit and push to GitHub (using [Semantic Versioning](https://semver.org/)).
2. The [CD](https://github.com/JeffersonLab/presenter/blob/main/.github/workflows/cd.yaml) GitHub Action should run automatically invoking:
   - The [Create release](https://github.com/JeffersonLab/java-workflows/blob/main/.github/workflows/gh-release.yaml) GitHub Action to tag the source and create release notes summarizing any pull requests.   Edit the release notes to add any missing details.  A war file artifact is attached to the release.
   - The [Publish docker image](https://github.com/JeffersonLab/container-workflows/blob/main/.github/workflows/docker-publish.yaml) GitHub Action to create a new demo Docker image.
   - The [Deploy to JLab](https://github.com/JeffersonLab/general-workflows/blob/main/.github/workflows/jlab-deploy-app.yaml) GitHub Action to deploy to the JLab test environment.

## Deploy
At JLab this app is found at [ace.jlab.org/presenter](https://ace.jlab.org/presenter) and internally at [acctest.acc.jlab.org/presenter](https://acctest.acc.jlab.org/presenter).  However, those servers are proxies for `wildfly5.acc.jlab.org` and `wildflytest5.acc.jlab.org` respectively.   A [deploy script](https://github.com/JeffersonLab/wildfly/blob/main/scripts/deploy.sh) is provided to automate wget and deploy.  Example:

```
/opt/wildfly/cd/deploy.sh presenter v1.2.3
```

**JLab Internal Docs**:  [RHEL9 Wildfly](https://acgdocs.acc.jlab.org/en/ace/builds/rhel9-wildfly)

## See Also
 - [JLab ACE management-app list](https://github.com/search?q=org%3Ajeffersonlab+topic%3Aace+topic%3Amanagement-app&type=repositories)
