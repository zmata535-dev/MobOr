# MobOr

MobOr contains two Android apps: **MobOr Server** manages a business profile, priced menu, and received orders; **MobOr Client** saves a customer's required name and phone, loads the server menu, selects options/items, calculates a running total, and sends an order to the server.

## Build

GitHub Actions builds debug APKs for both apps on each push to `main` and on manual dispatch. Download `MobOr-Android-APKs` from the Actions run. Builds use a persistent signing key stored in GitHub Actions secrets, so builds after the initial migration can replace each other in place.

## Run on a local network

1. Install and open MobOr Server, enter the business profile and menu items, then tap **Start menu service**. The service info shows the phone’s Wi-Fi IPv4 address, port, and public internet IP lookup result.
2. On the client enter the Wi-Fi IP and port shown in the server service info, such as `192.168.1.20:8765`, the business WhatsApp number, and the customer's name and number; save the profile.
3. Select items, choose options and quantities, then tap **Send order**. The server saves orders on the device and displays them in its **Orders** section.
4. **Request menu access on WhatsApp** opens a prefilled request to the configured business number. The WhatsApp action is user initiated; automatic outbound WhatsApp messages and verified access require a WhatsApp Business Platform integration and credentials, which are not included.

## Internet access

The laptop relay listens at its Wi-Fi address on TCP port `8765` and forwards to the server app in the Android emulator. For clients outside the Wi-Fi network, allow inbound TCP `8765` in the laptop firewall, reserve the laptop's LAN address in the router, then configure the router to forward external TCP `8765` to that laptop address on port `8765`. Enter the router's public IPv4 address and `:8765` in the client. The ISP must allow inbound connections and the router must not be behind CGNAT. The current test build has no server-side client authentication; internet exposure allows anyone who can reach the port to read the menu and submit orders.

Menu prices are numeric values in the business's chosen currency. Item options are comma-separated labels.
