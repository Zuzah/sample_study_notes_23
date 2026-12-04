Email updates:

report_defin

```python
"""
    email_connection (optional, e.g. "AllDownstream"): which named email
    connection (app/services/email_connection_service.py) this report notifies
    on run completion. None (default): this report sends no email.
    email_template (optional, e.g. "my_report.html.j2"): filename inside
    assets/email_templates/ to use instead of the shared default.html.j2.
"""
```

command:
```bash
docker compose run --rm app python -c "from app.services.notification_service import NotificationService; print('ok')"
```

Outside container
```bash
python3 -c "import socket; socket.create_connection(('emailGWApp-NP.bns', 25), timeout=5); print('connected')"
```

Inside Container
```bash
docker compose run --rm app python -c "import socket; socket.create_connection(('emailGWApp-NP.bns', 25), timeout=5); print('connected')"
```
