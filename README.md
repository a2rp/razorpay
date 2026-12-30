# Razorpay Notes

A beginner-friendly, chapter-based learning path for integrating and operating Razorpay payment products. The outline moves from payment fundamentals and API setup through checkout, verification, webhooks, refunds, subscriptions, reconciliation, security, and production readiness.

## Who these notes are for

These notes are for learners and developers who want to understand online payments and build reliable Razorpay integrations. Basic web development and HTTP familiarity are helpful; early chapters introduce the payment and API concepts step by step.

## How to use this repository

Study the chapters in order. Each chapter file is currently an empty placeholder for its future beginner-friendly lesson, examples, exercises, challenges, and answers. Confirm current product availability, API behavior, and account requirements in the official Razorpay documentation before using an integration in production.

## Chapters

### Foundations and account setup

1. [Payments and Razorpay overview](notes/001-payments-and-razorpay-overview.md)
2. [Payment lifecycle and key terminology](notes/002-payment-lifecycle-and-key-terminology.md)
3. [Merchant account onboarding and dashboard tour](notes/003-merchant-account-onboarding-and-dashboard-tour.md)
4. [Razorpay products and choosing an integration](notes/004-razorpay-products-and-choosing-an-integration.md)
5. [Test mode, live mode, and environment planning](notes/005-test-mode-live-mode-and-environment-planning.md)
6. [API keys, key rotation, and secret handling](notes/006-api-keys-key-rotation-and-secret-handling.md)

### API and integration fundamentals

7. [REST API basics and request structure](notes/007-rest-api-basics-and-request-structure.md)
8. [Authentication, headers, and API permissions](notes/008-authentication-headers-and-api-permissions.md)
9. [Responses, pagination, and data formats](notes/009-responses-pagination-and-data-formats.md)
10. [Errors, retries, timeouts, and troubleshooting](notes/010-errors-retries-timeouts-and-troubleshooting.md)
11. [Idempotency and safe duplicate prevention](notes/011-idempotency-and-safe-duplicate-prevention.md)
12. [SDKs, supported languages, and version management](notes/012-sdks-supported-languages-and-version-management.md)

### Accepting payments

13. [Orders API and order lifecycle](notes/013-orders-api-and-order-lifecycle.md)
14. [Standard Checkout integration overview](notes/014-standard-checkout-integration-overview.md)
15. [Frontend Checkout integration](notes/015-frontend-checkout-integration.md)
16. [Backend order creation and payment confirmation](notes/016-backend-order-creation-and-payment-confirmation.md)
17. [Cards, tokenization, and saved payment methods](notes/017-cards-tokenization-and-saved-payment-methods.md)
18. [UPI, collect, intent, and QR payments](notes/018-upi-collect-intent-and-qr-payments.md)
19. [Netbanking, wallets, EMI, and other payment methods](notes/019-netbanking-wallets-emi-and-other-payment-methods.md)
20. [Payment status, callbacks, and customer experience](notes/020-payment-status-callbacks-and-customer-experience.md)

### Verification and webhooks

21. [Payment signature verification](notes/021-payment-signature-verification.md)
22. [Webhooks: concepts and event-driven workflows](notes/022-webhooks-concepts-and-event-driven-workflows.md)
23. [Webhook setup, event selection, and endpoint design](notes/023-webhook-setup-event-selection-and-endpoint-design.md)
24. [Webhook signature validation and secure handling](notes/024-webhook-signature-validation-and-secure-handling.md)
25. [Retries, duplicate events, ordering, and replay safety](notes/025-retries-duplicate-events-ordering-and-replay-safety.md)
26. [Testing webhooks locally and in test mode](notes/026-testing-webhooks-locally-and-in-test-mode.md)

### Payment operations

27. [Fetching and managing payments](notes/027-fetching-and-managing-payments.md)
28. [Full and partial refunds](notes/028-full-and-partial-refunds.md)
29. [Settlements, settlement lifecycle, and reports](notes/029-settlements-settlement-lifecycle-and-reports.md)
30. [Reconciliation and matching payment records](notes/030-reconciliation-and-matching-payment-records.md)
31. [Disputes, chargebacks, and evidence workflows](notes/031-disputes-chargebacks-and-evidence-workflows.md)
32. [Payment failures, declines, and customer support](notes/032-payment-failures-declines-and-customer-support.md)

### Razorpay products

33. [Payment Links and link-based collections](notes/033-payment-links-and-link-based-collections.md)
34. [Invoices and invoice payment workflows](notes/034-invoices-and-invoice-payment-workflows.md)
35. [Subscriptions, plans, and recurring payments](notes/035-subscriptions-plans-and-recurring-payments.md)
36. [Customers, saved cards, and recurring mandates](notes/036-customers-saved-cards-and-recurring-mandates.md)
37. [Offers, discounts, and promotional payment flows](notes/037-offers-discounts-and-promotional-payment-flows.md)
38. [QR codes and in-person collections](notes/038-qr-codes-and-in-person-collections.md)
39. [Payment Pages and no-code collection options](notes/039-payment-pages-and-no-code-collection-options.md)

### Platforms, payouts, and extensions

40. [Razorpay Route and marketplace payments](notes/040-razorpay-route-and-marketplace-payments.md)
41. [Linked accounts, transfers, and settlements for platforms](notes/041-linked-accounts-transfers-and-settlements-for-platforms.md)
42. [RazorpayX overview and payout fundamentals](notes/042-razorpayx-overview-and-payout-fundamentals.md)
43. [Payout APIs, approvals, and payout webhooks](notes/043-payout-apis-approvals-and-payout-webhooks.md)
44. [Plugins and e-commerce platform integrations](notes/044-plugins-and-e-commerce-platform-integrations.md)
45. [Mobile app integrations and deep links](notes/045-mobile-app-integrations-and-deep-links.md)

### Security and compliance

46. [Secure payment architecture and PCI-aware design](notes/046-secure-payment-architecture-and-pci-aware-design.md)
47. [Protecting keys, customer data, and payment endpoints](notes/047-protecting-keys-customer-data-and-payment-endpoints.md)
48. [HTTPS, input validation, and common integration risks](notes/048-https-input-validation-and-common-integration-risks.md)
49. [Privacy, data retention, and operational controls](notes/049-privacy-data-retention-and-operational-controls.md)
50. [Access control, audit trails, and team practices](notes/050-access-control-audit-trails-and-team-practices.md)

### Testing, launch, and operations

51. [Test cards, UPI, and simulated payment scenarios](notes/051-test-cards-upi-and-simulated-payment-scenarios.md)
52. [End-to-end integration testing and test checklists](notes/052-end-to-end-integration-testing-and-test-checklists.md)
53. [Going live: production readiness and launch checklist](notes/053-going-live-production-readiness-and-launch-checklist.md)
54. [Logging, monitoring, alerts, and incident response](notes/054-logging-monitoring-alerts-and-incident-response.md)
55. [Performance, reliability, and graceful failure handling](notes/055-performance-reliability-and-graceful-failure-handling.md)
56. [Deployment patterns and environment configuration](notes/056-deployment-patterns-and-environment-configuration.md)

### Projects and reference

57. [Build a basic checkout integration: guided project](notes/057-build-a-basic-checkout-integration-guided-project.md)
58. [Build subscriptions and webhook processing: guided project](notes/058-build-subscriptions-and-webhook-processing-guided-project.md)
59. [Build a payment reconciliation workflow: guided project](notes/059-build-a-payment-reconciliation-workflow-guided-project.md)
60. [Common integration recipes and troubleshooting guide](notes/060-common-integration-recipes-and-troubleshooting-guide.md)
61. [Glossary, review checklist, and next steps](notes/061-glossary-review-checklist-and-next-steps.md)

## Learning and safety note

Payment integrations handle sensitive transactions. Keep secret keys out of source code and client-side bundles, validate payment signatures on a trusted server, and use HTTPS. This repository is educational material, not legal, financial, or compliance advice.

## Official references

- [Razorpay Documentation](https://razorpay.com/docs/)
- [Razorpay API reference](https://razorpay.com/docs/api/)
- [Razorpay security checklist](https://razorpay.com/security/checklist)

Product availability, account eligibility, API fields, payment methods, security requirements, and operational procedures can change. Use the current official documentation and your Dashboard as the source of truth; update these learning notes when the documented behavior changes.
