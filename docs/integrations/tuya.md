# Tuya Smart Life integration

This runbook covers Tuya-side setup for `smart-bridge`. Cloud Run deployment and Yandex Smart Home setup are separate steps.

## Prerequisites

- Tuya Smart or Smart Life mobile app account with the target devices already added and working.
- Tuya IoT Platform account. Create it at [iot.tuya.com](https://iot.tuya.com/) if needed.
- Device data center is known.

## Create Cloud Project

1. Open the [Tuya IoT Platform](https://iot.tuya.com/).
2. Go to **Cloud** -> **Development**.
3. Create a Smart Home / Smart Home PaaS cloud project.
4. Select the data center that contains the devices from the Tuya Smart or Smart Life mobile app.
5. Enable the API products required by the project wizard for device discovery, status reads, and device control.

The project data center, OpenAPI endpoint, and linked app account must match.

## Fill smart-bridge Config

Create local config if it does not exist yet:

```sh
cp config.example.yaml config.yaml
```

Copy the project credentials from the Tuya project overview / authorization page:

```text
Access ID / Client ID -> tuya.client_id
Access Secret / Client Secret -> tuya.client_secret
OpenAPI endpoint for the same data center -> tuya.endpoint
```

Example for Europe:

```yaml
tuya:
  endpoint: https://openapi.tuyaeu.com
  client_id: <Access ID / Client ID>
  client_secret: <Access Secret / Client Secret>
```

## Link Mobile App Account

1. In the Tuya cloud project, open **Devices**.
2. Choose **Link App Account** / **Link Devices by App Account**.
3. Select the same mobile app family that owns the devices, usually **Smart Life** or **Tuya Smart**.
4. Scan the QR code from that mobile app account.
5. Confirm that the devices appear in the cloud project device list.

`smart-bridge` can only discover and control devices visible to the linked Tuya cloud project.

## Verify

After saving `config.yaml`, verify through the CLI:

```sh
bin/smart-bridge --config config.yaml devices list
bin/smart-bridge --config config.yaml devices capabilities "YOUR_DEVICE_ID"
```

Replace `YOUR_DEVICE_ID` with a device ID returned by `devices list`. Confirm that the expected devices and supported capabilities appear; a successful command with an empty result is not enough.

These commands check Tuya upstream access independently of Yandex OAuth. The server's `GET /health` returns `204 No Content` locally without calling Tuya; it can remain healthy after the Tuya subscription expires.

## IoT Core trial expiry and renewal

The bridge depends on Tuya Cloud for device discovery, specifications, status reads, and control. An IoT Core trial is time-limited. Tuya allows applications for further free trial extensions, up to six months at a time; each application needs approval. Do not assume automatic or unlimited renewal. The Trial Edition is intended for individual developers and debugging, with usage limits and no commercial use.

### Check the expiry date

1. Open the [Tuya Developer Platform](https://platform.tuya.com/) and go to **Cloud** -> your project.
2. Open **Service API** -> **IoT Core** -> **View Details** -> **My Subscriptions**. Some console versions also expose this under **Cloud** -> **My Services** / **Cloud Services**.
3. Select the data center used by the project and `tuya.endpoint`, such as **Central Europe Data Center**. This selector changes the view; it does not migrate devices.
4. Record the **Expiration Date** and **Status** for **IoT Core** and the associated trial resource pack. Check the displayed time zone, if available; do not infer expiry from the project creation date.

### Create reminders and request an extension

Whenever a trial starts or an extension is approved, immediately create two calendar reminders based on the new expiry date:

| When | Action |
| --- | --- |
| 10 days before expiry | Check the service status and submit a trial extension request if available. |
| 3 days before expiry | Check approval and the new expiry date. If the request is pending or the extension option is unavailable, contact Tuya support. |

For example, an expiry date of December 16 means reminders on December 6 and December 13. These are preparation checkpoints, not a guarantee that the console permits renewal before expiry. Tuya's FAQ describes renewal after expiration, so an interruption remains possible.

1. On **My Subscriptions**, find **IoT Core** and choose **Apply for Extension** / **Extend Trial Period** when available.
2. Complete the form with the actual purpose of the project, such as personal smart-home integration development and testing, and select the offered extension period.
3. Submit the request. Tuya documents a review time of one to two working days; allow additional lead time for weekends or follow-up questions.
4. Return to the subscription page and verify approval, **In service** status, and the updated expiry date. An old approval message alone does not confirm a new extension.
5. Run the smoke checks below, then replace the calendar reminders using the new expiry date.

If the extension option is missing, check the correct data center and service status, and contact Tuya support before expiry. Do not treat a missing button as proof that repeat extensions are prohibited. If an extension is refused, evaluate alternatives separately; purchasing a paid tier is not part of this runbook.

### Smoke checks after approval

Using a local config with the same Tuya credentials and endpoint as the deployed bridge, run a fresh CLI process for each check:

```sh
bin/smart-bridge --config config.yaml devices list
bin/smart-bridge --config config.yaml devices capabilities "YOUR_DEVICE_ID"
```

Choose a known supported device from the list and confirm its expected capabilities. These read-only checks exercise discovery and capability/status reads, but do not prove that control commands work. For the deployed Yandex path, also run the authenticated discovery and device query checks in the [Cloud Run runbook](../deployment/cloud-run.md#smoke-checks) and inspect the response bodies for device errors.

## Troubleshooting

If Tuya reports `No permissions. Your subscription to cloud development plan has expired`, check IoT Core expiry and renewal first. After expiry, relevant Tuya APIs can become unavailable even while `/health` returns `204` and Yandex account linking still succeeds. Discovery, status reads, or commands can then fail. Re-linking Yandex or rotating its OAuth credentials will not renew Tuya access.

If Yandex rejects account linking or the bridge returns `401` for its bearer token, investigate the [Yandex integration](yandex.md) separately. Use the direct CLI checks above to distinguish Tuya API access failures from Yandex authorization failures.

If authentication fails, check credentials and data center.

If authentication works but no devices appear, check the linked app account and whether devices are visible in the Tuya cloud project.

## Sources

- [Manage projects](https://developer.tuya.com/en/docs/iot/manage-projects?_source=02ec1530a4f6dda7f2863fcb220b292a&id=Ka49p0n8vkzm6)
- [Link devices](https://developer.tuya.com/en/docs/iot/link-devices?id=Ka471nu1sfmkl)
- [Free trial and further extensions](https://support.tuya.com/en/help/_detail/Kam16w82cm0hw)
- [Extend an expired IoT Core trial](https://support.tuya.com/en/help/_detail/Kc3n6kr7kllhc)
- [API availability after trial expiry](https://support.tuya.com/en/help/_detail/Kbm9zue1v7vvu)
- [IoT Core pricing and trial limits](https://developer.tuya.com/en/docs/iot/membership-service?id=K9m8k45jwvg9j)
