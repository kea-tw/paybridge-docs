# Outgoing payment

A payer (a legal entity) pays a merchant's invoice by QR code or payment link from their online banking. The payment is checked and the funds are reserved synchronously, while the payment is sent to the NPN asynchronously, so online banking receives the final status through a webhook.

![Outgoing B2B payment](../diagrams/out/outgoing-payment.svg)

## Steps

1. Online banking retrieves the details of the merchant's payment link by its ID: `GET /v1/payment-links/{linkId}`.
2. After the payer confirms the payment, online banking creates it: `POST /v1/payments` with the `Idempotency-Key` header.
3. Payment Service reserves the funds in the core banking system and responds immediately with `202 Accepted` and the `PROCESSING` status.
4. The payment is sent to the NPN. Once the NPN confirms it, Payment Service publishes a debit posting, and online banking receives a webhook with the `COMPLETED` status.

!!! note "API reference for online banking"
    The Payment Service methods for online banking are not part of this demo project. They use the same status and error formats as the Merchant API.

!!! warning "Retrying a request"
    If you don't receive a response to `POST /v1/payments` (timeout, connection drop), retry the request **with the same** `Idempotency-Key`. The service returns the payment it has already created instead of creating a second one. With a new key, you risk debiting the payer twice.

## Payment statuses

![Payment status model](../diagrams/out/payment-statuses.svg)

| Status | Final | Description | Action |
| --- | --- | --- | --- |
| `CREATED` | No | The payment is accepted; funds are not reserved yet. | Wait. |
| `PROCESSING` | No | Funds are reserved; the payment has been sent to the NPN. | Wait for the webhook. |
| `UNKNOWN` | No | The NPN didn't respond within 30 seconds. The status will be determined during reconciliation. | Don't create a new payment; request the status again in 5 minutes. |
| `COMPLETED` | Yes | The payment is executed; funds are debited. | Show the payer a success message. |
| `REJECTED` | Yes | The payment is rejected by the bank or the NPN. The reservation is released. | Show the reason from the `reason` field. |
| `REFUNDED` | Yes | The payment has been fully refunded. | — |

After a partial refund, the status stays `COMPLETED`, and the total refunded amount is shown in the `refundedAmount` field.
