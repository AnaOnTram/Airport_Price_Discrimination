# Airport Price
This repo is aimed to demonstrate the possibility of applying 2nd-grade price discrimination in an airport system with multiple terminals that designed to serve different purposes (FSC Terminal V.S. LCC Terminal). Applying the abstract thinking theory promoted by Prof. Charlie, a minimalist airport system with only two terminals was used for demonstration.
## Project Background
- Target Airport: HKIA (ICAO: VHHH)
With the undergoing three-runway-system (3RS) project, HKIA is scheduled to have a new terminal 2 coming into service at the year 2027. The new terminal(s), composed of a departure hall (T2) and a separate concourse (T2C). According to official announcement made by Airport Authority, terminal 2 is targeted to serve short-haul, regional flights. In additional to this official positioning, all airlines that will conduct operations in the terminal are low cost carriers (i.e. HKE, GBA, Peach) while major FSCs remain their operations at terminal 1. The departure hall + apron side concourse design is also supposed to add additional travel time for passengers using the facility. Hence, it is recognized that terminal 1 with its relatively superior features will likely be the premium product that inducing high WTP. 
## Modeling (Operational Research)
Assumption for WTP can be found in following table
|                | High-WTP Passenger | Budget Traveler |
|----------------|--------------------|-----------------|
| **Terminal 1** | 500                | 250             |
| **Terminal 2** | 300                | 150             |

A linear programming model was constructed as
<img src='Assets/feasible.png' width=75%><br>
A interactive page can be found [here](https://anaontram.github.io/Airport_Price_Discrimination/Assets/Price_discrimination_lp.html).