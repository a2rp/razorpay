# Razorpay Notes

![razorpay notes overview](screenshot.png)

A beginner-friendly, chapter-based learning path for integrating and operating Razorpay payment products. The outline moves from payment fundamentals and API setup through checkout, verification, webhooks, refunds, subscriptions, reconciliation, security, and production readiness.

## Who these notes are for

These notes are for learners and developers who want to understand online payments and build reliable Razorpay integrations. Basic web development and HTTP familiarity are helpful; early lessons introduce the payment and API concepts step by step.

## How to use this repository

Study the lessons in order. Each lesson file is currently an empty placeholder for its future beginner-friendly lesson, examples, exercises, challenges, and answers. Confirm current product availability, API behavior, and account requirements in the official Razorpay documentation before using an integration in production.

## Lessons

### Foundations and account setup

1. [Payments and Razorpay overview](lessons/001-payments-and-razorpay-overview.md)
2. [Payment lifecycle and key terminology](lessons/002-payment-lifecycle-and-key-terminology.md)
3. [Merchant account onboarding and dashboard tour](lessons/003-merchant-account-onboarding-and-dashboard-tour.md)
4. [Razorpay products and choosing an integration](lessons/004-razorpay-products-and-choosing-an-integration.md)
5. [Test mode, live mode, and environment planning](lessons/005-test-mode-live-mode-and-environment-planning.md)
6. [API keys, key rotation, and secret handling](lessons/006-api-keys-key-rotation-and-secret-handling.md)

### API and integration fundamentals

7. [REST API basics and request structure](lessons/007-rest-api-basics-and-request-structure.md)
8. [Authentication, headers, and API permissions](lessons/008-authentication-headers-and-api-permissions.md)
9. [Responses, pagination, and data formats](lessons/009-responses-pagination-and-data-formats.md)
10. [Errors, retries, timeouts, and troubleshooting](lessons/010-errors-retries-timeouts-and-troubleshooting.md)
11. [Idempotency and safe duplicate prevention](lessons/011-idempotency-and-safe-duplicate-prevention.md)
12. [SDKs, supported languages, and version management](lessons/012-sdks-supported-languages-and-version-management.md)

### Accepting payments

13. [Orders API and order lifecycle](lessons/013-orders-api-and-order-lifecycle.md)
14. [Standard Checkout integration overview](lessons/014-standard-checkout-integration-overview.md)
15. [Frontend Checkout integration](lessons/015-frontend-checkout-integration.md)
16. [Backend order creation and payment confirmation](lessons/016-backend-order-creation-and-payment-confirmation.md)
17. [Cards, tokenization, and saved payment methods](lessons/017-cards-tokenization-and-saved-payment-methods.md)
18. [UPI, collect, intent, and QR payments](lessons/018-upi-collect-intent-and-qr-payments.md)
19. [Netbanking, wallets, EMI, and other payment methods](lessons/019-netbanking-wallets-emi-and-other-payment-methods.md)
20. [Payment status, callbacks, and customer experience](lessons/020-payment-status-callbacks-and-customer-experience.md)

### Verification and webhooks

21. [Payment signature verification](lessons/021-payment-signature-verification.md)
22. [Webhooks: concepts and event-driven workflows](lessons/022-webhooks-concepts-and-event-driven-workflows.md)
23. [Webhook setup, event selection, and endpoint design](lessons/023-webhook-setup-event-selection-and-endpoint-design.md)
24. [Webhook signature validation and secure handling](lessons/024-webhook-signature-validation-and-secure-handling.md)
25. [Retries, duplicate events, ordering, and replay safety](lessons/025-retries-duplicate-events-ordering-and-replay-safety.md)
26. [Testing webhooks locally and in test mode](lessons/026-testing-webhooks-locally-and-in-test-mode.md)

### Payment operations

27. [Fetching and managing payments](lessons/027-fetching-and-managing-payments.md)
28. [Full and partial refunds](lessons/028-full-and-partial-refunds.md)
29. [Settlements, settlement lifecycle, and reports](lessons/029-settlements-settlement-lifecycle-and-reports.md)
30. [Reconciliation and matching payment records](lessons/030-reconciliation-and-matching-payment-records.md)
31. [Disputes, chargebacks, and evidence workflows](lessons/031-disputes-chargebacks-and-evidence-workflows.md)
32. [Payment failures, declines, and customer support](lessons/032-payment-failures-declines-and-customer-support.md)

### Razorpay products

33. [Payment Links and link-based collections](lessons/033-payment-links-and-link-based-collections.md)
34. [Invoices and invoice payment workflows](lessons/034-invoices-and-invoice-payment-workflows.md)
35. [Subscriptions, plans, and recurring payments](lessons/035-subscriptions-plans-and-recurring-payments.md)
36. [Customers, saved cards, and recurring mandates](lessons/036-customers-saved-cards-and-recurring-mandates.md)
37. [Offers, discounts, and promotional payment flows](lessons/037-offers-discounts-and-promotional-payment-flows.md)
38. [QR codes and in-person collections](lessons/038-qr-codes-and-in-person-collections.md)
39. [Payment Pages and no-code collection options](lessons/039-payment-pages-and-no-code-collection-options.md)

### Platforms, payouts, and extensions

40. [Razorpay Route and marketplace payments](lessons/040-razorpay-route-and-marketplace-payments.md)
41. [Linked accounts, transfers, and settlements for platforms](lessons/041-linked-accounts-transfers-and-settlements-for-platforms.md)
42. [RazorpayX overview and payout fundamentals](lessons/042-razorpayx-overview-and-payout-fundamentals.md)
43. [Payout APIs, approvals, and payout webhooks](lessons/043-payout-apis-approvals-and-payout-webhooks.md)
44. [Plugins and e-commerce platform integrations](lessons/044-plugins-and-e-commerce-platform-integrations.md)
45. [Mobile app integrations and deep links](lessons/045-mobile-app-integrations-and-deep-links.md)

### Security and compliance

46. [Secure payment architecture and PCI-aware design](lessons/046-secure-payment-architecture-and-pci-aware-design.md)
47. [Protecting keys, customer data, and payment endpoints](lessons/047-protecting-keys-customer-data-and-payment-endpoints.md)
48. [HTTPS, input validation, and common integration risks](lessons/048-https-input-validation-and-common-integration-risks.md)
49. [Privacy, data retention, and operational controls](lessons/049-privacy-data-retention-and-operational-controls.md)
50. [Access control, audit trails, and team practices](lessons/050-access-control-audit-trails-and-team-practices.md)

### Testing, launch, and operations

51. [Test cards, UPI, and simulated payment scenarios](lessons/051-test-cards-upi-and-simulated-payment-scenarios.md)
52. [End-to-end integration testing and test checklists](lessons/052-end-to-end-integration-testing-and-test-checklists.md)
53. [Going live: production readiness and launch checklist](lessons/053-going-live-production-readiness-and-launch-checklist.md)
54. [Logging, monitoring, alerts, and incident response](lessons/054-logging-monitoring-alerts-and-incident-response.md)
55. [Performance, reliability, and graceful failure handling](lessons/055-performance-reliability-and-graceful-failure-handling.md)
56. [Deployment patterns and environment configuration](lessons/056-deployment-patterns-and-environment-configuration.md)

### Projects and reference

57. [Build a basic checkout integration: guided project](lessons/057-build-a-basic-checkout-integration-guided-project.md)
58. [Build subscriptions and webhook processing: guided project](lessons/058-build-subscriptions-and-webhook-processing-guided-project.md)
59. [Build a payment reconciliation workflow: guided project](lessons/059-build-a-payment-reconciliation-workflow-guided-project.md)
60. [Common integration recipes and troubleshooting guide](lessons/060-common-integration-recipes-and-troubleshooting-guide.md)
61. [Glossary, review checklist, and next steps](lessons/061-glossary-review-checklist-and-next-steps.md)

## Learning and safety note

Payment integrations handle sensitive transactions. Keep secret keys out of source code and client-side bundles, validate payment signatures on a trusted server, and use HTTPS. This repository is educational material, not legal, financial, or compliance advice.

## Official references

- [Razorpay Documentation](https://razorpay.com/docs/)
- [Razorpay API reference](https://razorpay.com/docs/api/)
- [Razorpay security checklist](https://razorpay.com/security/checklist)

Product availability, account eligibility, API fields, payment methods, security requirements, and operational procedures can change. Use the current official documentation and your Dashboard as the source of truth; update these learning notes when the documented behavior changes.
