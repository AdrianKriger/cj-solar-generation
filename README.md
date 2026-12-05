## cj-solar-generation (`EnergySolar`)

A CityJSON 2.0 extension for representing solar photovoltaic (PV) and solar thermal installations.

### Scope & Future Space

* **Current scope (`v0.1.0`):** Solar installations modeled as `BuildingInstallation` objects linked to parent `Building` objects.
* **Future extensions:** Building-integrated photovoltaics (BIPV) embedded directly in building surfaces (façades, windows, roofs) and solar installations integrated into transport infrastructure (e.g., roads).

### Attributes (`BuildingInstallation`)

* **Classification:** `+solar-generatorSource`, `+solar-generatorMethod`, `+solar-generatorType`
* **Source & mounting details:** `+solar-outputElectricity`, `+solar-outputHeat`, `+solar-outputHotWater`, `+solar-tracking`, `+solar-location`
* **Physical & capacity measures:** `+solar-ratedCapacity`, `+solar-area` — using `Solar-Measure` (`{ "+solar-value": number, "+solar-uom": string }`)
* **Orientation:** `+solar-azimuth` (`0`–`360` deg clockwise from North), `+solar-inclination` (`0`–`90` deg from horizontal)