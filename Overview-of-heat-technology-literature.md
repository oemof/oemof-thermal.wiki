# General questions

If the goal is to compare technologies some characteristics might be omitted if they are the same for all technologies..

TODOS: build "kind of modelling categories" grouped by technology e.g. "constant efficiency, varying efficiency, ..." if literature review is finished!

## Non-linear fuel consumption (=costs)

| Source | Comments |
| --- | --- |
| [11](#l11) | Literature survey shows approaches of piecewise linear (PWL) formulations for different power plants |
| [4](#l4) | MILP compromise between accuracy and runtime. A constant fuel block occurs if the unit is turned on to minimum load and a linear part increases fuel consumption between min and max load: "Eine elegante Methode unterteilt den Brennstoffeinsatz in einen leistungsunabhängigen Grundumsatz und einen leistungsbezogenen Anteil /IFE 03 05/. Bei steigender Leistung schwindet der spezifische Einfluss des Grundumsatzes" |

## Minimum up- and downtimes

| Source | Comments |
| --- | --- |
| [21](#l21) | "As transient operational conditions are critical for short operating periods, and technical considerations suggest for real-world operation to minimise the number of unit starts and stops, a constraint is furthermore introduced by which a unit (excluding boiler and thermal storages) is only allowed to operate at full capacity or not at all within each hour of operation. Under this constraint it is assumed that the use of steady-state operational parameters, such as constant conversion efficiencies, is reasonable." |
| [4](#l4) | Shows general formulation for different plant types |

## Load gradients

| Source | Comments |
| --- | --- |
| [2](#l2) | General formulation and assumptions for extraction and back-pressure turbines |
| [4](#l4) | Shows general formulation for different plant types |

# Heat load

## District heating networks

### Literature on formulations

#### Simple load time series

| Source | Comments |
| --- | --- |
| [1](#l1) | "Due to the dependency of the feed flow temperature on the ambient temperature and the implementation of a complete forecast for the ambient temperature, the temperature in the district heating network for every time interval is calculated during pre-processing for the entire planning period and thus is a parameter." |
| [2](#l2) | Foundation of [1](#l1) that has been published in *Energy*. Far more detailed but only available in German. "Die Zeitreihen der Strompreise bestehen aus historischen Daten des Day-Ahead-Spotmarkts der Leipziger Strombörse EEX, während die Wärmenachfrage aus dem skalierten synthetischen Lastgang des Berliner Fernwärmenetzes der Vattenfall Europe Wärme AG und der Wahl einer maximal auftretenden Wärmelast von 600 MW und einer Jahreswärmearbeit von 1.674 GWh zusammengesetzt wurde. Mit Hilfe von Durchschnittswerten der Außentemperatur und einer typischen Heizkurve, die ab einer Außentemperatur von unter 12 °C eine Vorlauftemperatur von 120 °C, bei einer Außentemperatur von über 12 °C eine Vorlauftemperatur von 80 °C vorsieht und dazwischen linear verläuft, wird die Vorlauftemperatur für jeden Zeitschritt berechnet. Hierbei ist darauf zu achten, dass die Wärmelast und die aus Heizkurve und Außentemperatur resultierende Vorlauftemperatur im Hinblick auf Gl. 7 aufeinander abgestimmt sind."|
| [3](#l3) | Not explained in detail but load directly related to the ambient temperature | 
| [4](#l4) | Simple forecasting approach by including the ambient temperature and a "residual" social component
| [9](#l9) | Classical thermal balance and load from simple forecasting approach |
| [8](#l8) | "Die im Fernwärmenetz erforderliche Vorlauftemperatur ist abhängig von der Umgebungstemperatur". Vorlauf und Rücklauftemperatur sind bekannt und somit kann durch das Delta zusammen mit c_p und dem Sollwärmebedarf der benötigte Massenstrom berechnet werden. |

#### Component based

| Source | Comments |
| --- | --- |
| [7](#l7) | "The district heating pipelines are modeled by mass balances for each node [...] and by diameter  restrictions." |

### Representation within oemof

# Heat storage

## Water heat storages

### Literature on formulations

#### Pressureless with constant feed flow and return temperature

| Source | Comments |
| --- | --- |
| [1](#l1) | 110 °C max. temperature with additional boilers if the feed flow temperature needs to be higher |
| [2](#l2) | To be evaluated! |
| [3](#l3) | Very simple and possibly not correct since the capacity is given through a heat storage volume V in MWh/h. It would normally refer to an amount of energy and this would imply that the heat exchangers can (un)fill the storage in one timestep. Is this realistic? |
| [9](#l9) | Classical storage balance including losses per time increment |
| [8](#l8) | Storage balance with mass flows and temperatures, filling level depending losses per time increment. Approach is based on the feed mass flow but could be transferred to an exergetic approach. |
| [7](#l8) | Modelling based on [8](#l8) |
| [18](#l18) | Simple "generic" storage equation as in [4](#l4) that is often used for electrical storages |
| [21](#l21) | "Sh is equal to the storage content in the previous time interval minus the storage loss Slh plus net production to the storage where the empty storage loss rate sleh is added to the differential storage loss rate sldh multiplied by the filled share of the storage. The differential storage loss rate is the full storage loss rate minus the empty storage loss rate." |
| [16](#l16) | Simple balance: "The heat content of the accumulator is restricted up by the capacity of the accumulator and down by a limit that is applied for safety reasons (23). Furthermore there is an upper limit of the heat that flows into and out of the accumulator (24)." |
| [23](#l23) | Simple balance as in [16](#l16) |

### Representation within oemof

# Peak load

## Boilers

| Source | Comments |
| --- | --- |
| [3](#l3) | Simple approach Q_boiler=Q_fuel/eta_boiler with an operating range based on binary operational variables |
| [9](#l9) | Only load range without efficiency |
| [10](#l10) | Load range with linear fuel consumption |
| [7](#l7) | "The boiler is modeled by a constant thermal efficiency of 95%, coupling heat output and fuel consumption, and an  upper load limit to be optimized." |
| [15](#l15) | Detailed modelling based on mass flows with non-linear piecewise approximated fuel consumption |
| [16](#l16) | Simple approach Q_boiler=Q_fuel/eta_boiler with an operating range based on binary operational variables |
| [23](#l23) | Simple approach as in [16](#l16) |

### Literature on formulations

### Representation within oemof

# Power to heat

## Heating rods

According to different people I have talked to, (electrical) heating rods can be represented like peak load boilers with a constant efficiency and an optional load range. 

### Literature on formulations

Not literature found! It might be interesting to get some characteristics from the Stadtwerke Flensburg or other industry partners and have a look at it. This might add some value to publications if it differs from the simple approach described above.

### Representation within oemof

## Heat pumps

### Literature on formulations

| Source | Comments |
| --- | --- |
| [19](#l19) | Via COP as presented in [20](#l20): "The working domains of a model of a compression heat pump using different fluids and a model of a compression-absorption heat pump using water-ammonia mixtures are defined, plotted and discussed. These domains are defined by means of limiting values for their electrical coefficient of performance, volumetric heating capacity, and low and high pressure." |
| [22](#l22) | "Um den benötigten Strombedarf der Wärmepumpen vorhersagen zu können, muss die Leistungszahl bestimmt werden, mit der Strom in Wärme umgewandelt wird. Da die Leistungszahl abhängig von der variablen Wärmequellen- und Wärmesenkentemperatur ist, wird diese zunächst für jede Stunde des Jahres berechnet. Verschiedene Wärmequellen können im Modell durch Vorgabe des jeweiligen Temperaturverlaufs berücksichtigt werden. Zudem können die Wärmepumpen monovalent oder monoenergetisch, d.h. mit Heizungsunterstützung durch den selben Energieträger, betrieben werden." |
| [21](#l21) | Pre-calculated COP: "The fuel-to-energy conversion factors in Eq. (3) will use the HP unit’s COP." |
| [16](#l16) | Pre-calculated COP and min/max Q_out using binary variables |
| [24](#l24) | MILP representation with performance curves approximated using piecewise linear functions |
| [25](#l25) | Constant COP that is varied in calculation. Paper is not focused on optimization but on a general modelling approach for heat pumps in combination with CHP systems. "For the sake of simplicity, it is assumed that the EHP COP is independent of a Q , although in general it might change in dependence on the energy input according to off-design characteristics relevant to the specific machine [32]. However, this approximation does not affect the general validity of the models developed above, and more detailed studies could be run for specific cases." |
| [26](#l26) | Pre-calculated vs constant COP (to be discussed if this is formally correct). Result: "No significant impact was found when comparing fixed and varying operation characteristics of the HP." Approach: "We have further developed a more detailed description of heat pumps in the Balmorel model that capture the variation in COP over time. Equations (1) and (2) present the fuel consumption rate equations utilised in Balmorel. The addition to the standard Balmorel model, is that we use generation efficiencies, h , that depend on the network and ambient temperatures and thus vary over time, h g,t ." |

### Representation within oemof

# Combined heat and power plants

## Combined cycle technologies

### Literature on formulations

| Source | Comments |
| --- | --- |
| [13](#l13) | "There are situations where the convexity of a power plant cannot be assumed. If the marginal efficiency of the power plant is an increasing function of p or q, this results in a non-convex characteristic. It is also possible that the operating area in the (p, q) plane is non-convex. These situations are common with advanced production techniques, such as in backpressure plants with condensing and auxiliary cooling options, in gas turbines, and in combined gas and steam cycles." |
| [14](#l14) | Generic modelling approach with operational PQ-region for steam power plants (back-pressure and extraction) and combined cycle power plants based on a few plant characteristics. Comparison to dynamic modelling and discussion of shortcomings. Detailed explanation for different plant setups! |

### Representation within oemof

## Back-pressure turbines

### Literature on formulations

| Source | Comments |
| --- | --- |
| [2](#l2) | Detailed and specific description. Only available in German. |
| [3](#l3) | Via fixed power a to heat ratio with fuel dependend operational costs P_t * C_fuel and costs at P_min if turned on |
| [4](#l4) | Via fixed power a to heat ratio with fuel dependend operational costs P_t * C_fuel and costs at P_min if turned on |
| [8](#l8) | Via fixed power a to heat ratio with costs linearly depending on the power and heat production |
| [14](#l14) | Generic modelling approach with operational PQ-region for steam power plants (back-pressure and extraction) and combined cycle power plants based on a few plant characteristics. Comparison to dynamic modelling and discussion of shortcomings. Detailed explanation for different plant setups! |
| [15](#l15) | Detailed modelling based on mass flows with non-linear piecewise approximated fuel consumption |
| [16](#l16) | Operational one segment PQ-region |
| [19](#l19) | Operational one segment PQ-region: "With this type of formulation, it is possible to include more than one unit type using in the same set of equations. In the case of a back-pressure CHP-plant, b can be fixed to 0. Similar, in the case of a separate electricity production plant, the electricity efficiency and total efficiency are equal, while b is fixed to 0." |

### Representation within oemof

## Extraction turbines

### Literature on formulations

| Source | Comments |
| --- | --- |
| [1](#l1) | Operational one segment PQ-region |
| [2](#l2) | Operational one segment PQ-region. Only available in German. |
| [3](#l3) | Operational one segment PQ-region |
| [11](#l11) | Operational one segment PQ-region as in [1](#l1) and [2](#l2) and two segment PQ-region: "[...] it is mentioned that the irregular quadrilateral shape is suitable for modeling any cogeneration system, and the most appropriate for gas turbine systems. Also, it is indicated that the feasible two-segment model does not offer considerable advantages compared to the feasible simple one." Additional approach with PQ-region based on min/max power to heat ratio. |
| [12](#l12) | Operational PQ-region as in [1](#l1),[2](#l2) and [11](#l11). |
| [14](#l14) | Generic modelling approach with operational PQ-region for steam power plants (back-pressure and extraction) and combined cycle power plants based on a few plant characteristics. Comparison to dynamic modelling and discussion of shortcomings. Detailed explanation for different plant setups! |
| [15](#l15) | Detailed modelling based on mass flows with non-linear piecewise approximated fuel consumption |
| [16](#l16) | Operational one segment PQ-region |
| [17](#l17) | Similar as back-pressure turbines via PQ-region |
| [19](#l19) | Operational one segment PQ-region: "With this type of formulation, it is possible to include more than one unit type using in the same set of equations. In the case of a back-pressure CHP-plant, b can be fixed to 0. Similar, in the case of a separate electricity production plant, the electricity efficiency and total efficiency are equal, while b is fixed to 0." |


### Representation within oemof

## Motoric combined heat and power plants

### Literature on formulations

| Source | Comments |
| --- | --- |
| [5](#l5) | Simple approach with a semi-continous power variable (P_el=P_min*y+P_part) and a similar formulation for the linear fuel consumption/costs (one segment linearisation) and a fixed heat-to-power ratio |
| [9](#l9) | Fixed heat-to-power ratio and load range |
| [7](#l7) | Fixed heat-to-power ratio and load range |
| [11](#l11) | Operational one segment PQ-region as in [1](#l1) and [2](#l2) and two segment PQ-region: "[...] it is mentioned that the irregular quadrilateral shape is suitable for modeling any cogeneration system, and the most appropriate for gas turbine systems. Also, it is indicated that the feasible two-segment model does not offer considerable advantages compared to the feasible simple one." Additional approach with PQ-region based on min/max power to heat ratio. |
| [12](#l12) | Operational one segment PQ-region as in [1](#l1),[2](#l2) and [11](#l11). |
| [16](#l16) | Operational one segment PQ-region |

### Representation within oemof

## Gas turbines (stand-alone)

### Literature on formulations

| Source | Comments |
| --- | --- |
| [3](#l3) | Via power a to heat ration with fuel dependend operational costs P_t * C_fuel and costs at P_min if turned on |
| [11](#l11) | Operational one segment PQ-region as in [1](#l1) and [2](#l2) and two segment PQ-region: "[...] it is mentioned that the irregular quadrilateral shape is suitable for modeling any cogeneration system, and the most appropriate for gas turbine systems. Also, it is indicated that the feasible two-segment model does not offer considerable advantages compared to the feasible simple one." Additional approach with PQ-region based on min/max power to heat ratio. |
| [12](#l12) | Operational one segment PQ-region as in [1](#l1),[2](#l2) and [11](#l11). |
| [13](#l13) | "There are situations where the convexity of a power plant cannot be assumed. If the marginal efficiency of the power plant is an increasing function of p or q, this results in a non-convex characteristic. It is also possible that the operating area in the (p, q) plane is non-convex. These situations are common with advanced production techniques, such as in backpressure plants with condensing and auxiliary cooling options, in gas turbines, and in combined gas and steam cycles." |
| [16](#l16) | Similar as back-pressure turbines via PQ-region |
| [17](#l17) | Similar as back-pressure turbines via PQ-region |

### Representation within oemof

# Literature

<a name="l1">[1]</a> Andreas Christidis, Christoph Koch, Lothar Pottel, George Tsatsaronis, The contribution of heat storage to the profitable operation of combined heat and power plants in liberalized electricity markets, Energy, Volume 41, Issue 1, May 2012, Pages 75-82, ISSN 0360-5442, http://dx.doi.org/10.1016/j.energy.2011.06.048.

<a name="l2">[2]</a> Christidis, A.; Tsatsaronis, G.; Das ökonomische Potential von Wärmespeichern bei Heizkraftwerken im heutigen Strommarkt, VDI-Berichte Nr. 2157, 2011

<a name="l3">[3]</a> I. Dimoulkas, M. Amelin, "Constructing bidding curves for a CHP producer in day-ahead electricity markets," 2014 IEEE International Energy Conference (ENERGYCON), Cavtat, 2014, pp. 487-494.

<a name="l4">[4]</a> M. H. E. Steck, Entwicklung und Bewertung von Algorithmen zur Einsatzplanerstellung virtueller Kraftwerke. Dissertation. 2013, TU-München

<a name="l5">[5]</a> Patrick Hochloff, Martin Braun, Optimizing biogas plants with excess power unit and storage capacity in electricity and control reserve markets, Biomass and Bioenergy, Volume 65, June 2014, Pages 125-135, ISSN 0961-9534, http://dx.doi.org/10.1016/j.biombioe.2013.12.012.

<a name="l6">[6]</a> Erik Dotzauer, 2002, Simple model for prediction of loads in district-heating systems. Applied Energy 73(3):277-284. DOI: 10.1016/S0306-2619(02)00078-8

<a name="l7">[7]</a> A. Rieder, A. Christidis G. Tsatsaronis, Multi criteria dynamic design optimization of a small scale distributed energy system Energy , 2014, 74, 230 - 239

<a name="l8">[8]</a> M. Hofmann, A. Christidis, J. Schneider, G. Tsatsaronis, Optimierung eines Energiesystems mit Kraft-Wärme-Kopplungsanlagen und Kurzzeit-Wärmespeichern - Der wirtschaftliche Betrieb eines Fernwärmenetzes VDI Expertenforum, 2012

<a name="l9">[9]</a> Bernhard Wille-Haussmann, Thomas Erge, Christof Wittwer, Decentralised optimisation of cogeneration in virtual power plants, Solar Energy, Volume 84, Issue 4, April 2010, Pages 604-611, ISSN 0038-092X, http://dx.doi.org/10.1016/j.solener.2009.10.009

<a name="l10">[10]</a> E. Gomez-Villalva, A. Ramos, "Optimal energy management of an industrial consumer in liberalized markets," in IEEE Transactions on Power Systems, vol. 18, no. 2, pp. 716-723, May 2003.
doi: 10.1109/TPWRS.2003.811197

<a name="l11">[11]</a> Salgado, F. & Pedrero, P. Short-term operation planning on cogeneration systems: A survey. Journal: Electric Power Systems Research. University of Concepcion, Chile, 2007

<a name="l12">[12]</a> Algie, C. & Wong, K. P. A test system for combined heat and power economic dispatch problems 2004 IEEE International Conference on Electric Utility Deregulation, Restructuring and Power Technologies. Proceedings, 2004, 1, 96-101 Vol.1

<a name="l13">[13]</a> Makkonen, S. & Lahdelma, R. Non-convex power plant modelling in energy optimisation European Journal of Operational Research, 2006, 171

<a name="l14">[14]</a> Mollenhauer, E.; Christidis, A. & Tsatsaronis, G. Evaluation of an energy- and exergy-based generic modeling approach of combined heat and power plants International Journal of Energy and Environmental Engineering, 2016, 7, 167-176

<a name="l15">[15]</a> Dvorak, M. & Havel, P. Combined heat and power production planning under liberalized market conditions. Journal: Applied Thermal Engineering. Czech Technical University in Prague, 2012

<a name="l16">[16]</a> Dimoulkas, I. District heating system operation in power systems with high share of wind power Not published yet, 2017

<a name="l17">[17]</a> Thorin, E.; Brand, H. & Weber, C. Long-term optimization of cogeneration systems in a competitive market environment. Journal: Applied Energy Department of Public Technology, Mï¿½lardalen University, Sweden / Institute of Energy Economics and the Rational Use of Energy, University of Stuttgart, Germany, 2005

<a name="l18">[18]</a> Short, M.; Dawood, M.; Crosbie, T. & Dawood, N. Compact LP/MILP models for Decentralized Co-generation Plant Optimization Proceedings of SusTEM 2015, Newcastle, UK, Technology Futures Institute, Teesside University, 2015

<a name="l19">[19]</a> Ommen, T.; Brix Markussen, W. & Elmegaard, B. Comparison of linear, mixed integer and non-linear programming methods in energy system dispatch modelling. Journal: Energy. Technical University of Denmark, 2014

<a name="l20">[20]</a> Brunin, O.; Feidt, M. & Hivet, B. Comparison of the working domains of some compression heat pumps and a compression-absorption heat pump International Journal of Refrigeration, 1997, 20, 308 - 318

<a name="l21">[21]</a> Blarke, M. B. & Dotzauer, E. Intermittency-friendly and high-efficiency cogeneration: Operational optimisation of cogeneration with compression heat pump, flue gas heat recovery, and intermediate cold storage Energy , 2011, 36, 6867 - 6878

<a name="l22">[22]</a> Pützschler, Marena. Auswirkungen des Ausbaus von Wärmepumpen auf ein regionales Energieversorgungssystem. Bachelorthesis. Hochschule für Technik und Wirtschaft, Berlin, 2014

<a name="l23">[23]</a> I. Dimoulkas and M. Amelin, "Probabilistic day-ahead CHP operation scheduling," 2015 IEEE Power & Energy Society General Meeting, Denver, CO, 2015, pp. 1-5.
doi: 10.1109/PESGM.2015.7285962

<a name="l24">[24]</a> Aldo Bischi, Leonardo Taccari, Emanuele Martelli, Edoardo Amaldi, Giampaolo Manzolini, Paolo Silva, Stefano Campanari, Ennio Macchi, A detailed MILP optimization model for combined cooling, heat and power system operation planning, Energy, Volume 74, 1 September 2014, Pages 12-26, ISSN 0360-5442, http://dx.doi.org/10.1016/j.energy.2014.02.042.

<a name="l25">[25]</a> Pierluigi Mancarella, Cogeneration systems with electric heat pumps: Energy-shifting properties and equivalent plant modelling, Energy Conversion and Management, Volume 50, Issue 8, August 2009, Pages 1991-1999, ISSN 0196-8904, http://dx.doi.org/10.1016/j.enconman.2009.04.010.

<a name="l26">[26]</a> Bjarne Bach, Jesper Werling, Torben Ommen, Marie Münster, Juan M. Morales, Brian Elmegaard, Integration of large-scale heat pumps in the district heating systems of Greater Copenhagen, Energy, Volume 107, 15 July 2016, Pages 321-334, ISSN 0360-5442, http://dx.doi.org/10.1016/j.energy.2016.04.029.