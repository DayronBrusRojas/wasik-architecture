<div align="center">
  <img src="https://raw.githubusercontent.com/DayronBrusRojas/DayronBrusRojas/a54d66d62c0d508da7cc26dc1edab2e31d12b62a/wasik-cover.png" width="1200" alt="Wasik. Shared workspaces, transactional rental payments, and browser-rendered receipts.">
  <h1>Wasik · Engineering case study</h1>
  <p>Rental operations SaaS · Founder and full-stack developer</p>
  <p><a href="#español">Español</a> · <a href="#english">English</a> · <a href="#rendimiento--performance">Rendimiento</a> · <a href="https://wasik.app/">Visitar Wasik</a></p>
</div>

| Product architecture | Financial consistency | Local performance investigation |
| --- | --- | --- |
| **20 business modules** in the reviewed codebase | **PostgreSQL transactions, row locks and stale-balance checks** | **217 → 0 P2028 errors** when repeating a 500-journey burst after the fix |

## Español

Construí Wasik para administrar propiedades, ocupaciones, servicios, cobros y documentación en un solo lugar. La parte difícil aparece cuando dos colaboradores operan sobre el mismo alquiler y ambos ven el mismo saldo. Ahí la aplicación tiene que delimitar a qué datos puede acceder cada persona, confirmar cuánto queda por pagar y conservar el historial correcto.

### Identidad del operador y espacio de trabajo

Better Auth identifica al operador. El servidor resuelve por separado el propietario efectivo del espacio de trabajo. Los servicios y repositorios acotan las consultas de negocio a ese propietario, y el historial puede atribuir el abono a la persona que lo registró. Así un colaborador trabaja con los alquileres que le corresponden usando su propia identidad.

### Del alquiler al abono

1. **Registrar al inquilino.** Una transacción coordina el cambio de ocupación de la habitación y conserva el historial de sus inquilinos.
2. **Generar la mensualidad.** La obligación puede reunir alquiler, consumos, servicios y saldo a favor. Su generación puede comenzar con cero pagado.
3. **Aplicar el abono.** En el flujo de recibos seleccionados, la interfaz envía el importe y el saldo que vio el operador. El servidor valida los recibos, bloquea las filas en un orden establecido, vuelve a leer los saldos y confirma los cambios juntos si el saldo esperado sigue vigente.
4. **Preparar el comprobante.** Canvas dibuja un PNG en el navegador. El operador puede descargarlo y adjuntarlo en WhatsApp. El historial permite regenerar el comprobante del movimiento registrado.

> [!NOTE]
> **Ejemplo ficticio.** Dos colaboradores ven **S/ 300** pendientes. El primero registra **S/ 200**. Cuando el segundo confirma desde la pantalla antigua, Wasik encuentra **S/ 100** bajo bloqueo, pide revisar el saldo y conserva el primer abono.

<p align="center"><img src="https://raw.githubusercontent.com/DayronBrusRojas/DayronBrusRojas/a54d66d62c0d508da7cc26dc1edab2e31d12b62a/wasik-balance-timeline.png" width="1100" alt="Dos colaboradores ven S/ 300. El primero registra S/ 200. El segundo recibe una solicitud de revisión porque el saldo vigente es S/ 100."><br><em>Ejemplo ficticio del control de saldo en pagos seleccionados. / Illustrative stale-balance scenario.</em></p>

### Contratos y documentos

El módulo prepara acuerdos a partir de los datos de la ocupación, admite plantillas editables e importación de Word y PDF, genera el documento y permite capturar la firma electrónica mediante un enlace. La disponibilidad depende de la configuración, el plan y el permiso correspondiente.

## English

I built Wasik to manage properties, occupancies, utility charges, payments and rental documents in one application. The engineering challenge is preserving a consistent financial history when different operators work on the same rental at the same time.

### Shared workspaces and financial writes

Better Auth identifies the signed-in operator. The server resolves the effective workspace owner separately. Business queries are scoped to that owner and payment history retains the operator's identity. The application is a **modular monolith**, with Next.js server operations delegating to domain services and PostgreSQL repositories.

Monthly charges can include rent, utilities and available credit. Recording a partial payment is a separate operation. For selected receipts, the server locks the relevant rows, reads balances again and compares them with the values the operator saw. If a balance has changed, the operator reviews the updated amount before confirming. Integration tests cover concurrent partial payments, tenant history, collaborator attribution and rollback on related failures.

### Receipts and rental agreements

Canvas renders a PNG receipt in the browser. The operator can download it, attach it in WhatsApp or regenerate it later from the payment history. Rental agreements use a separate PDF workflow with editable templates, document imports and a link for review and electronic signature capture.

<p align="center"><img src="https://raw.githubusercontent.com/DayronBrusRojas/DayronBrusRojas/a54d66d62c0d508da7cc26dc1edab2e31d12b62a/wasik-fictitious-receipt.png" width="860" alt="Illustrative Wasik receipt with fictional figures: S/750 monthly total, S/500 recorded, S/250 outstanding."></p>

*Ejemplo ilustrativo con datos ficticios · Illustrative receipt with fictional figures.*

## Architecture / Arquitectura

```mermaid
flowchart TD
    Owner[Owner or collaborator] --> UI[React workspace]
    UI --> Server[Next.js server operations]
    Server --> Access[Operator identity and workspace scope]
    Access --> Rental[Properties and occupancies]
    Access --> Payments[Monthly charges and partial payments]
    Access --> Contracts[Rental agreements]
    Rental --> Store[(PostgreSQL and Prisma)]
    Payments --> Store
    Contracts --> Store
    Payments --> Receipt[Browser Canvas to PNG]
    Contracts --> PDF[PDF and signature workflow]
    classDef app fill:#e8e6df,stroke:#52616b,color:#232824
    classDef domain fill:#e5ebdf,stroke:#536951,color:#222b23
    classDef docs fill:#efe4d7,stroke:#8c674d,color:#30251d
    class Owner,UI,Server,Access app
    class Rental,Payments,Contracts,Store domain
    class Receipt,PDF docs
```

## Rendimiento / Performance

El benchmark local de octubre de 2026 usó sesiones autenticadas, datos ficticios, una base PostgreSQL aislada y un recorrido completo: **crear habitación → registrar inquilino → generar recibo → comprobar el estado final**. La investigación reprodujo un desajuste entre la espera de Prisma para iniciar una transacción y la espera de conexión del driver. Al ajustar la primera, desapareció ese error concreto en la repetición de la ráfaga.

| Local test · 500 journeys | Before | After |
| --- | ---: | ---: |
| Prisma P2028 errors | 217 | **0** |
| Completed journeys | 159 | **332** |
| Completion rate | 31.8% | **66.4%** |

<p align="center"><img src="https://raw.githubusercontent.com/DayronBrusRojas/DayronBrusRojas/a54d66d62c0d508da7cc26dc1edab2e31d12b62a/wasik-local-benchmark.png" width="1100" alt="Ráfaga local: los recorridos completos suben de 159 a 332 de 500; los errores P2028 bajan de 217 a cero."><br><em>Prueba local histórica con sesiones sintéticas. / Historical local test with synthetic sessions.</em></p>

Con una rampa distinta, de cinco segundos, se completaron **500/500** recorridos locales. El p95 de generar el recibo fue **16,20 s** en esa variante. La primera ráfaga repetida conservó fallos de conexión, y los tiempos seguían por encima del objetivo provisional. Otra investigación documentada redujo la lectura de habitaciones de **cinco consultas SQL a dos** y comprobó la equivalencia de los resultados normalizados.

*Historical local measurements with synthetic users. The table describes the original burst; the five-second ramp was a separate run.*

## Stack and quality

| Layer | Technologies and checks |
| --- | --- |
| Web and server | Next.js App Router, React, TypeScript, Tailwind CSS, Server Actions and domain services |
| Identity and validation | Better Auth, Zod and application-level ownership checks |
| Persistence | PostgreSQL, Prisma, node-postgres, transactional writes and integration tests |
| Documents | Canvas and PNG receipts, PDF generation, Word/PDF import |
| Delivery | Multi-stage Docker build, GitHub Actions, migration checks and production build |

The production implementation is private. This case study describes the architecture, verified code paths and documented local experiments.
