# Meter types and pulse sizes

A pulse is a count, not a litre: the meter and its pulse unit determine how much water each count represents.
Use this guide to identify your meter and find an expected value, then [calibrate your own meter](Calibration).

## Find your meter

Match the **model, counter layout and fitted pulse unit**, rather than the colour or shape alone. The drawings below are original, simplified illustrations with fictional readings and no brand logos. A visual match is a starting point for calibration, not confirmation of receiver compatibility.

### Elster / Honeywell V100 PSM-T: 5 black + 3 red wheels

<img src="images/meter-v100-5x3.svg" alt="Illustration of the standard V100 counter: five black wheels reading 01597 and three red wheels reading 765; expected 5 L per pulse" width="300">

- **How to recognise:** Elster (now Honeywell) V100 PSM-T with **5 black/white wheels + 3 red wheels**, for example the fictional reading `01597 | 765`.
- **Expected pulse size: 5 L per pulse.**
- **Confidence: High.** [S1]. This is the tested Gladstone meter (owner-confirmed), and the readings matched **5 L**.
- [photos of the real meter are in the spec sheet][S1].

### Elster / Honeywell V100: 4 black + 4 red wheels

<img src="images/meter-v100-4x4.svg" alt="Illustration of the V100 4 by 4 counter: four black wheels and four red wheels; expected 0.5 L per pulse" width="300">

- **How to recognise:** V100 with a **4×4 counter: 4 black + 4 red wheels**.
- **Expected pulse size: 0.5 L per pulse.**
- **Confidence: High.** [S1] footnote. The SV spec variant lists **0.5 L for small sizes and 5 L for larger ones** ([S2]).
- [photos of the real meter are in the spec sheet][S1]; also compare the [SV spec variant][S2].

### Black wheels + red pointer dials

<img src="images/meter-pointer-dials.svg" alt="Generic mechanical register with black wheels and three red pointer dials marked times 0.1, times 0.01 and times 0.001 cubic metres; pulse size depends on meter and sensor" width="300">

- **How to recognise:** black wheels and red pointer dials marked **×0.1 / ×0.01 / ×0.001**. This is a display layout, not a model identification. Read the printed units; see [how to read the dial](Calibration#step-1-learn-to-read-the-dial).
- **Expected pulse size:** identify the meter and fitted sensor first. The pointer multipliers describe the reading, not litres per pulse.
- **Sensus 620 with HRI:** **1 L base × divisor**. The lists disagree: **1 / 2.5 / 10 / 25 / 100 / 250 / 1000**, or **1 / 2.5 / 5 / 10 / 25 / 50 / 100 / 250 / 500 / 1000**.
- **Confidence: Medium (S8, S9).** Compare the [620 manual][S8] and [HRI product information][S9] to recognise the meter and sensor; the illustration is generic. **iPerl: no figure found.**

### Digital display: Honeywell V200HT with built-in Taggle radio

<img src="images/meter-lcd.svg" alt="Generic water meter LCD with a fictional reading; display resolution is not pulse size" width="300">

- **How to recognise:** a digital display; check for the **Honeywell V200HT** model and built-in Taggle radio. The drawing represents a generic LCD, not an exact V200HT face.
- **Expected pulse size: unknown.** The V200HT has **0.01 L register resolution** and sends the **current reading** ([S14]). That resolution is not a litres-per-pulse figure.
- **Support / confidence:** likely **NOT the 16-bit pulse format this receiver decodes**. Treat as **unknown/unsupported until someone reports it**; no confidence rating assigned.
- [photos of the real meter are in the spec sheet][S14].

### A pulse unit or sensor clipped onto the meter

<img src="images/meter-pulse-unit.svg" alt="Generic pulse sensor clipped onto a mechanical meter with a cable leaving the sensor; identify both meter and pulse unit" width="300">

**How to recognise:** identify the **meter model and pulse-unit label together**. The drawing is a generic shape, not a PR6, PR7, Cyble or HRI product likeness.

| Meter / pulse unit | Expected pulse size | Confidence and identification source |
| --- | --- | --- |
| **Elster PR6 / PR7**, fitted to V200 and bulk meters | **Register factor P × K**, with **K = 1 / 10 / 100 / 1000**: **1, 10, 100 or 1000 L**; **×10 on P:10 meters** | **Medium (reseller copy, S5).** [photos of the real meter are in the spec sheet][S5]; compare the pulse unit and register factor. |
| **Itron Aquadis+ with Cyble sensor** | **K = 1 / 2.5 / 10 / 25 / 100 / 1000**: **1, 2.5, 10, 25, 100 L or 1 m³** for **DN25–40**. Small class-D meters are finer, for example **0.1 L at K=1**. | **Medium (S6, S7).** [photos of the real meter are in the spec sheet][S6]; also compare the [Cyble sensor information][S7]. |
| **Elster V100 with “e-sens” inductive output** | **1 or 10 L** | **Unverified (NMI approval 14/3/1 summary only, S4 not read).** The [approval link][S4] is supplied for follow-up, not as a reviewed spec sheet. |

### Taggle transmitter: identify the meter it counts

<img src="https://raw.githubusercontent.com/Spicynostalgia/ha-taggle/main/docs/images/tested-transmitter.jpg" alt="Real tested Gladstone installation: white cable-connected Taggle transmitter beside the owner-confirmed Elster V100, with identifying details blurred" width="300">

*The tested Elster V100 + Taggle installation in Gladstone. The V100 is owner-confirmed and the readings matched 5 L per pulse; the transmitter's exact model is unconfirmed.*

- **How to recognise:** check the tag's model label separately from the meter. **SP2A / SP3C / HP3D** tags only count pulses from **reed / open collector** inputs; **the value comes from the meter** ([S10]–[S12]). Their model names do not supply a litres-per-pulse value.
- **Expected pulse size:** depends on the connected meter and pulse unit; no confidence rating assigned to the tag family.
- **MRC-2 clip-on:** made for the **Elster V100 DN20**, sensing its magnet by **Hall effect** ([S13]). **Inferred to have the V100's pulse value (5 or 0.5 L), not confirmed.**
- Compare the [SP3C spec sheet][S10], [SP3C-T2 spec sheet][S11], [Taggle products][S12] and [MRC-2 spec sheet][S13] for real device photos. The tested photo above does not identify an SP-series model.

## Summary table

The confidence labels below describe the supplied evidence for pulse size. They do not certify ha-taggle support. A dash means no confidence rating was assigned.

| Meter / pulse unit | How to recognise | Litres per pulse | Confidence | Source |
| --- | --- | --- | --- | --- |
| Elster (now Honeywell) V100 PSM-T, standard counter | 5 black/white wheels + 3 red wheels, e.g. fictional `01597 / 765` | **5 L**; tested Gladstone meter, owner-confirmed, readings matched 5 L | **High** | [S1] |
| Elster / Honeywell V100, 4×4 counter | 4 black + 4 red wheels | **0.5 L**; SV variant lists 0.5 L for small sizes and 5 L for larger ones | **High** | [S1] footnote; [S2] |
| Elster V100 with “e-sens” inductive output | Check the output type as well as the V100 model | **1 or 10 L** | **Unverified (NMI approval 14/3/1 summary only, S4 not read)** | [S4] |
| Elster PR6 / PR7 pulse unit | Unit fitted to V200 and bulk meters; check register factor P and K | **P × K**; K ∈ 1/10/100/1000 → **1, 10, 100 or 1000 L** (**×10 on P:10 meters**) | **Medium (reseller copy, S5)** | [S5] |
| Honeywell V200HT with built-in Taggle radio | Digital display; confirm model and built-in radio | **Unknown**: register resolution **0.01 L**, sends current reading; likely **NOT** the 16-bit pulse format this receiver decodes. Treat as **unknown/unsupported until someone reports it**. | — | [S14] |
| Itron Aquadis+ with Cyble sensor | Confirm both Aquadis+ meter and Cyble sensor | K = 1/2.5/10/25/100/1000 → **1, 2.5, 10, 25, 100 L or 1 m³** (DN25–40); small class-D meters finer, e.g. **0.1 L at K=1** | **Medium (S6, S7)** | [S6], [S7] |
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
[S6]: https://www.altecnic.co.uk/wp/wp-content/uploads/downloads/PS-P,100%20AquadisPlus%20Brass%20Water%20Meter%20Data%20Sheet.pdf
[S7]: https://waterfitters.com/en/cyble-sensor-2w-k1-l5
[S8]: https://manuals.online/sensus/measuring-instrument/620/user-manual/1l5gy
[S9]: https://sensus.com/emea/products/hri/
[S10]: https://taggle.com/wp-content/uploads/2025/12/Datasheet-SP3C-002.pdf
[S11]: https://taggle.com/wp-content/uploads/2026/05/Datasheet-SP3C-T2-002b.pdf
[S12]: https://taggle.com/products/
[S13]: https://taggle.com/wp-content/uploads/2023/05/Datasheet-MRC2-001.pdf
[S14]: https://taggle.com/wp-content/uploads/2023/05/Datasheet-Honeywell-V200HT-V4.pdf
