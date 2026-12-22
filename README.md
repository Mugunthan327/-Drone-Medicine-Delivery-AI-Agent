# Drone Medicine Delivery AI Agent

## Project Overview
An AI-powered drone medicine delivery planning and safety evaluation system built using n8n and AI agents.

## Workflow Features
- Webhook-based medicine delivery requests
- Input validation using Guardrail
- AI-powered drone selection and delivery planning
- Independent safety evaluation using a Critic AI Agent
- Risk-based delivery classification
- Human approval for high-risk deliveries
- Automatic rejection of unsafe delivery requests
- Final delivery status response

## Technology Stack
- n8n
- AI Agent
- Google Gemini
- JavaScript
- Webhooks
- Human-in-the-loop approval

## Test Scenarios
1. MED-101 – Low-risk delivery
2. MED-102 – High-risk delivery with human approval
3. MED-104 – Unsafe delivery rejection
4. MED-106 – Invalid request rejection

## Important Note
This project is a simulated AI decision-support workflow. It does not control real drones or authorize actual flight operations.

## Setup
1. Import the workflow JSON into n8n.
2. Configure your own Gemini credentials.
3. Configure the webhook and human approval Wait node.
4. Activate the workflow and test using Postman.


