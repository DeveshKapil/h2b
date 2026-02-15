# Requirements Document

## Introduction

The Dynamic Market-Aware Crop Advisor (DMCA) is an AI-powered agricultural decision support system that analyzes multiple data sources to provide farmers with optimal crop recommendations and real-time adaptive guidance. The system goes beyond traditional static recommendations by incorporating real-time weather monitoring, satellite-based remote sensing, market intelligence, and dynamic adaptation capabilities to maximize both crop yield and farmer profitability. The system is designed with a human-in-the-loop approach, requiring extension agent approval for major recommendations, and prioritizes low-connectivity deployment through SMS/IVR/USSD channels alongside Android offline apps.

## Glossary

- **System**: The Dynamic Market-Aware Crop Advisor (DMCA)
- **Farmer**: The primary end user who receives crop recommendations and guidance
- **Extension_Agent**: Agricultural extension worker or cooperative manager who validates and approves recommendations
- **Crop_Recommendation**: A suggested crop with projected yield, profit, water requirement, and confidence metrics
- **Soil_Sample**: Laboratory or field analysis results including texture, pH, organic carbon, and NPK estimates
- **Weather_Condition**: Current and forecasted meteorological data including temperature, rainfall, humidity, and wind
- **Water_Availability**: Measured or estimated water resources accessible for irrigation, specified in hours per week or volume
- **Sowing_Intent**: Aggregated data on what crops other farmers in the region plan to plant, detected via surveys or satellite
- **Mandi_Price**: Current market price for crops at agricultural market yards (mandis)
- **Adaptive_Alert**: Real-time notification with actionable guidance when conditions change post-planting
- **Market_Intelligence**: Analysis of regional planting patterns, price trends, and buyer demand to predict supply-demand dynamics
- **Planting_Phase**: The period before crops are planted in the field
- **Post_Planting_Phase**: The period after crops have been planted and are growing
- **NDVI**: Normalized Difference Vegetation Index from satellite imagery indicating crop vigor
- **Confidence_Score**: A quantified measure of recommendation reliability based on data quality and model certainty
- **Provenance_Record**: Complete audit trail of data sources, model version, and factors used in a recommendation
- **Growth_Stage**: The current developmental phase of a planted crop (germination, vegetative, flowering, maturation)
- **Mitigation_Action**: Specific intervention recommended to protect crops from adverse conditions

## Requirements

### Requirement 1: Crop Recommendation Generation

**User Story:** As a farmer, I want to receive crop recommendations based on my specific conditions, so that I can choose crops that will maximize both quality and quantity.

#### Acceptance Criteria

1. WHEN a Farmer provides Soil_Sample data, Water_Availability data, and Weather_Condition data, THE System SHALL generate at least one Crop_Recommendation
2. WHEN generating Crop_Recommendations, THE System SHALL include projected quality metrics for each recommended crop
3. WHEN generating Crop_Recommendations, THE System SHALL include projected quantity metrics for each recommended crop
4. WHEN multiple crops are suitable, THE System SHALL rank Crop_Recommendations by combined quality and quantity potential
5. WHEN Soil_Sample data indicates nutrient deficiencies, THE System SHALL only recommend crops compatible with the soil condition or suggest amendments

### Requirement 2: Real-Time Weather Monitoring

**User Story:** As a farmer, I want the system to monitor weather conditions continuously, so that I receive timely alerts when conditions change significantly.

#### Acceptance Criteria

1. WHEN Weather_Condition data is updated, THE System SHALL process the new data within 5 minutes
2. WHEN a significant weather change is detected during Post_Planting_Phase, THE System SHALL generate an Adaptive_Alert within 10 minutes
3. WHEN Weather_Condition forecasts indicate adverse events (heatwaves, frost, storms), THE System SHALL generate preventive Adaptive_Alerts at least 24 hours in advance
4. WHEN Weather_Condition data becomes unavailable, THE System SHALL log the outage and continue operating with the most recent available data

### Requirement 3: Dynamic Adaptive Guidance

**User Story:** As a farmer, I want to receive updated guidance when conditions change after planting, so that I can take action to protect my crops and maximize yield.

#### Acceptance Criteria

1. WHEN the System detects adverse Weather_Conditions during Post_Planting_Phase, THE System SHALL generate Adaptive_Alerts with specific mitigation actions
2. WHEN generating Adaptive_Alerts, THE System SHALL include quantified recommendations (e.g., "increase irrigation by 20%")
3. WHEN Weather_Conditions improve after an adverse event, THE System SHALL generate Adaptive_Alerts to adjust previous recommendations
4. WHEN multiple adverse conditions occur simultaneously, THE System SHALL prioritize Adaptive_Alerts by crop survival impact
5. IF a Farmer has not planted crops, THEN THE System SHALL provide Crop_Recommendations rather than Adaptive_Alerts

### Requirement 4: Market Intelligence Integration

**User Story:** As a farmer, I want crop recommendations that consider market conditions, so that I can maximize my profit and avoid market crashes from oversupply.

#### Acceptance Criteria

1. WHEN generating Crop_Recommendations, THE System SHALL incorporate current Mandi_Price data for all recommended crops
2. WHEN generating Crop_Recommendations, THE System SHALL incorporate regional Sowing_Intent data to predict future supply
3. WHEN Sowing_Intent data indicates high regional planting of a specific crop, THE System SHALL adjust that crop's recommendation ranking downward
4. WHEN Mandi_Price trends show increasing prices for a crop, THE System SHALL adjust that crop's recommendation ranking upward
5. WHEN displaying Crop_Recommendations, THE System SHALL show projected profit estimates based on Market_Intelligence

### Requirement 5: Soil Analysis Processing

**User Story:** As a farmer, I want the system to analyze my soil samples accurately, so that recommendations match my soil's capabilities.

#### Acceptance Criteria

1. WHEN a Farmer submits Soil_Sample data, THE System SHALL validate that all required parameters (pH, nitrogen, phosphorus, potassium, organic matter) are present
2. WHEN Soil_Sample data is incomplete, THE System SHALL request the missing parameters before generating Crop_Recommendations
3. WHEN Soil_Sample data indicates extreme values (pH below 4 or above 9), THE System SHALL flag the data for verification
4. WHEN processing Soil_Sample data, THE System SHALL identify nutrient deficiencies and include them in the recommendation logic
5. WHEN Soil_Sample data is older than 12 months, THE System SHALL notify the Farmer that updated testing is recommended

### Requirement 6: Water Availability Assessment

**User Story:** As a farmer, I want the system to account for my water resources, so that I don't plant crops I cannot adequately irrigate.

#### Acceptance Criteria

1. WHEN a Farmer provides Water_Availability data, THE System SHALL validate that the quantity and reliability metrics are specified
2. WHEN Water_Availability is below the minimum threshold for a crop, THE System SHALL exclude that crop from Crop_Recommendations
3. WHEN Water_Availability is limited, THE System SHALL prioritize drought-resistant crops in Crop_Recommendations
4. WHEN generating Adaptive_Alerts for irrigation, THE System SHALL verify that recommended water usage does not exceed Water_Availability
5. WHEN Water_Availability changes during Post_Planting_Phase, THE System SHALL update irrigation recommendations accordingly

### Requirement 7: Multi-Factor Optimization

**User Story:** As a farmer, I want recommendations that balance agronomic suitability with economic viability, so that I achieve both good yields and good profits.

#### Acceptance Criteria

1. WHEN generating Crop_Recommendations, THE System SHALL compute a composite score combining soil suitability, water requirements, weather compatibility, and market potential
2. WHEN two crops have similar agronomic scores, THE System SHALL rank the crop with higher market potential first
3. WHEN a crop has excellent market potential but poor agronomic fit, THE System SHALL rank it lower than crops with balanced scores
4. WHEN displaying Crop_Recommendations, THE System SHALL show the breakdown of agronomic score and market score separately
5. WHEN all factors are equal, THE System SHALL prioritize crops with shorter growing seasons

### Requirement 8: Alert Prioritization and Delivery

**User Story:** As a farmer, I want to receive the most critical alerts first, so that I can focus on actions that have the greatest impact on my crops.

#### Acceptance Criteria

1. WHEN multiple Adaptive_Alerts are generated simultaneously, THE System SHALL rank them by urgency (immediate, within 24 hours, within 7 days)
2. WHEN an Adaptive_Alert requires immediate action, THE System SHALL mark it as high priority
3. WHEN delivering Adaptive_Alerts, THE System SHALL include the time window for effective action
4. WHEN an Adaptive_Alert becomes obsolete due to changed conditions, THE System SHALL mark it as resolved
5. WHEN a Farmer acknowledges an Adaptive_Alert, THE System SHALL record the acknowledgment timestamp

### Requirement 9: Regional Sowing Intent Analysis

**User Story:** As a farmer, I want to know what other farmers in my region are planting, so that I can avoid crops that will be oversupplied.

#### Acceptance Criteria

1. WHEN Sowing_Intent data is available for the region, THE System SHALL incorporate it into Market_Intelligence analysis
2. WHEN Sowing_Intent indicates that more than 40% of regional farmers plan to plant the same crop, THE System SHALL generate a market oversupply warning
3. WHEN Sowing_Intent data is unavailable, THE System SHALL use historical planting patterns as a fallback
4. WHEN displaying Market_Intelligence, THE System SHALL show the percentage of regional farmers planning to plant each crop
5. WHEN Sowing_Intent changes significantly during Planting_Phase, THE System SHALL update Crop_Recommendations accordingly

### Requirement 10: Historical Data and Learning

**User Story:** As a farmer, I want the system to learn from past seasons, so that recommendations improve over time based on actual outcomes.

#### Acceptance Criteria

1. WHEN a growing season completes, THE System SHALL record actual yield and quality outcomes for planted crops
2. WHEN actual outcomes differ significantly from predictions, THE System SHALL adjust its recommendation models
3. WHEN a Farmer provides feedback on recommendation accuracy, THE System SHALL incorporate the feedback into future recommendations
4. WHEN historical data shows consistent patterns for a region, THE System SHALL weight those patterns in Crop_Recommendations
5. WHEN insufficient historical data exists for a region, THE System SHALL rely more heavily on scientific crop models

### Requirement 11: Data Validation and Quality

**User Story:** As a system administrator, I want all input data to be validated, so that recommendations are based on accurate and reliable information.

#### Acceptance Criteria

1. WHEN any input data is received, THE System SHALL validate that values are within scientifically plausible ranges
2. WHEN Weather_Condition data contains anomalies, THE System SHALL flag the data and request verification
3. WHEN Mandi_Price data shows sudden price spikes (more than 50% change), THE System SHALL verify the data before using it
4. WHEN data validation fails, THE System SHALL log the error and notify the administrator
5. WHEN critical data sources are unavailable for more than 6 hours, THE System SHALL generate a system health alert

### Requirement 12: Recommendation Explanation

**User Story:** As a farmer, I want to understand why specific crops are recommended, so that I can make informed decisions and trust the system.

#### Acceptance Criteria

1. WHEN displaying a Crop_Recommendation, THE System SHALL provide a summary explanation of the key factors influencing the recommendation
2. WHEN a crop is not recommended despite good market prices, THE System SHALL explain the agronomic limitations
3. WHEN Adaptive_Alerts are issued, THE System SHALL explain what conditions triggered the alert
4. WHEN a Farmer requests detailed reasoning, THE System SHALL provide the complete factor breakdown with weights
5. WHEN recommendations change from previous seasons, THE System SHALL highlight what factors changed
