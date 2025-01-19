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





