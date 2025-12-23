[[English](readme.md)]

<h1 align="center">
  <br>
  Implementación de CI/CD en Azure para Microservicios Spring Cloud: Monorepo + App Service
  <br>
</h1>

<h4 align="center">
Este recurso es una <b>Guía de Implementación Técnica</b> para desplegar una aplicación basada en <b>Spring Cloud</b> en la nube de <b>Microsoft Azure</b>.
</h4>

## 🏗️ Esquema general de la solución

El siguiente esquema representa el flujo completo de automatización que se implementará a lo largo de esta guía. Este circuito cubre tanto la fase de **Integración Continua (CI)** como la de **Despliegue Continuo (CD)**, permitiendo construir, publicar y desplegar microservicios Spring Boot de forma automatizada en un entorno cloud.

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

## 📋 Requisitos

Antes de comenzar, es necesario contar con los siguientes componentes y herramientas:

- Aplicación Spring Cloud organizada bajo un enfoque monorepo, ejecutándose sobre Java 17.
- Docker y/o Docker Compose instalados localmente
- Cuenta activa en Docker Hub para el almacenamiento de imágene
- Cuenta en Microsoft Azure con acceso a Azure App Service (Linux).
- Azure CLI (opcional), en caso de realizar configuraciones desde línea de comandos
- **Proyecto en Azure** DevOps con acceso a Pipelines y Releases

Además, es necesario validar que el **proyecto en Azure DevOps** disponga de las siguientes conexiones activas, ubicadas en la sección **Project Settings**:

- **GitHub Service Connection** activa y vinculada al repositorio donde se encuentra alojada la aplicación Spring Cloud.
En caso contrario, puede revisar esta guía: [Azure DevOps – GitHub Service Connection](azuredevops-github-connection-es.md)
- **Docker Registry Service Connection** hacia Docker Hub, en estado Verified, y con especial atención al valor configurado en Service connection name, ya que será utilizado dentro del pipeline.
En caso contrario, puede revisar esta guía: [Azure DevOps – Docker Hub Registry Connection](azuredevops-dockeregistry-dockerhub-connection-es.md)

> ⚠️ Importante
Las configuraciones anteriores son prioritarias, ya que todo el flujo CI/CD depende de ambas integraciones. Azure DevOps consumirá el código fuente desde GitHub durante la fase de CI para construir las imágenes Docker y publicarlas en Docker Hub. Posteriormente, durante la fase de CD, Azure DevOps utilizará dichas imágenes para desplegarlas automáticamente en Azure App Service.


## Configuración del pipeline de CD

