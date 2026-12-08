# Proxyman Tips for API Testing (Desktop and Mobile)

Personal notes on using Proxyman to inspect API traffic, especially from mobile apps. Based on the official [Proxyman documentation](https://proxyman.com/docs/).

## Why I use Proxyman

- It has a clean interface for viewing HTTP/HTTPS requests and responses, with JSON formatting.
- It works well for **mobile app API testing**: proxying an iPhone through Proxyman on the Mac, or using the standalone Proxyman for iOS app.
- Logs from Proxyman for iOS can be shared to Proxyman for macOS for deeper analysis.

## Option 1: Proxy an iPhone through Proxyman on the Mac

Source: [Proxyman - iOS Device setup](https://proxyman.com/docs/debug-devices/ios-device)

1. Install the Proxyman root certificate on the Mac.
2. On the iPhone, open **Settings > Wi-Fi > (current network) > Configure Proxy > Manual** and enter:
   - **Server:** the Mac's IP address (not the phone's)
   - **Port:** Proxyman's port (9090 by default)
   - **Authentication:** off
3. On the iPhone, open `http://proxy.man/ssl` (or `http://cert.proxyman.io`) in Safari to download the Proxyman certificate profile.
4. **Install** the profile: **Settings > Profile Downloaded > Proxyman CA > Install**.
5. **Trust** the certificate: **Settings > General > About > Certificate Trust Settings > enable Proxyman CA**. Installing the profile alone doesn't enable trust.
6. In Proxyman, enable **SSL Proxying** for the API domains you want to inspect.

Notes:

- Turn off VPN apps on the Mac and the phone while proxying, because they conflict with the Wi-Fi proxy setting.
- If `proxy.man` doesn't load, forget the Wi-Fi network, reconnect, and make sure Proxyman is running.
- If requests appear but HTTPS fails, re-check that the certificate is both installed and trusted.
- The iOS Simulator has a separate guide, since it shares the Mac's network settings.

## Option 2: Proxyman for iOS (on the phone, no Mac needed)

Source: [Proxyman for iOS](https://proxyman.com/docs/proxyman-ios/vpn-and-proxyman-certificate)

- Proxyman for iOS is a standalone app that creates a **local VPN** on the device and routes traffic through a local interception server on the phone.
- It generates its own self-signed root certificate on the device. Captured data is stored locally on the device.
- It supports debugging tools such as Map Local, Breakpoint, and an SSL Proxying list.
- The [tutorial for iOS](https://proxyman.com/docs/proxyman-ios/tutorial-for-ios) covers editing requests and responses with Breakpoint and mocking responses with Map Local.

## Certificate notes

- Installing a trusted root CA lets that proxy decrypt HTTPS traffic. **Only install your own proxy certificate on test devices.**
- **Remove the proxy certificate and turn off the Wi-Fi proxy (or local VPN) when you finish testing**, so normal traffic isn't intercepted.
- **Certificate pinning:** some mobile apps pin the server certificate or public key and refuse connections through a proxy. In that case HTTPS requests fail even with the certificate installed and trusted. Only work around pinning on apps you own or are authorized to test.
- Managed or corporate devices may restrict installing certificates. Follow your organization's policy.

## Useful features for API testing

| Feature | Use |
|---------|-----|
| SSL Proxying list | Decrypt HTTPS only for the domains in scope |
| Filter / Content Filter | Find API calls among noisy traffic (analytics, ads) |
| Breakpoint | Pause and edit a request or response (for example, change an object ID) |
| Repeat / Edit & Repeat | Resend a request, optionally modified |
| Map Local / Map Remote | Return a local mock response or redirect to another server |
| Compose | Build a new request from scratch |
| Copy as cURL | Copy a request to replay it from the terminal or import into Burp |

## Workflow: mobile API authorization test

1. Start capturing on the phone with Proxyman.
2. Log in as User A in the app and note the API calls and object IDs.
3. Log in as User B and collect User B's object IDs.
4. Use Breakpoint or Edit & Repeat to send User A's session with User B's object ID, or export the request (**Copy as cURL**) and replay it in Burp Repeater.
5. Compare responses and record the result in the [finding template](../templates/finding-writeup-template.md).
