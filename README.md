# ISP Management & Electronic Invoicing Platform — Architecture Case Study

> **Plataforma de gestión y facturación electrónica para proveedores de internet (ISP) regionales.**
> *Clientes y abonos, cobranza, caja, facturación electrónica con ARCA, comunicación por WhatsApp y mapa de la red, en un solo sistema multi-tenant.*

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-async-005571?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://neon.tech/)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Cloud%20API-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://developers.facebook.com/docs/whatsapp/cloud-api)

---

## 📌 Contexto

La plataforma está **en producción** en un ISP regional del interior de la provincia de Buenos Aires, donde reemplazó una base Access y planillas de Excel que se llevaban a mano.

El código de producción es privado. **Este repositorio es una vidriera técnica:** documenta el problema, la arquitectura y las decisiones de diseño, sin código fuente ni datos reales.

---

## 📡 El problema

Un ISP chico vive entre tres mundos que el software genérico no une:

1. **La red física:** torres, nodos, sectores, enlaces y equipos en casa de cada cliente. Cuando algo se cae, hay que saber a quién afecta.
2. **La cobranza mensual en un país con inflación:** abonos que suben seguido, avisos de aumento con anticipación, saldos a favor, débito por CBU y clientes que pagan por transferencia.
3. **La facturación electrónica de ARCA (ex AFIP):** web services SOAP con reglas estrictas, un número de comprobante que no se puede repetir ni saltear y respuestas que a veces no llegan.

Y todo eso, comunicado por **WhatsApp**, que es por donde los clientes realmente leen.

---

## 🏛️ Arquitectura

```mermaid
flowchart LR
    subgraph Clientes["Usuarios"]
        Admin["Panel administrativo<br/>(React 18 + TS)"]
        Publico["Páginas públicas<br/>(alta, visitas, adhesión a débito)"]
        Abonado["Abonado por WhatsApp"]
    end

    subgraph Edge["Edge"]
        CF["Cloudflare<br/>(Access, Turnstile, origen verificado)"]
        CDN["AWS S3 + CloudFront<br/>(SPA)"]
    end

    subgraph API["Backend (Render)"]
        Fast["FastAPI async<br/>(Pydantic v2)"]
        Ten["Tenancy<br/>(schema por tenant)"]
        Jobs["Lotes y barridos<br/>(tareas en segundo plano)"]
    end

    subgraph Externos["Servicios externos"]
        ARCA["ARCA<br/>(WSAA + WSFEv1, SOAP)"]
        Meta["WhatsApp Cloud API"]
        IA["Gemini<br/>(cascada de modelos)"]
        Router["Equipos de red<br/>(solo lectura)"]
    end

    DB["PostgreSQL (Neon)<br/>schemas aislados"]
    S3["S3<br/>(PDF de comprobantes)"]

    Admin --> CF --> CDN
    Admin -->|REST + JWT| Fast
    Publico -->|REST + Turnstile| Fast
    Abonado <-->|webhook firmado| Meta <--> Fast
    Fast --> Ten --> DB
    Fast --> ARCA
    Fast --> IA
    Fast --> S3
    Jobs --> Meta
    Jobs --> ARCA
    Fast --> Router
```

---

## 💡 Decisiones de ingeniería

### 1. Facturación electrónica que nunca duplica un comprobante
* **El riesgo:** ARCA puede autorizar un comprobante (CAE) y que la respuesta no llegue. Reintentar a ciegas emite dos facturas; darlo por fallido deja un hueco en la numeración.
* **La solución:** cada comprobante nace `pendiente` antes de llamar a ARCA. Si la respuesta es incierta, el sistema **no reintenta**: consulta a ARCA qué números tiene autorizados en ese punto de venta y solo lo marca como reintentable cuando puede probar que no se emitió.
* La emisión se serializa por punto de venta con un lock, los cargos del período pasan a `facturando` **en el mismo commit** que el comprobante pendiente (nadie los edita mientras ARCA responde), y una emisión masiva se frena sola tras 3 fallas seguidas del servicio.
* La unicidad es `(entorno, punto de venta, tipo, número)`, porque homologación y producción numeran por separado.
* Validación del receptor antes de ARCA: CUIT con dígito verificador, DNI o consumidor final. Un dato inválido nunca "baja" a consumidor final en silencio.

### 2. Idempotencia en todo lo que mueve plata
* Los POST de cobros, movimientos de caja, ventas y emisiones llevan `Idempotency-Key`. Si la operación ya se guardó y la respuesta se pierde, el reintento devuelve la respuesta guardada en vez de cobrar dos veces.
* Las acciones secundarias (avisos y recibos por WhatsApp) corren después del commit y nunca hacen fallar lo ya guardado.

### 3. WhatsApp directo con la Cloud API de Meta, sin intermediarios
* Webhook con verificación de firma, tope de tamaño antes de validar y filtro por número del tenant.
* Cada mensaje entrante y cada ítem de un envío masivo se "toma" con un `UPDATE` condicional: dos procesos nunca contestan ni envían lo mismo.
* Los envíos masivos (resumen mensual, facturas, avisos) se pausan solos tras 5 errores seguidos, y los estados de Meta solo avanzan (enviado → entregado → leído).
* Un barrido periódico recupera mensajes trabados, con una frecuencia elegida para no mantener despierta la base serverless.

### 4. Asistente con IA que no ve datos sensibles
* El bot de WhatsApp responde consultas con Gemini en **cascada de modelos** (si uno está sin cuota o falla, pasa al siguiente) y con plazos por conversación.
* Antes de cada prompt, una capa de **seudonimización** reemplaza IPs, domicilios, DNI y teléfonos por alias. Los números de serie de equipos nunca llegan al modelo.

### 5. Precios en contexto inflacionario
* Los aumentos se avisan dentro del resumen mensual, con reserva previa para no avisar dos veces a la misma persona.
* Las estadísticas se pueden ver en **pesos constantes**, deflactadas con el IPC del INDEC (sin extrapolar meses sin dato).
* El panel sugiere cuánto subir cada plan para empatar la inflación desde el último aumento.

### 6. Superficie pública fail-closed
* El backend solo acepta tráfico que viene por Cloudflare (encabezado secreto de origen) y el panel está detrás de Cloudflare Access.
* Formularios públicos con Turnstile por tenant y rate limit por `(tenant, IP)`, agrupando IPv6 por su /64.
* Links firmados de uso único y con vencimiento (adhesión a débito, resumen de cuenta), revocables desde el panel.
* En producción, el arranque **falla** si la configuración es insegura (autenticación apagada, secretos cortos, firma de webhook desactivada).

### 7. Multi-tenant por schema con una librería propia
* Cada tenant opera en su propio schema de PostgreSQL. Las consultas se reescriben con `schema_translate_map` de SQLAlchemy 2: nunca `SET search_path`, que contaminaría conexiones compartidas del pooler.
* La resolución de tenant vive en una **librería propia versionada** que comparten varios de mis proyectos (también la usa la plataforma para clubes: [sports-club-erp](https://github.com/merlinaCabrera/sports-club-erp)).
* Cada módulo (abonos, factura ARCA, WhatsApp, red, equipos, agenda técnica, stock y ventas, asistente IA) se habilita por tenant desde un catálogo.

---

## 🧩 Módulos

| Módulo | Qué resuelve |
| :--- | :--- |
| **Clientes y abonos** | Planes, conexiones, cargos del mes, saldos, bajas y reactivaciones. |
| **Facturación ARCA** | Factura electrónica con CAE, notas de crédito, emisión masiva del mes, PDF con QR. |
| **Cobranza y caja** | Pagos, caja del negocio, ingresos sin identificar, débito automático por CBU. |
| **WhatsApp** | Resumen mensual, envío de facturas, avisos de suspensión y aumento, bot de consultas. |
| **Red** | Torres, nodos, sectores, enlaces e IPs, con mapa y monitoreo de solo lectura. |
| **Equipos y agenda técnica** | Inventario por cliente, visitas técnicas por zona y hoja de ruta en PDF. |
| **Stock y ventas** | Productos con variantes, venta de mostrador, cuotas propias. |
| **Estadísticas** | Facturado y cobrado en pesos nominales o constantes. |

---

## 🛠️ Stack

| Capa | Tecnología | Por qué |
| :--- | :--- | :--- |
| **Frontend** | React 18 + TypeScript + Vite, CSS propio, Leaflet | Panel rápido, sin librería de UI, mapa de nodos. |
| **Backend** | Python 3.11 + FastAPI + Pydantic v2 | API async con validación estricta. |
| **ORM y migraciones** | SQLAlchemy 2 async (asyncpg) + Alembic | ~60 tablas, migraciones aplicadas en cada schema de tenant al desplegar. |
| **Base de datos** | PostgreSQL serverless (Neon) | Branching y schemas aislados por tenant. |
| **Facturación** | Zeep (SOAP) + ReportLab | WSAA/WSFEv1 de ARCA y comprobantes PDF con QR (RG 4892/2020). |
| **Mensajería** | WhatsApp Cloud API (Meta) | Plantillas aprobadas, webhooks y envíos en lote. |
| **IA** | Gemini, con cascada de modelos | Bot de consultas y consola del administrador. |
| **Edge y seguridad** | Cloudflare (Access, Turnstile), AWS S3 + CloudFront | Origen verificado, anti-bot y SPA en CDN. |
| **CI/CD** | GitHub Actions + Render + CI local en Docker | Tests, lint y deploy; la misma batería corre en contenedores descartables. |

---

## ✅ Calidad

* **Más de 2.700 tests de backend** (pytest en paralelo) y tests de frontend con Vitest.
* Tests "guardianes" de reglas de arquitectura: por ejemplo, que todo SQL crudo de las migraciones esté calificado con el schema del tenant.
* Auditorías de seguridad periódicas con los hallazgos cerrados en el código y en tests.

---

## 👤 Autora

**Merlina Cabrera**
Ingeniera en Computación (UNLP) · Full Stack Developer
*Python/FastAPI, TypeScript/React, integraciones con servicios del Estado y diseño de sistemas multi-tenant.*

* 💼 LinkedIn: [linkedin.com/in/merlina-cabrera](https://www.linkedin.com/in/merlina-cabrera)
* 🐙 GitHub: [@merlinaCabrera](https://github.com/merlinaCabrera)
