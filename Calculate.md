_Note: these notes are incomplete! If you'd like to contribute, shoot us an email at michael.donatti@gmail.com and aurimasmb@gmail.com_

Accurately calculating the carbon footprint you wish to offset is vital and challenging. For the most part, you can trust the calculators built into the [providers](Offset). This page is for those interested in learning more about how carbon footprints are calculated, especially for flights.

[Carbonfootprint.com](http://www.carbonfootprint.com/calculatorfaqs.html) has a decent explanation. The baseline emissions for a flight are calculated based on the type of flight/plane and the distance traveled. An 8% bump is added to account for planes not often taking the most direct route (avoiding international airspace, etc.). The calculation for your personal share of that flight is based on the seat you have (First or Economy) and average plane occupancy numbers. Sometimes, a factor of 1.9 is used to account for Radiative Forcing (basically, high altitude emissions are more powerful than low-altitude ones). This factor comes from Defra.

The UK government has provided [standard guidance for calculating emissions](https://www.gov.uk/government/collections/government-conversion-factors-for-company-reporting) associated with various activities. 

## Online Calculators

Many websites exist to help you calculate your carbon footprint, which you can then partially or fully offset. Most of our recommended [providers](Offset) also have calculators built in.




| Calculator        | Emissions Types | Notes | Methodology  |  
|-------------------|----------------------|-------------|---|
| [Climate Care](https://climatecare.org/calculator/)      |     Flight, Car, Domestic Energy Use, Event   | Nice calculator. You can easily see your total carbon emissions on the basket page. |  [Methodology](http://climatecare.org/calculator-methodology/) |   
| [BP Target Neutral](https://www.bptargetneutral.com/uk/calculate/cart#) |   Flight, Car, Coach Train, Tube, Tonnes    | Slightly annoyingly doesn't show a total CO2 emissions for all journeys. However, you can easily back-calculate this from the price of CO2 offsets provided. | [Methodology](https://www.bptargetneutral.com/uk/calculate/bundles/offset/pdf/uk/BP-Target-Neutral_Online-Calculator-Transport-Emissions-Methodology-Statement_April2017.pdf) |   
| [Carbon Footprint](http://www.carbonfootprint.com/calculator.aspx) |  Flights, Car, Motorcycle, Various Public Transport, Domestic Energy Use, Embodied Energy of Common Products  |   Annoyingly only allows 3 flight legs. Results don't show individual flights or other itemized contributions. Not recommended.  | Various Sources (Listed on Calculator page.) Not clear how values are chosen for each calculation, because no detailed methodology provided.   |   
| [ICOA](https://www.icao.int/environmental-protection/CarbonOffset/Pages/default.aspx)   | Flights | Annoyingly doesn't allow you to change the origin airport on flights after the first leg has been added. | [Methodology](https://www.icao.int/environmental-protection/CarbonOffset/Documents/Methodology_ICAO_Carbon_Calculator_v9_2016.pdf) |  
| [Climate Neutral Now](http://climateneutralnow.org/Pages/calculator.aspx)       |Various Transport, Household Waste, Domestic Energy| Generally just a really crappy design. Wouldn't trust this. | Various sources listed. No detailed methodology. |
| [MyClimate](https://co2.myclimate.org/en/offset_further_emissions)    | Flights, Various Transport, Domestic Energy,  | Seems fine for flights at least. You have to click through to add things to basket before you can see totals.  |  [Methodology](http://www.myclimate.org/fileadmin/myc/files_myc_perf/12_flight_calculator_documentation_EN.pdf) | [Methodology](http://www.myclimate.org/fileadmin/myc/files_myc_perf/12_flight_calculator_documentation_EN.pdf) | 
|  [CarbonBalanced.Org](http://www.carbonbalanced.org/calculator/flights.asp)    |  Flights, Various Transport, Domestic Energy, Tonnes | Seems fine.   | Uses [UK Gov Standard Guidance](https://www.gov.uk/government/collections/government-conversion-factors-for-company-reporting)  |   

## Discussion

All current publicly accessible carbon footprint web calculators seem to suffer from one or more of the following problems:
* Are created by a company with vested interest in users purchasing more carbon offsets.
* Use annoying captive interfaces.
* Don't output data in machine-readable + human-readable format (i.e. JSON) which could be manipulated by other tools.
* Sometimes don't provide clear sources for values used. 
* Aren't open-source.

Auri would love to find an open-source tool which sources standard government data and allows for simple machine and human interfacing with this data and established calculation methods. 

If no such tool yet exists, would be nice if someone made one.

## Further Reading

http://www.co2list.info/topics/calculators

https://www.scu.edu/ethics/focus-areas/more/environmental-ethics/carbon-footprint-calculator/create_calc/

UK Government Standard for Reporting Emissions for Businesses: https://www.gov.uk/government/publications/environmental-reporting-guidelines-including-mandatory-greenhouse-gas-emissions-reporting-guidance

http://www.open.edu/openlearncreate/mod/oucontent/view.php?id=22692&printable=1

Track Real-time carbon emissions of UK power grid: http://www.gridcarbon.uk/