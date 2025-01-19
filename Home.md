# Electric Vehicle Demand Simulator

The **Electric Vehicle Demand Simulator** is an innovative project by the **Open Insights Squad** that models the impact of electric vehicle (EV) adoption on electricity consumption patterns. This simulation examines how introducing EVs influences power demand over time, considering variables such as adoption rates and charging behavior profiles.

By analyzing various scenarios with different EV adoption levels and user behaviors, the project provides valuable insights into shifting demand curves, peak usage trends, and potential stress on power grids. The results are designed to assist utility companies, policymakers, and stakeholders in planning for a sustainable and efficient energy future.

---

## Input Data

- **Origin/Destination (O/D) Surveys:**  
  These surveys generate a synthetic population using Agent-Based Models (ABM) to simulate power consumption patterns based on the travel behaviors and characteristics of a given area.

- **Power Consumption Open Data:**  
  Current power consumption datasets serve as the baseline. ABM-generated power consumption charts are added to this data to evaluate the impact of EV adoption.

---

## Data Processing and Modeling

The O/D survey data provides detailed information on trip origins, destinations, and vehicle ownership within specific zones. This data enables the generation of agent profiles with unique characteristics, which are then expanded into a synthetic population capable of simulating the behavior of EVs in the O/D zonification.  

![EV Agent Generation Diagram](https://github.com/open-insights-squad/ev-demand-simulation/blob/78dd3a6284eae32ee1d17964c8668e63cabe5e6e/assets/img/od-to-agent-diagram.png)

Each EV agent contributes to power consumption simulation through three primary variables:  

- **Battery Status:**  
  Tracks the remaining charge (kW) in an EV’s battery. The difference between a vehicle’s total battery capacity and its current status represents the potential energy demand when the EV is charged.  

- **Battery Consumption:**  
  Each trip depletes the battery, reducing its charge level and contributing to eventual charging needs.  

- **Battery Charge:**  
  When an EV is plugged in, it draws power from the grid based on usage profiles and charging point specifications (e.g., kWh capacity, time of day, partial or full charges).  

![EV Agent Sample Chart](https://github.com/open-insights-squad/ev-demand-simulation/blob/78dd3a6284eae32ee1d17964c8668e63cabe5e6e/assets/img/agent-chart.png)

By introducing randomized parameters and a variety of agent profiles, the simulation generates a synthetic population with diverse behaviors. These agents collectively produce a demand curve (battery charging activity) that integrates with current power consumption trends, enabling the calculation and visualization of the impact of EV adoption.

---

## Expected Output

The project’s primary output is an interactive dashboard that allows users to configure parameters such as EV adoption rates and user profiles. The dashboard visualizes the simulation results, showing how EV integration could affect current power consumption trends.  

![Dashboard Sample Chart](https://github.com/open-insights-squad/ev-demand-simulation/blob/78dd3a6284eae32ee1d17964c8668e63cabe5e6e/assets/img/dashboard-chart.png)

The dashboard will provide:  
1. **Current Trends:** Baseline power consumption data.  
2. **Generated Demand:** Potential power demand from EV trips until they are charged.  
3. **Expected Demand:** The total energy required for EV charging based on the configured parameters.  

By combining this data, the dashboard highlights the difference between the current energy landscape and the projected scenario under increased EV adoption, offering actionable insights for planning and decision-making.  
















-----------------------



The Electric Vehicle Demand Simulator is an innovative project developed by the Open Insights Squad to explore the impact of electric vehicle (EV) adoption on power consumption patterns. This simulation models how the introduction of EVs affects electricity demand over days and weeks, considering varying adoption rates and charging behavior profiles.

By analyzing scenarios with different numbers of new EVs and user habits, the project aims to provide valuable insights into shifting demand curves, peak usage times, and the potential stress on power grids. The results can inform utility companies, policymakers, and stakeholders in planning for a sustainable and efficient energy future.

# Input data

- **Origin/destination surveys:** Used for generating a synthetic population of Agent Based Models (ABM) that will create power consumption patterns based on survey data for a certain area.
- **Power consumption open data:** Current power consumption data that will be the base for adding the ABM power consumption charts and analyze the impact of the electric vehicle introduction.

# Data processing and modeling

OD data provides information about which zone and home each vehicle belongs to, and the trip profile for each one of them. This will allow generating different agent profiles with different characteristics, that can be expanded to generate a synthetic population able to simulate the expected behaviour of vehicles within the OD zonification.

![EV Agent generation diagram](https://github.com/open-insights-squad/ev-demand-simulation/blob/78dd3a6284eae32ee1d17964c8668e63cabe5e6e/assets/img/od-to-agent-diagram.png)

Each vehicle or agent will then be able to generate power consumption data, based on its behaviour. There will be 3 variables that will generate data over time:

- Battery status: Amount of kW remaining in the battery of the vehicle. The difference between the EV total battery and the remaining battery status is already a potential demand for the electric infrastructure, that will be required when the vehicle is plugged to charge.
- Battery consumption: Each trip will generate some battery consumption, that will then demand power in the battery, reducing its charge.
- Battery charge: Each time the vehicle is plugged it will demand kW to the network, depending on the usage profile and charging point specs (kWH, time of day, fully or partial charge).

![EV Agent Sample chart](https://github.com/open-insights-squad/ev-demand-simulation/blob/78dd3a6284eae32ee1d17964c8668e63cabe5e6e/assets/img/agent-chart.png)


A randomization of the agents, plus the creation of different types of agents based on the input data, will generate a population that will generate a demand curve (battery charge) that can be added to the current power consumption trends in order to calculate and visualize the impact.


# Expected output

A dashboard in which the user can configure different parameters (percentage of EV, profiles) and will show the result of a simulation based on the parameters and how it would impact current power consumption trends.





![Dashboard Sample chart](https://github.com/open-insights-squad/ev-demand-simulation/blob/78dd3a6284eae32ee1d17964c8668e63cabe5e6e/assets/img/dashboard-chart.png)

Based on the parameters, the simulation will be run, and the output dashboard will reflect the current trends, the generated demand (potential demand generated by trips until the EV is charged) and the expected demand when vehicles are charged. 

Adding this to the current trend will reflect the difference between current situation and how it would be under the simulated introduction of electric vehicles.



