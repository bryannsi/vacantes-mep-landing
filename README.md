# 🇨🇷 Sistema de Notificaciones de Vacantes MEP (Costa Rica)

### 🚀 Propósito del Proyecto
Este es un proyecto educativo de código abierto desarrollado para asistir a los docentes del **Ministerio de Educación Pública (MEP)** en la identificación oportuna de plazas vacantes. Utiliza técnicas de automatización para extraer información pública del portal oficial y notificar a los usuarios interesados de forma gratuita.

---

## 🛠️ Stack Tecnológico
- **Backend:** Node.js v20+
- **Automatización:** Puppeteer (Web Scraping de datos públicos).
- **Infraestructura de Email:** [Resend.com](https://resend.com) (Enterprise-grade Email Service Provider).
- **Base de Datos:** Supabase (PostgreSQL) para la gestión segura de suscripciones.
- **Frontend:** HTML5, Tailwind CSS (Landing Page informativa).

---

## 🛡️ Políticas Anti-Spam y Ética de Envío
Este proyecto se adhiere estrictamente a las mejores prácticas de entregabilidad de correo electrónico para garantizar la seguridad y privacidad de los usuarios:

1. **Confirmed Opt-In (COI):** No enviamos correos masivos. Cada usuario debe confirmar manualmente su suscripción mediante un enlace de verificación único antes de recibir cualquier alerta.
2. **Autenticación de Dominio:** Implementamos protocolos **SPF**, **DKIM** y **DMARC** (`p=none`) para validar la identidad del remitente.
3. **Transparencia:** El servicio es meramente informativo y los datos provienen de fuentes de acceso público del Gobierno de Costa Rica.
4. **Desuscripción Fácil:** Cada correo incluye un enlace funcional para revocar el consentimiento y eliminar los datos del usuario de forma inmediata.

---

## 📂 Estructura del Repositorio
- `/`: Landing page informativa (`index.html`).
- `docs/`: Documentación del flujo de scraping y lógica de negocio.
- `assets/`: Recursos visuales y diagramas de arquitectura.

---

## 👨‍💻 Autor
**Bryan Chavarría Hughes** *Senior FullStack Developer & Systems Engineer* Costa Rica 🇨🇷

---

> **Nota para Entidades de Seguridad (Spamhaus/Hostinger):** Este dominio (`notificacionesmep.online`) es de uso exclusivo para este fin educativo y social. No se realizan actividades de marketing, phishing ni distribución de contenido malicioso.
