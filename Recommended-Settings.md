# Recommended settings

Starting points for each signal mode. They are the values PGenerator+ itself uses in the Auto Cal wizard and in its reference settings for LG OLED TVs. Change them when your display, room or content calls for something else.

## At a glance

| | SDR | HDR10 | Dolby Vision | HLG |
| --- | --- | --- | --- | --- |
| **Colour format** | YCbCr 4:4:4 for TV and movies; RGB for PC and console | YCbCr 4:4:4 | RGB (set automatically) | YCbCr 4:4:4 |
| **Bit depth** | 10-bit | 10-bit | 8-bit (set automatically) | 10-bit |
| **Range** | Limited for TV and movies; Full for PC and console | Limited | Full (set automatically) | Limited |
| **Colorimetry** | BT.709 | BT.2020 | Default | BT.2020 |
| **Target colour space** | BT.709 | P3-D65 | P3-D65 | BT.2020 |
| **Target gamma** | BT.1886 for movies; 2.2 for PC and console | ST 2084 (PQ) | ST 2084 (PQ) | HLG |
| **White point** | D65 | D65 | D65 | D65 |
| **LG Auto Cal** | Greyscale + 3D LUT | Greyscale + 3D LUT + tone map | Greyscale + DV config | Not available; measurements only |

## Output settings by use

Calibrate with the signal format the display normally receives.

| The display is used for | Colour format | Range | Bit depth | SDR gamma target |
| --- | --- | --- | --- | --- |
| **TV and movies** (players, streaming boxes) | YCbCr 4:4:4 | Limited | 10-bit | BT.1886 |
| **PC monitor** | RGB | Full | 10-bit | Gamma 2.2, or sRGB for colour-managed desktop work |
| **Game console** | RGB | Full | 10-bit | Gamma 2.2 |

The Auto Cal wizard asks this question and sets the output for you. For HDR10, YCbCr 4:4:4 Limited is the recommended choice; RGB works for PC and console sources.

**Resolution:** any mode the display accepts works for measuring. The default is 1080p at 60 Hz. The LG reference settings use 1080p at 24 Hz.

### Which SDR gamma?

- **BT.1886:** the SDR video standard. On an OLED it is a pure 2.4 power curve. Best for movies and TV in a dim room.
- **Gamma 2.2:** brighter shadows. The usual choice for PC monitors, consoles and brighter rooms.
- **sRGB:** close to 2.2, with a linear section near black. For PC desktop and colour-managed work.

## HDR10

| Setting | Value |
| --- | --- |
| EOTF | ST 2084 (PQ) |
| Colorimetry | BT.2020 |
| Primaries (metadata) | P3-D65 |
| Max Luma / Min Luma | 1000 / 0.005 nits |
| MaxCLL / MaxFALL | 1000 / 400 |

The metadata decides how many TVs tone-map, so measure with the values your content uses; 1000 nits is the most common mastering level. In **Calibration**, set **Target Colorspace** to P3-D65 and turn on **HDR Roll-off: BT.2390** to compare against a target that rolls off at the display's peak, as a tone-mapping display does.

During HDR10 Auto Cal the greyscale is calibrated in a fixed 2.2 space and then verified against PQ; the gamma target is not a choice.

### Which white point?

Use D65 unless you have a reason not to. If your display measures D65 but looks different from another screen beside it, try an [alternative white point](Calibration-Settings#alternative-white-point), which is worked out from your display's own spectrum.

## Dolby Vision

| Setting | Value |
| --- | --- |
| Transport | **Standard** |
| Colorimetry | **Default** |
| Map Mode | **Relative** to calibrate, **Absolute** to verify against mastering levels |
| DV patch range | **Auto** |
| Max Luma / Min Luma | 1000 / 0.005 nits, or **Use display peak & black** |
| MaxCLL / MaxFALL | 1000 / 400 |

When Dolby Vision is selected, PGenerator+ sets the HDMI format itself (RGB, 8-bit, Full range, as Dolby Vision is tunnelled). Auto Cal switches the map mode for you: Absolute for the before report, Relative for the calibration, then Absolute for the shadow fix and the after report.

## Measurement settings

| Setting | OLED | LCD, QNED and Mini-LED |
| --- | --- | --- |
| **Patch Size** | 10% Window | 10% APL (window on black) |
| **Pattern Insertion** | On | Off |
| **Stabilization Pattern** | Off | Optional |
| **Low Light Handler** | On | On |
| **Meter Profile** | The profile for your model, or the generic one for the technology (WOLED or QD-OLED) | The profile for your model or backlight type |
| **Observer** | CIE 1931 2° | CIE 1931 2° |

- Choosing the **Display Type** sets the patch size and pattern insertion to these values for you.
- The LG reference settings use a **Pattern Delay** of about 1 second, and a settle time of 8 seconds after the TV changes picture mode.
- Let the display warm up for 30 minutes, and measure in a dark room.

See [Calibration settings](Calibration-Settings) for what each setting does.

## LG TV picture settings

The reference starting settings for an LG OLED before Auto Cal. [Automation](Automation) applies them for you; for a manual Auto Cal, set them with the remote or in [Display Control](LG-TV-Control#display-control) after the wizard's reset step. In SDR, the reset step sets contrast and brightness for you. 2026 LG TVs start with an SDR contrast of 95, which clips near white, so check that it is 85 if you calibrate another way.

| Control | SDR | HDR10 | Dolby Vision |
| --- | --- | --- | --- |
| Picture mode | Filmmaker, Cinema or Expert | HDR Filmmaker or HDR Cinema | Dolby Vision Filmmaker or Cinema Home |
| OLED Pixel Brightness (panel light) | To taste; see below | 100 | 100 |
| Contrast | 85 | 100 | 100 |
| Brightness | 50 | 50 | 50 |
| Sharpness | 0 | 0 | 0 |
| Colour / Tint | 50 / 0 | 50 / 0 | 50 / 0 |
| Gamma | Matches the target: BT.1886 or 2.2 | n/a | n/a |
| Colour gamut | Auto | Auto | Set by Dolby Vision |
| Peak Brightness | Off | High | High |
| Dynamic Tone Mapping | n/a | Off | Set by Dolby Vision |
| Black level | Auto | Auto | Auto |
| Energy saving | Off | Off | Off |
| Dynamic contrast, dynamic colour, super resolution, noise reduction, MPEG noise reduction, smooth gradation | Off | Off | Off |
| Real Cinema | Off while measuring | Off while measuring | Off while measuring |

Also check in the TV's menu, where the TV has them: **TruMotion** off, **AI Brightness** off, **Motion Eye Care** off, **Expression Enhancer** off, ambient light features off, and **Near Black Detail** at 0. These are not all reachable over the network. Turn Real Cinema back on afterwards for 24p viewing if you prefer it.

### SDR peak brightness

In SDR you choose how bright white should be, with OLED Pixel Brightness (or Backlight on an LCD). The wizard shows the live luminance of 100% white while you adjust it. Common targets are about 100 cd/m² for a dark room and 150 to 250 cd/m² for a brighter room.

After the calibration, 100% white usually lands about 15% lower than the value you set, so set it a little above your goal.

## Auto Cal options

| Option | Recommendation |
| --- | --- |
| **Calibration level** | Standard. Choose Thorough if you have the time and want dim and in-between colours to be as close as possible. The options below are what Advanced shows. |
| **3D LUT builder or profiling** | [Matrix + Fine tune](LG-Auto-Cal#matrix--fine-tune) for SDR and HDR10. Dolby Vision always uses a 5-patch configuration. |
| **Target ΔE** | 0.5 ΔE ITP. The closest result is kept if it cannot be reached. |
| **Dark Detail** | On if shadow accuracy matters to you. Adds about 20 minutes. |
| **Tone Mapping Shadow Fix** | HDR10: on. Adds about 5 minutes. Dolby Vision always runs it. |
| **Pre-cal and post-cal reports** | On for a first calibration, so you can see what changed. |
| **Apply to All Inputs** | After you are happy with the result, so every HDMI input uses the calibration. |

## What to aim for

- **Greyscale:** RGB balance within about 1% of 100 at every step, gamma following the target line, ΔE under 1.
- **Colour:** ColorChecker and saturation sweep averages under 1 to 2, with no patch above 3.
- The default quality limits in Automation for SDR are an average of 2 and a maximum of 3.
