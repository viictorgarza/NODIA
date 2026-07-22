# Roadmap — 12 semanas: de cero a cliente pagando

**Inicio:** 22 jul 2026 · **Meta:** primer cliente pagando ≤ 15 oct 2026

## Cómo leer esto
- Cada semana tiene UN objetivo. Si solo logras eso, la semana fue un éxito.
- ✅ = criterio de terminado. Sin ambigüedad: se cumple o no se cumple.
- 🛒 = actividad de venta. **No se salta aunque el código esté a medias.**
- Los domingos: marca lo hecho, mueve lo pendiente, escribe el `HOY.md` del lunes.

## Mapa general

| Fase | Semanas | Resultado |
|---|---|---|
| 1. Fundamentos | S1-S2 | Decisiones tomadas, entorno listo, esqueleto corriendo |
| 2. Core | S3-S4 | Login multi-tenant + activación de módulos funcionando |
| 3. Producto vendible | S5-S8 | CRM + Leads terminados, demo lista, prospección iniciada |
| 4. Primer cliente | S9-S12 | Piloto implementado, cobrando, ingreso recurrente activo |

---

## FASE 1 — FUNDAMENTOS

### Semana 1 (22-26 jul) — Decisiones
Objetivo: eliminar toda decisión pendiente. Las decisiones abiertas matan proyectos.

- [x] Responder las 4 preguntas de decisión — HECHO 22 jul: stack Next.js+Supabase, nicho servicios profesionales, 10-20h/sem, México
- [x] Definir el nicho inicial — HECHO 22 jul: servicios profesionales (ver `02-NEGOCIO.md`)
- [x] Elegir nombre del producto — HECHO 22 jul: **NODIA** (Núcleo Operativo De Inteligencia Aplicada)
- [ ] Comprar dominio nodia.com (~$300 MXN)
  - ✅ Dominio comprado y apuntando a Vercel.
- [ ] 🛒 Lista inicial: 10 negocios de servicios profesionales que conozcas (despachos, agencias, consultores de tu red)
  - ✅ Lista de 10 con nombre y cómo contactarlos, en `03-VENTAS.md` (tablero de prospectos)

### Semana 2 (27 jul - 2 ago) — Setup técnico
Objetivo: entorno funcionando y esqueleto desplegado en internet.

- [ ] Instalar entorno: Claude Code, Git, Node/stack elegido
  - ✅ `claude` corre en la terminal dentro de la carpeta `/app`
- [ ] Crear repo con estructura de `04-ARQUITECTURA.md` (core + modules)
  - ✅ Repo en GitHub con la estructura de carpetas
- [ ] "Hola mundo" desplegado en el dominio real
  - ✅ Entras a tudominio.com desde el celular y carga
- [ ] Crear proyecto de base de datos (Supabase o equivalente)
  - ✅ Conexión desde la app funcionando

---

## FASE 2 — CORE (lo que comparten todos los módulos)

### Semana 3 (3-9 ago) — Autenticación multi-tenant
Objetivo: varias empresas pueden registrarse y sus datos no se mezclan.

- [ ] Registro/login de usuarios
- [ ] Modelo de "organización" (tenant): cada usuario pertenece a una
- [ ] Aislamiento de datos por tenant (RLS en Supabase)
  - ✅ Prueba: creas 2 empresas de prueba, ninguna ve datos de la otra
- [ ] Roles básicos: admin y usuario
  - ✅ Un usuario normal no puede entrar a configuración

### Semana 4 (10-16 ago) — UI base + sistema de módulos
Objetivo: el "chasis" donde se enchufan los módulos.

- [ ] Layout general: sidebar, header, navegación
- [ ] Tabla `módulos_activados` por tenant + menú que se adapta
  - ✅ Prueba: activas/desactivas "CRM" en la config y el menú aparece/desaparece
- [ ] Página de configuración de la organización (logo, nombre, usuarios)
- [ ] 🛒 Redactar mensaje de contacto para tu lista de 10 (con Claude en Cowork)
  - ✅ Mensaje listo y guardado en `03-VENTAS.md`

---

## FASE 3 — PRODUCTO VENDIBLE

### Semana 5 (17-23 ago) — Módulo CRM (parte 1)
Objetivo: gestión de clientes funcionando.

- [ ] CRUD de contactos/clientes (nombre, teléfono, email, notas, etiquetas)
- [ ] Historial de interacciones por cliente (llamada, reunión, nota)
- [ ] Búsqueda y filtros
  - ✅ Puedes dar de alta 20 clientes y encontrar cualquiera en 5 segundos
- [ ] 🛒 Enviar mensaje a los primeros 5 de tu lista. Meta: 2 reuniones de diagnóstico agendadas para S7-S8
  - ✅ 5 mensajes enviados (la respuesta no depende de ti; el envío sí)

### Semana 6 (24-30 ago) — Módulo CRM (parte 2)
Objetivo: lo que hace que el CRM se sienta "vivo".

- [ ] Recordatorios/tareas por cliente ("llamar el jueves")
- [ ] Vista de "hoy": qué seguimientos tocan
- [ ] Importación desde Excel/CSV (crítico: todos vienen de Excel)
  - ✅ Importas un Excel de 50 contactos sin errores
- [ ] 🛒 Enviar mensaje a los otros 5 de la lista

### Semana 7 (31 ago - 6 sep) — Módulo Leads
Objetivo: pipeline de ventas visual.

- [ ] Pipeline kanban: etapas configurables (Nuevo → Contactado → Propuesta → Ganado/Perdido)
- [ ] Convertir lead ganado en cliente del CRM (un clic)
- [ ] Valor estimado por lead + total por etapa
  - ✅ Mueves leads entre etapas arrastrando y los totales se actualizan
- [ ] 🛒 Primeras reuniones de diagnóstico (usa el guion de `03-VENTAS.md`)
  - ✅ Al menos 1 reunión hecha, notas guardadas en la carpeta `clientes/`

### Semana 8 (7-13 sep) — Demo + material de venta
Objetivo: todo listo para vender sin pena.

- [ ] Tenant "demo" con datos realistas del nicho elegido (nombres, ventas, pipeline creíbles)
  - ✅ Puedes mostrar la demo en el iPad sin explicar "esto todavía no jala"
- [ ] Landing page simple en el dominio (qué es, para quién, botón de WhatsApp)
- [ ] 🛒 Plantilla de propuesta/cotización terminada (`03-VENTAS.md`)
- [ ] 🛒 Enviar propuesta a los interesados de las reuniones de S7
  - ✅ Al menos 1 propuesta enviada

---

## FASE 4 — PRIMER CLIENTE

### Semana 9 (14-20 sep) — Cierre e implementación del piloto
Objetivo: un cliente real usando el sistema (aunque sea con descuento de piloto).

- [ ] 🛒 Cerrar cliente piloto (precio piloto: ver `02-NEGOCIO.md`)
- [ ] Crear su tenant, activar sus módulos, cargar su branding
- [ ] Migrar sus datos (su Excel → tu importador)
  - ✅ El cliente entra con su usuario y ve SUS datos

### Semana 10 (21-27 sep) — Adopción + cobro
Objetivo: que lo usen de verdad y que el dinero fluya.

- [ ] Capacitación al cliente (1 sesión de 1 hora, grabada)
- [ ] Canal de soporte (WhatsApp) + registro de bugs/pedidos
- [ ] Definir cómo cobras (transferencia + factura, o Stripe) y cobrar el primer pago
  - ✅ Primer dinero recibido 💰
- [ ] Arreglar los 3 problemas más molestos que reporte

### Semana 11 (28 sep - 4 oct) — Iteración + segundo cliente
Objetivo: convertir el piloto en caso de éxito.

- [ ] Iterar según uso real (máximo 3 mejoras, no 10)
- [ ] 🛒 Pedir al piloto: testimonio + 2 referidos
- [ ] 🛒 Retomar prospectos fríos de la lista con la demo ya probada
  - ✅ 2 reuniones nuevas agendadas

### Semana 12 (5-11 oct) — Estabilizar y escalar
Objetivo: modo operación: el negocio ya existe.

- [ ] Activar cobro mensual recurrente del piloto (fin del periodo de prueba)
- [ ] Checklist de "alta de cliente nuevo" documentado (para que el cliente 2 tome horas, no semanas)
- [ ] 🛒 Cerrar o encaminar cliente 2
- [ ] Retrospectiva conmigo: qué funcionó, qué ajustar, roadmap de los siguientes módulos (Inventario, Facturación/CFDI, Citas)

---

## Después de la semana 12 (no abrir antes 🔒)
- Módulo Inventario / Punto de venta
- Módulo Facturación con timbrado CFDI (vía PAC tipo Facturama/SW Sapien)
- Módulo Agenda y citas
- Automatizaciones IA (WhatsApp bot, clasificación de leads)
- Portal de clientes
