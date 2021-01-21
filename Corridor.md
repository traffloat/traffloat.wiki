Corridors (also known as "edges")
connect [[terminals|Terminal]]
to other terminals or other buildings.

## Appearance
Corridors are cylinders that connect
the centers of the two endpoint buildings.

- In the Normal Perspective,
electricity and gases are not rendered.
Pipes are rendered as narrow cylinders
with the color of the liquid transferred.
Rails are rendered as monorails
with vehicles on them.
Inhabitants are rendered as gray cuboids
under low resolution.
- In the Electricity Grid Perspective,
each grid gets assigned a color.
Each active power cable is rendered with
the color of its net.

## Transportation
Corridors allow [[electricity]], [[liquids|Liquid]],
[[gases|Gas]], [[vehicles|Vehicle]]
and [[inhabitants|Population]]
to move across the endpoints.

### Electricity
Corridors come with power cables to connect
the electricity grids of the two endpoints.
The cable can be manually disconnected
to split power grids.

Transferring electricity through cables
consumes electricity and generates heat.
Therefore, it may be useful to turn off
electricity cables that are not necessary.

### Gases
Gases diffuse through the corridor.
Fans can be installed on terminals
to adjust the flow rate of gases,
but the corridor itself cannot control the gas flow.
There is no restriction in the variety and pressure of gases.

### Liquids
Pipes can be built in corridors through upgrades.
Each pipe can only transfer one type of liquid in one direction.
The throughput is computed based on the terminal pumps
and the viscosity of the liquid type being transferred.

If the transferred liquid is a [[refrigerant]],
it can absorb heat at the cost of consuming the liquid.

### Vehicles
Rails can be built in corridors to allow [[trucks|Truck]] to move.
The speed of the rail is bounded by the slowest truck in the rail.

### Inhabitants
Inhabitants can walk in corridors slowly.

## Vanilla data
### Production
- Each unit of rail generates 1kW of [[heat]].
- Each unit of power cable generates 1kW of [[heat]].

Excessive heat may disable the power cable and rails.

### Consumption
- Each unit of power cable consumes 2 kW of [[electricity]].
  - Deficiency has no effect.
- Each unit of pipe transferring [[refrigerant]]
  consumes the liquid and heat when the corridor is hot.