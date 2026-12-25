# MobOr

MobOr contains two Android apps: **MobOr Server** manages a business profile and priced menu; **MobOr Client** saves a customer's required name and phone, requests menu access through WhatsApp, loads the server menu, selects options/items, and calculates a running total.

## Build

GitHub Actions builds debug APKs for both apps on each push to `main` and on manual dispatch. Download `MobOr-Android-APKs` from the Actions run. These are debug-signed APKs.

## Run on a local network

1. Install and open MobOr Server, enter the business profile and menu items, then tap **Start menu service**. The service info shows the phone’s Wi-Fi IPv4 address and port.
2. On the client enter the Wi-Fi IP and port shown in the server service info, such as `192.168.1.20:8765`, the business WhatsApp number, and the customer's name and number; save the profile.
3. **Request menu access on WhatsApp** opens a prefilled request to the configured business number. Menu data is currently served over the same trusted Wi-Fi network without an access approval check. The WhatsApp action is user initiated; automatic outbound WhatsApp messages and verified access require a WhatsApp Business Platform integration and credentials, which are not included.

Menu prices are numeric values in the business's chosen currency. Item options are comma-separated labels. The current client supports item selection and total calculation; order confirmation is handled by contacting the business.
