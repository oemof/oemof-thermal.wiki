[link](#h1)
[link](#h2)
[link](#h3)


# Heat sink

## District heating networks

### Literature on formulations

#### Feed-flow temperature of network as a pre-processed parameter

| Source | Comments |
| --- | --- |
| Andreas Christidis, Christoph Koch, Lothar Pottel, George Tsatsaronis, The contribution of heat storage to the profitable operation of combined heat and power plants in liberalized electricity markets, Energy, Volume 41, Issue 1, May 2012, Pages 75-82, ISSN 0360-5442, http://dx.doi.org/10.1016/j.energy.2011.06.048. | "Due to the dependency of the feed flow temperature on the ambient temperature and the implementation of a complete forecast for the ambient temperature, the temperature in the district heating network for every time interval is calculated during pre-processing for the entire planning period and thus is a parameter." |
| Christidis, A.; Tsatsaronis, G.; Das ökonomische Potential von Wärmespeichern bei Heizkraftwerken im heutigen Strommarkt, VDI-Berichte Nr. 2157, 2011 | Foundation of the paper that has been published in *Energy*. Far more detailed but only available in German. | 

### Representation within oemof

# Heat storage

## Water heat storages

### Literature on formulations

#### Pressureless with constant feed flow and return temperature

| Source | Comments |
| --- | --- |
| Andreas Christidis, Christoph Koch, Lothar Pottel, George Tsatsaronis, The contribution of heat storage to the profitable operation of combined heat and power plants in liberalized electricity markets, Energy, Volume 41, Issue 1, May 2012, Pages 75-82, ISSN 0360-5442, http://dx.doi.org/10.1016/j.energy.2011.06.048. | 110 °C max. temperature with additional boilers if the feed flow temperature needs to be higher |
| Christidis, A.; Tsatsaronis, G.; Das ökonomische Potential von Wärmespeichern bei Heizkraftwerken im heutigen Strommarkt, VDI-Berichte Nr. 2157, 2011 | To be evaluated! |

### Representation within oemof

## Downhole heat exchanger heat storages

### Literature on formulations

### Representation within oemof

# Peak load

## Boilers

| Source | Comments |
| --- | --- |
| I. Dimoulkas, M. Amelin, "Constructing bidding curves for a CHP producer in day-ahead electricity markets," 2014 IEEE International Energy Conference (ENERGYCON), Cavtat, 2014, pp. 487-494. | Simple approach Q_boiler=Q_fuel/eta_boiler |

### Literature on formulations

### Representation within oemof

# Power to heat

## Heating rods

### Literature on formulations

### Representation within oemof

## Heat pumps

### Literature on formulations

### Representation within oemof

# Combined heat and power plants

## Combined cycle technologies

### Literature on formulations

### Representation within oemof

## Back-pressure turbines

### Literature on formulations

| Source | Comments |
| --- | --- |
| Christidis, A.; Tsatsaronis, G.; Das ökonomische Potential von Wärmespeichern bei Heizkraftwerken im heutigen Strommarkt, VDI-Berichte Nr. 2157, 2011 | Detailed and specific description. Only available in German. |
| I. Dimoulkas, M. Amelin, "Constructing bidding curves for a CHP producer in day-ahead electricity markets," 2014 IEEE International Energy Conference (ENERGYCON), Cavtat, 2014, pp. 487-494. | Via power a to heat ration with fuel dependend operational costs P_t * C_fuel and costs at P_min if turned on |
| M. H. E. Steck, Entwicklung und Bewertung von Algorithmen zur Einsatzplanerstellung virtueller Kraftwerke. Dissertation. 2013, TU-München | Via power a to heat ration with fuel dependend operational costs P_t * C_fuel and costs at P_min if turned on |

### Representation within oemof

## Extraction turbines

### Literature on formulations

| Source | Comments |
| --- | --- |
| Christidis, A.; Tsatsaronis, G.; Das ökonomische Potential von Wärmespeichern bei Heizkraftwerken im heutigen Strommarkt, VDI-Berichte Nr. 2157, 2011 | Detailed and specific description. Only available in German. |

### Representation within oemof

## Motoric combined heat and power plants

### Literature on formulations

| Source | Comments |
| --- | --- |
| Patrick Hochloff, Martin Braun, Optimizing biogas plants with excess power unit and storage capacity in electricity and control reserve markets, Biomass and Bioenergy, Volume 65, June 2014, Pages 125-135, ISSN 0961-9534, http://dx.doi.org/10.1016/j.biombioe.2013.12.012. | Simple approach with a semi-continous power variable (P=P_min*y+P_part) and a similar formulation for the linear costs (one segment linearisation) |

### Representation within oemof

## Gas turbines (stand-alone)

### Literature on formulations

| Source | Comments |
| --- | --- |
| I. Dimoulkas, M. Amelin, "Constructing bidding curves for a CHP producer in day-ahead electricity markets," 2014 IEEE International Energy Conference (ENERGYCON), Cavtat, 2014, pp. 487-494. | Via power a to heat ration with fuel dependend operational costs P_t * C_fuel and costs at P_min if turned on |

### Representation within oemof



# Bla

My first element <a name="h1"></a>
My second element <a name="h2"></a>
My third element <a name="h2"></a>
