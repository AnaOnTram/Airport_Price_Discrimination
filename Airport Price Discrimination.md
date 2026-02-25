# Airport Price Discrimination
Discussing potential implementation of a new pricing strategy based on imposing various prices on different (satellite) terminals to achieve 2nd grade price discrimination.

## Motivation
- Better Resources Allocations: Allocate more resources to provide premium services to passengers with higher (high-end) travel demand.
- Affordable Travel: Lower the entry limit for budget constraint travel who may be insensitive to service quality --> Increased social welfare.
- __Revenue Maximization__: Capture both high-end travelers and budget travelers at their corresponding 
## Price Discrimination
- What is price discrimination
- 2nd-grade price discrimination
## Terminal System At VHHH
Dual terminal systems with the new terminal two as part of the 3RS Infrastructure expansion project. T2 itself includes departure hall and T2 concourse (T2C) with a APM shuttle system connecting two buildings (2.6KM inter-distance). __Budget/leisure-oriented terminal__.
## New Pricing Strategy
### Where are we now
"Fixed" aeronautical charge solely based on Aircraft MTOW, flight distance (short v.s. long haul), flight type (connecting or not) and cabin class (Econ v.s. Business). 
### What we would like to achieve
__Abstract Thinking__: Of course, the actual decision making would involve various factors with airline products as most direct factors. However, in this case, we only consider the airport itself but not others. <br>
1. Having the business traveler and long-haul travelers (with high WTP) choose to travel at Terminal 1 which offers premium service quality (_e.g. Shorter check-ink, security, custom, and security to gate time_).
2. Having the leisure and budget travelers (with relative low WTP) choose to travel at terminal 2 which offers relative generic service and less nice to have (motivator) features compared to terminal 1.
3. We __do not__ want all passenger choose the "cheaper" solution where we failed to discriminate them.
### How to do that
Having the consumer surplus of high WTP travelers for terminal 1 & 2 be: __C1__ & __C2__ and consumer surplus of low WTP travelers be: __C3__ & __C4__. 
__key Principle (condition)__:
1. __C1 > C2__
2. __C1 & C4 >= 0__
3. __C4 ≥ C3__
Through market surveys, we are likely to build distribution functions for WTP of two types of passengers and hence it became a classic linear programming problem with one maximization function and two constraint functions.  
