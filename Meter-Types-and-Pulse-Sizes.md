# Meter types and pulse sizes

A pulse is a count, not a litre: the meter and its pulse unit determine how much water each count represents.
Use this guide to identify your meter and find an expected value, then [calibrate your own meter](Calibration).

## Find your meter

Match the **model, counter layout and fitted pulse unit**, rather than the colour or shape alone. The drawings below are original, simplified illustrations with fictional readings and no brand logos. A visual match is a starting point for calibration, not confirmation of receiver compatibility. The Commons photos are **unmodified originals**, with the exact credit wording and linked licences/source pages below each photo. Some originals show manufacturer serials; those are not example transmitter IDs. The [photo attribution and licence record](images/photos/ATTRIBUTION.md) is kept with them.

### Elster / Honeywell V100 PSM-T: 5 black + 3 red wheels

<img src="images/meter-v100-5x3.svg" alt="Illustration of the standard V100 counter: five black wheels reading 01597 and three red wheels reading 765; expected 5 L per pulse" width="300">

<img src="images/photos/elster-v100-register-wagga-commons.jpg" alt="Elster 5 black + 3 red register in Wagga Wagga. Commons does not identify the model; its appearance matches the PSM/V100 family." width="300">

*Photo: Bidgee, [CC BY-SA 3.0 AU](https://creativecommons.org/licenses/by-sa/3.0/au/deed.en), via Wikimedia Commons. [Source](<https://commons.wikimedia.org/wiki/File:Elster_water_meter.jpg>).*

Elster 5 black + 3 red register in Wagga Wagga. Commons does not identify the model; its appearance matches the PSM/V100 family.

<img src="images/photos/apator-5black-3red-commons.jpg" alt="Apator JS90 Smart+ hot-water meter: another 5 black + 3 red register example, not an Elster V100. No pulse size or radio compatibility is inferred." width="300">

*Photo: Rakoon, [CC0](https://creativecommons.org/publicdomain/zero/1.0/), via Wikimedia Commons. [Source](<https://commons.wikimedia.org/wiki/File:20251021_092826_Water_meter.jpg>).*

Apator JS90 Smart+ hot-water meter: another 5 black + 3 red register example, not an Elster V100. No pulse size or radio compatibility is inferred.

- **How to recognise:** Elster (now Honeywell) V100 PSM-T with **5 black/white wheels + 3 red wheels**, for example the fictional reading `01597 | 765`.
- **Expected pulse size: 5 L per pulse.**
- **Confidence: High.** [S1], with independent 5 L/pulse context from [S15]. This is the tested Gladstone meter (owner-confirmed), and the readings matched **5 L**.
- **Second source for 5 L/pulse:** [davidjb’s configuration][S15] uses official Taggle cloud MQTT and **pulses × 5 = litres**. It does not identify every meter or confirm a radio decoder.
- [photos of the real meter are in the spec sheet][S1].

### Elster / Honeywell V100: 4 black + 4 red wheels

<img src="images/meter-v100-4x4.svg" alt="Illustration of the V100 4 by 4 counter: four black wheels and four red wheels; expected 0.5 L per pulse" width="300">

<img src="images/photos/register-4black-4red-commons.jpg" alt="Four black + four red register example. Commons does not identify this as a V100; compare the digit layout only." width="300">

*Photo: patschw, [public domain](https://commons.wikimedia.org/wiki/Template:PD-self), via Wikimedia Commons. [Source](<https://commons.wikimedia.org/wiki/File:Compteur_Eau_01.jpg>).*

Four black + four red register example. Commons does not identify this as a V100; compare the digit layout only.

- **How to recognise:** V100 with a **4×4 counter: 4 black + 4 red wheels**.
- **Expected pulse size: 0.5 L per pulse.**
- **Confidence: High.** [S1] footnote. The SV spec variant lists **0.5 L for small sizes and 5 L for larger ones** ([S2]).
- [photos of the real meter are in the spec sheet][S1]; also compare the [SV spec variant][S2].

### Black wheels + red pointer dials

<img src="images/meter-pointer-dials.svg" alt="Generic mechanical register with black wheels and three red pointer dials marked times 0.1, times 0.01 and times 0.001 cubic metres; pulse size depends on meter and sensor" width="300">

<img src="images/photos/istameter-5black-3red-plus-pointer-commons.jpg" alt="istameter II: five black + three red wheels and an additional ×0.0001 pointer. Do not count the wheel fractions twice." width="300">

*Photo: André Karwath (Aka), [CC BY-SA 2.5](https://creativecommons.org/licenses/by-sa/2.5), via Wikimedia Commons. [Source](<https://commons.wikimedia.org/wiki/File:Water_meter_(aka).jpg>).*

istameter II: five black + three red wheels and an additional ×0.0001 pointer. Do not count the wheel fractions twice.

<img src="images/photos/arad-mv-ma-pointer-dials-commons.jpg" alt="Arad MV-MA: number wheels plus red pointer dials. Read its printed multipliers; this photo establishes neither a pulse size nor Taggle compatibility." width="300">

*Photo: Orron100, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0), via Wikimedia Commons. [Source](<https://commons.wikimedia.org/wiki/File:%D7%9E%D7%93_%D7%9E%D7%99%D7%9D_%D7%91%D7%A9%D7%9B%D7%95%D7%A0%D7%AA_%D7%A0%D7%97%D7%9C%D7%90%D7%95%D7%AA_%D7%91%D7%99%D7%A8%D7%95%D7%A9%D7%9C%D7%99%D7%9D.jpg>).*

Arad MV-MA: number wheels plus red pointer dials. Read its printed multipliers; this photo establishes neither a pulse size nor Taggle compatibility.

- **How to recognise:** black wheels and red pointer dials marked **×0.1 / ×0.01 / ×0.001**. This is a display layout, not a model identification. Read the printed units; see [how to read the dial](Calibration#reading-your-dial).
- **Expected pulse size:** identify the meter and fitted sensor first. The pointer multipliers describe the reading, not litres per pulse.
- **Sensus 620 with HRI:** **1 L base × divisor**. The lists disagree: **1 / 2.5 / 10 / 25 / 100 / 250 / 1000**, or **1 / 2.5 / 5 / 10 / 25 / 50 / 100 / 250 / 500 / 1000**.
- **Confidence: Medium (S8, S9).** Compare the [620 manual][S8] and [HRI product information][S9] to recognise the meter and sensor; the illustration is generic. **iPerl: no figure found.**

### Digital display: Honeywell V200HT with built-in Taggle radio

<img src="images/meter-lcd.svg" alt="Generic water meter LCD with a fictional reading; display resolution is not pulse size" width="300">

<img src="images/photos/kamstrup-flowiq-lcd-digital-commons.jpg" alt="Kamstrup flowIQ 2200 LCD example, not a Honeywell V200HT. Enter the cumulative volume and its displayed unit; the flow rate is separate. No ha-taggle compatibility is claimed." width="300">

*Photo: HelgeRieder, [CC0](https://creativecommons.org/publicdomain/zero/1.0/), via Wikimedia Commons. [Source](<https://commons.wikimedia.org/wiki/File:Digitaler_Wasserzaehler.jpg>).*

Kamstrup flowIQ 2200 LCD example, not a Honeywell V200HT. Enter the cumulative volume and its displayed unit; the flow rate is separate. No ha-taggle compatibility is claimed.

- **How to recognise:** a digital display; check for the **Honeywell V200HT** model and built-in Taggle radio. The drawing represents a generic LCD, not an exact V200HT face.
- **Expected pulse size: unknown.** The V200HT has **0.01 L register resolution** and sends the **current reading** ([S14]). That resolution is not a litres-per-pulse figure.
- **Support / confidence:** likely **NOT the 16-bit pulse format this receiver decodes**. Treat as **unknown/unsupported until someone reports it**; no confidence rating assigned.
- [photos of the real meter are in the spec sheet][S14].

### A pulse unit or sensor clipped onto the meter

<img src="images/meter-pulse-unit.svg" alt="Generic pulse sensor clipped onto a mechanical meter with a cable leaving the sensor; identify both meter and pulse unit" width="300">

<img src="images/photos/hydrometer-wired-pulse-output-commons.jpg" alt="Closest pulse-output photo example: an ista-branded Hydrometer with factory wired pulse/reed output. This is a wired pulse output, not a clip-on unit." width="300">

*Photo: Raimond Spekking, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0), via Wikimedia Commons. [Source](<https://commons.wikimedia.org/wiki/File:Hydrometer_GmbH_DE-07-MI004-PTB023_water_meter-6095.jpg>).*

Closest pulse-output photo example: an ista-branded Hydrometer with factory wired pulse/reed output. This is a wired pulse output, not a clip-on unit.

<img src="images/photos/itron-aquadis-plus-commons.jpg" alt="Itron Aquadis+ with register wheels, pointer and Cyble target disc. Identify the fitted sensor separately; this photo alone does not establish a pulse factor." width="300">

*Photo: Andy Mabbett, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0), via Wikimedia Commons. [Source](<https://commons.wikimedia.org/wiki/File:Water_meter_-_Andy_Mabbett_-_2015-04-14.JPG>).*

Itron Aquadis+ with register wheels, pointer and Cyble target disc. Identify the fitted sensor separately; this photo alone does not establish a pulse factor.

<img src="images/photos/itron-multimag-cyble-pointer-dials-commons.jpg" alt="Itron Multimag Cyble-ready meter with red pointer dials. Cyble-ready does not mean a clip-on Cyble sensor is fitted." width="300">

*Photo: Ganesh Dhamodkar, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0), via Wikimedia Commons. [Source](<https://commons.wikimedia.org/wiki/File:Itron_Water_Meter.jpg>).*

Itron Multimag Cyble-ready meter with red pointer dials. Cyble-ready does not mean a clip-on Cyble sensor is fitted.

**How to recognise:** identify the **meter model and pulse-unit label together**. The drawing is a generic shape, not a PR6, PR7, Cyble or HRI product likeness.

| Meter / pulse unit | Expected pulse size | Confidence and identification source |
| --- | --- | --- |
| **Elster PR6 / PR7**, fitted to V200 and bulk meters | **Register factor P × K**, with **K = 1 / 10 / 100 / 1000**: **1, 10, 100 or 1000 L**; **×10 on P:10 meters** | **Medium (reseller copy, S5).** [photos of the real meter are in the spec sheet][S5]; compare the pulse unit and register factor. |
| **Itron Aquadis+ with Cyble sensor** | **K = 1 / 2.5 / 10 / 25 / 100 / 1000**: **1, 2.5, 10, 25, 100 L or 1 m³** for **DN20–25 in S6**. Confirm your meter variant and fitted K factor. | **Medium (S6, S7).** [photos of the real meter are in the spec sheet][S6]; also compare the [Cyble sensor information][S7]. |
| **Elster V100 with “e-sens” inductive output** | **1 or 10 L** | **Unverified (NMI approval 14/3/1 summary only, S4 not read).** The [approval link][S4] is supplied for follow-up, not as a reviewed spec sheet. |

### Taggle transmitter: identify the meter it counts

<img src="https://raw.githubusercontent.com/Spicynostalgia/ha-taggle/main/docs/images/tested-transmitter.jpg" alt="Real tested Gladstone installation: white cable-connected Taggle transmitter beside the owner-confirmed Elster V100, with identifying details blurred" width="300">

*The tested Elster V100 + Taggle installation in Gladstone. The V100 is owner-confirmed and the readings matched 5 L per pulse; the transmitter's exact model is unconfirmed.*

- **How to recognise:** check the tag's model label separately from the meter. **SP2A / SP3C / HP3D** tags only count pulses from **reed / open collector** inputs; **the value comes from the meter** ([S10]–[S12]). Their model names do not supply a litres-per-pulse value.
- **Expected pulse size:** depends on the connected meter and pulse unit; no confidence rating assigned to the tag family.
- **MRC-2 clip-on:** made for the **Elster V100 DN20**, sensing its magnet by **Hall effect** ([S13]). **Inferred to have the V100's pulse value (5 or 0.5 L), not confirmed.**
- Compare the [SP3C spec sheet][S10], [SP3C-T2 spec sheet][S11], [Taggle products][S12] and [MRC-2 spec sheet][S13] for real device photos. The tested photo above does not identify an SP-series model.

## See the real product

- [Honeywell Elster V100 product page (photos, spec sheets, pulse-unit option)](https://process.honeywell.com/us/en/products/utilities/water/residential-metering/volumetric-meters/v100)
- [V100 PSM-T spec sheet (kL + litres counter register)](https://cdn.shopify.com/s/files/1/0556/0283/9744/files/V100_PSM_T_SML001_SpecSheet.pdf)
- [V100 brochure, including the retrofittable probe pulse unit](https://cdn.shopify.com/s/files/1/0556/0283/9744/files/ELS10139_V100_Brochure_V2_INT.pdf)
- [Itron Cyble sensor (clip-on pulse unit) product page](https://apac.itron.com/products/cyble-sensor)
- [Taggle transmitters (SP3C / HP3D / NB3D) product page](https://taggle.com.au/products/)
- [Sensus metal iPERL data sheet (LCD meter)](https://www.xylem.com/siteassets/brand/sensus/resources/brochure/metal-iperl-data-sheet.pdf)
- [Council "how to read the iPERL" guide (display photos)](https://aurora-010-ca.govstack.com/media/lx4i0rwo/how-to-read-the-iperl-water-meter.pdf)
- [HA community thread on an Elster digital meter (user photos, no licence)](https://community.home-assistant.io/t/elster-digital-water-meter/623373)

## Summary table

The confidence labels below describe the supplied evidence for pulse size. They do not certify ha-taggle support. A dash means no confidence rating was assigned.

| Meter / pulse unit | How to recognise | Litres per pulse | Confidence | Source |
| --- | --- | --- | --- | --- |
| Elster (now Honeywell) V100 PSM-T, standard counter | 5 black/white wheels + 3 red wheels, e.g. fictional `01597 / 765` | **5 L**; tested Gladstone meter, owner-confirmed, readings matched 5 L | **High** | [S1]; [S15] (cloud MQTT example) |
| Elster / Honeywell V100, 4×4 counter | 4 black + 4 red wheels | **0.5 L**; SV variant lists 0.5 L for small sizes and 5 L for larger ones | **High** | [S1] footnote; [S2] |
| Elster V100 with “e-sens” inductive output | Check the output type as well as the V100 model | **1 or 10 L** | **Unverified (NMI approval 14/3/1 summary only, S4 not read)** | [S4] |
| Elster PR6 / PR7 pulse unit | Unit fitted to V200 and bulk meters; check register factor P and K | **P × K**; K ∈ 1/10/100/1000 → **1, 10, 100 or 1000 L** (**×10 on P:10 meters**) | **Medium (reseller copy, S5)** | [S5] |
| Honeywell V200HT with built-in Taggle radio | Digital display; confirm model and built-in radio | **Unknown**: register resolution **0.01 L**, sends current reading; likely **NOT** the 16-bit pulse format this receiver decodes. Treat as **unknown/unsupported until someone reports it**. | — | [S14] |
| Itron Aquadis+ with Cyble sensor | Confirm both Aquadis+ meter and Cyble sensor | K = 1/2.5/10/25/100/1000 → **1, 2.5, 10, 25, 100 L or 1 m³** (DN20–25 in S6); confirm variant and K factor | **Medium (S6, S7)** | [S6], [S7] |
| Sensus 620 with HRI | Confirm 620 meter and HRI unit | **1 L base × divisor**; lists disagree: **1/2.5/10/25/100/250/1000** or **1/2.5/5/10/25/50/100/250/500/1000** | **Medium (S8, S9)** | [S8], [S9] |
| Sensus iPerl | Check model label | **No figure found** | — | No pulse-size source found |
| Taggle SP2A / SP3C / HP3D | Tag model plus connected meter; reed / open collector input | **Value comes from the meter**; tags only count pulses | — | [S10]–[S12] |
| Taggle MRC-2 + Elster V100 DN20 | Clip-on unit sensing the meter's magnet (Hall effect) | **5 or 0.5 L inferred from V100, not confirmed** | **Inferred, not confirmed** | [S13] |
| Kent, Zenner, Arad / Master Meter, Iskraemeco | [Report your model](Reporting-Compatibility) | **Not researched yet** | — | Reports invited |

### Sources

- **S1:** [V100 PSM-T spec sheet][S1].
- **S2:** [V100 SV spec variant][S2].
- **S3:** [Home Assistant community discussion][S3] (background discussion).
- **S4:** [NMI approval 14/3/1][S4] (**not read**; summary only).
- **S5:** [PR6 / PR7 document, reseller copy][S5].
- **S6:** [Aquadis+ brass water meter data sheet][S6].
- **S7:** [Cyble sensor information][S7].
- **S8:** [Sensus 620 manual][S8].
- **S9:** [Sensus HRI product information][S9].
- **S10:** [Taggle SP3C datasheet][S10].
- **S11:** [Taggle SP3C-T2 datasheet][S11].
- **S12:** [Taggle products][S12].
- **S13:** [Taggle MRC-2 datasheet][S13].
- **S14:** [Honeywell V200HT datasheet][S14].
- **S15:** [davidjb: MQTT-based water meter configuration for Home Assistant][S15], official Taggle cloud MQTT; pulses × 5 = litres.

## No standard fixes the pulse size

**We found no standard that does.** Manufacturers choose the pulse value; approvals certify the declared value under **AS 3565.1 / NMI R49**. The **ISO 4064 / OIML R49 text was not read**, so this is a finding from the supplied research, not a claim to have checked every standard. See the supplied [V100 specifications][S1], [SV variant][S2] and [V200HT datasheet][S14]; [S4] remains unread.

Pulse values come from a **1–2.5–5 × 10ⁿ family**. ha-taggle's calibration snaps to **0.1, 0.5, 1, 2.5, 5, 10, 25, 50, 100 or 1000 L** only when **exactly one** fits. That list is a set of calibration candidates, not a standard imposed on meter manufacturers.

**Still calibrate.** Use the expected value as a check against your observations, then follow [Calibration](Calibration).

## Report your meter

Please [report your meter](Reporting-Compatibility), especially **Kent, Zenner, Arad / Master Meter or Iskraemeco**, which have not been researched yet. Include the model, counter layout, fitted pulse unit and measured litres per pulse if known; unknown is fine. Reports of **V200HT, e-sens, iPerl and MRC-2** would help resolve the gaps above.

Follow the [reporting guide's photo-sharing instructions](Reporting-Compatibility#how-to-blur-a-photo). Cover real IDs, serial numbers and barcodes before sharing; use fictional `123456` in examples.

[S1]: https://cdn.shopify.com/s/files/1/0556/0283/9744/files/V100_PSM_T_SML001_SpecSheet.pdf
[S2]: https://cdn.shopify.com/s/files/1/0556/0283/9744/files/els10138_v100_specsheet_v2_sv.pdf
[S3]: https://community.home-assistant.io/t/water-meter-sensor-australia-victoria/543528
[S4]: https://www.industry.gov.au/sites/default/files/nmi/certificates-approval/2024-11/14-3-1_r13.pdf
[S5]: https://webshop.cedel.nl/Files/8/120000/120581/Attachments/Product/2o3f680qv854E3ee324689z8c73k85K2.pdf
[S6]: https://www.altecnic.co.uk/wp-content/uploads/2024/10/PS-100_PS-P-Aquadis-Plus-Brass-Water-Meter-Data-Sheet.pdf
[S7]: https://waterfitters.com/en/cyble-sensor-2w-k1-l5
[S8]: https://manuals.online/sensus/measuring-instrument/620/user-manual/1l5gy
[S9]: https://sensus.com/emea/products/hri/
[S10]: https://taggle.com/wp-content/uploads/2025/12/Datasheet-SP3C-002.pdf
[S11]: https://taggle.com/wp-content/uploads/2026/05/Datasheet-SP3C-T2-002b.pdf
[S12]: https://taggle.com/products/
[S13]: https://taggle.com/wp-content/uploads/2023/05/Datasheet-MRC2-001.pdf
[S14]: https://taggle.com/wp-content/uploads/2023/05/Datasheet-Honeywell-V200HT-V4.pdf

[S15]: https://gist.github.com/davidjb/faffe4a8ce14dea58b9b9b3cee862aae
