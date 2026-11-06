# Windows 11 Build & Google Drive Upload Workflow

GitHub Actions automated workflow to build Windows 11 Insider / 24H2 build with updates integrated and upload the finished ISO directly to Google Drive via `rclone`.

## Setup Steps

### 1. Get your rclone configuration for Google Drive
On your local machine (or any computer with `rclone`):
```bash
rclone config
```
1. Select `n` (New remote)
2. Name it `gdrive` (or whatever name you prefer)
3. Select `drive` (Google Drive)
4. Leave `client_id` and `client_secret` blank (or provide your own)
5. Select `1` (Full access)
6. Follow the browser prompt to log into Google and authorize rclone
7. Print the generated configuration:
   ```bash
   rclone config show
   # or
   cat ~/.config/rclone/rclone.conf
   ```

### 2. Add `RCLONE_CONFIG` Secret in GitHub
1. In your GitHub repository, go to **Settings** > **Secrets and variables** > **Actions**.
2. Click **New repository secret**.
3. Name: `RCLONE_CONFIG`
4. Value: Paste the full text from your `rclone.conf` file.
5. Click **Add secret**.

### 3. Push and Run
1. Push this repository to your private GitHub repo:
   ```bash
   git remote add origin https://github.com/<your-username>/<your-repo-name>.git
   git branch -M main
   git push -u origin main
   ```
2. In GitHub, go to the **Actions** tab.
3. Select **Build Windows 11 UUP ISO and Upload to Google Drive**.
4. Click **Run workflow**.
