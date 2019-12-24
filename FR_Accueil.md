![Photo](https://github.com/fve/gazefis_display/images_for_doc/gazefis1.jpg)

# gazefis_display
Partie display du projet GAZEFIS D'EFIS open source, basé sur écran industrial 4D Systems.

Basé sur un display [70D-SB](https://4dsystems.com.au/products/4d-intelligent-hmi-display-modules/gen4-ulcd-70d-sb) (super bright) de la société [4D Systems](https://4dsystems.com.au).

## Entrées

Le display lit des trames sur COM0 / COM1 ports.

###Format de trame (ASCII 8bits, 38400bps):
```
:SPEED,ALTITUDE_1013,QNH,PITCH,ROLL,GMETER,SLIP,HEADING,RPM,EGT,
WATER,TURBO,OILTEMP,OILPRESSURE,FUEL,AMPS,VOLTS,BAK,TEXT,CRLF
```

Separateur ESPACE , ; TAB
Plusieurs séparateurs sont autorisés (ex: / SPACE & ,), seul un seul est utilisé. Il faut utiliser 999 pour EGT/CHT si pas utilisé. Attention pas de point décimal!

Avec:
```
    // SPEED Speed in 1/10 kts or Km/h
    // ALTITUDE_1013 Flight level in feets
    // QNH QNH mbar
    // PITCH Pitch in 1/10 Deg (positive climbing). 
    // RRRR Roll in 1/10 Deg (positive turn right)
    // GMETER G=meter in 1/100 G
    // SLIP Slip in 1/10 G
    // HEADING Heading in Deg
    // RPM Engine rpm /10 (400 for 4000)
    // EGT in Deg / 10 (70 for 700)
    // WATER Temp water in deg
    // TURBO Turbo pressure in mbar / 10 (180 for 1800 mbar)
    // OILTEMP Oil temp in Deg
    // OILPRESSURE Oil pressure in mbar / 10
    // FUEL Fuel in liter
    // AMPS Amprs in 1/10 Amp
    // VOLTS Volts in 1/10 volts
    // BAK Backup voltage 1/10 volts
    // TEXT Ext temp in 1/10 Deg
    // CR Carriage return
    // LF Line feed
```

### Exemple

:125,10000,1028,40,-200,110,1,300,432,70,93,180,110,200,35,100,138,72,12CRLF
```
125 Knots
10000ft / 1013
QNH 1028
PITCH 4° UP
ROLL 10° LEFT
GMeter 1,1G
0,1G Right Slip
Heading 300°C
RPM 4320
EGT 700°C
Temp Eau 93°C
Turbo 1800 mbars
Oil Temp 110°C
Oil pressure 2000 mbars
Fuel 35 Liters
Amp 10.0 A load
Volts 13.8V
Volts backup battery EFIS 7.2V
Ext temperateure 12°C
```

## Sorties
There is no output. Future versions will return Heading offset and QNH 

# Plus d'informations
* [Comment ça marche](https://github.com/fve/gazefis_display/wiki/FR_Comment_ca_marche)
* [Shopping list](https://github.com/fve/gazefis_display/wiki/Shopping-list)

