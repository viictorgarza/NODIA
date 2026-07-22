# Arquitectura Técnica

## Principio rector
**Un solo despliegue sirve a todos los clientes.** Cliente nuevo = fila nueva en la base de datos, no servidor nuevo. Así el mantenimiento no crece con cada venta.

## Stack (CONFIRMADO 22 jul 2026)
> Víctor entiende código pero no lo escribe → Claude Code genera el 100% del código; Víctor dirige, revisa, prueba y despliega. El stack se eligió para maximizar lo que Claude genera bien y minimizar mantenimiento.

| Capa | Herramienta | Por qué |
|---|---|---|
| Frontend + Backend | **Next.js** (App Router, TypeScript) | Un solo framework para todo; el que mejor domino para generarte código |
| Base de datos + Auth | **Supabase** (Postgres) | Auth incluido, Row Level Security = aislamiento multi-tenant casi gratis, tier gratuito generoso |
| UI | **Tailwind + shadcn/ui** | Interfaces profesionales sin diseñador |
| Hosting | **Vercel** | Deploy con `git push`, HTTPS y dominio automáticos |
| Pagos (después) | Stripe | Suscripciones automáticas |

Alternativa si prefieres otro lenguaje que ya domines: Laravel + Filament (PHP). Decide UNA vez y no se cambia. El stack "perfecto" no existe; el stack terminado sí.

## Estructura del repo (`/app` dentro de esta carpeta)

```
app/
├── CLAUDE.md              ← instrucciones para Claude Code (contexto del proyecto)
├── src/
│   ├── core/              ← compartido por todos los módulos
│   │   ├── auth/          ← login, registro, sesiones
│   │   ├── tenants/       ← organizaciones, módulos activados, branding
│   │   ├── users/         ← usuarios, roles, permisos
│   │   └── ui/            ← layout, sidebar, componentes base
│   ├── modules/
│   │   ├── registry.ts    ← catálogo de módulos: nombre, rutas, menú, permisos
│   │   ├── crm/           ← contactos, interacciones, recordatorios, importador
│   │   ├── leads/         ← pipeline kanban, conversión a cliente
│   │   └── (futuros: inventario/, facturacion/, citas/)
│   └── app/               ← rutas Next.js
└── supabase/
    └── migrations/        ← cada cambio de BD versionado
```

**Regla de oro:** los módulos pueden usar el core; el core NUNCA importa de un módulo; un módulo NUNCA importa de otro módulo. Eso mantiene el "enchufable".

## Multi-tenant: cómo se aíslan los datos

1. Tabla `organizations` (el tenant): id, nombre, logo, plan.
2. **Toda** tabla de datos lleva columna `organization_id`.
3. `organization_members`: qué usuario pertenece a qué organización y con qué rol.
4. **Row Level Security (RLS)** en Postgres: política en cada tabla — "solo ves filas de tu organización". El aislamiento vive en la base de datos, no en tu código; aunque un query tenga un bug, no cruza datos.

## Activación de módulos

```
organization_modules: organization_id | module_key | enabled
```

- `registry.ts` define cada módulo (nombre, ícono, rutas, ítems de menú).
- El sidebar se construye leyendo qué módulos tiene activos el tenant.
- Middleware bloquea rutas de módulos no activados.
- Activar un módulo a un cliente = un UPDATE. Sin deploy, sin código.

## Esquema inicial de BD (mínimo para arrancar)

```
core:    organizations, organization_members, organization_modules, profiles
crm:     contacts, contact_interactions, contact_tasks, tags
leads:   pipelines, pipeline_stages, leads
```
(Detallamos columnas cuando abramos Claude Code — no antes.)

## Flujo de trabajo con Claude Code

1. `cd app && claude`
2. El `CLAUDE.md` del repo me da contexto (lo escribimos juntos en Semana 2).
3. **Una feature por sesión**, alineada al roadmap: "hoy toca el importador CSV del CRM".
4. Pídeme el plan antes del código: "dame el plan primero" → lo revisas → "adelante".
5. Al final de cada sesión: probar, commit, push (= deploy automático).
6. Nunca dejar la sesión con algo roto a medias: o se termina, o se revierte.

## Alta de cliente nuevo (checklist repetible)
1. Crear organización + usuario admin del cliente
2. Activar módulos comprados (`organization_modules`)
3. Subir logo / colores
4. Importar su Excel con el importador del CRM
5. Enviar accesos + agendar capacitación
⏱️ Meta: menos de 2 horas por cliente.

## Decisiones tomadas (bitácora)
| Fecha | Decisión | Por qué |
|---|---|---|
| 22 jul 2026 | Monolito modular, no microservicios | Un solo deploy, mantenimiento mínimo |
| 22 jul 2026 | Multi-tenant por RLS, no por instalación | Cero costo marginal por cliente |
| 22 jul 2026 | Stack: Next.js + Supabase + Vercel | Claude genera el código; Víctor dirige y prueba |
| 22 jul 2026 | Nicho inicial: servicios profesionales (MX) | Acceso por red de contactos; dolor = leads y propuestas |
| 22 jul 2026 | Nombre del producto: **NODIA** | Núcleo Operativo De Inteligencia Aplicada — suena tech, posiciona IA futura, dominio nodia.com disponible |
