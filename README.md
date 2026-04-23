# -SHAKTI-System-Hardening-And-Service-Conversion

## Overview

SHAKTI is a deterministic, config-driven energy intelligence pipeline designed to process multi-device time-series data and generate grid-level insights, signals, and actions.
The system is built with a focus on scalability, traceability, and real-world deployment readiness.

## System Architecture
Data → Validation → Metrics → Signals → Routing → Output → API → Dashboard

## Key Features
Config-driven rules (no hardcoded logic)

Validation layer (ALLOW / FLAG / REJECT)

Time-series intelligence (demand spike detection)

Grid-level signals (DEFICIT / SURPLUS / BALANCED)

Role & region-based routing (action engine)

Full traceability (input → computation → decision)

API service for integration

Interactive dashboard for monitoring

## Project Structure

data/              → Input dataset  

config/            → System configuration  

src/               → Core pipeline modules  

api/               → FastAPI service  

dashboard/         → Jason 

main.py            → Pipeline execution  

output.json        → Final results  

## Output Format

Each record contains:

{

  "device_id": "S1",
  
  "timestamp": "...",
  
  "status": "ALLOW / FLAG / REJECT",
  
  "signals": {...},
  
  "actions": [...],
  
  "trace": {...}
  
}

## Validation Logic

ALLOW → Valid data

FLAG → Supply < Demand (deficit condition) 

REJECT → Invalid / extreme data

## Signal Intelligence

Grid state (DEFICIT / SURPLUS / BALANCED)

Efficiency band (LOW / MEDIUM / HIGH)

Renewable band (LOW / MEDIUM / HIGH)

Demand spike detection (time-series)

## Use Cases

Energy grid monitoring

Demand-supply imbalance detection

Renewable optimization insights

Operational decision support

## Summary

A production-style SHAKTI system that transforms raw energy data into structured, explainable, and actionable intelligence, ready for integration with real-world platforms.
