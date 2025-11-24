# Vaultwarden Setup Guide

## Introduction
Vaultwarden is a more efficient re-implementation of the Bitwarden server API aimed at self-hosting. It is compatible with Bitwarden clients and provides a secure way to manage passwords.

## Prerequisites
- Docker installed
- Vaultwarden container running in your Docker stack
- A domain name and SSL certificate (optional but recommended for security)

## Configuration Steps

### Step 1: Accessing the Vaultwarden UI
1. Open your browser and navigate to `http://<your-ip-address>:<port>`.
> **⚠️ Hint: Depending on your setup you might not be able to reach by IP and need to use the domain name (i.e. vault.example.com)
2. Log in with your Vaultwarden credentials.
3. If everything looks ok go to the admin page to configure Valutwarden's settings
   ```
    http://<your-ip-address>:<port>/admin`.
   ```
### Step 2: Genertal settings
1. Once the admin page is open go to the `General settings` blade
2. Domain URL: https://vault.example.com
3. Require email verification on signups: Enable
4. Save

![Vaultwarden General](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/vaultwarden_general.png)

### Step 3: SMTP Email Settings
1. Navigate to the `SMTP Email Settings` tab.
2. Host: smtp.gmail.com
3. From Address: vaultwarden@example.ca
4. Port: 587
5. From Name: Vaultwarden
6. Username: example@exampl.com
7. Password: <I create a app password in my google account>
8. Save
9. select `Send test email`

![Vaultwarden SMTP](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/vaultwarden_smtp.png)

### Step 6: Managing Users
1. Navigate to the `Users` tab.
2. Add new users by filling the users email and clicking invite

![Vaultwarden Invite](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/vaultwarden_invite.png)

### Step 7: Bitwarden Mobile App Setup (Self-Hosted)

To connect the Bitwarden mobile app to your self-hosted Vaultwarden instance:

1. **Open the Bitwarden app** on your phone.
2. Tap **Log In**.
3. Enter your **email address**.
4. Tap **Self-Hosted Environment**.
5. Enter your server URL (e.g., `https://192.168.1.50:${Port Used}`, or if you setup secure access `https://valutwarden.example.com`).
6. Tap **Save**, then enter your **master password** to unlock your vault.

> 💡 If you're using mTLS, make sure your `.p12` certificate is imported, there is option at the bottom of the server configuration.

![Vaultwarden Invite](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/vaultwarden_mobileapp.png)

### Step 8: Monitoring and Logs
1. Go to the `Dashboard` tab.
2. Monitor the status of your Vaultwarden instance, including active users and any errors.
3. Use the logs to troubleshoot issues.

### Step 9: Cloudflare Access + mTLS Integration

Secure Vaultwarden behind a Cloudflare Tunnel using client certificate authentication. This assumes your Cloudflare Tunnel is already set up.

#### Prerequisites
- Cloudflare Tunnel for `vaultwarden.example.com`
- Access to Cloudflare Zero Trust (Applications + Client Certificates)
- Client certificate issued via Cloudflare Managed CA (certificate and key copied from dashboard)

#### Cloudflare Access policy setup
1. Access → Applications → open your Vaultwarden app (or catch‑all `*.example.com`).
2. Add a policy:
   - **Action:** Service Auth
   - **Include:** Valid Certificate → Any valid certificate
3. Ensure this policy is listed **above** identity policies (e.g., Google Auth).
4. Save.

![Vaultwarden Cert Policy](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/cloudflare_certifcate_policy.png)

#### Create the client certificate
1. Go to **Zero Trust → Access → Client Certificates**.
2. Click **Create Certificate**.
   - **Key type**: RSA (2048)
   - **Validity**: Choose your preferred duration (e.g., 1 year)
3. Click **Create**.

![Vaultwarden Cert client](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/cloudflare_certifcate_client.png)

4. Copy the PEM blocks shown:
   - Paste the **certificate** into `example.crt`
   - Paste the **private key** into `example.key`

![Vaultwarden Cert client](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/cloudflare_certifcate_copy.png)

5. Create host to enable mTLS
   - Edit and type the name of your sub domain

![Vaultwarden Cert client](https://raw.githubusercontent.com/ajgillis04/GillisDockerDepot/main/wiki/cloudflare_certifcate_host.png)

#### Create a `.p12` bundle (optional for mobile/Windows apps)

```bash
openssl pkcs12 -export \
  -inkey example.key \
  -in example.crt \
  -out example.p12 \
  -name "Example Cloudflare"
```
- Use formats appropriately:
  - **Mobile/Windows apps:** Import `example.p12` into Windows → Current User → Personal, then enable automatic client certificate selection in the app.
  - **CLI/scripts:** Use `example.crt` and `example.key`.

#### Test with curl (API prelogin)

```bash
curl -v https://vaultwarden.example.com/api/accounts/prelogin --cert example.crt --key example.key
```

Expected output:

```json
{"Kdf":"PBKDF2_SHA256","KdfIterations":100000}
```
- > Browsers without a client cert will fall back to identity login (e.g., Google Auth) if that policy is placed below the Service Auth rule.
- > For Windows apps, importing `.p12` into the **Current User → Personal** store avoids file‑path and parsing issues.

### Notes
- Ensure all paths and environment variables are updated in the `vaultwarden.yaml` file.
- Regularly backup your `config` directory to save your settings and user data.

### Troubleshooting
- **Common Issues**: List common issues and solutions.
- **Logs**: Check Vaultwarden logs for error messages.
- **Support**: Link to the Vaultwarden community and support resources.
