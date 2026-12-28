# Flight Delays and Cancellations Analysis

 1. What problem does this solve?

This project identifies which airlines, airports, months, weekdays, and departure hours experienced higher flight delays and cancellations across US domestic flights in 2015, helping operations teams identify recurring operational problem areas.

 2. What is the business impact?

The analysis covers 5,819,079 flight records and highlights the scale and distribution of operational disruptions.

Key metrics:

- Overall Delay Rate: 18.61%
- Cancellation Rate: 1.54%
- Average Delay of Delayed Flights: 58.91 minutes
- Late Aircraft Delay Share: 39.84% of total delay minutes
- Weather-related Cancellations: 54.35% of all cancellations

These findings can help airline operations teams prioritise areas for further investigation and operational improvement.

 3. What did you do?

Cleaned and validated the 2015 US flight dataset using Python and Pandas, performed exploratory analysis across airlines, airports, routes and time periods, investigated delay causes and cancellation reasons, and developed an interactive Tableau dashboard to communicate the findings.

 4. What are the key findings?

- NK had the highest airline delay rate at 29.71%.
- ORD had the highest delay rate (24.10%) among the ten busiest origin airports.
- June recorded the highest monthly delay rate at 23.48%.
- Flights departing at 8 PM had the highest hourly delay rate at 26.32%.
- Late aircraft delays contributed the largest share of total delay minutes at 39.84%.
- Weather accounted for 54.35% of all cancellations.

 5. What should someone do about it?

- Investigate operational bottlenecks at airports with consistently high delay rates.
- Review airline-specific processes, particularly for airlines with higher delay rates.
- Examine aircraft turnaround and scheduling practices to address late aircraft delays.
- Strengthen weather disruption planning and cancellation management.
- Review evening departure operations and seasonal performance patterns when planning resources.

 Tableau Dashboard

Tableau Public Dashboard: https://public.tableau.com/app/profile/chirag.dixit/viz/Book1_17918788971830/FlightOperationsDashboard?publish=yes

 Project Files

- Notebook: `notebooks/NL_FlightDelays.ipynb`
- Cleaned Dataset: Available through the download link in `Cleaned file'
- Project Report: Available in the `report` folder.
- Dashboard Screenshot: Available in the `images` folder.

 Tools and Technologies

Python | Pandas | NumPy | Matplotlib | Jupyter Notebook | Tableau Public | GitHub

 Limitations

- Analysis is based on historical 2015 flight data.
- Some five-digit numeric-looking airport codes could not be matched with the available IATA airport lookup.
- This project performs exploratory analysis and does not predict future flight delays.
