# Is my area covered?

> [!WARNING]
> **A Taggle meter in your area does not mean this receiver will work.** So far only **one** transmitter, in Gladstone, QLD, has been confirmed, at the default 922.2 MHz setting. Other areas may use different radio channels, other Taggle generations, or encrypted messages.

## Quick check

1. [ ] Search your council or water utility's website for **"smart water meter"**, **"digital meter"** or **"Taggle"**.
2. [ ] Look at your water bill or online portal. Hourly usage graphs or leak alerts are useful clues. They don't prove it's Taggle, though. Other brands and mobile-network meters offer these too.
3. [ ] Open your meter box and look for a Taggle label ([how to do it safely](Finding-Your-Meter)).
4. [ ] If you're unsure, phone your council and ask whether **your property** has a Taggle transmitter.

Before buying, confirm Taggle at **your property** and check the label for **NB-IoT**. A portal or a matching appearance is not proof. After installation, a reception test must establish whether your own configured transmitter supplies usable pulses; the scan checks decoded messages near the supported channel, not all Taggle frequencies.

## Reported working

| Council | State | Transmitter | Result |
| --- | --- | --- | --- |
| Gladstone Regional Council | QLD | White cylindrical, cable-connected Taggle tag; no model number on the label | **Working**: 18-byte clear frames, hourly, 922.2 MHz centre, RTL-SDR Blog V4. Exactly **one** unit tested. |

The confirmed report used receiver **0.2.1**: cable-connected tube, **18-byte clear** frames, usage worked, **RTL-SDR Blog V4**, maintainer test (**1 report**). The [generated compatibility table](https://github.com/Spicynostalgia/ha-taggle/blob/main/docs/COMPATIBILITY.md) keeps the full report fields and badge count.

This is one field report. It doesn't confirm every meter in Gladstone, or anywhere else. **Please [report your result](Reporting-Compatibility)**, whether it worked or not.

## Publicly announced deployments

Taggle has said it works with [over 45 councils and water utilities](https://taggle.com/case-studies/), and [75 across Australia in a 2025 announcement](https://taggle.com/taggle-announces-plan-to-expand-to-new-zealand/). It doesn't publish a full list.

The table below lists public announcements only. It is **not complete**. Some entries are pilots, partial rollouts or older plans, and rollouts change over time. Being on this list **does not mean ha-taggle works there**.

| Council / utility | State | Public source |
| --- | --- | --- |
| Gladstone Regional Council | QLD | [Inside Water: staged rollout](https://insidewater.com.au/smart-water-metering-gladstone-taggle/) |
| Mackay Regional Council (meters since 2013) | QLD | [ITnews: smart water agreement](https://www.itnews.com.au/news/mackay-council-signs-multi-million-dollar-smart-water-app-deal-536652) |
| Logan City Council / Logan Water (selected areas, including Bannockburn) | QLD | **Source needs confirmation** for this entry; [Taggle case-studies archive](https://taggle.com/category/case-studies/) |
| Southern Downs Regional Council (Warwick, Stanthorpe) | QLD | [Taggle: staged installations](https://taggle.com/smart-water-meters-saving-dollars-and-drops-in-southern-downs/) |
| Douglas Shire Council | QLD | [Council Magazine: rollout announcement](https://councilmagazine.com.au/douglas-shire-council-makes-the-switch-to-smart-water-metering/) |
| Longreach Regional Council | QLD | [Taggle: community rollout](https://taggle.com/community-embraces-water-security-in-longreach/) |
| Central Highlands Regional Council (pilot reported 2024; **Taggle involvement unconfirmed**) | QLD | [Council: Capella installation, April 2024](https://chrc.qld.gov.au/council/news/capella-set-to-welcome-smart-water-meter-technology/). Confirms smart meters but doesn't name Taggle; the [supplied Inside Water overview](https://insidewater.com.au/saving-gigalitres-of-water-with-smart-water/) does not identify this pilot. Confirmation needed. |
| Cassowary Coast Regional Council (reported installing) | QLD | [Inside Water: Queensland councils, 2022](https://insidewater.com.au/queensland-councils-saving-water-with-smart-meters/) |
| Flinders Shire Council (reported installing) | QLD | [Inside Water: Queensland councils, 2022](https://insidewater.com.au/queensland-councils-saving-water-with-smart-meters/) |
| Richmond Shire Council (reported installing) | QLD | [Inside Water: Queensland councils, 2022](https://insidewater.com.au/queensland-councils-saving-water-with-smart-meters/) |
| Townsville City Council | QLD | [Taggle: smart water overview](https://taggle.com/saving-gigalitres-a-year-with-smart-water/) |
| Hinchinbrook Shire Council | QLD | [Inside Water: reduced leak duration](https://insidewater.com.au/taggle-smart-water-meters-reduced-leak-duration/) |
| Isaac Regional Council | QLD | [Council: meter replacement notice](https://www.isaac.qld.gov.au/Your-Council/News-and-media/Latest-News/Water-Meter-Replacement-Program-20APRIL2026) |
| Tamworth Regional Council (about 23,000 meters; completed 2024; includes satellite installations) | NSW | [Taggle: completed project](https://taggle.com/tamworth-embraces-saving-water-with-taggle/) |
| Dubbo Regional Council | NSW | [Daily Liberal: 2020 tender](https://www.dailyliberal.com.au/story/6597478/dubbo-council-awards-tender-for-compulsory-rollout-of-smart-meters/); [Council: December 2025 meeting outcomes](https://www.dubbo.nsw.gov.au/news-and-media/news-and-resources/council-news/2025/outcomes-from-the-december-2025-ordinary-council-meeting) |
| Armidale Regional Council | NSW | [Rollout decision, published on Taggle's site](https://taggle.com/armidale-regional-council-to-roll-out-smart-water-meters/). The article itself doesn't name the supplier. |
| Queanbeyan-Palerang Regional Council | NSW | [Taggle: rollout announcement](https://taggle.com/securing-water-for-growing-population-in-queanbeyan-palerang-regional-council/) |
| Narromine Shire Council | NSW | [Taggle: smart metering and district monitoring](https://taggle.com/transforming-regional-water-management-with-dmas/) |
| Narrabri Shire Council | NSW | **Source needs confirmation** for this entry; [Taggle case-studies archive](https://taggle.com/category/case-studies/) |
| Lithgow City Council | NSW | [2LT: smart water announcement](https://www.2lt.com.au/smart-water-meters-to-save-lithgow-council-1-million-a-year) |
| Mid-Western Regional Council | NSW | [Council: smart metering report (PDF)](https://www.midwestern.nsw.gov.au/files/assets/public/v/1/council-meetings/2021/13.-3-november-2021/report-council-meeting-3-november-2021-10.3-exemption-from-tender-smart-water-metering-software-data-storage.pdf) |
| Gunnedah Shire Council | NSW | [Taggle: automatic meters](https://taggle.com.au/gunnedah-shire-council-automatic-meters/) |
| Leeton Shire Council | NSW | [Council: Taggle project](https://www.leeton.nsw.gov.au/Council-Services/Water-and-Wastewater/Smart-Water-Meters); [Utility Magazine: rollout and portal](https://utilitymagazine.com.au/smart-water-meters-and-customer-portals-provide-council-community-and-environmental-benefits/) |
| Orange City Council | NSW | [Taggle: smart water overview](https://taggle.com/saving-gigalitres-a-year-with-smart-water/) |
| Bathurst Regional Council | NSW | [Taggle: smart water overview](https://taggle.com/saving-gigalitres-a-year-with-smart-water/) |
| Moree Plains Shire Council | NSW | [Council: rollout notice](https://www.mpsc.nsw.gov.au/media-releases/955-roll-out-of-smart-water-meters-starting-june-2020) |
| Glen Innes Severn Council | NSW | [Council: meter replacement program](https://www.gisc.nsw.gov.au/Infrastructure-Services/Water-Services/Water-Meter-Replacement-Program) |
| Goldenfields Water | NSW | [Utility: contracts register (PDF)](https://www.gwcc.nsw.gov.au/files/assets/public/v/1/document-resources/about-us/community/new-folder/contracts-register-class-1-internet-version-18052026.pdf) |
| GWMWater (Grampians Wimmera Mallee Water) | VIC | [Taggle: rural meter replacement program](https://taggle.com/gwmwater-are-preparing-for-round-two/) |
| Nhulunbuy Corporation | NT | [Corporation: 2022 rollout and FAQ](https://ncl.net.au/our-community/news/2022/roll-out-taggle-systems-smart-metering-solution-and-faq) |
| New Zealand expansion (no council named) | NZ | [Taggle: expansion plans, 2025](https://taggle.com/taggle-announces-plan-to-expand-to-new-zealand/) |

Taggle's [NB-IoT deployment update](https://www.linkedin.com/posts/taggle-systems-pty-ltd_nbiot-watermanagement-smartwater-activity-7434818766124900352-GKTY) names Armidale, Longreach, Yass and Queanbeyan-Palerang among councils using NB-IoT. **Those NB-IoT meters cannot be received by the 922 MHz SDR.** This does not establish which radio every meter in those areas uses; check your own transmitter label.

The full table of public announcements now lives here. Please send corrections through an [issue](https://github.com/Spicynostalgia/ha-taggle/issues) or [PR](https://github.com/Spicynostalgia/ha-taggle/pulls). See [Tested hardware](Tested-Hardware) for the single confirmed transmitter and the November 2026 VM test.

## Why might it not work in a "Taggle area"?

- **Different channel.** Taggle's [V200HT datasheet](https://taggle.com/wp-content/uploads/2023/05/Datasheet-Honeywell-V200HT-V4.pdf) allows 915–928 MHz **or** 928–933 MHz. ha-taggle listens near 922 MHz only. It doesn't sweep every channel.
- **Encryption.** Taggle's [SP3C datasheet](https://taggle.com/wp-content/uploads/2025/12/Datasheet-SP3C-002.pdf) says its transmissions use AES-128 encryption. ha-taggle can see an encrypted meter's ID and signal strength, but **not its usage**, and it won't try to decrypt it.
- **Mobile-network (NB-IoT) meters.** Some newer Taggle products use NB-IoT, a mobile-phone-network radio. Taggle's [product list](https://taggle.com/products/) includes NB-IoT versions such as the Q400, EDMI WP20 and NB3D. ha-taggle can't receive these at all.

### Encryption research notes (November 2026)

[Central Coast Council NSW’s MyWater page](https://www.centralcoast.nsw.gov.au/mywater-smart-water-meters) says the meter data is **“transmitted as an encrypted radio signal”** — **quoted from a search excerpt; page blocked automated access**. This describes that program, not every Taggle installation.

Taggle’s [Telemetry Devices page](https://taggle.com/telemetry-devices/) says the **Parakeet “includes AES encryption”**. For these encrypted deployments, expect **IDs only** (plus signal diagnostics) if ha-taggle can receive a supported frame; usage is unavailable. These statements do not establish channel or frame compatibility, so even ID reception is not guaranteed.

> [!TIP]
> Find your meter first, then buy hardware. If your label says NB-IoT, save your money.

## Further reading

- [Taggle: case studies](https://taggle.com/case-studies/)
- [Taggle: products](https://taggle.com/products/)
- [Taggle V200HT datasheet (PDF)](https://taggle.com/wp-content/uploads/2023/05/Datasheet-Honeywell-V200HT-V4.pdf)
- [Taggle SP3C datasheet (PDF)](https://taggle.com/wp-content/uploads/2025/12/Datasheet-SP3C-002.pdf)
- [Reporting compatibility](Reporting-Compatibility): add your council
