# Enabling Live Camera View for Tapo Cameras in Home Assistant

How to get a Tapo camera (e.g. C100/C110/C120/C200/C210/C220/D230 families)
to show its live RTSP stream inside Home Assistant using the built-in
**TP-Link Smart Home** (`tplink`) integration.

The single most common reason this fails: the camera entity never gets
created, because live view is opt-in on **both** sides — a local *Camera
Account* must exist on the device, and live view must be switched on (with
those credentials) on the Home Assistant config entry.

## TL;DR checklist

| # | Step | Where |
|---|------|-------|
| 1 | Camera provisioned and working in the Tapo app | Tapo app |
| 2 | **Third-Party Compatibility** enabled | Tapo app → Me → Third-Party Services |
| 3 | **Camera Account** created (username + password) | Tapo app → device → Settings → Advanced Settings → Camera Account |
| 4 | Device added to Home Assistant with TP-Link **cloud** username/password | HA → Settings → Devices & services → TP-Link Smart Home |
| 5 | **Enable camera live view** ticked + camera-account username/password entered | HA → TP-Link entry → Reconfigure |
| 6 | `<device> Live view` camera entity exists and streams | HA entity/device page, dashboard card |

## Two different accounts — don't mix them up

| Account | What it is | Used for |
|---------|------------|----------|
| **TP-Link cloud account** | Your TP-Link ID (usually your email) + password | Authenticating to Tapo/newer Kasa devices locally from Home Assistant (device control, sensors, switches) |
| **Camera Account** | A *separate*, local-only username/password you create per camera | RTSP/ONVIF live view (the `Live view` camera entity), NVRs, third-party viewers |

The Camera Account password does **not** need to match your TP-Link cloud
password, and ideally shouldn't be the same. Pick something unique; it only
ever lives on the device, in Home Assistant, and in RTSP URLs/clients.

## Prerequisites

- Home Assistant with the **TP-Link Smart Home** integration available
  (Settings → Devices & services → Add integration → TP-Link Smart Home).
- The camera already set up and viewable in the official Tapo (or Kasa)
  app. HA cannot provision a brand-new camera for you.
- A static IP / DHCP reservation for the camera is strongly recommended.
  Discovery doesn't cross subnets, and a DHCP change breaks the entry.
  If the camera is on an IoT/guest VLAN, make sure Home Assistant is
  allowed to reach it on TCP ports 80/443 (control) and 554/2020
  (RTSP/ONVIF).

## Step 1 — Enable Third-Party Compatibility in the Tapo app

Some firmware versions refuse third-party local access until this is on:

1. Tapo app → **Me** tab
2. **Third-Party Services** → **Third-Party Compatibility**
3. Turn the toggle **on**

If your app version exposes this per-device instead (device → Settings →
Tapo Lab), enable it there for the camera.

## Step 2 — Create the Camera Account on the device

1. Tapo app → select the camera → gear icon (**Settings**)
2. **Advanced Settings → Camera Account**
3. Enable/create the account and set a username and password
4. Save

Notes:

- This is a *local device* account. Creating it typically opens the
  camera's RTSP (TCP 554) and ONVIF (TCP 2020) listeners immediately.
- If the settings page loads slowly or hangs (seen with the app running
  in an Android emulator), use the Tapo app on a real phone — the
  setting is identical, and the phone app talks to the device directly.
- The HA docs also suggest: if live view still fails, toggle the Camera
  Account off/on, or reset its credentials in the app and re-enter them
  in HA.

## Step 3 — Add (or check) the device in Home Assistant

For a **new** device: Settings → Devices & services → Add integration →
TP-Link Smart Home, and provide:

- **Host** — the camera's IP/hostname
- **Username** — your TP-Link cloud username (case-sensitive email)
- **Password** — your TP-Link cloud password
- **Live view** — ☑ ticked, plus the **Camera account username/password**
  from Step 2

For an **existing** entry that has switches/sensors but no camera entity:

1. Settings → Devices & services → TP-Link Smart Home → (device) →
   **Reconfigure**
2. Confirm the **Host**
3. On the “Set camera account credentials” step:
   - **Enable camera live view** → ☑ (this is off by default, and is
     exactly why no camera entity was created)
   - **Username / Password** → the Camera Account from Step 2
4. Submit — a successful flow ends with `reconfigure_successful` and the
   entry reloads.

A common gotcha borrowed from the HA troubleshooting notes: the TP-Link
cloud username is **case-sensitive**, and it may have been auto-capitalised
when first entered into the Tapo app. If auth keeps failing, try the
username exactly as shown in the app's profile (including capitalisation),
and make sure the password is the cloud password — entering the *Camera
Account* password in the cloud field (or vice versa) is a frequent mix-up.

## Step 4 — Verify

1. The device page in HA should now list a camera entity named
   **`<device name> Live view`** (e.g.
   `camera.<device>_live_view`), in addition to the existing switches and
   detection sensors. Its state is normally `idle` when nobody is watching
   — that's expected.
2. Click the entity → live stream should play.
3. Add it to a dashboard with a **Picture Glance** or **Camera** card
   pointing at that entity.
4. Sanity-check the feed independent of HA, e.g. with ffprobe/ffmpeg or
   VLC:

   ```sh
   ffprobe -rtsp_transport tcp \
     "rtsp://<camera-user>:<camera-password>@<camera-ip>:554/stream1"
   ffprobe -rtsp_transport tcp \
     "rtsp://<camera-user>:<camera-password>@<camera-ip>:554/stream2"
   ```

   `stream1` is the main (higher-resolution) stream, `stream2` the sub
   stream. If these fail, the problem is the Camera Account/network, not
   HA — fix that first. If they work but HA shows nothing, re-check
   Step 3's credentials and live-view checkbox.

## Troubleshooting

| Symptom | Likely cause / fix |
|---------|--------------------|
| Switches/sensors exist, but **no camera entity** | Live view not enabled on the HA entry, or Camera Account credentials missing (Step 3). Reconfigure the entry. |
| Camera entity exists but stream is black/hangs | Privacy Mode on in the Tapo app; camera on a different subnet/VLAN with client isolation; wrong Camera Account password. Test the RTSP URL directly (Step 4). |
| Auth errors in logs (`-40209`, `-40211`, “unknown error code” from `kasa.transports...`) | Newer firmware uses a newer local protocol (V4/TPAP). Update Home Assistant (and its bundled python-kasa) to current; make sure Third-Party Compatibility is on (Step 1); re-check username case-sensitivity and that cloud vs. camera-account passwords aren't swapped. |
| `kasa` CLI can't connect but HA can (or vice versa) | Match the transport the firmware advertises: newer Tapo cameras serve KLAP/AES over **TCP 443** (HTTPS), not port 80. A refused :80 is normal. |
| Device discovered but setup fails | Remove custom Tapo/TP-Link integrations that fight over the device; power-cycle other TP-Link devices during onboarding (the TSS protocol can share wrong credentials); try adding by IP instead of discovery. |
| Settings page in the Tapo app hangs (“isn't responding”) | Known with the app inside an Android emulator (slow cloud relay). Use the phone app to change device settings. |
| Live view works, then breaks after DHCP change | Give the camera a static IP/DHCP reservation and update the HA entry host. |
| Everything fails after a firmware update | Re-check Step 1 (compatibility may need re-enabling), reset/re-enter the Camera Account credentials in both the app and HA, and check the supported-device list for your firmware in python-kasa. |

## Security notes

- The Camera Account is a LAN credential: anyone who can reach TCP 554
  and guesses it can watch the stream. Use a long, unique password; do
  not reuse your TP-Link cloud password.
- Keep cameras on an IoT/guest network/VLAN with no internet egress if
  possible; only Home Assistant (and your NVR, if any) needs to reach
  :554/:2020 locally.
- Enabling Third-Party Compatibility widens local attack surface (the
  app warns about this). That's the trade-off that makes HA live view
  possible.
- Rotate the Camera Account password in both the Tapo app and HA if you
  ever share the RTSP URL.

## References

- Home Assistant — TP-Link Smart Home integration:
  <https://www.home-assistant.io/integrations/tplink/>
- python-kasa supported devices:
  <https://python-kasa.readthedocs.io/en/stable/SUPPORTED.html>
- TP-Link — Tapo camera account (create/change/delete):
  <https://www.tapo.com/en/faq/76>
