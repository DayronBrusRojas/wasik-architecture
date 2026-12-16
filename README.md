# Wasik · Architecture overview

**Rental management SaaS · Founder and full-stack developer · In production with pilot users**

Wasik helps property managers track rentals across multiple properties, keep payment records, and generate contracts and digital receipts.

[Visit Wasik](https://wasik.app/)

## System at a glance

```mermaid
flowchart TD
    Manager[Property manager] --> Web[Next.js and React interface]
    Web --> App[TypeScript application]
    App --> Access[Role and tenant checks]
    Access --> Data[(PostgreSQL)]
    Access --> Docs[Contracts and receipts]
    Docs --> Share[Receipts ready to share on WhatsApp]
```

This diagram shows the application at a high level. Role and tenant checks are part of the application.

| Area | What I built |
| --- | --- |
| Rental operations | Workflows for managing multiple properties, tracking payments, and preparing rental documents. |
| Access control | Roles govern what a user can do. Tenant isolation keeps one customer's records separate from another customer's records. |
| Deployment | Next.js, React, TypeScript, and PostgreSQL, deployed with Dokploy on Oracle Cloud. |
| Performance | I use Docker to run concurrent-use tests against key workflows and identify where to investigate performance. |

## An example workflow

A property manager opens a rental, records a payment, and generates a receipt that can be shared on WhatsApp. The application checks that the user can access the rental within their account and has the role needed for the action.

The application source is maintained in a private repository.
