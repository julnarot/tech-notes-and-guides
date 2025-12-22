# 🚀Implementation of CI/CD in Azure for Spring Cloud Microservices: Monorepo + App Service

Este recurso es una **Guía de Implementación Técnica** para desplegar una applicacion spring cloud en a la nube de azure **azure service**



> [!IMPORTANT]
> Este recurso está diseñado para perfiles **DevOps/Developer**.

## 🏗️ Arquitectura del Sistema
Utilizamos un enfoque de "Service Mesh" con alta disponibilidad.

```mermaid
graph LR
    %% Definición de Nodos
    Dev[💻 Developer] -->|Git Push| GH((GitHub))
    
    subgraph Azure_DevOps_Services [Azure DevOps]
        direction TB
        CI[⚡ Pipeline CI: Build]
        CD[🚀 Pipeline CD: Release]
    end

    GH -->| | CI
    
    subgraph External_Registry [Docker Hub]
        DH[(Docker Registry)]
    end

    CI -->|3. Push Image| DH
    CI -->|4. Notify Success| CD
    
    subgraph Azure_Cloud [Azure Cloud]
        App[☁️ App Service]
    end

    CD -->|5. Pull Image & Deploy| App
    DH -.->|Pull| App

    %% Estilos
    style Dev fill:#f9f,stroke:#333,stroke-width:2px
    style CI fill:#0078d4,color:#fff
    style CD fill:#0078d4,color:#fff
    style DH fill:#066da5,color:#fff
    style App fill:#0089d6,color:#fff

```
