# Plataforma de Banca Digital – Reto técnico de Arquitecto de Soluciones

Propuesta de arquitectura para la plataforma de banca digital (web y móvil) de Banco Ecuador: consulta de clientes y movimientos, transferencias propias e interbancarias, onboarding digital con reconocimiento facial, notificaciones, auditoría y caché.

El alcance es de **diseño y documentación**. Este repositorio no contiene código.

## Estructura del repositorio

```
arquitectura-quarkus/
├── README.md
├── diagramas/
│   ├── c4-01-contexto.png
│   ├── c4-02-contenedores.png
│   ├── diagrama componentes/
│   ├── diagramas secuencia/
│   └── infraestructura/
└── justificación/        (documento de justificaciones en PDF)
```

## Entregables

| Requisito del reto | Entregable | Ubicación |
|---|---|---|
| Modelo C4 – Contexto | Actores y sistemas externos | [c4-01-contexto.png](diagramas/c4-01-contexto.png) |
| Modelo C4 – Contenedores | Canales, API Gateway, Keycloak, microservicios, datos, broker y sistemas existentes | [c4-02-contenedores.png](diagramas/c4-02-contenedores.png) |
| Modelo C4 – Componentes | API Gateway, Onboarding, Transfer, Customer (caché), Movement y Notification | [diagrama componentes](diagramas/diagrama%20componentes/) |
| Flujos principales | Onboarding, autenticación, consulta de movimientos, transferencia y notificación | [diagramas secuencia](diagramas/diagramas%20secuencia/) |
| Infraestructura cloud | OpenShift, datos y mensajería, recuperación ante desastres y CI/CD | [infraestructura](diagramas/infraestructura/) |
| Justificaciones | Documento breve de decisiones de diseño | [justificación](justificaci%C3%B3n/) |

## Resumen de la arquitectura

- **Estilo:** microservicios por capacidad de negocio detrás de un API Gateway: Customer, Movement, Transfer, Onboarding, Notification y Audit.
- **Backend:** Java con Quarkus y Gradle.
- **Canales:** SPA en Angular y app móvil con Kotlin Multiplatform.
- **Identidad:** Keycloak con OAuth 2.0 y OpenID Connect, Authorization Code con PKCE (S256).
- **KYC y biometría:** Facephi (proveedor propuesto) para el onboarding; biometría del dispositivo para el acceso recurrente.
- **Datos y eventos:** PostgreSQL por servicio, Redis como caché (Cache-Aside) y broker de eventos.
- **Patrones:** API Gateway, Ports & Adapters, Cache-Aside, Strategy, Idempotency Key, Saga, Transactional Outbox, publicación/suscripción y Circuit Breaker.
- **Notificaciones:** push (FCM y APNs), correo y SMS como respaldo.
- **Plataforma:** Red Hat OpenShift administrado en AWS (ROSA), multi-AZ, con región secundaria en warm standby.

## Decisiones clave

- El Core Bancario y el sistema de datos extendidos se acceden solo mediante adaptadores; ningún microservicio consulta directamente la base de datos principal.
- Redis es solo caché y nunca fuente de verdad de saldos ni transferencias.
- Las transferencias no dependen de una transacción distribuida única: usan idempotencia, estados de operación, conciliación y Outbox.
- Un broker de eventos desacopla notificaciones y auditoría, sin imponer una tecnología concreta sin justificar volumen y operación.
- La auditoría se guarda en una base PostgreSQL independiente, solo de inserción, alimentada por eventos del Gateway y los servicios.

## Supuestos y pendientes de validación

- La región cloud definitiva se decide con mediciones de latencia desde Ecuador y la disponibilidad de servicios. México Central (primaria) y São Paulo (DR) son candidatas.
- Los objetivos de RTO y RPO son iniciales y requieren aprobación del negocio.
- El proveedor KYC y los proveedores de notificación están sujetos a contrato, cobertura de documentos de Ecuador y residencia de datos.
- La normativa (LOPDP, Superintendencia de Bancos, PCI DSS) debe validarse con Cumplimiento. Este material no es un dictamen legal.

## Autor

Paola Castro · Reto técnico – Arquitecto de Soluciones