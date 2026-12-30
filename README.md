# AI-Coursework

Multi-Day Delivery Route Optimisation Using Heuristic Search
AI coursework project (CU6051NP Artificial Intelligence) on the Dynamic Multi-Period Vehicle Routing Problem: which orders to deliver each day, which vehicle takes them and in what order.

# Status
Coursework 1: research and solution design-	Complete
Nearest Neighbour design check-	Implemented
Clarke–Wright, VNS, ALNS, HGS-	Designed, not yet implemented
Experimental comparison-	Planned for Coursework 2


# Approach
The planner works on a rolling horizon, one day at a time:
1.	Take the orders received before today whose delivery window is open.
2.	Mark orders due today as priority 1 and orders due tomorrow as priority 2.
3.	Build routes, serving priority 1 first.
4.	Deliver, remove served orders and move to the next day.

Plans are ranked by unserved priority 1 orders, then unserved priority 2 orders, then total distance.

# Algorithms and its roles
Nearest Neighbour:	Baseline
Clarke–Wright Savings:	Construction heuristic
Variable Neighbourhood Search:	Local-search metaheuristic
Adaptive Large Neighbourhood Search:	Proposed solution
Hybrid Genetic Search:	Advanced benchmark


# Constraints
1.	23 identical vehicles, 40,000 kg each
2.	Route duration of at most 1,440 minutes
3.	45 km/h over straight-line distances
4.	Loading time of demand ÷ 400 minutes


# Dataset
Larsen, J. (2025) Dynamic multi-period vehicle routing problem, Technical University of Denmark, CC BY licence. 
Link: https://data.dtu.dk/articles/dataset/Dynamic_multi-period_vehicle_routing_problem/29532095

The main instance, Data101.txt, has 764 orders over 10 days.


# Running the design check
Requires Python 3 and no extra packages. Download Data101.txt from the dataset page, place it next to design_check.py, then run:

bash
python design_check.py


Preliminary Nearest Neighbour results:
Measure	Result
Orders delivered	764 of 764
Routes	128
Most vehicles in one day	21
Total distance	about 61,508 km
Average load use	93%
Average waiting	0.57 days

These are baseline figures, not a final evaluation.


# Limitations
Straight-line distances, constant speed, identical vehicles and a one-day look-ahead.


# Key references
Wen, M. et al. (2010) The dynamic multi-period vehicle routing problem. https://doi.org/10.1016/j.cor.2009.12.002

Ropke, S. and Pisinger, D. (2006) Adaptive large neighbourhood search. https://doi.org/10.1287/trsc.1050.0135

Vidal, T. (2022) Hybrid genetic search for the CVRP. https://doi.org/10.1016/j.cor.2021.105643
