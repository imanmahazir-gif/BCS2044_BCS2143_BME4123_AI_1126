# T01 · Answers

**Name:NUR IMAN BIN MAHAZIR**
**Student ID:QIU-202410-007799**
**Course code:BME4123**

## Question 1 · PEAS for the smart irrigation controller

| PEAS | Your answer (at least two items each) |
|---|---|
| **P**erformance measure |1. Maintain healthy plants by providing sufficient water. 
2. Minimize water consumption and avoid overwatering. |
| **E**nvironment | University campus gardens, including different garden zones and plants. 
2. Soil conditions and weather conditions, such as rainfall, temperature, and humidity. |
| **A**ctuators |1. Water valves that control the flow of water to each garden zone. 
2. Water pumps that supply water to the irrigation system |
| **S**ensors |1. Soil moisture sensors that measure the moisture level in the soil. 
2. Weather forecast data that provides information about expected rainfall and weather conditions |

## Question 2 · Environment properties

| Property | Your choice | Reason (one line) |
|---|---|---|
| Fully or partially observable | Partially observable| The controller cannot directly observe all plant conditions, soil moisture levels, or future weather conditions at all times.|
| Single or multi-agent |

Single-agent |The irrigation controller makes its own decisions without competing or cooperating with other intelligent agents |
| Deterministic or stochastic |Stochastic |Rainfall, evaporation, and changes in soil moisture are unpredictable and can affect the results of irrigation actions. |
| Episodic or sequential |Sequential |Each irrigation decision affects future soil moisture levels and influences subsequent watering decisions. |
| Static or dynamic | Dynamic|Soil moisture and weather conditions can change while the controller is making decisions. |
| Discrete or continuous |Continuous |Soil moisture, temperature, and water flow vary continuously, even though the controller may switch valves on or off. |

## Question 3 · Model-based agent

Paste the output of `check_model_based_agent.py`:

```text
PASS  Dirty square is cleaned
PASS  Moves on while B is unknown
PASS  Cleans A, moves, finds B clean, stops
PASS  Starts in B, cleans both, stops
4 of 4 checks passed.
```

In one or two sentences: what does the internal state let this agent do that the simple reflex agent in T00 cannot?

(your answer)

---

## AI use declaration

- [ ] I did not use any AI tool for this tutorial.
- [X ] I used GitHub Copilot or another AI tool, as described below.

| Question | Tool | What I asked or accepted | What I changed or checked myself |
|QUESTION 2,3|CHATGPT|I ASK QUESTION 3HOW TO SOLVE|NO CHANGE|
| | | | |
