# docker-cloudflared
Cloudflare tunnels

## Use

**Clone git to system**
```bash
rm -fr /opt/stacks/cloudflared
mkdir -p /opt/stacks/cloudflared
git clone https://github.com/FinchTechSoCal/docker-cloudflared.git /opt/stacks/cloudflared
sed -i 's;TUNNEL_HOSTNAME=cloudflared;TUNNEL_HOSTNAME='$(cat /etc/hostname)';g' /opt/stacks/cloudflared/.env
```

Set your tunnel token in .env then

**Run**
```bash
docker compose -f /opt/stacks/cloudflared/compose.yaml up -d
```