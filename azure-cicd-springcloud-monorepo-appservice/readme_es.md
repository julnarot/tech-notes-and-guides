[[English](readme.md)]


<h1 align="center">
  <br>
  Implementación de CI/CD en Azure for Spring Cloud Microservices: Monorepo + App Service
  <br>
</h1>

<h4 align="center">Este recurso es una <b>Guía de Implementación Técnica</b> para desplegar una applicacion spring cloud en a la nube de <b>azure service</b>.</h4>

## 🏗️ Esquema principal
Estes circuito muestra la automatizacion de despliegue que podra implementar tras seguir los pasos para el despliugue de sus servicios en un entorno nube.

```mermaid
graph LR
    
    Dev[💻 Developer] -->|Git Push| GH((GitHub))
    
    subgraph Azure_DevOps_Services [Azure DevOps]
        direction TB
        CI[Pipeline CI: Build]
        CD[Pipeline CD: Release]
    end

    GH <-.-| ⚡  | CI
    
    subgraph External_Registry [Docker Hub]
        DH[(Docker Registry)]
    end

    CI -->|Push Image| DH
    CI <-.-|⚡| CD
    
    subgraph Azure_Cloud [Azure Cloud]
        App[☁️ App Service]
    end

    CD -->|5. Pull Image & Deploy| App
    DH -.->|Pull| App
    
    style CI fill:#0078d4,color:#fff
    style CD fill:#0078d4,color:#fff
    style DH fill:#066da5,color:#fff
    style App fill:#0089d6,color:#fff

```

## Requisitos

- Aplicación spring cloud monorepo sobre java 17.
- Dockerd/docker-compose.
- DockerHub account
- Azure acount (recurso: Web service).
- Azure CLI (En caso de usar el modo linea de comandos).


