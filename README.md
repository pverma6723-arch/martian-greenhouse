The goal of our project was to see if an automated greenhouse could keep lettuce alive for 30
sols (Martian days) in a simulated Mars mission with minimal crew intervention. The greenhouse
had to maintain conditions the plants needed to grow even when dust storms reduced sunlight or
faulty sensors gave unreliable carbon dioxide readings.

Our team built a Python controller for the heater, grow lights, CO2 valve, and irrigation pump. I
helped identify stakeholder needs and design trade-offs, documented early ideas, and prepared the launch-mass breakdown and simulation data summary.

Early tests showed that the grow lights could heat the greenhouse above 33.5 °C. We updated
the controller to dim the lights above 30 °C and turn them off at 33.5 °C. 
We also revised when the controller switched to the backup CO2 sensor after the primary sensor froze.
The updated controller met the CO2 requirement on all three test runs. The mean absolute temperature error was about 0.32 °C in each run

Code not included per course policy. Code can be shown upon request.
