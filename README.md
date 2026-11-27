# Mis horitas

Calculadora de horas extra con sueldo fijo o **precio hora de planilla/gremio**, feriados, horas a favor, **faltas**, **aguinaldo (SAC)**, descuentos y cuenta en la nube.

## Novedades
- **Modo sueldo mensual** o **precio hora gremio** (manual).
- **Horas perdidas / faltas**: descuentan del bruto.
- **Aguinaldo**: cuota completa y proporcional (meses del semestre).
- **Inicio**: bruto del mes con extras, faltas y neto limpio (desglose).
- Colores personalizables (como siempre).
- Login / nube Supabase sin cambios.
- Mejoras para celular.

## Archivos
- `public/index.html`: la app completa (un solo archivo).
- `wrangler.jsonc`: configuración para publicar en Cloudflare.

## Publicar
1. Si es proyecto nuevo, corré el SQL de Supabase (si lo tenías de antes, no hace falta de nuevo: faltas viajan en el JSON `datos`).
2. Subí estos archivos al repositorio, con la carpeta `public` incluida.
3. Cloudflare publica con cada push.

No subas nunca la clave `service_role` de Supabase. La clave `anon` del HTML es pública por diseño.
