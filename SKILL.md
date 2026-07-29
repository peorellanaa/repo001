---
name: netmon-pro
description: Use when deploying NetMon Pro monitoring stack.
version: 1.0.0
author: Administrador Senior Infra
license: MIT
metadata:
  hermes:
    tags: [monitoring, netmon, python, icmp, tcp, smtp, systemd, dashboard]
    related_skills: [custom-netmon-dashboard, server-network-monitoring]
---

# NetMon Pro - Monitoring Stack Completo

## Overview
Stack de monitoreo ligero, single-file Python (`net_monitor.py`), cero dependencias externas. Diseñado para reemplazar/suplementar Pandora FMS en entornos donde las alertas fallan por rutas de red, SMTP sin spool, o falta de dependencias Parent/Child.

## Capabilities
- **Dual Check Engine**: ICMP (switches/servers) + TCP (DBs, HTTP, APIs)
- **Web Dashboard**: Auth Basic, búsqueda instantánea, grid responsivo, modal SMTP
- **Alertas Inteligentes**: Solo en cambio de estado (UP↔DOWN), anti-spam
- **SMTP Configurable**: Host, puerto, user, pass, destino — guardado en SQLite
- **Test Email**: Botón 🧪 en UI valida conectividad SMTP real
- **Systemd Ready**: Logs rotados, auto-restart, deployment en 3 comandos

## Quick Deploy (Ubuntu/Debian)
```bash
sudo cp -r netmon /opt/netmon
sudo cp /opt/netmon/netmon.service /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now netmon
curl -u admin:netmon2026 http://<IP>:8080/
```

## Default Credentials
| Key | Value |
|-----|-------|
| User | `admin` |
| Pass | `netmon2026` |

> Change on first login via UI (⚙️ Configuración) or `sqlite3 /opt/netmon/netmon.db "UPDATE settings SET value='newpass' WHERE key='admin_pass';"`

## Database Schema (`netmon.db`)
```sql
CREATE TABLE hosts (
  id INTEGER PRIMARY KEY,
  name TEXT, ip TEXT, host_type TEXT,
  check_type TEXT DEFAULT 'ICMP',   -- 'ICMP' | 'TCP'
  service_port INTEGER DEFAULT 0,   -- required for TCP
  status TEXT DEFAULT 'UNKNOWN',    -- 'UP' | 'DOWN' | 'UNKNOWN'
  last_check TEXT,                  -- HH:MM:SS
  latency_ms REAL DEFAULT 0.0
);

CREATE TABLE settings (
  key TEXT PRIMARY KEY, value TEXT
);
-- Keys: admin_user, admin_pass, smtp_host, smtp_port, smtp_user, smtp_pass, alert_to
```

## Check Types
| Type | Target | Example |
|------|--------|---------|
| ICMP | Switches, routers, servers | `ping -c 1 -W 1` |
| TCP  | MySQL (3306), Postgres (5432), HTTP (80/443), custom APIs | `socket.connect((ip, port), timeout=2)` |

## API Endpoints (All require Basic Auth)
| Method | Path | Payload | Description |
|--------|------|---------|-------------|
| GET | `/` | — | Dashboard HTML |
| GET | `/api/hosts` | — | List all hosts |
| POST | `/api/hosts` | `{name, ip, host_type?, check_type?, service_port?}` | Create host |
| DELETE | `/api/hosts/:id` | — | Delete host |
| GET | `/api/settings` | — | Get SMTP config (safe keys only) |
| POST | `/api/settings` | `{smtp_host, smtp_port, smtp_user, smtp_pass, alert_to}` | Save SMTP |
| POST | `/api/test-email` | — | Send test email via configured SMTP |

## Logs & Debugging
```bash
# Live logs
sudo journalctl -u netmon -f

# Files (systemd StandardOutput/Error)
tail -f /var/log/netmon.log
tail -f /var/log/netmon_error.log

# Manual engine test
cd /opt/netmon && python3 -c "
import net_monitor
net_monitor.init_db()
print('ICMP 127.0.0.1:', net_monitor.check_icmp('127.0.0.1'))
print('TCP  127.0.0.1:80:', net_monitor.check_tcp('127.0.0.1', 80))
"
```

## Common Pitfalls & Fixes

| Symptom | Root Cause | Fix |
|---------|------------|-----|
| Dashboard shows only "NetMon Autenticado" | Old process still bound to port 8080 | `sudo systemctl restart netmon` or kill stale PIDs |
| Test Email fails (timeout) | Outbound 587/25 blocked by firewall | `ufw allow out 587/tcp` / check cloud SG |
| Test Email fails (auth) | Wrong user/pass or App Password needed | Use App Password for O365/Gmail; test with `swaks` |
| No alerts received | SMTP not configured OR monitoring loop not running | Configure SMTP in UI; check `journalctl -u netmon` for loop logs |
| Permission denied on DB | systemd runs as root, file owned by user | `sudo chown root:root /opt/netmon/netmon.db` |
| Port 8080 in use | Another service (or stale netmon) | `sudo lsof -i :8080` → kill / change port in service file |

## Updating the App
```bash
sudo systemctl stop netmon
sudo cp net_monitor.py /opt/netmon/
sudo systemctl start netmon
```

## Design Principles (for future agents)
1. **Zero deps** — only Python stdlib (`http.server`, `sqlite3`, `smtplib`, `socket`, `subprocess`, `threading`)
2. **Single file** — easy to copy, audit, deploy
3. **Auth first** — every endpoint checks Basic Auth before any logic
4. **State-change alerts** — no spam on flapping; only UP→DOWN / DOWN→UP
5. **Graceful degradation** — if SMTP missing, log to console; if ping fails, mark DOWN, continue loop
6. **UI/UX** — dark theme, instant search, modal config, responsive grid, clear badges

## References
- `references/deployment-guide.md` — extended ops guide
- `references/schema.md` — SQL schema + indexes
- `templates/netmon.service` — systemd unit template