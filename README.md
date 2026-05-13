# TP04 — Redes y YAML

## Entregables
### 1. YAML multi-entorno (`config/app-config.yml`)
Configuración completa para dev / staging / producción con:
- Parámetros de servidor, base de datos y caché por entorno [cite: 664]
- Configuración de monitoreo y logging compartida [cite: 665]
- Registro de scripts con sus schedules cron [cite: 666]

### 2. Diagnóstico de red (`scripts/diagnostico-red.sh`)
Script que genera un reporte completo de conectividad incluyendo interfaces, rutas, DNS, Ping, HTTP y puertos locales[cite: 671, 672].

**Uso:**
`bash scripts/diagnostico-red.sh "google.com github.com 8.8.8.8"` [cite: 674]
Los reportes se guardan en `reports/red_FECHA.txt`[cite: 675].
