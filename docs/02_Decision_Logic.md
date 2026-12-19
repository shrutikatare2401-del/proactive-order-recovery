# Decision Logic — Proactive Order Recovery

## Purpose

This document translates the BRD into decision steps for the two
proposed automation workflows.

## Automation 1: Cancellation

1. Receive the customer’s request ID and order ID.
2. If the request ID has already been processed, return the previous result.
3. If the order cannot be found, reject the request and log the reason.
4. If the order is already cancelled, return its existing status.
5. If payment or fulfilment data is missing, unclear or stale, send the case
   for manual review.
6. If fulfilment has started, do not automatically cancel; send for review.
7. If payment is captured and fulfilment has not started, cancel the
   sandbox order and create one mock refund request.
8. Record the decision, action and outcome in the audit log.

## Automation 2: Delivery Exception

1. Check orders on a daily schedule.
2. Close any active delivery exception if an order is delivered or cancelled.
3. Check whether the order has a reliable status and estimated delivery date.
   If not, send it for review.
4. If the estimated delivery date has passed and the order is not delivered,
   flag it as delayed.
5. Otherwise, if the order is not dispatched and the estimated delivery date
   is within the next 48 hours, flag it as at risk.
6. Create or update the exception without sending duplicate alerts.
7. Record the decision and send a mock notification or route it for review.

## Data and limitations

The workflows will use synthetic sandbox orders and mock notifications.
They will not cancel real orders or issue real refunds.
