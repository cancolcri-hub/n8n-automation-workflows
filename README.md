# n8n Automation Workflows

Colección de **flujos de automatización reales en n8n** que conectan IA, mensajería, email y bases de datos para eliminar trabajo manual en PYMEs. Cada flujo está exportado en JSON listo para importar, con las credenciales externalizadas a variables de entorno.

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_AI-D97757?style=flat&logo=anthropic&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white)
![Brevo](https://img.shields.io/badge/Brevo-0B996E?style=flat&logoColor=white)

---

## Flujos incluidos

### 1. `instagram-keyword-dm.json` — DM automático por palabra clave
Cuando alguien comenta una keyword (`AUTOMATIZAR`, `PROCESO`, `DEMO`) en una publicación de Instagram, el flujo le envía un **DM personalizado** con recursos o un enlace para reservar llamada.
- **Trigger:** webhook de Instagram Graph API (verificación `hub.challenge` + recepción de eventos).
- **Lógica clave:** detección de keyword, **deduplicación en Supabase** (no enviar dos veces al mismo usuario), envío del DM y registro del evento.
- **Extras:** notificación interna por Telegram cada vez que se dispara.
- **Nodos:** 12 · **Stack:** Instagram Graph API · Supabase · Telegram.

### 2. `booking-reminder.json` — Email → Calendar + WhatsApp con IA
Vigila la bandeja de Gmail; cuando llega una respuesta proponiendo reunión, **Claude extrae fecha, hora y contexto**, crea el evento en Google Calendar y avisa por WhatsApp.
- **Trigger:** Gmail (emails nuevos no leídos).
- **Lógica clave:** filtro de respuestas → llamada a Claude (Haiku) para parsear la cita a JSON → creación del evento → notificación.
- **Nodos:** 7 · **Stack:** Gmail · Claude · Google Calendar · WhatsApp.

### 3. `lead-capture-to-list.json` — Captación de leads con doble opt-in
Webhook de alta → valida el contacto en Supabase → lo inserta/actualiza → lo da de alta en Brevo con **double opt-in** (GDPR).
- **Nodos:** captación + validación + sincronización · **Stack:** Supabase · Brevo.

### 4. `welcome-sequence.json` — Secuencia de bienvenida post opt-in
Al confirmar el opt-in en Brevo, actualiza el estado en Supabase y entra al contacto en la automation de bienvenida (emails en cascada).
- **Stack:** Brevo automations · Supabase.

### 5. `unsubscribe-handler.json` — Gestión de bajas (GDPR)
Webhook de Brevo "unsubscribed" → marca el contacto como dado de baja en Supabase y registra el evento. Componente pequeño pero **crítico para cumplimiento**.
- **Stack:** Brevo webhooks · Supabase.

---

## Cómo importar un flujo en n8n

1. n8n → **Workflows** → menú **⋮** → **Import from File**.
2. Selecciona el JSON de [`workflows/`](workflows/).
3. Crea las **credenciales** que pide cada nodo (Supabase, Brevo, Google, Anthropic, Instagram).
4. Rellena las **variables de entorno** del flujo — ver [`.env.example`](.env.example).
5. Activa el workflow.

> **Sin secretos en el repo:** teléfonos, tokens, URLs de booking y endpoints están externalizados a `$env.*` o a credenciales de n8n. Los JSON son seguros para compartir.

## Variables de entorno usadas

Ver [`.env.example`](.env.example): `WHATSAPP_WEBHOOK_URL`, `WHATSAPP_RECIPIENT_PHONE`, `CALENDLY_LINK`, `CHECKLIST_URL`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`.

---

**Autora:** Cristina Collado — Automation & AI Engineer ·
[LinkedIn](https://www.linkedin.com/in/digitalproject/) · [digitalproject.pro](https://digitalproject.pro)
