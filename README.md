# Wasik · Engineering case study

[Español](#español) · [English](#english) · [Live product](https://wasik.app/)

**Rental operations SaaS · Founder and full-stack developer · In production with pilot users**

I built Wasik so property managers can go from a rental agreement to a payment record and a shareable receipt in one workflow. This case study covers the engineering behind that workflow. The product source is private.

## Español

### El problema que resuelve

Administrar alquileres implica mantener relacionadas varias cosas: propiedades, alquileres, contratos, pagos y comprobantes. Construí Wasik para que un administrador pueda manejar varias propiedades desde una cuenta, registrar un pago en el alquiler correcto y preparar un comprobante para compartir por WhatsApp.

### Las decisiones de ingeniería

| Decisión | Cómo se aplica en Wasik |
| --- | --- |
| **Separar las cuentas de cada cliente** | Una cuenta puede gestionar varias propiedades. La pertenencia a una cuenta delimita qué datos puede consultar o modificar cada usuario. |
| **Dar permisos según el rol** | El rol determina qué acciones puede realizar un usuario dentro de su cuenta. Para registrar un pago, importan tanto el permiso para hacerlo como la pertenencia del alquiler a esa cuenta. |
| **Mantener el contexto del alquiler** | El administrador parte del alquiler que está gestionando y registra el pago allí. El comprobante se prepara a partir de ese flujo y puede compartirse por WhatsApp. |
| **Desplegar y operar el producto** | La aplicación usa Next.js, React y TypeScript, con PostgreSQL para persistencia. El despliegue corre en Oracle Cloud con Dokploy. |

### Cómo investigo rendimiento y errores

Uso Docker para probar qué pasa cuando varios usuarios ejecutan la misma función al mismo tiempo. Me interesa saber en qué flujo empieza a subir el tiempo de respuesta y dónde conviene investigar. Cuando recibo un reporte de alguien que usa Wasik, lo convierto en pasos reproducibles y compruebo esos pasos en la aplicación.

### Un caso de principio a fin

1. El administrador abre el alquiler que quiere gestionar.
2. La aplicación aplica los límites de la cuenta y los permisos del usuario.
3. El administrador registra el pago del alquiler, y el registro se guarda en PostgreSQL.
4. El administrador genera un comprobante digital que puede compartir por WhatsApp.

[Ver diagrama de arquitectura](#architecture--arquitectura)

## English

### The problem

Rental operations connect properties, tenancies, contracts, payments, and receipts. I built Wasik so a property manager can manage multiple properties in one account, record a payment against the right tenancy, and prepare a receipt for sharing on WhatsApp.

### Engineering decisions

| Decision | How it works in Wasik |
| --- | --- |
| **Isolate customer accounts** | One account can manage multiple properties. Account membership defines which records a user can view or modify. |
| **Authorize actions by role** | Roles determine what a user can do within the account. Recording a payment requires both the relevant permission and a tenancy belonging to that account. |
| **Keep payments in context** | The property manager records the payment from the tenancy they are managing. The same workflow produces a digital receipt ready to share via WhatsApp. |
| **Deploy and operate the product** | The app uses Next.js, React, and TypeScript with PostgreSQL for persistence. It is deployed on Oracle Cloud using Dokploy. |

### How I investigate performance and bugs

I use Docker to test what happens when several users run the same workflow concurrently. I check which operation starts responding more slowly and use that finding to guide my investigation. When a user reports a problem, I turn their description into reproduction steps and check them against the running app.

### One workflow end to end

1. The property manager opens a tenancy.
2. The application applies the account boundary and the user's permissions.
3. The property manager records the payment, and the record is saved in PostgreSQL.
4. The property manager generates a digital receipt to share via WhatsApp.

## Architecture / Arquitectura

```mermaid
flowchart TD
    Manager[Property manager] --> App[Next.js and TypeScript app]
    App --> Scope[Account boundary and role checks]
    Scope --> Rental[Rental and payment workflow]
    Rental --> Store[(PostgreSQL records)]
    Rental --> Receipt[Digital receipt]
    Receipt --> Share[Manager shares via WhatsApp]
```

The diagram shows the payment-to-receipt workflow. The account boundary and role checks are application responsibilities.
