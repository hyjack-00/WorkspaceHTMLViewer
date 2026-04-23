# Workspace HTML Viewer

A small read-only HTTP service for browsing HTML files under `/workspace`.

## Run Manually

```bash
cd /workspace/workspace-html-viewer
python3 workspace_html_server.py --root /workspace --host 0.0.0.0 --port 8001 --scan-interval 60
```

Open:

```text
http://<server>:8001/
```

Useful paths:

```text
http://<server>:8001/files/AgentExecTunnel.ntfy/var/availability/reports/report-latest.html
http://<server>:8001/files/precision_testing/docs/<your-report>.html
```

The home page scans for `.html` and `.htm` files, supports filtering, and has a manual path box.

## Ignore Rules

The service reads `/workspace/.viewerignore` on every scan. The home page has an editor at the bottom; saving it rewrites that file and immediately rescans.

Supported rules:

```gitignore
# comments and blank lines are ignored
.venv/
node_modules/
*.tmp.html
precision_testing/private/*.html
```

Directory rules ending in `/` hide everything below that directory. Plain names/globs without `/` match any path component.

## systemd --user

Install the unit:

```bash
mkdir -p ~/.config/systemd/user
cp /workspace/workspace-html-viewer/systemd/workspace-html.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now workspace-html.service
```

Check logs:

```bash
systemctl --user status workspace-html.service
journalctl --user -u workspace-html.service -f
```

Restart after edits:

```bash
systemctl --user restart workspace-html.service
```

## Security

This service exposes files under `/workspace` that match the allowed static suffix list. It binds to `0.0.0.0` by default for convenience, so restrict access with firewall/security-group rules if needed.
