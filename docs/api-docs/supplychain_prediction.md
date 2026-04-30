
---

# **1. Supply Chain Risk Prediction API Overview**

This API is built on real-time global event tracking capabilities and integrates the following four proprietary databases to provide Supply Chain Risk Prediction for any enterprise.

The proprietary databases include:

* 400M+ global enterprise database
* 1.5M+ industrial product database
* Product dependency graph database (describing product structure, production consumables, and associated suppliers)
* 5M+ global historical supply chain risk events database

It is important to note:

* The system continuously monitors and updates global supply chain-related events 24/7 in the background
* All risk identification, transmission analysis, and early warning results are dynamically computed based on the latest events and data

Therefore:

* Multiple API calls for the same enterprise
* May return different risk event lists, risk levels, and action recommendations over time

This characteristic makes the API not only suitable for one-time queries, but also highly suitable for:

* Continuous monitoring
* Dynamic early warning
* Real-time decision support scenarios

---

# **2. API Application Scenarios**

Different user roles can leverage the API output to support their core decision-making scenarios.

---

## **2.1 Corporate Executives**

```
Used to support rapid risk decision-making and resource allocation at the enterprise level

Application scenarios include:

1) High-priority risk identification and ranking
   - Top N risk events that require immediate attention
   - Risk levels and trend changes
   - Determine whether escalation to management decision-making is required

2) Short-term actionable recommendations
   - Prioritize executable actions within 0–30 days
   - Including price locking, stockpiling, alternative suppliers, contract adjustments, supplier negotiations, etc.
   - Each recommendation should indicate priority, execution difficulty, and expected mitigation effect

3) Quantitative decision basis
   - Assess the impact of key raw material or component price changes on revenue, profit, and sales volume
   - Output estimated cost, benefit, risk reduction, or confidence intervals
   - Explain the calculation logic and reasoning behind recommendations

4) Key supply chain node positioning
   - Identify where the risk occurs in the supply chain
   - For example: resource level, raw material processing, components, manufacturing, logistics
   - Combine enterprise BOM, supplier master data, procurement scale, or internal risk scoring for customized judgment

5) Compliance and strategic risk identification
   - Monitor risks such as EU regulations, Carbon Border Adjustment Mechanism (CBAM), human rights due diligence, critical raw materials
   - Determine impact on mid-to-long-term supply chain security and strategic planning

Typical scenarios:

- Daily or weekly executive risk briefings  
- Strategic meeting risk inputs  
- Major procurement decision support  
- Supplier adjustment decision support  
- Business risk review and audit  
```

---

## **2.2 Inventory Management Experts**

```
Used to support inventory optimization, replenishment strategy adjustment, stockout risk management, and service level control

Application scenarios include:

1) Inventory impact quantification
   - Evaluate DOI (Days of Inventory)
   - Assess stockout probability
   - Estimate potential sales loss
   - Evaluate inventory holding cost changes

2) Safety stock and replenishment strategy adjustment
   - Determine whether early replenishment is required
   - Determine whether safety stock needs to be increased
   - Determine whether to enter emergency replenishment mode
   - Adjust replenishment pace based on risk arrival timing

3) Identification of critical material stockout risks
   - Identify raw materials, components, or goods at risk of short-term shortage
   - Determine which products or orders are affected
   - Evaluate impact on sales, production, and delivery

4) Alternative supply and emergency procurement decisions
   - Determine whether to activate alternative suppliers
   - Determine whether emergency procurement is needed
   - Determine whether to switch supply chain paths
   - Apply special risk control for long-lead-time and perishable materials

5) Trade-off between inventory cost and service level
   - Compare the cost of increasing inventory
   - Compare the stockout risk of not replenishing
   - Balance inventory cost and customer service level

6) Scenario simulation
   - Simulate inventory and cost impact under 10% price increase
   - Simulate stockout risk under 7-day lead time extension
   - Compare inventory outcomes under different replenishment strategies
   - Set inventory risk thresholds and manage priorities

Typical scenarios:

- Daily replenishment decisions  
- Safety stock parameter adjustments  
- Critical material risk monitoring  
- Emergency procurement decisions  
- Inventory risk dashboard visualization  
```

---

## **2.3 Hedge Fund Managers**

```
Used to convert supply chain risks into quantifiable, verifiable, and tradable investment signals

Application scenarios include:

1) Risk event probability distribution
   - Assess impact probability within 0–30 days
   - Assess impact probability within 30–90 days
   - Assess impact probability within 90–180 days
   - Determine risk transmission timing and windows

2) Financial impact quantification
   - Assess impact on revenue
   - Assess impact on EPS
   - Assess impact on profit margin
   - Output mean, volatility range, and tail risk

3) Mapping supply chain shocks to stock price impact
   - Map cost shocks to margin compression
   - Map supply shocks to shipment decline
   - Map profit and revenue changes to potential stock price impact
   - Generate alpha signal strength

4) High-confidence trading opportunity identification
   - Identify events with high risk value, high confidence, and price validation
   - Filter out low-quality noise
   - Determine long/short/reduce/hedge signals

5) Historical backtesting and statistical validation
   - Evaluate hit rate based on similar historical events
   - Evaluate IC
   - Evaluate Sharpe ratio
   - Determine statistical significance

6) Signal decay analysis
   - Evaluate signal performance over 1, 5, 10, 20-day windows
   - Determine whether the event is already priced in
   - Adjust holding periods dynamically

7) Portfolio risk management
   - Identify common supply chain exposure across portfolio
   - Evaluate concentration risk
   - Evaluate correlation changes
   - Evaluate VaR and ES changes

8) Cross-market validation
   - Validate with commodity prices
   - Validate with implied volatility
   - Validate with CDS
   - Validate with industry linkage

9) Trading execution strategies
   - Generate actions such as entry, exit, hedge, options strategies
   - Continuously monitor event changes
   - Dynamically adjust positions or strategies

Typical scenarios:

- Event-driven trading  
- Industry thematic investing  
- Supply chain risk alpha mining  
- Portfolio hedging  
- Dynamic position management  
```

---

## **2.4 Supply Chain Risk Management Experts**

Used for systematic risk identification, assessment, monitoring, and response management of enterprise supply chains.

Application scenarios include:

1. Risk event identification and filtering

   * Identify events that truly impact the enterprise
   * Filter low-relevance or low-impact events
   * Determine persistence and transmissibility

2. Risk transmission path analysis

   * Identify transmission from upstream resources → raw materials → components → enterprise
   * Determine current position in the supply chain
   * Identify key nodes and dominant paths

3. Risk quantification and classification

   * Calculate risk value for each node and event
   * Classify risk levels: low / medium / high / critical
   * Identify trend: rising / declining / volatile
   * Combine confidence level for reliability

4. Risk arrival time estimation

   * Estimate when risk will impact enterprise
   * Distinguish short-term vs mid/long-term risks
   * Identify imminent risks

5. Multi-event prioritization

   * Rank multiple concurrent events
   * Prioritize high-risk, high-confidence, imminent events
   * Establish response priority mechanism

6. Risk monitoring and alerting

   * Track multi-round evolution of events
   * Identify strengthening, easing, or uncertain trends
   * Adjust based on historical warning data

7. Risk response strategy design

   * Develop differentiated strategies for different nodes
   * Including supplier substitution, contract adjustment, inventory strategy, procurement strategy
   * Ensure executability and relevance

8. Risk explainability and audit support

   * Provide basis for each risk judgment
   * Including events, price signals, model outputs
   * Support audit and compliance

9. Risk closed-loop management

   * Track execution of mitigation actions
   * Evaluate effectiveness
   * Form closed loop: identification → assessment → response → review

Typical scenarios:

* Enterprise supply chain risk monitoring systems
* Risk early warning centers / control towers
* Major risk emergency response
* Supply chain risk assessment and audit
* Multi-event unified risk management

---

---

# **3. API Invocation Method**

## **3.1 Endpoint**

```
Interface Name  
  Enterprise Supply Chain Risk Prediction Query API  

Endpoint URL  
  https://supplygraph.ai/api/v1/supply-chain/risk-prediction  

Request Method  
  POST  

Request Data Format  
  application/json  

Response Data Format  
  application/json  
```

---

## **3.2 Authentication Method**

```
The API uses a Token-based authentication mechanism  

The Authorization field must be included in the request header  

  Authorization: Bearer <access_token>  

Description  
  The access_token can be obtained after the developer logs into the system  
  Each caller must obtain an authorized credential  
  Requests without a token or with an invalid token will be rejected  
```

---

## **3.3 Request Parameters**

```
The request body is in JSON format  

Parameter structure is as follows:  

  Parameter 1: enterprise_id  
    Type: string  
    Required: Yes  
    Description:  
      Unique identifier of the target enterprise  
      The system will automatically identify and analyze related risk events  
      based on the enterprise's supply chain graph  

  Parameter 2: role  
    Type: string  
    Required: No  
    Default: general mode  
    Description:  
      Specifies the target user role for the response output  
      The system will automatically adjust risk interpretation,  
      granularity of action recommendations, and output focus  

    Optional values:  

      executive  
        Corporate executive  
        Output focuses on decision summaries, risk prioritization,  
        and short-term actionable recommendations  

      inventory_manager  
        Inventory manager or supply chain operations lead  
        Output focuses on inventory impact, stockout risk,  
        replenishment strategies, and inventory optimization  

      risk_manager  
        Supply chain risk management expert  
        Output focuses on risk identification, transmission path,  
        risk classification, and multi-event management  

      hedge_fund  
        Hedge fund manager or investment researcher  
        Output focuses on probability distribution, financial impact,  
        trading signals, and market validation  

      general  
        General mode (default)  
        Outputs standard risk early warning results  
        without role-specific optimization  
```

---

# **4. API Response Description**

## **4.1 Structure of Response Data**

In general mode, the response returns:

For each risk event related to the target enterprise,
the API outputs a corresponding risk early warning result.

Each warning result contains the following **7 core sections**:

---

### **1) Basic Event Information**

* Event ID, title, type, and status
* Used to distinguish and track risk events

---

### **2) Warning Summary**

* A one-sentence summary including risk source, impact level,
  estimated timing, and key recommendations
* Used for quick understanding

---

### **3) Warning Time and Round**

* Current warning timestamp and warning round number
* Used to track risk evolution

---

### **4) Enterprise-Level Risk Metrics**

* Risk value, risk change, confidence level, confidence change
* Risk transmission position, estimated impact timing
* Used to quantify risk magnitude, urgency, and reliability

---

### **5) Key Product Prices**

* Key commodity prices and their changes
* Used to validate whether the risk is confirmed by the market

---

### **6) Risk Interpretation and Data Support**

* Explanation of event evolution, risk source, transmission path,
  node-level impact, and supporting data
* Used to explain the reasoning behind the risk

---

### **7) Actionable Recommendations**

* Executable actions with reasons and supporting data
* Used to support real-world decision-making

---

## **4.2 Response Example**


```json
[
  {
    "event_id": "EVT_LITHIUM_20260418_001",
    "event_title": "Chile Lithium Supply Tightening Event",
    "event_type": "resource_supply",
    "event_status": "active",

    "warning_summary": "Upstream lithium supply is tightening, prices have risen, and the risk is expected to reach the enterprise within 6 days. It is recommended to lock in prices and increase inventory. Compared with the previous warning, the risk has increased and confidence has strengthened.",
    "warning_time": "2026-04-18",
    "warning_round": 3,

    "enterprise_risk": {
      "risk_value": 87,
      "risk_change": 12,
      "confidence": 82,
      "confidence_change": 9,
      "risk_position": "Risk has propagated to lithium salt processing → cathode materials, approaching the enterprise node",
      "estimated_arrival_days": 6
    },

    "key_prices": [
      {
        "product_name": "Battery-grade lithium carbonate",
        "price": 155000,
        "price_unit": "CNY/ton",
        "price_change": 8.4,
        "price_change_description": "Increased by 8.4% compared with the previous round",
        "previous_warning_time": "2026-04-11"
      }
    ],

    "reasoning": {
      "event_change_and_source": {
        "timeline": [
          "Late March 2026: Water resource disputes emerged in Chile’s Atacama Salt Flat, increasing expectations of stricter regulation",
          "Early April 2026: National lithium resource strategy advanced, regulatory policies began to be implemented",
          "Mid-April 2026: Enterprise expansion restricted, projects slowed, supply expectations tightened"
        ],
        "current_judgement": "The event has moved from the policy expectation stage to the stage of actual supply impact, and risk has significantly increased.",
        "risk_source": "Overseas lithium resource side, Chile, supply constraints"
      },

      "transmission_path": {
        "dominant_path": "Overseas lithium ore → lithium carbonate → cathode materials → battery manufacturing",
        "current_status": "Risk has propagated from the resource side to lithium salt processing and cathode materials, rapidly approaching the enterprise."
      },

      "key_node_impacts": [
        {
          "node_name": "Lithium Carbonate",
          "impacts": [
            "Price increased by approximately 8.4%",
            "Upstream quotations tightening, reduced bargaining space",
            "Supply expectations shifted from loose to tight"
          ]
        },
        {
          "node_name": "Cathode Materials",
          "impacts": [
            "Cost pressure beginning to transmit",
            "Some enterprises report shortened procurement cycles"
          ]
        }
      ],

      "data_and_market_signals": {
        "price_signal": "Battery-grade lithium carbonate spot price is around 155,000 CNY/ton, showing continuous increases.",
        "supply_signal": "Project approvals slowing, expansion restricted, supply expectations tightening.",
        "market_signal": "Multiple institutions have raised price expectations, and downstream feedback indicates tighter quotations.",
        "multi_source_consistency": "Policy, enterprise, and market price signals are consistent, increasing confidence."
      },

      "enterprise_impact": {
        "current_status": "Has not yet fully impacted enterprise procurement costs.",
        "estimated_arrival": "Expected to impact the enterprise within approximately 6 days.",
        "impact_type": "Primarily cost increase risk, accompanied by rising supply uncertainty."
      }
    },

    "actionable_recommendations": [
      {
        "recommendation_id": 1,
        "action": "While locking in lithium carbonate procurement prices for the next 1–2 weeks, moderately increase safety stock to cover 7–10 days of production demand.",
        "reason": "The risk has moved from policy expectation to actual supply impact. Prices are rising and supply uncertainty exists, requiring hedging against both price and supply risks.",
        "data_support": [
          "Risk value 87 (high level)",
          "Risk change +12 (increasing)",
          "Expected impact in ~6 days",
          "Lithium carbonate price increased by 8.4%",
          "A 10% price increase may compress profit margins by ~6%"
        ]
      },
      {
        "recommendation_id": 2,
        "action": "Initiate evaluation of alternative supply sources, including lithium resources or intermediate material suppliers from different regions.",
        "reason": "The core risk lies in resource-side policy and environmental constraints, representing structural supply risk. Continued development may affect regional supply stability.",
        "data_support": [
          "Event type: resource-country policy and environmental constraints",
          "Slowing expansion pace",
          "Uncertainty in approvals and contracts",
          "Consistency across policy, project, environment, and market signals"
        ]
      },
      {
        "recommendation_id": 3,
        "action": "Issue cost warnings to procurement, finance, and sales departments, and evaluate pricing adjustments or profit protection strategies.",
        "reason": "The event has entered the market validation stage. Further price increases are possible, and failure to act may cause delayed profit impact.",
        "data_support": [
          "Tightening supply expectations",
          "Tightening quotations",
          "10% price increase may reduce profit by ~6%",
          "Revenue may decline by ~1%–2%",
          "High confidence from multi-source consistency"
        ]
      },
      {
        "recommendation_id": 4,
        "action": "Increase monitoring frequency of this event, shifting from regular cycles to 24-hour rolling monitoring.",
        "reason": "The event is at a critical stage from policy implementation to market transmission. Rapid changes require timely detection of escalation or easing signals.",
        "data_support": [
          "Transition from expectation to actual impact stage",
          "Positive risk change",
          "Positive confidence change",
          "Continuous updates from policy, enterprise, and market signals"
        ]
      }
    ]
  }
]
```

---

## **4.3 Response Field Description**

---

## **event_id** (string)

* Unique identifier of the event
* Generated by the system
* Used for event tracking and deduplication

---

## **event_title** (string)

* Event title
* Summarizes the source of the risk

---

## **event_type** (string)

* Event type
* Examples: resource supply, policy regulation, logistics disruption, price fluctuation, etc.

---

## **event_status** (string)

* Event status
* `active`: event is ongoing
* `inactive`: event is no longer active

---

## **warning_summary** (string)

* Summary of the current warning round
* Provides a one-sentence overview including:

  * Risk source
  * Risk status
  * Estimated impact timing
  * Risk change
  * Key recommendations

---

## **warning_time** (string)

* Timestamp of the current warning

---

## **warning_round** (integer)

* Indicates which warning round this is for the given event and enterprise

---

## **enterprise_risk** (object)

* Enterprise-level risk assessment result

```id="9zc82o"
risk_value (number)
  - Enterprise risk score (0–100)  
  - Higher values indicate higher risk  

risk_change (number)
  - Change in risk compared to the previous round  
  - Positive value indicates increasing risk  

confidence (number)
  - Confidence level (0–100)  
  - Indicates reliability of the risk assessment  

confidence_change (number)
  - Change in confidence compared to the previous round  
  - Positive value indicates stronger supporting evidence  

risk_position (string)
  - Current position of risk propagation within the supply chain  
  - Examples: resource layer, raw material layer, manufacturing layer, near enterprise node  

estimated_arrival_days (number)
  - Estimated time for the risk to reach the enterprise  
  - Unit: days  
```

---

## **key_prices** (array)

* Collection of key commodity prices
* Used to validate the existence and strength of the risk

```id="qjf0wm"
product_name (string)
  - Name of the product or material  

price (number)
  - Current price  

price_unit (string)
  - Unit of price  

price_change (number)
  - Price change percentage  

price_change_description (string)
  - Description of the price change  

previous_warning_time (string)
  - Timestamp of the previous warning for comparison  
```

---

## **reasoning** (object)

* Enterprise-level risk interpretation and supporting data

---

### **event_change_and_source** (object)

* Event evolution and risk source

```id="dwrh4u"
timeline (array)
  - Timeline of event development  

current_judgement (string)
  - Current stage assessment of the event  

risk_source (string)
  - Source of the risk (location + type)  
```

---

### **transmission_path** (object)

* Risk transmission path

```id="5xy15u"
dominant_path (string)
  - Dominant risk transmission path  

current_status (string)
  - Current transmission status  
```

---

### **key_node_impacts** (array)

* Impact on key supply chain nodes

```id="s4m2g4"
node_name (string)
  - Name of the node  

impacts (array)
  - Description of impacts  
  - Examples: price increase, supply tightening, etc.  
```

---

### **data_and_market_signals** (object)

* Data and market signals supporting the risk

```id="qgtdjh"
price_signal (string)
  - Price movement signal  

supply_signal (string)
  - Supply-side signal  

market_signal (string)
  - Market feedback signal  

multi_source_consistency (string)
  - Consistency across multiple data sources  
```

---

### **enterprise_impact** (object)

* Direct impact on the enterprise

```id="bb8b0j"
current_status (string)
  - Whether the enterprise is currently affected  

estimated_arrival (string)
  - Estimated time of impact  

impact_type (string)
  - Type of impact  
  - Examples: cost, supply, delivery, profit  
```

---

## **actionable_recommendations** (array)

* Collection of enterprise-level actionable recommendations

```id="zv8p8v"
recommendation_id (integer)
  - Recommendation ID  

action (string)
  - Specific executable action  

reason (string)
  - Reason for the recommendation  

data_support (array)
  - Supporting data  
  - Includes risk values, price changes, transmission paths, sensitivity analysis, etc.  
```

---


# **5. Appendix: Data Inventory**

This inventory lists the main data types available through this API.
It covers enterprise-level, event-level, node-level, path-level, pricing, sensitivity analysis, and decision-support data.

---

## **A1 Enterprise-Level Risk Summary**

* Overall enterprise risk score
* Risk level (low / medium / high / critical)
* Risk trend (increasing / decreasing / stable)
* Magnitude of risk change
* Enterprise confidence level
* Change in confidence
* Risk propagation position
* First impact time on the enterprise
* Estimated time for risk to reach the enterprise
* Estimated duration of the risk
* Number of active risk events
* Number of high-risk events
* Number of critical-risk events

---

## **A2 Risk Event List**

* Event ID
* Event name
* Event summary
* Event type (policy / raw materials / factory / logistics / price / geopolitics, etc.)
* Occurrence time
* Location of occurrence
* Event stage (expectation / implementation / market validation)
* Event status (active / inactive)
* Direction of impact (increasing / easing)
* Impact intensity
* Event confidence level
* Change in confidence
* Historical warning rounds
* Last updated time

---

## **A3 Key Risk Events (Top Events)**

* Top event list
* Enterprise risk value for each event
* Risk change for each event
* Confidence level for each event
* Estimated impact time for each event
* Contribution of each event to overall enterprise risk
* Dominant path identifier
* Event priority ranking

---

## **A4 Affected Product Node List**

* Product name
* Product type (raw material / intermediate goods / components / consumables)
* Supply chain tier (upstream / raw material / midstream / downstream)
* Node risk value
* Risk change
* Risk direction (increasing / easing)
* Node confidence level
* Whether threshold is exceeded
* Estimated risk arrival time
* Number of associated events
* List of associated events

---

## **A5 Key Risk Nodes (Top Nodes)**

* Top node list
* Risk value of each node
* Risk change of each node
* Confidence level of each node
* Contribution weight of each node to enterprise risk
* Node position (upstream / midstream / downstream)
* Associated key path

---

## **A6 Risk Transmission Paths**

* Source event
* Dominant path identifier
* Sequence of nodes along the path
* Path length
* Path risk value
* Path confidence level
* Estimated impact time of the path

Each node includes:

* Node risk value
* Node weight
* Node confidence level
* Estimated arrival time at the node

---

## **A7 Industrial Product Pricing Data**

* Product name
* Current price
* Price unit
* Price time series
* Price change magnitude
* Price trend (increasing / decreasing / volatile)
* Price change compared to previous round
* Price-risk consistency indicator

---

## **A8 Risk Interpretation and Data Support**

* Event evolution timeline
* Risk source
* Risk stage assessment
* Risk transmission path explanation
* Key node impacts

Data signals include:

* Price signals

* Supply signals

* Market signals

* Multi-source consistency assessment

Enterprise impact includes:

* Current status
* Estimated impact time
* Impact type (cost / supply / delivery / profit)

---

## **A9 Actionable Recommendation Data**

* List of actionable recommendations

Each recommendation includes:

* Action content

* Reason for recommendation

* Supporting data

* Priority level

* Execution difficulty

* Expected mitigation effect

* Associated nodes or products

* Related risk events

---

## **A10 Historical Warnings and Trend Data**

* Multi-round warning time series

Each round includes:

* Risk value

* Risk change

* Confidence level

* Change in confidence

* Risk trend (increasing / decreasing / volatile)

* Event deactivation status

---

## **A11 Price Sensitivity and Enterprise Impact Analysis Data**

Data sources include:

* Enterprise financial data

* Product dependency graph

* Industry empirical models

* Product name

* Price change assumption (default: +10%)

Enterprise impact includes:

* Revenue impact
* Profit impact
* Sales volume impact

Cost structure includes:

* Cost share
* Cost pass-through ratio
* Cost pass-through lag time

Substitution and buffering capacity includes:

* Substitutability
* Substitution difficulty
* Inventory buffer days

Risk exposure intensity includes:

* Profit sensitivity coefficient
* Contribution weight to enterprise risk

---
