# Dynamic Market-Aware Crop Advisor (DMCA)

An AI-powered agricultural decision support system that helps farmers maximize crop yield and profitability through intelligent recommendations and real-time adaptive guidance.

## Overview

The DMCA system addresses two critical gaps in traditional agricultural advisory systems:

1. **The Static Data Trap**: Most systems rely on outdated historical averages. DMCA uses real-time weather monitoring, satellite imagery (NDVI), and dynamic rerouting to provide adaptive guidance when conditions change.

2. **Market-Blind Recommendations**: Traditional systems ignore economic dynamics. DMCA integrates market intelligence, regional sowing intent analysis, and price forecasting to prevent oversupply and maximize farmer profits.

## Key Features

- **Comprehensive Lifecycle Guidance**: From crop selection through harvest and selling
- **Real-Time Weather Alerts**: Dynamic rerouting with quantified mitigation actions
- **Satellite Monitoring**: NDVI-based crop health tracking and growth stage detection
- **Market Intelligence**: Price trend analysis and oversupply risk detection
- **Multi-Channel Delivery**: SMS/IVR/USSD, mobile app, extension dashboard, and local kiosks
- **Explainable AI**: Full provenance tracking and transparent recommendations

## System Modes

1. **Pre-Planting**: Crop recommendations based on soil, water, weather, satellite data, and market conditions
2. **Post-Planting**: Real-time adaptive alerts with mitigation strategies when conditions change
3. **Harvest & Market**: Optimal harvest timing and market selling guidance

## Documentation

- [Requirements Document](.kiro/specs/crop-recommendation-system/requirements.md) - Detailed user stories and acceptance criteria
- [Design Document](.kiro/specs/crop-recommendation-system/design.md) - System architecture and implementation design

## Technology Stack

- **Data Sources**: Satellite imagery (Sentinel), weather APIs, mandi price feeds, farmer surveys
- **ML Models**: Gradient boosting (XGBoost/LightGBM) for yield prediction, time-series models for price forecasting
- **Storage**: Time-series database for NDVI/weather data, document store for field metadata
- **Delivery**: SMS gateway, mobile app (offline-capable), web dashboard

## Target Users

- **Farmers**: Primary beneficiaries receiving recommendations and alerts
- **Extension Agents**: Agricultural workers who validate and approve recommendations
- **Cooperatives**: Organizations coordinating regional planting and harvest strategies
- **Buyers**: Agricultural aggregators accessing harvest forecasts (opt-in)

## Safety & Ethics

- All recommendations are advisory and require extension agent validation
- Farmer data is anonymized by default with opt-in for sharing
- Transparent confidence scoring and model limitations disclosure
- Human-in-the-loop for all critical decisions

## Getting Started

Documentation is currently in the specification phase. Implementation tasks will be defined once the design is finalized.

## License

[To be determined]