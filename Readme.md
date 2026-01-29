# React + AWS Cloud Roadmap 🚀

Este repositorio documenta mi proceso de aprendizaje y práctica real desplegando aplicaciones **Frontend (React)** en **AWS**, con un enfoque progresivo hacia **Cloud y Serverless**, sin perder el foco principal en Frontend.

![Roadmap](/images/roadmap.png)

El objetivo es llevar un **roadmap claro**, con entregables por mes, que pueda servir tanto como guía personal como evidencia técnica en portafolio y entrevistas.

---

## 🎯 Objetivo general

- Dominar el **deployment real de aplicaciones Frontend en AWS**
- Entender la **arquitectura cloud end-to-end** sin convertirme en DevOps
- Construir proyectos **defendibles en entrevistas técnicas**
- Evolucionar de Frontend → Frontend Cloud-ready → Frontend + Serverless

---

# 🗺️ Roadmap General

## 🟢 Mes 1 — Frontend en AWS (Fundamentos Cloud)

**Estado:** ✅ COMPLETADO

### Objetivos

- Desplegar una aplicación React en AWS
- Entender el flujo build → deploy → CDN
- Usar AWS con buenas prácticas básicas de seguridad

### Lo aprendido y aplicado

- Creación de cuenta AWS
- IAM: usuarios y grupos con permisos restringidos
- Uso de AWS CLI para despliegues
- Hosting de archivos estáticos en S3
- Automatización de deploy con `aws s3 sync`
- Uso de CloudFront como CDN
- Configuración de HTTPS
- Soporte para SPA routing (403/404 → index.html)

### Arquitectura implementada

```
User
 ↓
CloudFront (CDN + HTTPS)
 ↓
S3 (Static React Build)
```

### Servicios AWS usados

- **S3**: Hosting estático
- **CloudFront**: CDN, HTTPS, cache, SPA routing
- **IAM**: Accesos restringidos para deploy
- **AWS CLI**: Automatización de despliegue

### Deployment

```bash
npm run build
aws s3 sync dist/ s3://menikmati-react-first-site --delete
```

### Resultado

- Aplicación React servida desde CloudFront
- HTTPS activo
- CDN funcionando
- Deploy repetible y automatizado

---

## 🟡 Mes 2 — Backend Ligero para Frontend (Serverless)

**Estado:** ⏳ Planeado

### Objetivos

- Crear un backend serverless simple
- Conectar frontend con APIs reales

### Tecnologías a usar

- AWS Lambda
- API Gateway
- DynamoDB (CRUD básico)

### Entregable

- API REST simple (GET / POST / PUT / DELETE)
- Consumo de API desde React

---

## 🟡 Mes 3 — Autenticación y Seguridad

**Estado:** ⏳ Planeado

### Objetivos

- Manejar autenticación real en frontend
- Entender flujos de login en cloud

### Tecnologías a usar

- AWS Cognito
- Roles y permisos IAM

### Entregable

- Login / Signup funcional
- Protección de rutas

---

## 🟡 Mes 4 — Infraestructura como Código (IaC)

**Estado:** ⏳ Planeado

### Objetivos

- Versionar infraestructura
- Evitar configuraciones manuales

### Tecnologías a usar

- AWS CDK o Terraform

### Entregable

- Infra reproducible desde código

---

## 🟡 Mes 5 — Proyecto End-to-End

**Estado:** ⏳ Planeado

### Objetivos

- Integrar frontend + backend + auth
- Simular entorno productivo

### Entregable

- Aplicación completa serverless
- Arquitectura documentada

---

## 🟡 Mes 6 — Optimización & Perfil Profesional

**Estado:** ⏳ Planeado

### Objetivos

- Optimizar costos y performance
- Preparar discurso técnico

### Entregable

- Proyecto final listo para CV
- Explicación clara de arquitectura cloud

---

## 📌 Notas finales

Este repositorio representa **aprendizaje práctico**, no solo teoría. Cada mes incluye un resultado tangible que puede demostrarse y explicarse técnicamente.

> Frontend primero. Cloud como multiplicador.

---

## 🔗 Recursos

- Video base: [https://www.youtube.com/watch?v=7YD5l4f6Rv0](https://www.youtube.com/watch?v=7YD5l4f6Rv0)
