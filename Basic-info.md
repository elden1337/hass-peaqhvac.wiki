
### Heating

_Peaqhvac determines the current curve offset by looking at a multitude of factors:_

- **Price-curve:** The price curve is determined by the deviation from the mean value of known prices. `+- 10 steps`. If no prices are known baset offset is always `0`.
- **Single hour peak**: If the curve detects a single peak hour (or multiple) that are considerably higher than it's neighbors (a sharp peak rather than a flat top), the suggested peak for that hour will be `-10` to try and completely shut down heating and rely on the built up warmth in the house. There are also a few other factors for this such as current temperature, but in general this can occur for one hour at a time.
- **Temp offset:** tba
- **Temp extremas:** tba
- **Temp trend:** The indoor temp is measured by your sensor(s) and the trend will predict at what rate (°C/hour) it is changing. The predicted new temp will then be measured against your set temp to either add or deduct from the suggested curve.
- **Weather prognosis** _(optional)_**:** tba
- **Hvac mode:** The mode you've chosen for Hvac `[Normal, Eco, Away]` tells the algorithm at what deviations from the set temperature it should start adding or deducting from the offset. For instance, Normal will allow a temp `0.5` over set temp before doing anything, but only `-0.2` before starting to add to offset.
- **Hvac tolerance:** The tolerance caps the processed tolerance at a max/min `[steps]` from `0`. Ie, tolerance `2` will generally not allow more than `+/-2 steps`, unless certain edge cases are met.

The basic takeaway from this is that while Peaqhvac follows the price curves set, that's just one of many factors that go into setting the temperature. The goal for peaqhvac is to combine a temp as close (and even) to your desired temp, while acting to lower the cost based on price curve and peak-shaving factors.
Another obvious takeaway from this is that no matter the setup, Peaqhvac will let the heatpump and your curve there decide how much to heat. This means that even if the price is higher at hour x than y, the pump may run if the settings in it requires heat.

##### Best practice setup
Find a heating curve which works in your house at offset 0.

### Water

_tba_

- **Price-curve:** tba
- **Demand:** tba
- **DemandHours / NonHours** _(beta)_**:** tba

### Ventilation

_Peaqhvac will in some cases manipulate your ventilation. The following cases may occur and is no error_

- **Very low DM** - In order to avoid usage of the aux electric cartridge as much as possible, a ventilation boost will occur if the DM (degree minutes) drop below xxx and the outdoor temperature is more than -10C. When this happens, the compressor gets more air and can work on a higher frequency to battle the heating demand longer without aux cartridge. _This is not a setting but default as per 2023-10-25_
- **Very low DM** - tba _This is not a setting but default as per 2023-10-25_
- **Very low DM** - tba _This is not a setting but default as per 2023-10-25_

