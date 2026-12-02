# Algal Air-Quality Biosensor: an open, low-cost prototype

**Status:** concept and prototype design. No hardware has been built and no measurements exist yet.
**Author:** Miljenka Ćurković (Špajza Liminal Institute, Zagreb) · ORCID [0009-0000-8662-0515](https://orcid.org/0009-0000-8662-0515)
**Licence:** code under [PolyForm Noncommercial 1.0.0](LICENSE); documentation and hardware designs under [CC BY-NC-SA 4.0](LICENSE-docs). Commercial use requires a separate licence from the author: miljenkacurkovic@gmail.com

---

## The idea

Living microalgae react to polluted air. When harmful gases or particles dissolve into the water they live in, their photosynthesis comes under stress, and the way their chlorophyll glows under blue light changes.

This project aims to build a **cheap, open device** that bubbles outdoor air through a small culture of the green alga *Chlorella*, measures that glow, and compares it with an identical culture breathing filtered air. The difference between the two is a **biological signal of how toxic the air is to living cells**, a measure that complements, but does not replace, chemical sensors.

## Why

- Official air-quality stations measure individual pollutants accurately, but they are few, expensive and far from many neighbourhoods.
- Cheap chemical sensors tell you *how much* of a gas is present, not *how harmful* the mix is to living things.
- Algae and lichens have been used as indicators of air quality for decades, and algal biosensors for airborne toxic compounds exist in research (see Related work). What is still missing is an **open, low-cost, networked version** that citizens, schools and neighbourhood groups can build and run themselves.

## How it works

```
outdoor air ──► pump ──► culture chamber A (Chlorella) ──► fluorescence reading A
                 │
                 └──► filter (HEPA + activated carbon) ──► culture chamber B (control) ──► fluorescence reading B

signal = change in A relative to B, over time
```

1. **Two identical chambers** with the same *Chlorella* culture, light and temperature.
2. **Chamber A** receives outdoor air; **chamber B** receives the same air after filtering.
3. A **blue LED** (about 450–470 nm) excites the chlorophyll; a **photodiode behind a red long-pass filter** (about 680 nm) measures the emitted fluorescence.
4. Readings are taken at regular intervals. A sustained drop or shift in chamber A, not seen in chamber B, indicates stress caused by the air.
5. The control chamber is essential: it separates the effect of the air from changes caused by temperature, light, nutrients or the ageing of the culture.

## Hardware (first draft)

| Part | Purpose |
| --- | --- |
| ESP32 microcontroller | Reads sensors, controls LEDs, sends data over Wi-Fi |
| 2 small transparent chambers | *Chlorella* cultures A and B |
| Aquarium air pump + flow splitter | Delivers air to both chambers |
| HEPA + activated-carbon filter | Cleans air for control chamber B |
| Blue LEDs (450–470 nm) | Fluorescence excitation |
| Photodiodes with red long-pass filters | Fluorescence detection |
| White or warm LED panel on a timer | Growth light |
| Temperature sensor (e.g. DS18B20) | Logs temperature for both chambers |
| Optional: cheap gas / PM sensor | Side-by-side comparison with chemical readings |

The fluorescence measured this way is a **relative** signal. Laboratory instruments (PAM fluorometers) measure photosynthetic efficiency more precisely; this prototype trades precision for low cost and openness.

## Software

The monitoring skeleton in [`monitor.py`](monitor.py) (Python, using `numpy` and `pandas`) is the starting point:

- sensor classes with a hardware interface (`read_raw_value`) ready for real readings;
- thresholds and alerts;
- trend analysis over time;
- local storage in SQLite.

Run the simulated demo with `python monitor.py`. All sensors are currently simulated.

To be added:

- the A/B differential calculation and baseline correction;
- ESP32 firmware to send readings;
- comparison with public air-quality data for calibration.

## Calibration and validation

- Place the device next to an official monitoring station (in Zagreb, for example, a station of the national air-quality network) and compare its signal with measured NO₂, SO₂, O₃ and PM values over weeks.
- Run controlled tests with known clean and polluted air where possible.
- Report what the device responds to, and what it does not.

## Limitations

- Algae respond to the **overall toxicity** of what dissolves into their water, not to one specific pollutant. The device cannot say *which* pollutant is present.
- Responses are slow (hours rather than minutes) and depend on how well gases dissolve in water.
- Cultures need care: nutrients, light, temperature, and periodic renewal.
- Temperature and light changes can mimic pollution effects, which is why the control chamber is required.
- This is a citizen-science and research prototype, **not** a certified or regulatory air-quality monitor.

## Roadmap

1. **Bench test:** one chamber, LED and photodiode; confirm that fluorescence is stable under clean air.
2. **A/B setup:** two chambers, filtered control; test day-to-day drift.
3. **Outdoor pilot:** run next to an official station; compare signals.
4. **Open release:** wiring diagrams, firmware, assembly guide and data.

## Related work

- Algal biosensor for rapid detection of volatile toxic compounds: [record](https://bvbvf1.bib-bvb.de/vufind/PrimoRecord/cdi_proquest_miscellaneous_18886519)
- Biotoxicity of water-soluble species in PM2.5 assessed with *Chlorella*: [record](https://agris.fao.org/search/ar/records/65de15fd4c5aef494fd9c94c)
- Algal biofilms on tree bark to monitor airborne pollutants: [record](https://agris.fao.org/search/en/records/65df2fcb4c5aef494fe0938c)
- Contaminant-induced changes in chlorophyll fluorescence in an algal array: [PMC5872063](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5872063/)
- Early patent on biological air-quality monitoring: [US 4092221](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4092221)
- Lichens as long-established bioindicators of air quality (lichen biomonitoring is standardised in Europe)

## Repository structure

- `README.md`: this document
- `monitor.py`: monitoring skeleton (simulated sensors)
- `LICENSE`, `LICENSE-docs`: licences
- `archive/`: the earlier QBioSys experiment (2025), kept for the record

## Contributing

Ideas, critique and hardware experience are welcome, especially from people working in phycology, environmental monitoring or open hardware. Please open an issue.

## AI contribution

This README was drafted with Claude (Anthropic), with review by Sol (GPT, OpenAI), under the author's direction. The author is responsible for the content.
