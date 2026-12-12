# Duality VPN build artifacts

The files that the builds of the [Duality VPN](https://dualityvpn.io/?utm_source=github&utm_medium=readme&utm_campaign=open-source&utm_content=artifacts) repositories download: the
tunnel libraries of the apps and the IP geolocation databases of the backend. Each one is a
release asset here, and each repository that uses one names the release and the SHA-256 of the
file in its `external.lock`. Nothing here is the operator's configuration.

| Release | File | What it is | Used by | Source and licence |
|---|---|---|---|---|
| `libxray-apple-1.7` | `LibXray.xcframework.zip` | Xray-core bound for iOS and macOS with gomobile | [ios](https://github.com/dualityvpn/ios), `Packages/VPNService/Package.swift` | [XTLS/Xray-core](https://github.com/XTLS/Xray-core) (MPL-2.0) through a fork of [XTLS/libXray](https://github.com/XTLS/libXray) (MIT) that adds a dialer controller for Apple platforms; the changes are described in the iOS repository, `docs/PHASE2_LIBXRAY_SOCKET_BINDING.md` |
| `libxray-android-2026.12` | `libxray.aar` | Xray-core and tun2socks bound for Android with gomobile | [android](https://github.com/dualityvpn/android), `android/xray/libXray/libxray.aar` | Built from `android/xray/libxray-src` of the Android repository (`make libxray`): [XTLS/Xray-core](https://github.com/XTLS/Xray-core) (MPL-2.0), [xjasonlyu/tun2socks](https://github.com/xjasonlyu/tun2socks) (MIT) |
| `geoip-2026-12` | `dbip-country-lite.mmdb`, `dbip-asn-lite.mmdb` | Country and network (ASN) by IP address | [backend](https://github.com/dualityvpn/backend), the `geoip-init` service | [IP Geolocation by DB-IP](https://db-ip.com), the free Lite databases of December 2026, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); copied unchanged |

`geoip.dat` and `geosite.dat`, the routing data of the apps, are not mirrored here: the apps
download pinned releases of [v2fly/geoip](https://github.com/v2fly/geoip) and
[v2fly/domain-list-community](https://github.com/v2fly/domain-list-community) directly.

## Checksums

`SHA256SUMS` lists every asset. A build refuses a file whose checksum differs from the one in its
repository's `external.lock`.

## Adding a version

Create a new release with a new tag; never replace the asset of an existing release, because the
consumers pin its checksum.
