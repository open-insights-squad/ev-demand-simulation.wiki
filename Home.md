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
