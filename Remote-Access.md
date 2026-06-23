# Remote Access

Isaac runs on your local network. These options let you access it from anywhere.

---

## Tailscale VPN

The simplest option. Tailscale gives every device a stable private IP and works through NAT without port forwarding.

### Setup

1. Install Tailscale on the Pi:
   ```bash
   curl -fsSL https://tailscale.com/install.sh | sh
   sudo tailscale up
   ```

2. Install Tailscale on your phone or laptop and log in with the same account.

3. Access Isaac using the Pi's Tailscale IP or hostname (e.g., `http://100.x.x.x:8000`).

No firewall rules or port forwarding required.

---

## Cloudflare Tunnel

Makes Isaac available via a public URL (`https://isaac.yourdomain.com`) without opening ports. Authentication is handled by Cloudflare Access.

### Setup

1. Create a tunnel in the [Cloudflare Zero Trust dashboard](https://one.dash.cloudflare.com/)
2. Copy the tunnel token
3. Install on the Pi:
   ```bash
   sudo cloudflared service install <YOUR_TUNNEL_TOKEN>
   ```
4. Add the token to your `.env`:
   ```
   CLOUDFLARE_TUNNEL_TOKEN=your_token
   ```

### Optional: Cloudflare Access Authentication

Add a Cloudflare Access policy in front of your tunnel to require email verification before reaching Isaac. This adds a second authentication layer on top of Isaac's own login.

---

## No External Access (Default)

By default Isaac is only accessible on your local network (`isaac.local` or the Pi's IP). This is the most secure option — no exposure to the internet at all.
