# Clash OpenWrt Configs

This project keeps the OpenClash/Mihomo configs in one place.

Canonical project directory: `/Users/kim/Documents/Clash-Openwrt`.
The old `/Users/kim/Documents/openclash` folder was only a temporary working copy and is no longer maintained.

## Files

- `config-file-provider.yaml`: local `file` proxy provider config.
- `config-http-provider.yaml`: Sub-Store HTTP provider config. Replace the provider URLs before using it locally.
- `config-lan-http-provider.yaml`: LAN Sub-Store HTTP provider test config. Replace the provider URLs before using it locally.

## Current Stable Flow

Upload one of the config files to OpenClash.

## HTTP Provider

Before using `config-http-provider.yaml` or `config-lan-http-provider.yaml`, replace the provider URL placeholders:

```text
替换为你的 Sub-Store 订阅地址
替换为你的 AI Sub-Store 订阅地址
替换为你的 LAN Sub-Store 订阅地址
替换为你的 LAN AI Sub-Store 订阅地址
```
