# Servicios de alojamiento de repositorios y plataformas de CI/CD

José Antonio Medina Ayala

---

## 1. Conceptos básicos

| Término | Significado |
|---|---|
| Repositorio remoto | Servidor donde se aloja el código fuente versionado con Git (GitHub, GitLab, Bitbucket, etc.). |
| CI (Integración Continua) | Cada cambio que se sube al repositorio se compila y se prueba automáticamente para detectar errores pronto. |
| CD (Entrega / Despliegue Continuo) | Después de compilar y probar, el sistema genera el ejecutable o artefacto y lo publica o despliega en un servidor de forma automática. |
| Pipeline / Workflow | Archivo de configuración (normalmente YAML) que describe los pasos: instalar dependencias → probar → construir → desplegar. |
| Runner / Agente | Máquina (de la plataforma o propia) que ejecuta los pasos del pipeline. |
| Artefacto | Resultado del build: `.jar`, `.exe`, `.apk`, imagen Docker, carpeta `dist/`, etc. |

Comúnmente el flujo es:

```
subir cambios → probar → construir el ejecutable → desplegar
```

---

## 2. Servicios de alojamiento de repositorios

### 2.1 GitHub

- **Dueño:** Microsoft (desde 2018).
- **CI/CD integrado:** GitHub Actions (archivos YAML en `.github/workflows/`).
- **Formato del workflow:** YAML (`.yml` / `.yaml`).
- **Plan gratuito:** repositorios públicos y privados ilimitados. Actions es gratis e ilimitado en repositorios públicos con runners estándar. En privados hay una cuota mensual incluida (históricamente 2,000 minutos en el plan Free; desde 2026 GitHub reestructuró precios y la cuota se expresa en un monto de cómputo incluido). Lo que excede se cobra por minuto.
- **Runners propios (self-hosted):** sí; desde marzo de 2026 tienen un cargo de plataforma en repos privados.
- **Puntos fuertes:** la comunidad open source más grande, el Marketplace con miles de acciones reutilizables, integración con GitHub Pages, Packages, Releases y Dependabot.
- **Uso para el ejecutable y deploy:** se puede compilar en Linux, Windows y macOS (matriz de builds), subir el resultado como *release* y desplegar a la nube (AWS, Azure, Vercel, servidores por SSH, etc.).

### 2.2 GitLab

- **CI/CD integrado:** GitLab CI/CD (archivo `.gitlab-ci.yml` en la raíz). Fue de los primeros en integrar CI/CD dentro de la misma plataforma de repositorios.
- **Formato del workflow:** YAML (`.yml`).
- **Plan gratuito (GitLab.com):** hasta 5 usuarios por grupo privado, 400 minutos de cómputo al mes y 10 GiB de almacenamiento por proyecto. Premium sube a 10,000 minutos y Ultimate a 50,000. Minutos extra: $10 USD por cada 1,000.
- **Runners propios:** sí, y los minutos de runners propios no se descuentan de la cuota.
- **Self-managed:** existe una edición Free que se instala en un servidor propio (sin el límite de usuarios del plan en la nube).
- **Puntos fuertes:** plataforma DevSecOps "todo en uno": repos, CI/CD, registro de contenedores, entornos (*environments*), revisiones, escaneo de seguridad, issues y wiki.

### 2.3 Bitbucket (Atlassian)

- **CI/CD integrado:** Bitbucket Pipelines (archivo `bitbucket-pipelines.yml`), lanzado en 2016.
- **Formato del workflow:** YAML (`.yml`).
- **Plan gratuito:** hasta 5 usuarios, repositorios públicos y privados ilimitados, 1 GB de LFS y solo 50 minutos de build al mes. Standard: 2,500 min; Premium: 3,500 min. Minutos extra: $10 USD por cada 1,000. Si en el plan Free se agotan los minutos y no se pagan extras, ya no se pueden ejecutar pipelines ese mes.
- **Puntos fuertes:** integración nativa con Jira, Confluence y Trello; orientado a empresas.

### 2.4 Azure DevOps (Azure Repos)

- **Dueño:** Microsoft.
- **CI/CD integrado:** Azure Pipelines (archivo `azure-pipelines.yml`).
- **Formato del workflow:** YAML (`.yml`); también se puede usar el editor visual clásico.
- **Plan gratuito:** primeros 5 usuarios gratis, repos Git privados ilimitados. Pipelines: 1 job en paralelo con 1,800 minutos al mes en agentes de Microsoft y 1 job self-hosted con minutos ilimitados. En organizaciones nuevas, el beneficio gratuito a veces debe solicitarse mediante un formulario.
- **Puntos fuertes:** muy usado en empresas con stack Microsoft (.NET, Azure); incluye Azure Boards, Artifacts y Test Plans. Azure Pipelines también puede construir código alojado en GitHub o Bitbucket.

### 2.5 AWS CodeCommit

- **Dueño:** Amazon Web Services.
- **CI/CD integrado:** No por sí solo. Se combina con AWS CodeBuild (build) + CodeDeploy (deploy) + CodePipeline (orquestación).
- **Formato del workflow:** YAML (`buildspec.yml` de CodeBuild).
- **Estado:** en julio de 2024 AWS lo cerró a nuevos clientes, pero en noviembre de 2025 volvió a disponibilidad general.
- **Capa gratuita:** 5 usuarios activos, 50 GB y 10,000 solicitudes Git al mes.
- **Puntos fuertes:** integración con IAM y el resto de AWS.

### 2.6 Gitea, Forgejo y Codeberg

- **Tipo:** software libre que se instala en un servidor propio (*self-hosted*). Codeberg es una instancia pública y gratuita de Forgejo administrada por una organización sin fines de lucro.
- **CI/CD integrado:** parcialmente.
  - **Gitea Actions:** busca ser compatible con GitHub Actions, con algunas diferencias (ignora ciertas claves como `permissions` o `timeout-minutes`).
  - **Forgejo Actions:** busca ser familiar, no 100 % compatible; migrar un workflow de GitHub suele requerir ajustes mínimos.
- **Formato del workflow:** YAML (`.yml`), en `.gitea/workflows/` o `.forgejo/workflows/`.
- **Importante:** normalmente tú debes proveer el runner.

### 2.7 Otros

| Servicio | Formato del workflow | Notas |
|---|---|---|
| SourceHut | YAML (`.yml`) | Minimalista y open source; CI con `builds.sr.ht` (manifiestos YAML). |
| Gogs | No aplica | Servidor Git ligero self-hosted, sin CI integrado (requiere Jenkins, Drone, etc.). |
| Google Cloud Source Repositories | YAML (`cloudbuild.yaml`, con Cloud Build) | Ya no acepta clientes nuevos; Google recomienda migrar a otras opciones. |
| Servidor Git propio | No aplica | Un VPS con Git por SSH; sin interfaz ni CI, todo se arma por fuera. |

---

## 3. Plataformas de CI/CD independientes

Estas herramientas no alojan repositorios: se conectan a uno (GitHub, GitLab, Bitbucket…) y ejecutan los pipelines si el servicio no tiene Actions.

### 3.1 Jenkins

- **Tipo:** servidor de automatización open source y gratuito (licencia MIT), escrito en Java. Nació en 2011 como fork de Hudson tras una disputa con Oracle.
- **Configuración:** pipelines definidos en un `Jenkinsfile` (sintaxis basada en Groovy, declarativa o *scripted*) que se guarda en el repositorio.
- **Formato del workflow:** Groovy (archivo `Jenkinsfile`, sin extensión).
- **Extensibilidad:** más de 2,000 plugins (Git, Docker, Kubernetes, AWS, Slack, SonarQube, etc.).
- **Hosting:** se instala y mantiene uno mismo (servidor, VM, Docker o Kubernetes). Versión comercial con soporte: CloudBees CI.
- **Ventajas:** gratis, flexibilidad total, funciona con cualquier repositorio, muy presente en empresas.
- **Desventajas:** requiere administración (actualizaciones, seguridad, plugins), interfaz anticuada y curva de aprendizaje mayor.

### 3.2 CircleCI

- **Tipo:** CI/CD en la nube (SaaS), con opción de runners propios.
- **Configuración:** archivo `.circleci/config.yml`. Usa orbs (paquetes reutilizables de configuración, similares a las acciones del Marketplace).
- **Formato del workflow:** YAML (`.yml`).
- **Plan gratuito:** 30,000 créditos al mes (hasta ~6,000 minutos en la máquina Docker más pequeña), 5 usuarios activos. Proyectos open source: hasta 400,000 créditos al mes en Linux. Plan Performance desde $15 USD/mes.
- **Modelo de cobro:** por créditos, no por minutos; las máquinas grandes, Windows o macOS consumen créditos más rápido.
- **Compatible con:** GitHub, GitLab y Bitbucket.
- **Ventajas:** rápido, caché de dependencias y de capas Docker, builds en paralelo, soporte macOS (útil para apps iOS).

### 3.3 Azure Pipelines (como servicio independiente)

- **Formato del workflow:** YAML (`.yml`).

Además de funcionar dentro de Azure DevOps, Azure Pipelines puede conectarse a repositorios de GitHub o Bitbucket, así que también cuenta como CI/CD externo.

### 3.4 Otros servicios de CI/CD

| Herramienta | Formato del workflow | Notas |
|---|---|---|
| Travis CI | YAML (`.travis.yml`) | Fue muy popular para open source en GitHub; perdió terreno tras quitar su plan gratis generoso. |
| TeamCity (JetBrains) | Kotlin DSL (`.kts`) o interfaz web | Gratis on-premise con límites; muy usado con Java/.NET. |
| Drone / Woodpecker CI | YAML (`.yml`) | Basados en contenedores, ligeros y self-hosted. |
| Buildkite | YAML (`.yml`) | Orquestación en la nube con agentes propios. |
| Argo CD / Flux | YAML (manifiestos de Kubernetes) | Herramientas GitOps solo para la parte de CD en Kubernetes. |

---

## 4. Estrategias de CD cuando no hay "Actions" (o no alcanzan los minutos)

1. Runners propios (self-hosted). Instalar el runner de GitHub, GitLab, Gitea o Azure en una PC o VPS. El pipeline sigue definido en el repo, pero corre en tu máquina.
2. Servidor de CI externo (Jenkins, CircleCI, TeamCity, Woodpecker). El repositorio envía un webhook en cada push; el servidor de CI hace el build, las pruebas y el deploy.
3. La plataforma de hosting hace el build. Servicios como Vercel, Netlify, Render o Railway se conectan al repo y construyen y publican automáticamente en cada push (muy común en frontend y Next.js).
4. GitOps. El CI solo construye una imagen Docker y actualiza un manifiesto en un repositorio; Argo CD o Flux detecta el cambio y despliega en Kubernetes.
5. Webhook + script en el servidor. Un pequeño servicio recibe el webhook, hace `git pull`, compila y reinicia la aplicación. Simple pero frágil; requiere cuidar la seguridad.
6. Despliegue por releases o tags. Solo se despliega al crear un tag (`v1.2.0`): el pipeline compila el ejecutable, lo sube como *release* y lo despliega. Permite versionar y regresar a una versión anterior fácilmente.
7. Servicios de la nube. AWS CodePipeline + CodeBuild + CodeDeploy, Google Cloud Build o Azure Pipelines, conectados al repositorio externo.

---

## 5. En pocas palabras

- GitHub, GitLab, Bitbucket y Azure DevOps sí tienen CI/CD integrado, equivalente a GitHub Actions, aunque con nombre y sintaxis propios.
- GitHub es la opción más popular por su comunidad y su Marketplace; Actions es gratis e ilimitado en repos públicos.
- GitLab es la plataforma más completa "todo en uno" y la mejor opción si se quiere instalar en un servidor propio sin pagar.
- Bitbucket tiene un plan gratuito de CI muy limitado (50 min/mes) y conviene principalmente a equipos que usan Jira.
- Azure Pipelines tiene uno de los planes gratuitos más generosos (1,800 min/mes) y puede construir código de GitHub o Bitbucket.
- CircleCI es una buena alternativa en la nube, independiente del proveedor del repositorio.
- Jenkins es gratis y totalmente flexible, pero requiere instalar y mantener un servidor propio.
- Cuando el servicio de repositorios no tiene CI/CD (Gogs, CodeCommit, un servidor Git propio) o no alcanzan los minutos, las estrategias son: runners propios, un servidor de CI externo, plataformas que hacen el build (Vercel, Netlify), GitOps o webhooks con scripts.
