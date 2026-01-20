# Security Best Practices

1.  **Use a Tunnel**: We highly recommend **Cloudflare Tunnels**. It allows the agent to stay on `127.0.0.1` while being reachable via a secure `https://` and `wss://` URL.
2.  **Long Tokens**: Use a 32+ character string for `REMOTE_ACCESS_TOKEN`.
3.  **Whitelist Paths**: Only include paths in `REMOTE_ALLOWED_ROOTS` that you actually need to manage.
4.  **Firewall**: If not using a tunnel, ensure your Windows Firewall only allows the `REMOTE_PORT` on your LAN.
