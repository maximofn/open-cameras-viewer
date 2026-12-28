---
name: deploy-maximofn-subdomains
description: Cómo desplegar un subdominio de maximofn.com (Vercel + Cloudflare) y los baches conocidos
metadata:
  type: reference
---

Desplegar `<sub>.maximofn.com` = proyecto de Vercel + CNAME en Cloudflare (DNS only). El runbook completo, con comandos exactos e identificadores de las cuentas, está fuera de este repositorio porque es público: `DEPLOY-maximofn-vercel-cloudflare.md`, en la carpeta de proyectos del Mac.

Baches clave:
- El hook de RTK rompe `npx vercel` (usar `npm exec --yes -- vercel`) y `curl | python` (guardar en fichero y parsear).
- Dejar `ssoProtection: all_except_custom_domains`: así el dominio propio es público.
- El CAA del dominio permite Let's Encrypt, así que el certificado de Vercel funciona.
- El token de Cloudflare lo crea el usuario (plantilla «Edit zone DNS») y se borra al terminar.

Hecho por primera vez el 2026-08-14 con `open-cameras-viewer.maximofn.com`.
