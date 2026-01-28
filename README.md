# RabbitMQ Email Sender Service

## Overview
This project implements an asynchronous email delivery service using RabbitMQ to decouple email request ingestion from email sending.

The system follows a Publish–Subscribe / Producer–Consumer messaging pattern, where email events are published to a RabbitMQ exchange and processed by background workers. This design enables high-throughput message handling, fault tolerance, and non-blocking REST API responses.

Asynchronous email processing allows the system to retry failed deliveries, handle transient SMTP issues, and maintain low API latency under load — a common pattern used in CPaaS and messaging platforms.

## Architecture
1. REST API publishes email events to RabbitMQ

2. RabbitMQ routes messages to a durable queue

3. Background consumers process messages and send emails via SMTP

4. Failures can be retried without impacting API responsiveness

## Key Features

1. Asynchronous email delivery using RabbitMQ

2. Publish–Subscribe messaging model

3. Background workers for email processing

4. Improved reliability through message queuing and retries

5. Non-blocking REST API design

6. Configurable via environment variables