The Electric Vehicle Demand Simulator is an innovative project developed by the Open Insights Squad to explore the impact of electric vehicle (EV) adoption on power consumption patterns. This simulation models how the introduction of EVs affects electricity demand over days and weeks, considering varying adoption rates and charging behavior profiles.

By analyzing scenarios with different numbers of new EVs and user habits, the project aims to provide valuable insights into shifting demand curves, peak usage times, and the potential stress on power grids. The results can inform utility companies, policymakers, and stakeholders in planning for a sustainable and efficient energy future.

# Input data

- **Origin/destination surveys:** Used for generating a synthetic population of Agent Based Models (ABM) that will create power consumption patterns based on survey data for a certain area.
- **Power consumption open data:** Current power consumption data that will be the base for adding the ABM power consumption charts and analyze the impact of the electric vehicle introduction.

# Data processing and modeling

OD data provides information about which zone and home each vehicle belongs to, and the trip profile for each one of them. This will allow generating different agent profiles with different characteristics, that can be expanded to generate a synthetic population able to simulate the expected behaviour of vehicles within the OD zonification.

![EV Agent generation diagram](https://github.com/open-insights-squad/ev-demand-simulation/blob/78dd3a6284eae32ee1d17964c8668e63cabe5e6e/assets/img/od-to-agent-diagram.png)


# Expected output

A dashboard in which the user can configure different parameters (percentage of EV, profiles) and will show the result of a simulation based on the parameters and how it would impact current power consumption trends.





![Dashboard Sample chart](https://github.com/open-insights-squad/ev-demand-simulation/blob/78dd3a6284eae32ee1d17964c8668e63cabe5e6e/assets/img/dashboard-chart.png)



![EV Agent Sample chart](https://github.com/open-insights-squad/ev-demand-simulation/blob/78dd3a6284eae32ee1d17964c8668e63cabe5e6e/assets/img/agent-chart.png)



