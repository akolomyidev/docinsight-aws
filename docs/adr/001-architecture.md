# ADR-001: DocInsight Architecture

- Status: Proposed
- Date: 2026-12-17

## Context

DocInsight is a serverless AI-powered document analysis
application built on AWS.

The project aims to demonstrate cloud-native architecture,
event-driven processing, Infrastructure as Code, and
AI integration using .NET and Python.

The system should be secure, maintainable, and
cost-efficient.

## Decision

We will implement an event-driven serverless architecture
using the following technologies:

- AWS Region: `eu-central-1`
- Ingest service: `.NET 10`
- Analyzer service: `Python 3.13`
- Infrastructure as Code: `AWS SAM`
- Document storage: `Amazon S3`
- Message queue: `Amazon SQS`
- Database: `Amazon DynamoDB`
- AI service: `Amazon Bedrock`
- Monitoring: `Amazon CloudWatch`
- Monthly cost limit: `$25`

The Amazon Bedrock model will be selected in Week 6.

## Components

| Component | Responsibility |
|---|---|
| Amazon S3 | Store uploaded documents |
| Ingest Lambda | Process S3 events and enqueue analysis tasks |
| Amazon SQS | Decouple ingestion from document analysis |
| Analyzer Lambda | Retrieve documents and perform AI analysis |
| Amazon Bedrock | Provide AI inference capabilities |
| DynamoDB | Store processing status and analysis results |
| CloudWatch | Provide structured logs and monitoring |
| AWS SAM | Define and deploy AWS infrastructure |

### Architecture Diagram

```mermaid
flowchart TD
    User[User] -->|Upload document| S3[Amazon S3]
    S3 -->|ObjectCreated| Ingest[Ingest Lambda - .NET 10]
    Ingest -->|Send message| SQS[Amazon SQS]
    SQS -->|Trigger| Analyzer[Analyzer Lambda - Python 3.13]
    Analyzer -->|Read document| S3
    Analyzer -->|AI inference| Bedrock[Amazon Bedrock]
    Bedrock -->|Analysis response| Analyzer
    Analyzer -->|Save results| DB[Amazon DynamoDB]
    Ingest -.-> Logs[Amazon CloudWatch]
    Analyzer -.-> Logs
```

## Out of Scope

- Custom frontend application
- User authentication and multi-tenancy
- Production-scale infrastructure
- Multi-region deployment
- Custom AI model training
- Advanced RAG and vector database integration

## Risks

| Risk | Mitigation |
|---|---|
| Unexpected AWS costs | Configure AWS Budgets and billing alerts |
| Sensitive document exposure | Block public access and enable encryption |
| Duplicate event processing | Implement idempotent processing |
| Processing failures | Configure retries and a dead-letter queue |
| Excessive log storage | Set CloudWatch log retention to 14 days |
| AI model limitations | Evaluate Bedrock models in Week 6 |

Only synthetic or non-sensitive documents will be used
during development.