# Unraid Templates

Unraid Community Applications Docker templates maintained by [sittingmongoose](https://github.com/sittingmongoose).

## Templates

| App | Image | Template |
| --- | --- | --- |
| **AI Account Center** | [`sittingmongoose/ai-account-center:latest`](https://hub.docker.com/r/sittingmongoose/ai-account-center) | [`templates/ai-account-center.xml`](templates/ai-account-center.xml) |

## Installing on Unraid

### Unraid 6.10+ / 7.x (Recommended)

Unraid 6.10+ removed the legacy **Docker -> Template Repositories** text box in favor of Community Applications (**Apps**) and local user templates.

1. **Install via local template (immediate, with Docker Hub auto-updates):**
   In the Unraid terminal, fetch the template into `templates-user`:
   ```bash
   curl -fsSL https://raw.githubusercontent.com/sittingmongoose/unraid-templates/main/templates/ai-account-center.xml \
     -o /boot/config/plugins/dockerMan/templates-user/my-ai-account-center.xml
   ```
   Then open **Docker -> Add Container**, choose **ai-account-center** under **Template**, review the paths/port/network, and click **Apply**. Because the template tracks `sittingmongoose/ai-account-center:latest` on Docker Hub and sets `<TemplateURL>`, Unraid **Check for Updates / Apply Update** and the **CA Auto Update Applications** plugin update the container automatically.

2. **Show directly in the Apps tab (Private CA feed, without waiting for public Appfeed indexing):**
   In the Unraid terminal:
   ```bash
   mkdir -p /boot/config/plugins/community.applications/private/sittingmongoose
   curl -fsSL https://raw.githubusercontent.com/sittingmongoose/unraid-templates/main/templates/ai-account-center.xml \
     -o /boot/config/plugins/community.applications/private/sittingmongoose/ai-account-center.xml
   ```
   Open the **Apps** tab, select **Private Apps** in the sidebar (or search for **ai-account-center**), and click **Install**.

3. **Legacy Unraid (< 6.10):**
   Go to **Docker -> Template Repositories**, add `https://github.com/sittingmongoose/unraid-templates`, click **Save**, then use **Add Container** or **Apps** to install **ai-account-center**.

## AI Account Center Notes

- **Port:** Maps host port `3010` to container port `3000` by default to avoid collisions on port `3000`.
- **Permissions:** The container runs as UID/GID `1000:1000`. Ensure `/mnt/user/appdata/ai-account-center/ccs` and `/mnt/user/appdata/ai-account-center/ssh` are owned by `1000:1000` (`0700` directories, `0600` private SSH keys). Never run Unraid's **New Permissions** or **Docker Safe New Perms** against this folder.
- **Reverse Proxy (`aac-proxy`):** The template defaults to the custom bridge network `aac-proxy` at `172.28.0.10`. Create it before install: `docker network create --driver bridge --subnet 172.28.0.0/24 --ip-range 172.28.0.2/32 --gateway 172.28.0.1 aac-proxy`. The one-address `--ip-range` means any container joined without a fixed IP, such as SWAG (`letsencrypt`) listed under its template's **Extra networks**, always gets `172.28.0.2`, so `dashboard_tls.trusted_proxy_addresses: [172.28.0.2]` in `config.yaml` survives SWAG updates. Choose `bridge` instead if you do not use a reverse proxy.
- **Sign-in:** The template sets no sign-in variables. Unraid passes a blank template variable as an empty value, and an empty `CCS_DASHBOARD_AUTH_ENABLED` would turn dashboard sign-in off, so sign-in always comes from `config.yaml` in the CCS data directory.
- **Auto-updates:** Pulls `sittingmongoose/ai-account-center:latest` (`linux/amd64`) from Docker Hub. Pinned release tags (`<version>-<short-sha>`) are also published alongside `latest`.
