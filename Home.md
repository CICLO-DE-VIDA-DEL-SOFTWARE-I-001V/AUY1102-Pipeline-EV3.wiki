# DUOC UC — Escuela de Informática y Telecomunicaciones
AUY1102 — Ciclo de vida del Software I

## EVALUACIÓN PARCIAL N° 3

Aseguramiento de la Calidad del Software con GitHub y GitHub Actions  
(CI/CD, Docker, Pruebas Unitarias, SonarCloud, Snyk, GitHub Advanced Security y Docker Scout)

## 1. Información Repositorios

| **Campo**               | **Detalle**                                                               |
|-------------------------|---------------------------------------------------------------------------|
| **Integrante 1**        | Isidro Benítez — GitHub: isidro-benitez (isi.benitez@duocuc.cl)           |
| **Integrante 2**        | Rafael Heneche — GitHub: raheneche (ra.heneche@duocuc.cl)                 |
| **Repositorio Público** | <https://github.com/CICLO-DE-VIDA-DEL-SOFTWARE-I-001V/AUY1102-Pipeline-EV3> |
| **Fork de origen**      | Fundacion-Instituto-Profesional-Duoc-UC/AUY1102-Pipeline                  |
| **Docker Hub**          | https://hub.docker.com/r/isidrobenitez/auy1102-pipeline-ev3/tags          |


## 2. Evidencia — Integridad, Gestión Ética de Secretos y Colaboración

### 2.1 Resguardo ético de credenciales en GitHub Secrets

Para conectar GitHub Actions con Docker Hub, SonarCloud y Snyk sin exponer contraseñas ni tokens en el código fuente, se configuraron los 4 secretos cifrados a nivel de organización/repositorio en Settings -> Secrets and variables -> Actions: DOCKERHUB_USERNAME, DOCKERHUB_TOKEN, SONAR_TOKEN y SNYK_TOKEN.

<img width="1024" height="540" alt="figura-01" src="https://github.com/user-attachments/assets/3893fd1c-ed09-47dd-8793-bff65a2a5f9e" />

*Figura 1. Configuración segura de secretos cifrados (DOCKERHUB_TOKEN, DOCKERHUB_USERNAME, SNYK_TOKEN y SONAR_TOKEN).*

### 2.2 Repositorio público y trazabilidad del fork

El repositorio CICLO-DE-VIDA-DEL-SOFTWARE-I-001V/AUY1102-Pipeline-EV3 se creó mediante fork del repositorio oficial indicado por el docente (Fundacion-Instituto-Profesional-Duoc-UC/AUY1102-Pipeline) y se mantuvo con visibilidad Public.

<img width="1024" height="998" alt="figura-02" src="https://github.com/user-attachments/assets/f1767c88-47aa-4dab-850e-4f329bb32ebb" />

*Figura 2. Repositorio público AUY1102-Pipeline-EV3 mostrando el origen del fork institucional.*

### 2.3 Colaboradores y trabajo en pareja (Isidro Benítez y Rafael Heneche)

Ambos integrantes figuran con rol administrativo en el repositorio (raheneche e isidro-benitez) y trabajaron mediante ramas independientes y Pull Requests cruzados hacia develop antes de promover los cambios hacia main:

- **PR #4 (feat/docker-ci -> develop):** desarrollado por isidro-benitez (Dockerfile y pipeline base) y revisado/mergeado por raheneche.

- **PR #5 (feat/security-quality-gates -> develop):** desarrollado por raheneche (integración de SonarCloud, Snyk, GHAS y Docker Scout) y mergeado por isidro-benitez.

- **Commits colaborativos posteriores en develop:** 87e6be7 (Isidro), 9ad5c49 (Rafael), 62c1327 (Isidro), eb925e0 (Rafael), f317782 (Isidro) y f00ada6 (Rafael).

<img width="1024" height="590" alt="figura-03" src="https://github.com/user-attachments/assets/cce75774-b2b3-4831-8d25-c4e9107927a7" />

*Figura 3. Accesos de organización mostrando a raheneche e isidro-benitez como administradores.*

<img width="921" height="411" alt="figura-04" src="https://github.com/user-attachments/assets/c178f3b2-0f06-41e6-b9a8-0d9da12d50f9" />

*Figura 4. Pull Request #4 abierto por isidro-benitez (feat/docker-ci -> develop) y mergeado por raheneche.*

<img width="921" height="423" alt="figura-05" src="https://github.com/user-attachments/assets/9a26cf17-fc6b-4925-ac75-e42482824091" />

*Figura 5. Cierre del PR #4 con Quality Gate passed y merge ejecutado por raheneche.*

<img width="1024" height="998" alt="figura-06" src="https://github.com/user-attachments/assets/4aab73a2-86fb-4507-9a28-965407f694d1" />

*Figura 6. Pull Request #5 abierto por raheneche (feat/security-quality-gates -> develop) y mergeado por isidro-benitez.*

## 3. Parte 1 — Automatización con Docker y GitHub Actions

### 3.1 Dockerización multi-stage y pruebas unitarias dentro del contenedor

El Dockerfile se diseñó en dos etapas (test y production) sobre node:22-alpine. En la etapa test se instalan las dependencias, se compila TypeScript (npm run build) y el pipeline ejecuta las pruebas unitarias directamente dentro del contenedor mediante docker run --rm auy1102-pipeline-ev3:test npm run test:unit. En la etapa production se actualizan los paquetes Alpine, se instalan únicamente dependencias de producción (--omit=dev --ignore-scripts), se eliminan npm/corepack innecesarios en runtime y se ejecuta con usuario no privilegiado (USER node).

<img width="1024" height="590" alt="figura-07" src="https://github.com/user-attachments/assets/9567678b-56a0-4035-8754-070a1df2bd33" />

URL Job fallido:
https://github.com/CICLO-DE-VIDA-DEL-SOFTWARE-I-001V/AUY1102-Pipeline-EV3/actions/runs/44968569387/job/137043043802

<img width="1910" height="738" alt="image" src="https://github.com/user-attachments/assets/135ca3ef-553f-4f27-b48a-ed48bd10ba95" />

<img width="1901" height="946" alt="image" src="https://github.com/user-attachments/assets/7a425eb7-e6dd-49ec-af6f-16ca7b5b70e2" />

*Figura 7. Ejecución exitosa de las pruebas unitarias de Jest dentro del contenedor Docker.*

### 3.2 Disparo automático en push a develop

El workflow .github/workflows/ci-cd.yml se dispara automáticamente ante cada push a develop y ante cada pull_request a main. En push a develop ejecuta el build Docker, corre las pruebas unitarias en el contenedor, analiza la imagen con Docker Scout (0C 0H 0M 0L) y publica la imagen en Docker Hub.

<img width="1024" height="590" alt="figura-08" src="https://github.com/user-attachments/assets/7fe01310-39ec-42fc-beb6-afd3d6ccb10a" />

*Figura 8. Ejecución automática en push a develop con Build + Tests en contenedor, Docker Scout (0 vulnerabilidades) y Push a Docker Hub.*

## 4. Parte 2 — Evidencia de Bloqueo Real ante Problemas Críticos de Calidad y Seguridad

El repositorio base incluía fallos intencionales (credentials.yml con un PAT expuesto, token en .npmrc, credenciales y fetch en src/index.ts, errores de tipado y vulnerabilidades XSS/SQLi/CSRF en src/quality/*, dependencias vulnerables en chokidar@2.0.3 e imagen base obsoleta). Se abrió el PR #6 (develop -> main) antes de remediar dichos archivos para demostrar que el pipeline interrumpe automáticamente la publicación en Docker Hub.

<img width="1024" height="590" alt="figura-09" src="https://github.com/user-attachments/assets/c8eec8eb-f30c-40fa-8b26-e11d72a33b39" />

*Figura 9. Grafo del PR #6 mostrando Build + Tests en verde, pero bloqueo por SonarCloud, Snyk y Docker Scout (Publish Image to Docker Hub en Skipped).*

<img width="1024" height="590" alt="figura-10" src="https://github.com/user-attachments/assets/a8cdb200-b5e4-4bcb-9616-2747cc6cd46c" />

*Figura 10. Vista del PR #6 con Quality Gate failed (C Security Rating on New Code) bloqueando la integración.*

### 4.1 Hallazgos iniciales en SonarCloud

SonarCloud detectó inicialmente 15 Security Issues y un Security Rating E (20% Blocker, 7% High, 60% Medium, 13% Low), deteniendo el job en GitHub Actions mediante -Dsonar.qualitygate.wait=true (exit code 3).

<img width="1024" height="998" alt="figura-11" src="https://github.com/user-attachments/assets/a247a8a0-2c65-4bf9-a7b7-0fa54dd89a58" />

*Figura 11. Panel inicial de SonarCloud mostrando Security Rating E y 15 problemas de seguridad.*

<img width="1024" height="590" alt="figura-12" src="https://github.com/user-attachments/assets/01999095-c47d-4a6e-bcb8-95e627725761" />

*Figura 12. Log de GitHub Actions con QUALITY GATE STATUS: FAILED (exit code 3).*

### 4.2 Hallazgos iniciales en Snyk (Web UI y GitHub Actions)

Snyk identificó 58 vulnerabilidades en el repositorio base (52 en el Dockerfile original node:14-alpine3.16 y 6 en package.json) y detuvo el pipeline de PR #6 (exit code 1) al detectar 3 vulnerabilidades HIGH en chokidar@2.0.3 (braces, decode-uri-component y unset-value).

<img width="1024" height="590" alt="figura-13" src="https://github.com/user-attachments/assets/718c7b04-18de-429e-a100-7d2317f20780" />

*Figura 13. Proyecto AUY1102-Pipeline-EV3 en Snyk mostrando 58 vulnerabilidades totales (2 Critical, 26 High, 23 Medium, 7 Low).*

<img width="1024" height="590" alt="figura-14" src="https://github.com/user-attachments/assets/0744e944-8b68-4fd0-b930-640b7c7aef5a" />

*Figura 14. Detalle de Snyk sobre las 52 vulnerabilidades del Dockerfile inicial (node:14-alpine3.16).*

<img width="1024" height="590" alt="figura-15" src="https://github.com/user-attachments/assets/0db3608a-b721-430f-b215-5c28dd7120f1" />

*Figura 15. Detalle de Snyk sobre las 6 vulnerabilidades iniciales en package.json (chokidar@2.0.3 y cosmiconfig@6.0.0).*

<img width="1024" height="590" alt="figura-16" src="https://github.com/user-attachments/assets/a904648a-f1f4-46a1-b24f-1923759a4628" />

*Figura 16. Log de Snyk en GitHub Actions deteniendo PR #6 por 3 vulnerabilidades HIGH en chokidar@2.0.3.*

### 4.3 GitHub Advanced Security (Dependabot, CodeQL y Secret Scanning)

En la pestaña Security and quality se activaron Dependency graph, Dependabot alerts, Code scanning (CodeQL) y Secret scanning. Dependabot detectó 63 alertas abiertas en package-lock.json y CodeQL reportó 2 alertas en src/quality/ (Code injection Critical y Clear-text logging of sensitive information High).

<img width="1024" height="590" alt="figura-17" src="https://github.com/user-attachments/assets/2c843bd7-afb6-4be5-8b01-4d93fb6b3d31" />

*Figura 17. Resumen de seguridad de GitHub Advanced Security habilitado en el repositorio.*

<img width="1024" height="590" alt="figura-18" src="https://github.com/user-attachments/assets/587d8939-4ad0-4e9c-8d1d-d587a6b6c339" />

*Figura 18. Alertas abiertas de Dependabot en dependencias npm (Critical y High).*

<img width="1024" height="590" alt="figura-19" src="https://github.com/user-attachments/assets/e2b81d84-f806-44d4-967f-9bc4e48b9d5b" />

*Figura 19. Alertas de CodeQL (Code injection Critical y Clear-text logging High) en src/quality/.*

### 4.4 Detección de vulnerabilidades con Docker Scout

Al analizar la imagen previa a la limpieza de herramientas npm de runtime, Docker Scout detectó 11 vulnerabilidades HIGH en 7 paquetes e interrumpió el despliegue a Docker Hub.

<img width="1024" height="590" alt="figura-20" src="https://github.com/user-attachments/assets/12045cae-f0f1-46ee-927a-8aa30cc041a3" />

*Figura 20. Log de Docker Scout detectando 11 vulnerabilidades HIGH y bloqueando Publish Image to Docker Hub.*

## 5. Remediación Completa, Pipeline 100% en Verde y Despliegue en Docker Hub

Para superar todas las compuertas de calidad y seguridad en el PR #6 hacia main, el equipo implementó de manera colaborativa las siguientes correcciones:

- **Eliminación de secretos expuestos:** se eliminó credentials.yml y se removieron los tokens hardcodeados de .npmrc y src/index.ts.

- **Remediación de calidad y seguridad en código:** se corrigieron errores-object.ts, insecure-1-object.ts (escape HTML anti-XSS) e insecure-2-object.ts (consultas parametrizadas y validación CSRF), agregando test/quality/quality-objects.test.ts y estabilizando tests previos (11/11 suites, 21/21 tests).

- **Actualización de dependencias:** se actualizaron chokidar@^4.0.3 y cosmiconfig@^9.0.0 junto con npm audit fix, dejando 0 vulnerabilidades en producción.

- **Endurecimiento de CI/CD y Docker:** se fijaron todas las GitHub Actions por commit SHA de 40 caracteres, se movieron permisos al nivel de job, se agregó --ignore-scripts en npm ci, se pasaron secretos por env: y se removieron npm/corepack de la imagen final de runtime.

### 5.1 SonarCloud Quality Gate Passed (100% de cobertura en New Code)

<img width="1024" height="590" alt="figura-21" src="https://github.com/user-attachments/assets/d2b414a2-4507-4abb-bbad-58a1ffc032b3" />

*Figura 21. SonarCloud PR #6 con Quality Gate Passed, 0 New Issues, 0 Security Hotspots y 100% Coverage on New Code.*

### 5.2 Snyk Open Source y Snyk Code (SAST) — 0 Issues

<img width="1024" height="590" alt="figura-22" src="https://github.com/user-attachments/assets/fe6aec7e-83db-418a-8dae-51279a05e4ff" />

*Figura 22. Snyk Open Source pasando con 0 issues en 19 dependencias de producción.*

<img width="1024" height="590" alt="figura-23" src="https://github.com/user-attachments/assets/986442bc-4855-4a83-8473-03dbb8c0a614" />

*Figura 23. Snyk Code (SAST) pasando con Total issues: 0.*

### 5.3 Docker Scout — 0 Vulnerabilidades (0C 0H 0M 0L)

<img width="1024" height="590" alt="figura-24" src="https://github.com/user-attachments/assets/42c6233b-56d5-4e27-a0cd-7ceb3ffc5153" />

*Figura 24. Docker Scout analizando la imagen endurecida (80 MB, 47 paquetes) con 0C 0H 0M 0L (No vulnerable packages detected).*

### 5.4 Grafo completo en verde (PR #6) y publicación en Docker Hub

<img width="1024" height="590" alt="figura-25" src="https://github.com/user-attachments/assets/b2f1321e-f19e-420f-b5ff-23cf090f2993" />

*Figura 25. Grafo completo de GitHub Actions en PR #6 (develop -> main) con los 6 jobs en verde.*

<img width="1024" height="590" alt="figura-26" src="https://github.com/user-attachments/assets/91ef7eab-3c50-46d6-9f3e-a34e50636970" />

*Figura 26. PR #6 con Quality Gate passed de SonarQube Cloud y todos los checks aprobados (All checks have passed).*

<img width="664" height="1024" alt="figura-27" src="https://github.com/user-attachments/assets/a310c142-6db3-4860-a254-853063797541" />

*Figura 27. Pull Request #6 mergeado exitosamente hacia la rama main.*

<img width="1024" height="590" alt="figura-28" src="https://github.com/user-attachments/assets/0fb9c944-f36a-48c9-8324-e6a77f34b3bd" />

*Figura 28. Log del job Publish Image to Docker Hub subiendo el tag SHA y el tag latest.*

<img width="1024" height="590" alt="figura-29" src="https://github.com/user-attachments/assets/78ddaaa2-1585-48dc-afea-dbe18650f57e" />

*Figura 29. Repositorio público isidrobenitez/auy1102-pipeline-ev3 en Docker Hub con las etiquetas publicadas.*

## 6. Conclusiones

La implementación desarrollada cumple al 100% con los requerimientos técnicos de la Evaluación Parcial N° 3. Se logró un pipeline DevSecOps automatizado de extremo a extremo sobre un repositorio público con trabajo colaborativo verificable entre ambos integrantes, ejecutando pruebas unitarias dentro de contenedores Docker, validando calidad y seguridad con SonarCloud, Snyk, GitHub Advanced Security y Docker Scout, demostrando la interrupción real del despliegue ante hallazgos críticos y completando la publicación automática de una imagen limpia y endurecida en Docker Hub.
