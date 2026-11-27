# RAEC: Resource-Aware Execution Control

**Paper title:** Memory-Bounded Execution Control for Efficient Vision–Language Inference at the Satellite Edge

## Overview

Processing Earth observation imagery onboard a satellite can avoid waiting for a raw-image downlink. But a request that looked feasible when assigned may no longer fit the satellite’s memory budget or finish in time for a useful downlink.

RAEC is a request-time controller for onboard vision–language inference. The constellation planner decides **where** a request goes; the selected satellite uses its current memory, energy, queues, and ground-contact windows to decide **whether and how** to handle it.

## What RAEC does

- Estimates how long the model’s generated response may be and checks whether inference fits the onboard memory budget.
- Chooses among full inference, selective inference with a reduced visual input, raw-image downlink, and request rejection.
- Rechecks feasibility on the selected satellite before execution, rather than relying solely on the planner’s earlier view of available resources.
