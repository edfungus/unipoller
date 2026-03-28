# UnPoller Setup Guide
### Stack: UnPoller → InfluxDB 1.8 → Grafana

---

## Prerequisites
- Docker + Docker Compose installed on any always-on machine on your network
  (a Raspberry Pi, old PC, NAS, etc. — doesn't need to be powerful)
- UniFi controller running (UDM, UDM-Pro, CloudKey, or self-hosted)
- DPI enabled on your UniFi controller (Settings → System → Advanced → "Traffic & Device Identification")

---

## Step 1 — Create a read-only UniFi account for UnPoller

In your UniFi Network dashboard:

1. Go to **Settings → Admins & Users → Add Admin**
2. Create a **Local Access** account (not cloud)
   - Username: `unpoller`
   - Role: **View Only**
3. Save the password — you'll use it in `.env`

> UnPoller only needs read access. Never give it admin rights.

---

## Step 2 — Edit the .env file

Open `.env` and fill in:

```
UNIFI_URL=https://<your-controller-ip>
UNIFI_USER=unpoller
UNIFI_PASS=<the password you just set>
GRAFANA_PASSWORD=<pick something secure>
```

**URL tips:**
- UDM / UDM-Pro / UDM-SE: `https://192.168.1.1` (no port)
- Self-hosted controller: `https://192.168.1.x:8443`
- CloudKey Gen2: `https://192.168.1.x:8443`

---

## Step 3 — Start the stack

```bash
# from the folder containing docker-compose.yml and .env
docker compose up -d
```

That's it. Three containers will start:
- **influxdb** on port 8086 (data store, no UI needed)
- **grafana** on port 3000 (your dashboard — open this in a browser)
- **unpoller** (background poller, no UI)

Wait ~2 minutes for everything to initialize.

---

## Step 4 — Connect Grafana to InfluxDB

1. Open `http://<docker-host-ip>:3000` in your browser
2. Log in with `admin` / your `GRAFANA_PASSWORD`
3. Go to **Connections → Data Sources → Add data source**
4. Choose **InfluxDB**
5. Set:
   - URL: `http://influxdb:8086`
   - Database: `unpoller`
   - Leave user/password blank (auth is disabled)
6. Click **Save & Test** — should show green ✓

---

## Step 5 — Import the pre-built dashboards

Click the **+** icon → **Import** and enter these IDs one at a time:

| Dashboard | Grafana ID |
|---|---|
| Client DPI (per-device YouTube/Twitch/etc) | **10418** |
| Network Sites overview | **10414** |
| Client Devices | **10416** |
| USG/Gateway stats | **10417** |

For each: paste the ID → click Load → select your InfluxDB source → Import.

**The one you really want is #10418 — Client DPI.** That's where you'll see
YouTube, Twitch, Reddit, Google broken down per device over time.

---

## Step 6 — Enable DPI saving (critical!)

Make sure `UP_UNIFI_CONTROLLER_0_SAVE_DPI=true` is in your docker-compose.yml
(it already is in the provided file). Without this, app-level data won't be collected.

Also confirm in UniFi: **Settings → System → Advanced → Traffic & Device Identification = ON**

---

## Viewing YouTube / Twitch usage

In Grafana dashboard **#10418 (Client DPI)**:

- Use the **device dropdown** at the top to pick a specific device
- Use the **time range picker** (top right) to zoom into a day/week
- You'll see per-app traffic over time — YouTube, Twitch, Reddit will each
  show as a separate series when active
- "Activity" = bytes transferred in that 30-second poll window — if the line
  is flat/zero, nothing was being used

---

## Data retention

By default InfluxDB keeps data forever. To cap it (e.g. 90 days):

```bash
docker exec -it influxdb influx
> USE unpoller
> CREATE RETENTION POLICY "90days" ON unpoller DURATION 90d REPLICATION 1 DEFAULT
> exit
```

---

## Troubleshooting

```bash
# Check if all containers are running
docker compose ps

# See UnPoller logs (look for auth errors or "connected" messages)
docker logs unpoller

# If UnPoller can't reach your controller, try adding to .env:
# UP_UNIFI_CONTROLLER_0_VERIFY_SSL=false   (already set in compose file)
```

Common issues:
- **"Unable to login"** → wrong username/password, or account is cloud-based (must be local)
- **No DPI data** → DPI not enabled on controller, or SAVE_DPI not true
- **Can't reach controller** → check the URL format and that SSL verify is false
