---
title: GeoIP
published: true
---

The **Membership Pro - GeoIP** plugin detects the visitor's country from their IP address and preselects it on the subscription form. This is useful if you sell to international subscribers, especially when the price depends on the country, for example when the tax rate depends on it.

## Enable the Plugin

Go to **System -> Plugins**, find **Membership Pro - GeoIP** and enable it. The plugin has no settings.

## How It Works

- The plugin asks the free service [ip-api.com](https://ip-api.com/) for the country of the visitor's IP address.
- It asks only once per visitor session and keeps the result for that session, to stay within the service's request limits.
- If the IP address is private or reserved (for example on a local server), or the service does not answer, the plugin does nothing and the default country is used.
- The detected country is only a default. Visitors can still change it on the form.

>>>>> The visitor's IP address is sent to ip-api.com. If your privacy policy requires it, mention this service.
