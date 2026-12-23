# Configuration

PGenerator+ keeps its output settings in `/etc/PGenerator/PGenerator.conf`, a flat `key=value` file with no sections. The web interface and calibration software change it for you; edit it by hand only if you know what you are doing, then restart the service.

## Output keys

| Key | Values | Meaning |
| --- | --- | --- |
| `signal_mode` | `sdr`, `hdr10`, `hlg`, `dv` | Signal mode chosen in the web interface. |
| `mode_idx` | `-1` or an index | Output resolution, as an index into the display's mode list. `-1` picks the default, 1080p at 60 Hz. |
| `max_bpc` | `8`, `10`, `12` | Bits per channel. |
| `color_format` | `0` RGB, `1` YCbCr 4:4:4, `2` YCbCr 4:2:2 | HDMI colour format. |
| `colorimetry` | `2` BT.709, `9` BT.2020 | Colorimetry signalled in the AVI infoframe. |
| `rgb_quant_range` | `0` Default, `1` Limited, `2` Full | RGB quantisation range. |
| `is_sdr`, `is_hdr` | `0` / `1` | Signal mode flags kept in step with `signal_mode`. |

## HDR metadata keys

| Key | Values | Meaning |
| --- | --- | --- |
| `eotf` | `0` SDR gamma, `1` HDR gamma, `2` PQ (ST 2084), `3` HLG | EOTF in the HDR infoframe. |
| `primaries` | `0` BT.709, `1` BT.2020 / D65, `2` P3-D65, `3` DCI-P3 (theatrical) | Mastering display primaries. |
| `max_luma` | nits | Mastering display peak luminance. |
| `min_luma` | nits below 1 (for example `0.005`), or CTA-861 units of 0.0001 cd/m² (for example `50`) | Mastering display black level. |
| `max_cll`, `max_fall` | nits | Content light levels. |

## Dolby Vision keys

| Key | Values | Meaning |
| --- | --- | --- |
| `dv_status` | `0` off, `1` on | Run the Dolby Vision renderer (`PGeneratord.dv`). |
| `dv_transport` | `standard`, `lldv` | Standard (display-led) or Low Latency (source-led) Dolby Vision. |
| `dv_map_mode` | `2` Relative, `1` Absolute | Dolby Vision mapping mode. |
| `dv_std_colorimetry` | `0` Default, `9` BT.2020 | Colorimetry signalled in the AVI infoframe for Standard Dolby Vision. |
| `is_std_dovi`, `is_ll_dovi` | `0` / `1` | Dolby Vision mode flags. |
| `dv_interface`, `dv_color_space`, `dv_metadata` | numbers | Older Dolby Vision fields kept for compatibility with existing clients. |

## Other keys

| Key | Meaning |
| --- | --- |
| `ip_pattern`, `port_pattern` | Address and port of the pattern protocol listener (`0.0.0.0`, `85`). |
| `screensaver_enabled`, `screensaver_delay_s` | Idle screen on/off and its delay in seconds. |
| `calman_gci` | Set by the daemon while a Calman GCI session is active. Do not edit. |

Other keys are added by the daemon as features need them (network, Bluetooth, meter and LG settings). Leave keys you do not recognise alone.

## LUT correction

`/etc/PGenerator/lut.txt` holds optional per-colour corrections applied by the daemon before a pattern is drawn:

```
R,G,B=R_delta,G_delta,B_delta
ALL,ALL,ALL=R_delta,G_delta,B_delta
```

Each channel is a code value, or `ALL` for any value. The first line that matches the pattern is used, so put exact colours above `ALL` lines.

## Where data is kept

| Path | Contents |
| --- | --- |
| `/etc/PGenerator/` | Configuration, LUT correction |
| `/var/lib/PGenerator/` | Runtime state, LG pairing and calibration history, custom meter profiles, reports |
| `/usr/share/PGenerator/` | Program files, web interface, bundled meter profiles, TV capability profiles |

Use **System → Export System Settings** to back these up. See [System and updates](System-and-Updates#backup--logs).
