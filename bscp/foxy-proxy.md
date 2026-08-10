# Burp Suite + FoxyProxy Setup Guide

## 1. Configure FoxyProxy
1. Click **Add** on the FoxyProxy options page.
2. Enter the following details:
   - **Title:** `Burp Suite`
   - **Proxy Type:** `HTTP`
   - **Hostname / IP:** `127.0.0.1`
   - **Port:** `8080`
3. Click **Save**.

---

## 2. Verify Burp Suite Listener
1. Open **Burp Suite**.
2. Go to **Proxy** → **Proxy Settings** (or **Options**).
3. Ensure listener is running on `127.0.0.1:8080` and checked active.

---

## 3. Install Burp CA Certificate (HTTPS Support)
1. Switch FoxyProxy extension to **Burp Suite**.
2. Navigate to `http://burpsuite` (or `http://127.0.0.1:8080`) in Firefox.
3. Click **CA Certificate** (top right) to download `cacert.der`.
4. Open Firefox **Settings** → **Privacy & Security** → scroll to **Certificates** → **View Certificates...**.
5. Under the **Authorities** tab, click **Import...**.
6. Select `cacert.der`.
7. Check **"Trust this CA to identify websites"** and click **OK**.

---

## 4. Localhost / CTF Traffic Fix (Optional but Recommended)
1. In Firefox address bar, navigate to `about:config`.
2. Search for `network.proxy.allow_hijacking_localhost`.
3. Set value to `true`.

---

## 5. Usage
- **Enable Proxy:** Set FoxyProxy icon to **Burp Suite**.
- **Disable Proxy:** Set FoxyProxy icon to **Turn Off / Disable**.
- **Intercept:** Toggle **Intercept is on** in Burp Suite → **Proxy** → **Intercept**.
