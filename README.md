# Integrating Payment Gateways in .NET 10 with Paymob: The Complete Guide from Zero to Mastery

> A complete, self-contained, step-by-step, line-by-line, word-by-word engineering textbook on integrating online payment gateways into ASP.NET Core (.NET 10) Web API and MVC applications — using **Paymob** as our production-grade primary gateway, starting from absolute zero payment knowledge and ending at enterprise mastery.

**Audience:** Absolute beginners who have never integrated a payment gateway before, as well as mid-level and senior .NET developers who have wired up a basic checkout page once but want to master the full financial, cryptographic, architectural, and operational discipline required to move real money safely in production.

**Platform:** **.NET 10 (LTS)** · **C# 14** · **ASP.NET Core Web API & MVC** · **Entity Framework Core 10** · **SQL Server** · **Paymob Modern Intention API (Unified Checkout v1) & Classic 3-Step Accept API**.

**Promise of this guide:** By the time you finish the last chapter and the Capstone project, you will not merely know how to "call Paymob's API." You will be able to explain every hop a card payment takes across banks and networks, implement both Paymob's modern Unified Checkout and classic 3-step/wallet flows, verify HMAC-SHA512 webhooks without timing-attack vulnerabilities, design an idempotent payment ledger and state machine that survives retries and race conditions, implement captures, voids, partial refunds, saved cards (MOTO/recurring), and background reconciliation, abstract your payment layer cleanly for multiple gateways (Paymob, Stripe, Fawry, Tap), and test the entire lifecycle locally without spending a single piastre.

---

## How to Read This Guide

This single file is a complete, self-contained course organized into **5 Parts, 15 Chapters, and 4 Appendices**. Every chapter stands on the shoulders of the chapter before it, so read from top to bottom with your IDE and terminal open.

- **Part I: Foundations of Online Payments & Paymob (Chapters 1–3)** teaches you the complete financial, security, and historical foundation of online payments, dissects Paymob's MENA ecosystem and dashboard, and sets up your .NET 10 workshop, secret management, strongly-typed configuration, and local webhook tunnel.
- **Part II: Mastering Paymob's APIs (Chapters 4–6)** builds a resilient, production-grade `HttpClient` infrastructure, then walks you line-by-line through **both** Paymob's modern **Intention API (Unified Checkout)** and Paymob's **Classic 3-Step Accept API** (including card iframes, mobile wallets like Vodafone Cash, and Kiosk payments).
- **Part III: Security, Webhooks, Database Integrity & State Management (Chapters 7–9)** covers the single most dangerous area of payment engineering: webhooks vs. redirects, cryptographic HMAC-SHA512 verification (every single field, edge case, and constant-time comparison), financial database ledgers, state machines, idempotency keys, and concurrency control.
- **Part IV: Advanced Payment Operations & Enterprise Architecture (Chapters 10–12)** unlocks real-world production capabilities: Auth & Capture, Void vs. Full/Partial Refunds, Transaction Inquiry & Reconciliation Workers, Saved Card Tokenization (Card-on-File, CIT/MIT, MOTO recurring billing), and Clean Architecture multi-gateway abstraction using .NET keyed DI.
- **Part V: Testing, Observability, Capstone & Production Mastery (Chapters 13–15 + Appendices)** teaches deterministic unit/integration testing, OpenTelemetry payment observability, PCI-DSS hardening, a 20-point Go-Live playbook, and a complete end-to-end **ShopPay** capstone application tying all 15 chapters together.

### Conventions Used in This Guide

| Convention | Meaning |
| --- | --- |
| `code in backticks` | A C# keyword, type, method, JSON property, HTTP header, or file name. |
| `csharp` code blocks | Real, compilable .NET 10 / C# 14 code with numbered lines (`// 1`, `// 2`, ...). |
| `json` / `http` blocks | Exact Paymob HTTP requests, headers, and JSON payloads. |
| `bash` / `powershell` blocks | Commands you run in your terminal (`dotnet`, `ngrok`, `devtunnel`). |
| **BAD** code | A common naive implementation that causes security holes, lost money, or race conditions. |
| **GOOD** code | The production-hardened pattern you should ship. |
| **Line N** | A line-by-line explanation of line `N` in the code block immediately above it. |
| **WORD BY WORD** | Every token of a critical C# declaration or payment formula dissected individually. |
| **RULE** | A non-negotiable engineering law of payment systems — memorize it. |
| `<details>` blocks | Clickable collapsible quiz answers and exercise solutions so you can test yourself first. |

### The Chapter Recipe

Every chapter follows the same predictable learning structure so you always know where you are:

1. **Introduction & Mental Model** — what the concept is in plain English, anchored by a concrete real-world analogy.
2. **History & Origin** — why this mechanism was invented and what real-world failures created it.
3. **What It Provides** — concrete capabilities, guarantees, and reference tables.
4. **Why You Need It** — real production scenarios (and when *not* to use it).
5. **Exhaustive Subchapters (`X.1`, `X.2`, ...)** — deep theory, under-the-hood mechanics, Mermaid diagrams, and full numbered code with **Line-by-Line** and **Word-by-Word** explanations.
6. **Common Mistakes & Edge Cases** — the bugs that actually break payment systems in production.
7. **Cheat Sheet → Collapsible Quiz → Hands-On Exercises (with Solutions) → Interview Questions → Mini-Project → Mastery Checklist.**

### The Learning Roadmap

| Stage | Part & Chapters | What You Will Master |
| --- | --- | --- |
| **Stage 1 — Foundations** | Part I (Ch. 1–3) | Payment rails, banks, PCI-DSS, 3DS2, money math, Paymob ecosystem & dashboard, .NET 10 project setup, secrets, `IOptions`, local webhook tunnels. |
| **Stage 2 — Paymob APIs** | Part II (Ch. 4–6) | Typed `HttpClient` + Polly resilience, Modern Intention API + Unified Checkout, Classic 3-Step Accept API, Iframes, Mobile Wallets, Kiosk payments. |
| **Stage 3 — Security & Truth** | Part III (Ch. 7–9) | Webhooks vs. Redirects, exact 20-field & 8-field HMAC-SHA512 verification, timing attacks, EF Core financial ledger, payment state machines, idempotency, concurrency. |
| **Stage 4 — Advanced & Arch** | Part IV (Ch. 10–12) | Auth/Capture, Void, Full/Partial Refunds, Transaction Inquiry & Reconciliation Workers, Saved Card Tokenization & MOTO subscriptions, Clean Architecture multi-gateway abstraction. |
| **Stage 5 — Ship & Master** | Part V (Ch. 13–15 + App.) | Sandbox testing, xUnit unit/integration tests, OpenTelemetry metrics, Go-Live checklist, full **ShopPay** Capstone, Master Cheat Sheet, Glossary & Interview Bank. |

---

## Table of Contents

**Part I: Foundations of Online Payments & Paymob**
- [Chapter 1: How Online Payments Actually Work (From Click to Bank Settlement)](#chapter-1-how-online-payments-actually-work-from-click-to-bank-settlement)
  - [1.1 Introduction & The Restaurant Bill Analogy](#11-introduction--the-restaurant-bill-analogy)
  - [1.2 A Brief History of Digital Payments](#12-a-brief-history-of-digital-payments)
  - [1.3 The Six Actors in Every Card Transaction](#13-the-six-actors-in-every-card-transaction)
  - [1.4 Payment Gateway vs. Payment Processor vs. Payment Aggregator (PayFac)](#14-payment-gateway-vs-payment-processor-vs-payment-aggregator-payfac)
  - [1.5 The Complete Payment Lifecycle: Auth, Capture, Clearing, Settlement, Void, Refund & Chargeback](#15-the-complete-payment-lifecycle-auth-capture-clearing-settlement-void-refund--chargeback)
  - [1.6 Money Representation in .NET: Why `decimal` and Integer Minor Units Save You From Disasters](#16-money-representation-in-net-why-decimal-and-integer-minor-units-save-you-from-disasters)
  - [1.7 The Four Security Pillars: PCI-DSS, Tokenization, TLS & 3D Secure 2 (3DS2)](#17-the-four-security-pillars-pci-dss-tokenization-tls--3d-secure-2-3ds2)
  - [1.8 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist](#18-common-mistakes-cheat-sheet-quiz-exercises-interview-qas--checklist)
- [Chapter 2: Meet Paymob — History, Architecture & Ecosystem](#chapter-2-meet-paymob--history-architecture--ecosystem)
  - [2.1 What Is Paymob and Why Does It Dominate MENA?](#21-what-is-paymob-and-why-does-it-dominate-mena)
  - [2.2 The History of Paymob (2015–Present)](#22-the-history-of-paymob-2015present)
  - [2.3 Regional Base URLs, Currencies & Minor-Unit Trap (EGP, SAR, AED, OMR)](#23-regional-base-urls-currencies--minor-unit-trap-egp-sar-aed-omr)
  - [2.4 Payment Methods Supported by Paymob](#24-payment-methods-supported-by-paymob)
  - [2.5 Anatomy of the Paymob Dashboard: Every Key, ID & Setting Explained](#25-anatomy-of-the-paymob-dashboard-every-key-id--setting-explained)
  - [2.6 The Two Paymob API Eras: Modern Intention API vs. Classic 3-Step Accept API](#26-the-two-paymob-api-eras-modern-intention-api-vs-classic-3-step-accept-api)
  - [2.7 Complete Payment Terminology Master Glossary (Core Vocabulary)](#27-complete-payment-terminology-master-glossary-core-vocabulary)
  - [2.8 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist](#28-common-mistakes-cheat-sheet-quiz-exercises-interview-qas--checklist)
- [Chapter 3: Setting Up Your .NET 10 Payment Workshop & Local Webhook Tunnel](#chapter-3-setting-up-your-net-10-payment-workshop--local-webhook-tunnel)
  - [3.1 Prerequisites & Toolchain Verification](#31-prerequisites--toolchain-verification)
  - [3.2 Creating Your Paymob Sandbox Account & Collecting Credentials](#32-creating-your-paymob-sandbox-account--collecting-credentials)
  - [3.3 Scaffolding the `ShopPay` .NET 10 Solution](#33-scaffolding-the-shoppay-net-10-solution)
  - [3.4 Anatomy of `ShopPay.Web.csproj` & NuGet Packages (Line by Line)](#34-anatomy-of-shoppaywebcsproj--nuget-packages-line-by-line)
  - [3.5 Exposing `localhost` to Paymob Webhooks (Visual Studio Dev Tunnels, ngrok & Cloudflare Tunnel)](#35-exposing-localhost-to-paymob-webhooks-visual-studio-dev-tunnels-ngrok--cloudflare-tunnel)
  - [3.6 Secret Management in .NET: User Secrets, Environment Variables & Key Vault](#36-secret-management-in-net-user-secrets-environment-variables--key-vault)
  - [3.7 Strongly-Typed Options Pattern with Startup Validation (Line by Line & Word by Word)](#37-strongly-typed-options-pattern-with-startup-validation-line-by-line--word-by-word)
  - [3.8 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist](#38-common-mistakes-cheat-sheet-quiz-exercises-interview-qas--checklist)

**Part II: Mastering Paymob's APIs (Modern & Classic)**
- [Chapter 4: Resilient HTTP Communication in .NET (`IHttpClientFactory`, Typed Clients & Resilience)](#chapter-4-resilient-http-communication-in-net-ihttpclientfactory-typed-clients--resilience)
  - [4.1 Why `new HttpClient()` Kills Payment Systems](#41-why-new-httpclient-kills-payment-systems)
  - [4.2 Typed `HttpClient` Registration & Lifetime Rules](#42-typed-httpclient-registration--lifetime-rules)
  - [4.3 `System.Text.Json` Serialization Rules for Paymob (`snake_case` & Custom Converters)](#43-systemtextjson-serialization-rules-for-paymob-snake_case--custom-converters)
  - [4.4 Resilience with `Microsoft.Extensions.Http.Resilience` (And the Retry Danger Law)](#44-resilience-with-microsoftextensionshttpresilience-and-the-retry-danger-law)
  - [4.5 Safe HTTP Logging & Secret Redaction via `DelegatingHandler`](#45-safe-http-logging--secret-redaction-via-delegatinghandler)
  - [4.6 Building the Base `PaymobApiClient` (Line by Line & Word by Word)](#46-building-the-base-paymobapiclient-line-by-line--word-by-word)
  - [4.7 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist](#47-common-mistakes-cheat-sheet-quiz-exercises-interview-qas--checklist)
- [Chapter 5: The Modern Way — Paymob Intention API & Unified Checkout](#chapter-5-the-modern-way--paymob-intention-api--unified-checkout)
  - [5.1 Introduction & Mental Model: One Call Instead of Three](#51-introduction--mental-model-one-call-instead-of-three)
  - [5.2 End-to-End Unified Checkout Sequence](#52-end-to-end-unified-checkout-sequence)
  - [5.3 Dissecting `POST /v1/intention/` Request & Response Payloads Field by Field](#53-dissecting-post-v1intention-request--response-payloads-field-by-field)
  - [5.4 Constructing the Unified Checkout URL Safely](#54-constructing-the-unified-checkout-url-safely)
  - [5.5 Implementing Intention Creation in .NET 10 (DTOs, Client, Web API & MVC) — Line by Line](#55-implementing-intention-creation-in-net-10-dtos-client-web-api--mvc--line-by-line)
  - [5.6 Edge Cases: `items` Sum Validation, Single-Use `client_secret`, Expiration & Multi-Method Checkouts](#56-edge-cases-items-sum-validation-single-use-client_secret-expiration--multi-method-checkouts)
  - [5.7 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist](#57-common-mistakes-cheat-sheet-quiz-exercises-interview-qas--checklist)
- [Chapter 6: The Classic 3-Step Accept API (Legacy Systems, Iframes, Mobile Wallets & Kiosk)](#chapter-6-the-classic-3-step-accept-api-legacy-systems-iframes-mobile-wallets--kiosk)
  - [6.1 Why You Must Still Master the Classic 3-Step Flow](#61-why-you-must-still-master-the-classic-3-step-flow)
  - [6.2 The Complete Classic 3-Step + Execution Sequence](#62-the-complete-classic-3-step--execution-sequence)
  - [6.3 Step 1: Authentication (`POST /api/auth/tokens`) & Thread-Safe 55-Minute Token Caching](#63-step-1-authentication-post-apiauthtokens--thread-safe-55-minute-token-caching)
  - [6.4 Step 2: Order Registration (`POST /api/ecommerce/orders`) & `merchant_order_id`](#64-step-2-order-registration-post-apiecommerceorders--merchant_order_id)
  - [6.5 Step 3: Payment Key Generation (`POST /api/acceptance/payment_keys`) & The `"NA"` Billing Rule](#65-step-3-payment-key-generation-post-apiacceptancepayment_keys--the-na-billing-rule)
  - [6.6 Step 4A: Card Checkout via Paymob Hosted Iframe in MVC & SPAs](#66-step-4a-card-checkout-via-paymob-hosted-iframe-in-mvc--spas)
  - [6.7 Step 4B: Mobile Wallets (Vodafone Cash, Orange Cash, e& money, WE Pay)](#67-step-4b-mobile-wallets-vodafone-cash-orange-cash-e-money-we-pay)
  - [6.8 Step 4C: Kiosk Payments (Aman & Masary Bill Reference Codes)](#68-step-4c-kiosk-payments-aman--masary-bill-reference-codes)
  - [6.9 Complete Classic Flow Implementation in .NET 10 (Line by Line & Word by Word)](#69-complete-classic-flow-implementation-in-net-10-line-by-line--word-by-word)
  - [6.10 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist](#610-common-mistakes-cheat-sheet-quiz-exercises-interview-qas--checklist)

**Part III: Security, Webhooks, Database Integrity & State Management**
- [Chapter 7: Webhooks vs. Redirects — The Golden Rule of Payment Truth](#chapter-7-webhooks-vs-redirects--the-golden-rule-of-payment-truth)
  - [7.1 Why You Must Never Trust the Browser Redirect Alone](#71-why-you-must-never-trust-the-browser-redirect-alone)
  - [7.2 Paymob's Three Callback Types Compared](#72-paymobs-three-callback-types-compared)
  - [7.3 The Dual-Flow UX Pattern: Polling Return Page + Authoritative Webhook](#73-the-dual-flow-ux-pattern-polling-return-page--authoritative-webhook)
  - [7.4 Anatomy of a Real Paymob Transaction Processed Webhook Payload](#74-anatomy-of-a-real-paymob-transaction-processed-webhook-payload)
  - [7.5 Implementing Webhook & Redirect Endpoints in ASP.NET Core (Line by Line)](#75-implementing-webhook--redirect-endpoints-in-aspnet-core-line-by-line)
  - [7.6 Fast `200 OK` Acknowledgement & Async Processing with `Channel<T>` + `BackgroundService`](#76-fast-200-ok-acknowledgement--async-processing-with-channelt--backgroundservice)
  - [7.7 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist](#77-common-mistakes-cheat-sheet-quiz-exercises-interview-qas--checklist)
- [Chapter 8: Cryptographic Security & HMAC-SHA512 Verification From First Principles](#chapter-8-cryptographic-security--hmac-sha512-verification-from-first-principles)
  - [8.1 What Is HMAC? (Hash vs. Encryption vs. Keyed MAC)](#81-what-is-hmac-hash-vs-encryption-vs-keyed-mac)
  - [8.2 Timing Attacks & Why `==` Is Dangerous for Secrets](#82-timing-attacks--why--is-dangerous-for-secrets)
  - [8.3 The Exact 20-Field Concatenation Spec for Transaction POST & GET Callbacks](#83-the-exact-20-field-concatenation-spec-for-transaction-post--get-callbacks)
  - [8.4 The Exact 8-Field Concatenation Spec for Card Token (`TOKEN`) Callbacks](#84-the-exact-8-field-concatenation-spec-for-card-token-token-callbacks)
  - [8.5 The 7 Edge Cases That Break 90% of Paymob HMAC Implementations](#85-the-7-edge-cases-that-break-90-of-paymob-hmac-implementations)
  - [8.6 Building a Bulletproof `PaymobHmacValidator` in C# (Line by Line & Word by Word)](#86-building-a-bulletproof-paymobhmacvalidator-in-c-line-by-line--word-by-word)
  - [8.7 Defense in Depth: Amount, Currency, Integration ID & Replay Protection](#87-defense-in-depth-amount-currency-integration-id--replay-protection)
  - [8.8 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist](#88-common-mistakes-cheat-sheet-quiz-exercises-interview-qas--checklist)
- [Chapter 9: Database Design, State Machines, Idempotency & Concurrency Control](#chapter-9-database-design-state-machines-idempotency--concurrency-control)
  - [9.1 Why Payment Tables Are Financial Ledgers (Never `DELETE`, Always Audit)](#91-why-payment-tables-are-financial-ledgers-never-delete-always-audit)
  - [9.2 The Payment State Machine & Legal Transitions](#92-the-payment-state-machine--legal-transitions)
  - [9.3 Designing the EF Core 10 Financial Schema](#93-designing-the-ef-core-10-financial-schema)
  - [9.4 Idempotency Keys: Preventing Double-Charges on Retries and Double-Clicks](#94-idempotency-keys-preventing-double-charges-on-retries-and-double-clicks)
  - [9.5 Webhook Deduplication & Concurrency: Surviving Parallel Callbacks](#95-webhook-deduplication--concurrency-surviving-parallel-callbacks)
  - [9.6 Full EF Core Entities, Fluent API & `PaymentStateService` (Line by Line)](#96-full-ef-core-entities-fluent-api--paymentstateservice-line-by-line)
  - [9.7 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist](#97-common-mistakes-cheat-sheet-quiz-exercises-interview-qas--checklist)

**Part IV: Advanced Payment Operations & Enterprise Architecture**
- [Chapter 10: Post-Payment Operations — Capture, Void, Full/Partial Refunds & Transaction Inquiry](#chapter-10-post-payment-operations--capture-void-fullpartial-refunds--transaction-inquiry)
  - [10.1 Auth-Only vs. Direct Sale (When and Why to Hold Funds First)](#101-auth-only-vs-direct-sale-when-and-why-to-hold-funds-first)
  - [10.2 Implementing Full & Partial Capture (`POST /api/acceptance/capture`)](#102-implementing-full--partial-capture-post-apiacceptancecapture)
  - [10.3 Void vs. Refund: The Settlement Cutoff Window](#103-void-vs-refund-the-settlement-cutoff-window)
  - [10.4 Implementing Void (`POST /api/acceptance/void`)](#104-implementing-void-post-apiacceptancevoid)
  - [10.5 Implementing Full & Partial Refunds (`POST /api/acceptance/refund`) & Balance Invariants](#105-implementing-full--partial-refunds-post-apiacceptancerefund--balance-invariants)
  - [10.6 Transaction Inquiry & Automated Reconciliation Workers](#106-transaction-inquiry--automated-reconciliation-workers)
  - [10.7 Complete `PaymobOperationsService` & `PaymentReconciliationWorker` (Line by Line)](#107-complete-paymoboperationsservice--paymentreconciliationworker-line-by-line)
  - [10.8 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist](#108-common-mistakes-cheat-sheet-quiz-exercises-interview-qas--checklist)
- [Chapter 11: Saved Cards (Tokenization), MOTO & Recurring Subscriptions](#chapter-11-saved-cards-tokenization-moto--recurring-subscriptions)
  - [11.1 How Card-on-File Works Without Entering PCI-DSS Scope](#111-how-card-on-file-works-without-entering-pci-dss-scope)
  - [11.2 Handling the `TOKEN` Callback & Storing `SavedPaymentMethod` Safely](#112-handling-the-token-callback--storing-savedpaymentmethod-safely)
  - [11.3 Querying Saved Tokens (`POST /api/acceptance/order_card_tokens`)](#113-querying-saved-tokens-post-apiacceptanceorder_card_tokens)
  - [11.4 Charging a Saved Card: CIT vs. MIT & MOTO Integration](#114-charging-a-saved-card-cit-vs-mit--moto-integration)
  - [11.5 Designing a Recurring Subscription Billing & Dunning Engine in .NET 10](#115-designing-a-recurring-subscription-billing--dunning-engine-in-net-10)
  - [11.6 Complete Tokenization & MOTO Charging Implementation (Line by Line)](#116-complete-tokenization--moto-charging-implementation-line-by-line)
  - [11.7 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist](#117-common-mistakes-cheat-sheet-quiz-exercises-interview-qas--checklist)
- [Chapter 12: Clean Architecture & Multi-Gateway Abstraction (Paymob, Stripe, Fawry, Tap)](#chapter-12-clean-architecture--multi-gateway-abstraction-paymob-stripe-fawry-tap)
  - [12.1 Why Hard-Coding Paymob Inside Controllers Traps Your Business](#121-why-hard-coding-paymob-inside-controllers-traps-your-business)
  - [12.2 Designing a Gateway-Agnostic `IPaymentGateway` Contract & Canonical Models](#122-designing-a-gateway-agnostic-ipaymentgateway-contract--canonical-models)
  - [12.3 Strategy + Keyed Dependency Injection (`AddKeyedScoped`) for Multi-Provider Routing](#123-strategy--keyed-dependency-injection-addkeyedscoped-for-multi-provider-routing)
  - [12.4 Clean Architecture Folder Layout & Dependency Rule](#124-clean-architecture-folder-layout--dependency-rule)
  - [12.5 Unified Webhook Routing (`POST /api/webhooks/payments/{provider}`)](#125-unified-webhook-routing-post-apiwebhookspaymentsprovider)
  - [12.6 Complete Multi-Gateway Implementation in .NET 10 (Line by Line)](#126-complete-multi-gateway-implementation-in-net-10-line-by-line)
  - [12.7 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist](#127-common-mistakes-cheat-sheet-quiz-exercises-interview-qas--checklist)

**Part V: Testing, Observability, Capstone Project & Production Mastery**
- [Chapter 13: Testing Payment Integrations Without Spending a Single Piastre](#chapter-13-testing-payment-integrations-without-spending-a-single-piastre)
  - [13.1 The Testing Pyramid for Payment Systems](#131-the-testing-pyramid-for-payment-systems)
  - [13.2 Paymob Sandbox Reference: Official Test Cards, Mobile Wallets & Decline Scenarios](#132-paymob-sandbox-reference-official-test-cards-mobile-wallets--decline-scenarios)
  - [13.3 Unit Testing `PaymobHmacValidator` with Deterministic Test Vectors](#133-unit-testing-paymobhmacvalidator-with-deterministic-test-vectors)
  - [13.4 Unit Testing `PaymobApiClient` by Mocking `HttpMessageHandler`](#134-unit-testing-paymobapiclient-by-mocking-httpmessagehandler)
  - [13.5 End-to-End Webhook & Idempotency Integration Testing with `WebApplicationFactory`](#135-end-to-end-webhook--idempotency-integration-testing-with-webapplicationfactory)
  - [13.6 Complete xUnit Test Suite (Line by Line)](#136-complete-xunit-test-suite-line-by-line)
  - [13.7 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist](#137-common-mistakes-cheat-sheet-quiz-exercises-interview-qas--checklist)
- [Chapter 14: Observability, Production Hardening & The Go-Live Playbook](#chapter-14-observability-production-hardening--the-go-live-playbook)
  - [14.1 Structured Logging & OpenTelemetry Metrics for Payments](#141-structured-logging--opentelemetry-metrics-for-payments)
  - [14.2 PCI-DSS Hardening Checklist for .NET Engineers](#142-pci-dss-hardening-checklist-for-net-engineers)
  - [14.3 Handling Outages, Timeouts, Rate Limits & Discrepancies](#143-handling-outages-timeouts-rate-limits--discrepancies)
  - [14.4 Switching From Sandbox to Live: The 20-Point Go-Live Checklist](#144-switching-from-sandbox-to-live-the-20-point-go-live-checklist)
  - [14.5 Paymob Error & Troubleshooting Playbook](#145-paymob-error--troubleshooting-playbook)
  - [14.6 Common Mistakes, Quiz, Exercises, Interview Q&As & Checklist](#146-common-mistakes-quiz-exercises-interview-qas--checklist)
- [Chapter 15: The Grand Capstone — Building `ShopPay` End-to-End (.NET 10 Web API + MVC + Paymob)](#chapter-15-the-grand-capstone--building-shoppay-end-to-end-net-10-web-api--mvc--paymob)
  - [15.1 Complete Architecture & Project File Tree](#151-complete-architecture--project-file-tree)
  - [15.2 `Program.cs` Wiring & Middleware Pipeline (Line by Line)](#152-programcs-wiring--middleware-pipeline-line-by-line)
  - [15.3 ASP.NET Core MVC Checkout & Live Order-Status Views](#153-aspnet-core-mvc-checkout--live-order-status-views)
  - [15.4 Admin Operations API (Capture, Void, Partial Refund, Manual Reconcile)](#154-admin-operations-api-capture-void-partial-refund-manual-reconcile)
  - [15.5 Complete Live Sandbox Walkthrough (Order → Pay → Webhook → Partial Refund)](#155-complete-live-sandbox-walkthrough-order--pay--webhook--partial-refund)
  - [15.6 Capstone Portfolio Extensions](#156-capstone-portfolio-extensions)

**Appendices**
- [Appendix A: The Complete Paymob & .NET Payment Master Cheat Sheet](#appendix-a-the-complete-paymob--net-payment-master-cheat-sheet)
- [Appendix B: Master Payment & Paymob Glossary (A–Z)](#appendix-b-master-payment--paymob-glossary-az)
- [Appendix C: Senior .NET Payment Integration Interview Bank (20 Questions & Model Answers)](#appendix-c-senior-net-payment-integration-interview-bank-20-questions--model-answers)
- [Appendix D: Official Documentation & Further Reading](#appendix-d-official-documentation--further-reading)

---

# Part I: Foundations of Online Payments & Paymob

Before writing a single `HttpClient.PostAsync(...)`, you must understand **what actually happens to money** when a user clicks **"Pay Now."** Most catastrophic bugs in payment integrations — trusting redirect query strings, using `double` for money, double-charging customers on retries, leaking card data into logs, or mishandling voids vs. refunds — happen because developers treat a payment gateway like an ordinary CRUD REST API. It is not. It is a **distributed, asynchronous financial state machine** spanning your server, a gateway, card networks, and two separate banks.

Part I gives you the complete mental model, vocabulary, and local .NET 10 workshop you need.

---

## Chapter 1: How Online Payments Actually Work (From Click to Bank Settlement)

### 1.1 Introduction & The Restaurant Bill Analogy

When a customer enters their Visa card on your website and clicks **"Pay 500 EGP,"** it feels instant — two seconds later they see a green checkmark. Under the hood, however, **zero real cash moved during those two seconds.** What actually happened was a high-speed cryptographic phone call across five institutions asking one question: *"Does this person own this card, do they have 500 EGP available, and will their bank promise to send it to the merchant later?"*

Think of paying at a restaurant with a credit card:

1. You (**Cardholder**) hand your card to the waiter (**Payment Gateway**) at the restaurant (**Merchant**).
2. The waiter walks to the POS terminal (**Payment Processor**), which dials Visa/Mastercard (**Card Network**).
3. Visa dials your bank — say, CIB or NBE (**Issuing Bank**) — and asks: *"Does Aziz have 500 EGP available and is this card not stolen?"*
4. Your bank checks your balance, places a **hold (authorization)** on 500 EGP so you cannot spend it twice, and says *"Approved — here is authorization code `849201`."*
5. The restaurant prints your receipt (**Order Paid**), and you walk out with your meal.
6. **At the end of the business day (or 1–3 business days later)**, the restaurant's bank (**Acquiring Bank**) gathers all approved receipts in a batch (**Clearing**) and collects the actual funds from all customer banks (**Settlement**), depositing the money (minus processing fees) into the restaurant's bank account.

> **RULE:** In online payments, **Authorization** (instant promise to pay) and **Settlement** (actual movement of money between banks) are two completely separate events separated by hours or days. Confusing them is why developers confuse **Void** with **Refund**.

---

### 1.2 A Brief History of Digital Payments

Understanding *why* online payment APIs look so paranoid — tokens, HMACs, 3DS OTPs, iframes, webhooks — becomes effortless once you see the history that forced every one of those mechanisms into existence:

| Era | Milestone | Why It Matters to You as a .NET Developer |
| --- | --- | --- |
| **1950** | **Diners Club** launches the first charge card; **BankAmericard (1958, later Visa)** and **Master Charge (1966, later Mastercard)** follow. | Created the **four-party model** (Cardholder, Merchant, Issuer, Acquirer) still running under every API call today. |
| **1970s–1980s** | **Magnetic stripes & ISO 8583** messaging protocol standardize electronic authorization over phone lines. | Explains why payment APIs still use legacy concepts like **PAN**, **Auth Code**, **Capture**, **Void**, and **Batch Settlement**. |
| **1994** | **Netscape invents SSL** and the first encrypted online credit card purchase takes place (a Sting CD sold on NetMarket). | Proved commerce could happen over the public internet — and immediately created online card fraud. |
| **2001** | **3D Secure 1.0 (Verified by Visa / Mastercard SecureCode)** launches to verify cardholders via bank OTPs. | Introduced browser redirects/popups mid-checkout — the direct reason your checkout cannot be a single synchronous HTTP request. |
| **2004–2006** | Visa, Mastercard, Amex, Discover & JCB form the **PCI Security Standards Council** and publish **PCI-DSS**. | Made it legally and financially suicidal for ordinary apps to touch raw card numbers — giving birth to **Hosted Checkouts**, **Iframes**, and **Tokenization**. |
| **2010s** | **Developer-first API gateways** (Stripe in the US, **Paymob in Egypt/MENA in 2015**) replace painful bank-direct SOAP/XML integrations with clean REST + JSON + Webhooks. | Replaced months of direct bank paperwork with a single API supporting cards, mobile wallets, kiosks, and BNPL. |
| **2019–Present** | **3D Secure 2 (3DS2)**, **Apple Pay / Google Pay**, **Mobile Wallets**, **Instant Payments (InstaPay / Meeza)**, and **Unified Checkouts**. | Mobile-first, frictionless risk-based authentication and single-API multi-method checkouts (like Paymob's Intention API). |

---

### 1.3 The Six Actors in Every Card Transaction

Every online card payment involves **six distinct roles**. Never merge them mentally:

1. **Cardholder (Customer):** The buyer paying with a Visa, Mastercard, Meeza card, or Mobile Wallet.
2. **Merchant (Your .NET Application):** Your online store, SaaS platform, booking app, or marketplace selling goods or services.
3. **Payment Gateway (Paymob):** The secure technology bridge that captures payment details (via Hosted Checkout or Iframe), encrypts them, runs fraud checks, handles 3DS2 OTP flows, and communicates with processors/banks on your behalf.
4. **Payment Processor:** The technical network switch that formats messages (ISO 8583) and routes transactions between the gateway, card networks, and acquiring bank. *(Paymob acts as both gateway and facilitator/processor layer across multiple local acquirers.)*
5. **Card Network (Scheme):** Visa, Mastercard, Meeza, Mada (KSA), American Express. They set the network rules, operate the routing rails between banks, and arbitrate chargebacks.
6. **Two Separate Banks:**
   - **Issuing Bank (Issuer):** The *customer's* bank — the bank that issued the plastic/virtual card and holds the customer's money (e.g., CIB, NBE, Banque Misr, QNB, Al Rajhi).
   - **Acquiring Bank (Acquirer):** The *merchant's* bank (or Paymob's partner acquiring bank) — the bank licensed to accept card payments on behalf of merchants and settle funds into the merchant's payout account.

```mermaid
sequenceDiagram
    autonumber
    actor Customer as 1. Cardholder (Browser)
    participant App as 2. Your .NET 10 App (Merchant)
    participant Gateway as 3. Paymob (Gateway & Checkout)
    participant Acquirer as 4. Acquiring Bank / Processor
    participant Network as 5. Card Network (Visa / MC / Meeza)
    participant Issuer as 6. Issuing Bank (Customer's Bank)

    Customer->>App: Clicks "Pay 500 EGP" for Order #1042
    App->>Gateway: POST /v1/intention/ (Server-to-Server with Secret Key)
    Gateway-->>App: 201 Created { client_secret, intention_order_id }
    App-->>Customer: Redirect to Paymob Unified Checkout URL
    Customer->>Gateway: Enters card details directly on Paymob's PCI-DSS page
    Gateway->>Acquirer: Encrypted Authorization Request (50000 piastres)
    Acquirer->>Network: Route auth request by card BIN
    Network->>Issuer: Check balance, fraud rules & trigger 3DS2 OTP
    Issuer-->>Customer: 3DS2 OTP Challenge (SMS / Bank App)
    Customer->>Issuer: Submits OTP
    Issuer-->>Network: Approved (Funds Held / Auth Code)
    Network-->>Acquirer: Approved
    Acquirer-->>Gateway: Approved (Transaction ID #99887766)
    par Async Truth vs. UX Redirect
        Gateway->>App: POST Webhook (Transaction Processed + HMAC-SHA512)
        App->>App: Verify HMAC, mark Order #1042 Paid (Idempotent)
        App-->>Gateway: 200 OK
    and
        Gateway-->>Customer: GET Redirect to /checkout/result?hmac=...
        Customer->>App: Browser loads /checkout/result
        App-->>Customer: Shows Order Confirmed (reading DB state)
    end
```

Study arrows **13–17** in that diagram closely. Notice the **`par` (parallel)** block! Paymob sends the **server-to-server webhook** and redirects the **customer's browser** *independently*. Sometimes the webhook arrives first; sometimes the browser redirect arrives first; sometimes the customer's phone dies and the browser redirect *never* arrives at all. Chapter 7 and Chapter 9 teach you how to engineer for all three cases cleanly.

---

### 1.4 Payment Gateway vs. Payment Processor vs. Payment Aggregator (PayFac)

Developers often use these three words interchangeably — and get burned in architecture meetings and interviews. Here is the exact difference:

| Concept | What It Actually Does | Examples | Merchant Onboarding |
| --- | --- | --- | --- |
| **Payment Gateway** | The **software front door** — APIs, hosted checkout pages, tokenization, HMAC webhooks, dashboards, and fraud filters. | Paymob Accept, Authorize.Net, Cybersource | Fast technical integration; requires a merchant account behind it. |
| **Payment Processor** | The **plumbing switch** that translates gateway requests into banking network protocols (ISO 8583) and executes clearing/settlement with Visa/Mastercard. | Network International, Fiserv, Worldpay, Fawry rails | Deep banking infrastructure; rarely integrated directly by startups. |
| **Payment Aggregator / Payment Facilitator (PayFac)** | Holds a **master merchant account** with acquiring banks and onboards thousands of sub-merchants under its umbrella, combining gateway + acquiring + settlement payouts in one platform. | **Paymob**, Stripe, PayTabs, Moyasar, Tap | Days instead of months; one contract gives you Cards + Wallets + BNPL + Kiosk. |

**Why Paymob is so widely adopted in Egypt & MENA:** Historically, integrating directly with an Egyptian acquiring bank required months of legal contracts, separate integrations per payment method (one contract for cards, another for Vodafone Cash, another for ValU, another for Aman kiosks), and legacy XML/MPGS interfaces. Paymob acts as a **full-stack Payment Facilitator & Gateway**: one merchant onboarding, one dashboard, and one REST API unlock cards, local schemes (Meeza/Mada), mobile wallets, kiosks, Apple Pay, and BNPL.

---

### 1.5 The Complete Payment Lifecycle: Auth, Capture, Clearing, Settlement, Void, Refund & Chargeback

Every payment moves through a well-defined financial lifecycle. Memorize these **seven operations** — every one of them corresponds to an actual API or database state in Parts II–IV:

```mermaid
stateDiagram-v2
    [*] --> Created: Merchant creates Order & Payment Intention
    Created --> Pending: Customer redirected to Checkout / Wallet OTP sent
    Pending --> Failed: Declined / Insufficient funds / 3DS failed
    Pending --> Expired: Customer abandoned checkout (timeout)
    Pending --> Authorized: Auth-Only approved (funds held on card)
    Pending --> Captured: Direct Sale (Auth + Auto-Capture) succeeded

    Authorized --> Voided: Merchant cancels BEFORE capture/settlement
    Authorized --> Captured: Merchant calls /capture (full or partial)
    Authorized --> Expired: Auth hold expires uncaptured (typically 7-14 days)

    Captured --> Voided: Same-day cancellation BEFORE bank batch settlement
    Captured --> Settled: Bank batch clearing & settlement completes (T+1 to T+3)

    Settled --> PartiallyRefunded: Merchant refunds part of amount
    PartiallyRefunded --> Refunded: Remaining balance refunded
    Settled --> Refunded: Merchant refunds full amount
    Settled --> Disputed: Customer files Chargeback with Issuing Bank
    Disputed --> Settled: Merchant wins dispute (evidence accepted)
    Disputed --> ChargebackLost: Issuer rules for customer (funds + fee clawed back)
```

| Stage / Action | Plain-English Definition | Fee & Timing Reality |
| --- | --- | --- |
| **Authorization (Auth)** | Issuing bank verifies card + 3DS and places a **temporary hold** on funds. Money has not left the customer's bank yet. | Instant (1–3 seconds). Holds typically expire in 7–14 days if uncaptured. |
| **Capture** | Merchant confirms fulfillment and tells the gateway to **claim** the authorized funds. Most e-commerce checkouts use **Sale (Auth + Auto-Capture)** in one step. | Instant API call; enters the day's settlement batch. |
| **Clearing & Settlement** | Acquiring bank batches captured transactions at end-of-day, exchanges records with card networks, and transfers actual money to your merchant payout account. | Typically **T+1 to T+5 business days** depending on country, contract, and payment method. |
| **Void** | Cancels an authorized or *unsettled* captured transaction **before end-of-day batch settlement**. The hold simply disappears from the customer's statement. | **Free / fastest**; only possible before settlement cutoff! |
| **Refund** | Reverses an already **settled** transaction (full or partial) by sending money back to the customer's card/wallet. | Takes **3–14 business days** to appear on customer's bank statement; gateway processing fees are often non-refundable. |
| **Chargeback (Dispute)** | The customer contacts their *issuing bank* directly claiming fraud or non-delivery. The bank forcibly pulls the funds back from the merchant unless the merchant proves delivery. | Costly penalty fee + risk of account termination if chargeback ratio exceeds ~1%. |

---

### 1.6 Money Representation in .NET: Why `decimal` and Integer Minor Units Save You From Disasters

Before we touch Paymob, we must lock down **the #1 arithmetic bug in financial software**: using `float` or `double` for money.

#### Why `double` and `float` Are Forbidden for Money

`float` and `double` are **binary floating-point numbers (IEEE 754)** — they represent numbers in base 2 ($2^{-1}, 2^{-2}, 2^{-3}, \dots$). Just as $1/3 = 0.33333\dots$ repeats infinitely in base 10, **$0.1$ repeats infinitely in base 2** ($0.0001100110011\dots_2$). That tiny rounding error silently corrupts prices, taxes, and Paymob's strict `amount == sum(items)` validation!

Look at what happens in C#:

```csharp
// BAD: Binary floating-point money bug
double item1 = 0.1;                                         // 1
double item2 = 0.2;                                         // 2
double total = item1 + item2;                               // 3
Console.WriteLine(total == 0.3);                            // 4 -> Prints: False!
Console.WriteLine($"{total:R}");                            // 5 -> Prints: 0.30000000000000004

double priceEgp = 19.99;                                    // 6
int wrongCents = (int)(priceEgp * 100);                     // 7 -> Can truncate to 1998!
```

- **Lines 1–5:** `0.1 + 0.2` in IEEE-754 `double` equals `0.30000000000000004`, not `0.3`. If your checkout checks `cartTotal == expectedTotal`, it fails.
- **Lines 6–7:** Multiplying a `double` by `100` and casting with `(int)` truncates toward zero. For values like `19.99 * 100 = 1998.9999999999998` or `2.30 * 100 = 229.99999999999997`, `(int)` silently steals **1 piastre** from every transaction — and Paymob immediately rejects the request if `sum(items) != amount`!

#### The Production Standard: `decimal` in Domain + `long` Minor Units at the Gateway Boundary

In .NET, `decimal` is a **128-bit base-10 (decimal) floating-point type** designed specifically for financial calculations (28–29 significant digits, exact base-10 representation). And on the wire (Paymob JSON APIs), money is always transmitted as an **integer in the currency's smallest unit (minor units)**:

- **EGP (Egyptian Pound):** 1 EGP = **100 piastres** (2 decimal places) → `250.50 EGP` = `25050`
- **SAR (Saudi Riyal):** 1 SAR = **100 halalas** (2 decimal places) → `100.00 SAR` = `10000`
- **AED (UAE Dirham):** 1 AED = **100 fils** (2 decimal places) → `49.95 AED` = `4995`
- **OMR (Omani Rial):** 1 OMR = **1,000 baisa** (**3 decimal places!**) → `10.500 OMR` = `10500`

Let's write a bulletproof `Money` value object in C# 14 that makes currency and minor-unit bugs **impossible at compile time**:

```csharp
// File: src/ShopPay.Domain/ValueObjects/Money.cs
namespace ShopPay.Domain.ValueObjects;                                  // 1

public readonly record struct Money                                     // 2
{
    private static readonly Dictionary<string, int> CurrencyDecimals =  // 3
        new(StringComparer.OrdinalIgnoreCase)                           // 4
        {
            ["EGP"] = 2,                                                // 5
            ["SAR"] = 2,                                                // 6
            ["AED"] = 2,                                                // 7
            ["USD"] = 2,                                                // 8
            ["EUR"] = 2,                                                // 9
            ["PKR"] = 2,                                                // 10
            ["OMR"] = 3,                                                // 11
            ["KWD"] = 3,                                                // 12
            ["BHD"] = 3,                                                // 13
            ["JPY"] = 0                                                 // 14
        };

    public long MinorUnits { get; }                                     // 15
    public string Currency { get; }                                     // 16

    private Money(long minorUnits, string currency)                     // 17
    {
        MinorUnits = minorUnits;                                        // 18
        Currency = currency.ToUpperInvariant();                         // 19
    }

    public static Money FromMajor(decimal majorAmount, string currency) // 20
    {
        if (majorAmount < 0)                                            // 21
            throw new ArgumentOutOfRangeException(nameof(majorAmount),  // 22
                "Monetary amount cannot be negative.");                 // 23

        int decimals = GetDecimalPlaces(currency);                      // 24
        decimal factor = (decimal)Math.Pow(10, decimals);               // 25
        decimal scaled = majorAmount * factor;                          // 26

        if (scaled != Math.Truncate(scaled))                            // 27
            throw new ArgumentException(                                // 28
                $"Amount {majorAmount} has more than {decimals} decimal places for {currency}.",
                nameof(majorAmount));                                   // 29

        return new Money((long)scaled, currency);                       // 30
    }

    public static Money FromMinor(long minorUnits, string currency)     // 31
    {
        if (minorUnits < 0)                                             // 32
            throw new ArgumentOutOfRangeException(nameof(minorUnits),   // 33
                "Minor units cannot be negative.");                     // 34

        _ = GetDecimalPlaces(currency);                                 // 35
        return new Money(minorUnits, currency);                         // 36
    }

    public decimal ToMajor()                                            // 37
    {
        int decimals = GetDecimalPlaces(Currency);                      // 38
        decimal factor = (decimal)Math.Pow(10, decimals);               // 39
        return MinorUnits / factor;                                     // 40
    }

    public static Money operator +(Money left, Money right)             // 41
    {
        EnsureSameCurrency(left, right);                                // 42
        return new Money(checked(left.MinorUnits + right.MinorUnits),   // 43
            left.Currency);                                             // 44
    }

    public static Money operator -(Money left, Money right)             // 45
    {
        EnsureSameCurrency(left, right);                                // 46
        long result = checked(left.MinorUnits - right.MinorUnits);      // 47
        if (result < 0)                                                 // 48
            throw new InvalidOperationException("Resulting money cannot be negative.");
        return new Money(result, left.Currency);                        // 49
    }

    private static int GetDecimalPlaces(string currency)                // 50
    {
        if (string.IsNullOrWhiteSpace(currency) ||                      // 51
            !CurrencyDecimals.TryGetValue(currency, out int decimals))  // 52
        {
            throw new ArgumentException($"Unsupported ISO-4217 currency: '{currency}'.",
                nameof(currency));                                      // 53
        }
        return decimals;                                                // 54
    }

    private static void EnsureSameCurrency(Money left, Money right)     // 55
    {
        if (!string.Equals(left.Currency, right.Currency, StringComparison.Ordinal)) // 56
            throw new InvalidOperationException(                        // 57
                $"Cannot combine {left.Currency} with {right.Currency}.");
    }

    public override string ToString() => $"{ToMajor():N2} {Currency}";  // 58
}
```

#### Line-by-Line & Word-by-Word Dissection

- **Line 2 (WORD BY WORD):** `public readonly record struct Money`
  - `public`: visible across your Domain, Application, Infrastructure, and Web projects.
  - `readonly`: guarantees the struct cannot be mutated after construction (and avoids defensive copies by the JIT compiler).
  - `record`: auto-generates value-based equality (`Money.FromMinor(50000, "EGP") == Money.FromMajor(500m, "EGP")` is `true`!) and `GetHashCode()`.
  - `struct`: allocated on the stack (zero GC heap allocation!).
- **Lines 3–14:** ISO-4217 decimal scale table. Notice `["OMR"] = 3`, `["KWD"] = 3`, `["BHD"] = 3`. If you ever expand from Egypt to Oman or Kuwait and hard-coded `* 100`, every single customer would be charged **10× less** than intended!
- **Lines 15–16:** `long` (64-bit signed integer) holds up to `9,223,372,036,854,775,807` minor units — far safer than `int` which overflows at ~21.4 million EGP (a single B2B enterprise invoice can exceed `int.MaxValue` in piastres or weak currencies!).
- **Lines 17–19:** Private constructor enforces invariants — nobody can create `new Money(-500, "INVALID")`.
- **Lines 20–30:** `FromMajor(250.50m, "EGP")` multiplies in exact `decimal` arithmetic, verifies there are no stray sub-piastre fractions (like `250.505m` which would silently lose half a piastre!), and stores exact `25050L`.
- **Line 43 (`checked(...)`):** Uses C#'s `checked` arithmetic context so integer overflow throws `OverflowException` instead of silently wrapping around to a negative number!
- **Lines 55–57:** Prevents the classic multi-currency bug of accidentally adding `100 EGP + 100 SAR = 200`!

> **RULE:** Never use `float` or `double` anywhere in a payment codebase. Store exact minor units (`long`) alongside ISO-4217 `Currency` (`string`, 3 uppercase letters) in your database and gateway DTOs, and use `decimal` only for major-unit display and tax/discount math with explicit `MidpointRounding.AwayFromZero`.

---

### 1.7 The Four Security Pillars: PCI-DSS, Tokenization, TLS & 3D Secure 2 (3DS2)

When you integrate a payment gateway, four security frameworks protect you and your customers:

#### 1. PCI-DSS (Payment Card Industry Data Security Standard)
PCI-DSS is the global security standard mandated by Visa, Mastercard, and local schemes for any entity that stores, processes, or transmits cardholder data (PAN, CVV, expiry).

| Compliance Level | What Your Server Touches | Effort & Cost | How You Achieve It With Paymob |
| --- | --- | --- | --- |
| **SAQ-A (Lowest Scope — TARGET THIS!)** | **Zero** card data ever touches your server or your own JS DOM. All card fields live on Paymob's domain. | Tiny self-assessment questionnaire (~20 questions). | Use **Paymob Unified Checkout (redirect)** or **Paymob Hosted Iframe**. |
| **SAQ-A-EP** | Your page hosts custom inputs or JS that posts directly to gateway. | Heavy (~190+ controls, quarterly ASV network scans). | Custom JS card forms (avoid unless strictly required). |
| **SAQ-D (Full Scope — AVOID!)** | Raw card number (PAN) / CVV passes through your ASP.NET Core controller. | Hundreds of thousands of dollars/year, annual QSA audit, HSMs. | Sending card numbers to your `.NET` API directly — **NEVER DO THIS!** |

> **RULE:** Never accept a raw 16-digit card number (PAN) or 3-digit CVV in your ASP.NET Core controller, never pass it in a query string, never store it in SQL Server, and never log it. Always let Paymob's PCI-DSS Level 1 hosted checkout or iframe collect the card directly from the customer's browser.

#### 2. Tokenization
Tokenization replaces a sensitive 16-digit card number (`5123 4567 8901 2346`) with a meaningless surrogate string (`50c045bd5330aa3d666d...`) generated by Paymob. Even if an attacker steals your entire database, those tokens cannot be used at any other merchant or outside your Paymob account's Secret Key. We implement full Card Tokenization in Chapter 11.

#### 3. TLS 1.2 / 1.3 (Transport Layer Security)
All communication between the customer's browser, your ASP.NET Core server, and `accept.paymob.com` MUST happen over **HTTPS (TLS 1.2+)**. Paymob will refuse or flag insecure HTTP webhook URLs in production.

#### 4. 3D Secure 2 (3DS2 / EMV 3DS)
3DS2 is the authentication protocol between the merchant/gateway, card network, and issuing bank that proves *the real cardholder* is making the purchase:
- **Frictionless flow:** The issuing bank evaluates device signals + risk score and approves silently with no popup.
- **Challenge flow:** The bank sends an SMS OTP or banking app push approval (very common in Egypt, KSA, and UAE where central banks mandate strong customer authentication).
- **Liability Shift:** When a transaction completes with `is_3d_secure = true`, fraud chargeback liability generally shifts from **you (the merchant)** to the **issuing bank**!

---

### 1.8 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist

#### Common Mistakes in Chapter 1
1. **Using `double` or `float` for prices** → silent 1-piastre rounding bugs and Paymob `amount != sum(items)` rejections.
2. **Assuming `1 currency unit = 100 minor units` everywhere** → breaks immediately on OMR, KWD, BHD (1,000 minor units) and JPY (1 minor unit).
3. **Treating "Auth Approved" as "Money is in my bank account"** → trying to refund an unsettled transaction when you should have called **Void** (or panicking why money hasn't hit the bank on the same day).
4. **Building your own HTML `<input name="cardNumber">` and posting it to ASP.NET Core** → instantly drags your entire server into full PCI-DSS SAQ-D compliance and legal liability.

#### Chapter 1 Cheat Sheet

| Term | One-Line Meaning |
| --- | --- |
| **Issuing Bank** | Customer's bank (holds customer's money, issues the card). |
| **Acquiring Bank** | Merchant's bank (receives settled funds for the merchant). |
| **Authorization** | Instant check + temporary hold on customer's funds. |
| **Capture** | Claiming held funds for settlement. |
| **Void** | Canceling an authorized/unsettled transaction *before* batch settlement. |
| **Refund** | Returning funds *after* settlement (full or partial). |
| **SAQ-A** | Minimal PCI-DSS scope achieved by using Paymob Hosted Checkout / Iframe. |
| **3DS2** | Bank OTP / biometric cardholder verification (`is_3d_secure: true`). |

#### Self-Check Quiz

1. Which bank holds the **customer's** funds and decides whether to approve or decline a card transaction: the Acquiring Bank or the Issuing Bank?
2. A customer paid 300 EGP ten minutes ago and immediately asks to cancel the order. The daily bank settlement batch has not run yet. Should you prefer **Void** or **Refund**, and why?
3. What happens if you store `10.500 OMR` (Omani Rial) by multiplying by `100` instead of `1000`?
4. Why does sending a customer's CVV through your ASP.NET Core Web API violate PCI-DSS SAQ-A even if you don't save it to SQL Server?

<details><summary>Click to Reveal Answers</summary>

1. The **Issuing Bank** (the bank that issued the card to the customer). The Acquiring Bank is on the merchant's side.
2. **Void.** Because the transaction has not settled yet, a Void cancels the hold cleanly (typically without refund delays or settled transaction fees), whereas a Refund is for settled transactions and can take 3–14 business days to appear on the customer's card.
3. You would send `1050` baisa (`1.050 OMR`) instead of `10500` baisa (`10.500 OMR`) — undercharging the customer by 10×!
4. PCI-DSS applies to any system that **stores, processes, OR transmits** cardholder data. Merely passing raw PAN/CVV through your controller puts your server in scope for transmission/processing (SAQ-D), and storing CVV after authorization is strictly forbidden under all PCI-DSS levels.

</details>

#### Hands-On Exercises

**Exercise 1.1 — Spot the Rounding Bug.**
Run a quick C# snippet computing `(int)(2.30 * 100)` vs. `Money.FromMajor(2.30m, "EGP").MinorUnits`. Observe the exact difference and explain why it happens.

<details><summary>Solution</summary>

In IEEE-754 `double`, `2.30 * 100` evaluates to `229.99999999999997`, so `(int)(2.30 * 100)` truncates to **`229`** (losing 1 piastre!). `Money.FromMajor(2.30m, "EGP").MinorUnits` uses base-10 `decimal` arithmetic and produces exact **`230`**.

</details>

**Exercise 1.2 — Multi-Item Tax Split.**
An order has 3 items of `33.33 EGP` each plus 14% VAT. Write a small method using `Money` and `decimal` that computes the exact VAT in minor units using `Math.Round(..., MidpointRounding.AwayFromZero)` and ensures `sum(items) + vat == grandTotal`.

<details><summary>Solution</summary>

```csharp
var subtotal = Money.FromMajor(33.33m, "EGP")
             + Money.FromMajor(33.33m, "EGP")
             + Money.FromMajor(33.33m, "EGP"); // 9999 piastres (99.99 EGP)

long vatMinor = (long)Math.Round(subtotal.MinorUnits * 0.14m, 0, MidpointRounding.AwayFromZero); // 1400 piastres (14.00 EGP)
var vat = Money.FromMinor(vatMinor, "EGP");
var grandTotal = subtotal + vat; // 11399 piastres (113.99 EGP)
```

Notice we round the VAT **once** at the minor-unit integer boundary so `subtotal.MinorUnits + vat.MinorUnits == grandTotal.MinorUnits` is guaranteed to hold with zero drift.

</details>

#### Interview Questions

- **Q: Explain the difference between a Payment Gateway, a Payment Processor, and an Acquiring Bank.**
  - *A:* The Payment Gateway is the merchant-facing software layer (APIs, hosted checkout, tokenization, webhooks). The Payment Processor routes ISO 8583 messages over card networks (Visa/Mastercard/Meeza) and executes clearing. The Acquiring Bank is the licensed financial institution that underwrites the merchant and settles funds into the merchant's account. A PayFac like Paymob bundles gateway + facilitator onboarding + acquiring relationships into one platform.
- **Q: Why do payment APIs require integer minor units (like `amount_cents`) instead of JSON floats?**
  - *A:* Because JSON parsers across languages (JavaScript `Number`, Python `float`, C# `double`) deserialize floating-point numbers using IEEE-754 binary floats, which cannot represent decimal fractions like `0.10` or `19.99` exactly. Integer minor units eliminate cross-language rounding discrepancies completely.

#### Chapter 1 Mastery Checklist
- [ ] I can trace a card transaction across all 6 actors from click to settlement.
- [ ] I know the difference between Authorization, Capture, Clearing, Settlement, Void, Refund, and Chargeback.
- [ ] I will never use `float` or `double` for money; I use `long` minor units + `decimal` + ISO-4217 currency.
- [ ] I understand why Hosted Checkout / Iframes keep my .NET app in PCI-DSS SAQ-A scope.

---

## Chapter 2: Meet Paymob — History, Architecture & Ecosystem

### 2.1 What Is Paymob and Why Does It Dominate MENA?

If you are building e-commerce, SaaS, EdTech, healthcare, booking, or marketplace applications targeting **Egypt, Saudi Arabia, UAE, Oman, or Pakistan**, you will almost certainly meet **Paymob**.

Global gateways like Stripe are brilliant in the US and Europe — but Stripe does not natively support Egyptian Pounds (EGP) with local Egyptian bank settlement, Egyptian **Meeza** cards, **Vodafone Cash / Orange Cash / e& money / WE Pay** mobile wallets, **Aman / Masary** cash kiosks, or **ValU / Sympl** local Buy-Now-Pay-Later (BNPL) installments. In a market where a huge percentage of buyers pay via mobile wallets, debit cards, or local installments rather than international USD credit cards, a local-first payment infrastructure is not optional — it is your revenue engine.

**Paymob** is that infrastructure: one developer account, one REST API, and one dashboard that unifies **dozens of local and global payment methods** across MENA-P.

---

### 2.2 The History of Paymob (2015–Present)

Knowing Paymob's evolution explains *why* you will encounter two different API styles in StackOverflow posts, YouTube tutorials, and legacy client codebases:

1. **2015 — The Pivot in Cairo:** Three American University in Cairo (AUC) alumni — **Islam Shawky (CEO)**, **Alain El-Hajj (COO)**, and **Mostafa El Menessy (CTO)** — originally set out to build a Facebook social-commerce app. They hit an immediate brick wall: small Egyptian businesses had no accessible way to accept online payments. Bank integrations were slow, expensive, and hostile to developers. They pivoted to solve that exact problem, founding **Paymob**.
2. **2016–2020 — Paymob Accept (The Classic 3-Step Era):** Paymob launched **Accept**, its flagship online payment gateway, powered by the classic 3-step REST API (`/api/auth/tokens` → `/api/ecommerce/orders` → `/api/acceptance/payment_keys`) plus hosted iframes and mobile wallet endpoints. Thousands of Egyptian apps and tutorials were built on this API — which is why you still see it everywhere in existing production `.NET` codebases.
3. **2021–2023 — MENA-P Expansion & Omnichannel:** Backed by PayPal Ventures, Global Ventures, A15, and British International Investment, Paymob expanded beyond Egypt into **UAE, Saudi Arabia (KSA), Oman, and Pakistan**, adding POS terminals, Tap-on-Phone, Apple Pay, Mada (KSA), Tabby/Tamara/ValU BNPL, and Merchant Financing.
4. **2023–Present — The Modern Intention API & Unified Checkout:** To eliminate the boilerplate of 3 sequential API calls and multiple iframes, Paymob introduced the **Intention API (`POST /v1/intention/`)** paired with **Unified Checkout**. One backend HTTP request with `Authorization: Token <SecretKey>` creates a payment session supporting cards, wallets, Apple Pay, and BNPL in a single modern checkout UI.

> **Why this history saves you hours of debugging:** Half of online Paymob tutorials teach the **Classic 3-Step API** (`api_key` → `auth_token` → `order_id` → `payment_key` → `iframe`), while modern Paymob docs teach the **Intention API** (`Secret Key` → `POST /v1/intention/` → `client_secret` → `Unified Checkout`). Mixing keys or endpoints between the two eras (e.g., passing `api_key` into `Authorization: Token` instead of `Secret Key`, or sending `client_secret` to an iframe URL) is the #1 cause of `401 Unauthorized` and `400 Bad Request` errors! This guide teaches you **both** cleanly and separately so you never mix them up.

---

### 2.3 Regional Base URLs, Currencies & Minor-Unit Trap (EGP, SAR, AED, OMR)

Paymob operates **separate regional API clusters** depending on where your merchant account is registered. Test mode and Live mode share the **same regional base URL** — Paymob distinguishes Sandbox vs. Production purely by the **Secret Key / Public Key / Integration IDs** you send!

| Region | ISO Currency | Minor Unit (Scale) | API Base URL | Unified Checkout URL Pattern |
| --- | --- | --- | --- | --- |
| **Egypt (EG)** | `EGP` | Piastre (**100** = 2 decimals) | `https://accept.paymob.com` | `https://accept.paymob.com/unifiedcheckout/?publicKey={PK}&clientSecret={CS}` *(or `https://eg.checkout.paymob.com/?publicKey={PK}&clientSecret={CS}`)* |
| **Saudi Arabia (KSA)** | `SAR` | Halala (**100** = 2 decimals) | `https://ksa.paymob.com` | `https://ksa.paymob.com/unifiedcheckout/?publicKey={PK}&clientSecret={CS}` |
| **United Arab Emirates (UAE)** | `AED` | Fils (**100** = 2 decimals) | `https://uae.paymob.com` | `https://uae.paymob.com/unifiedcheckout/?publicKey={PK}&clientSecret={CS}` |
| **Oman (OM)** | `OMR` | Baisa (**1,000** = 3 decimals!) | `https://oman.paymob.com` | `https://oman.paymob.com/unifiedcheckout/?publicKey={PK}&clientSecret={CS}` *(or `https://om.checkout.paymob.com/...`)* |

> **WARNING — Never Hard-Code `accept.paymob.com`:** Always store `BaseUrl` and `CheckoutBaseUrl` in `PaymobSettings` (`appsettings.json` / configuration). That way, deploying the exact same .NET binary for an Egyptian tenant and a Saudi tenant is a zero-code configuration change!

---

### 2.4 Payment Methods Supported by Paymob

In Paymob, every payment channel is enabled on your merchant account as a distinct **Payment Integration** with its own numeric **`Integration ID`** (e.g., `4812345` for Test Cards, `4812346` for Test Mobile Wallets).

| Payment Method | Category | How the Customer Pays | Best Flow |
| --- | --- | --- | --- |
| **Online Cards (Visa / Mastercard / Meeza / Mada)** | Card | Enters card details + 3DS2 OTP on Paymob hosted page. | Unified Checkout or Classic Iframe |
| **Mobile Wallets (Vodafone Cash, Orange Cash, e& money, WE Pay)** | Wallet | Enters mobile number → receives SMS OTP / wallet app prompt + MPIN. | Unified Checkout (built-in) or Classic `POST /acceptance/payments/pay` |
| **Apple Pay / Google Pay** | Digital Wallet | Biometric Face ID / Touch ID on supported browsers/devices. | Unified Checkout / Mobile SDK |
| **Kiosk (Aman / Masary)** | Cash-to-Digital | Receives a **Bill Reference Number** (e.g., `84920144`), pays cash at any corner store kiosk, and Paymob fires your webhook when paid! | Classic `subtype: "AGGREGATOR"` or Unified Checkout |
| **BNPL & Installments (ValU, Sympl, Souhoola, Tabby, Tamara, Bank Installments)** | Credit / Split-Pay | Customer authenticates with BNPL provider and splits payment over months; merchant receives payout per contract. | Unified Checkout (include BNPL Integration ID in `payment_methods`) |
| **Saved Card (Token / MOTO)** | Card-on-File | One-click checkout (CIT) or automated recurring subscription charge (MIT) using a stored Paymob card token. | Token Callback + `POST /api/acceptance/payments/pay` (`subtype: "Token"`) |

---

### 2.5 Anatomy of the Paymob Dashboard: Every Key, ID & Setting Explained

When you log into the Paymob Dashboard (`https://accept.paymob.com/portal2/en/login` for Egypt), you will see a **Test / Live Mode toggle** at the top and several keys under **Settings → Account Info** and **Developers → Payment Integrations**. Knowing *exactly* which credential goes where is essential:

| Credential / ID | Example Format | Secret or Public? | Used By Which API? | Exact Purpose |
| --- | --- | --- | --- | --- |
| **Secret Key** | `egy_sk_test_...` / `egy_sk_live_...` | **STRICTLY SECRET (Backend Only!)** | Modern Intention API, Capture, Void, Refund, Inquiry | Sent in `Authorization: Token <SecretKey>` header for server-to-server calls. |
| **Public Key** | `egy_pk_test_...` / `egy_pk_live_...` | **Public (Safe in Browser URL)** | Unified Checkout URL | Sent as `?publicKey=...` query param when redirecting browser to Unified Checkout. |
| **API Key** | `ZXlKaGJHY2lPaUpJVXpJ...` (long base64 string) | **STRICTLY SECRET (Backend Only!)** | Classic 3-Step API (`POST /api/auth/tokens`) | Exchanged for a 60-minute `auth_token` in the Classic API flow. |
| **HMAC Secret** | `A1B2C3D4E5F6...` (hex string) | **STRICTLY SECRET (Backend Only!)** | All Webhooks & Redirect Callbacks | Cryptographic key used with HMAC-SHA512 to prove incoming callbacks came from Paymob. |
| **Integration ID** | `4812345` (integer) | Internal config | Both Modern (`payment_methods: [4812345]`) and Classic (`integration_id`) | Identifies *which* payment method & mode (Test Card vs. Live Card vs. Test Wallet vs. MOTO). |
| **Iframe ID** | `876543` (integer) | Public | Classic Card Iframe ONLY | Selects the visual checkout template hosted at `/api/acceptance/iframes/{iframeId}`. |
| **Transaction Processed Callback URL** | `https://api.yourdomain.com/api/webhooks/paymob` | Backend Endpoint | Webhook (POST) | Server-to-server URL where Paymob POSTs the authoritative transaction result. |
| **Transaction Response Callback URL** | `https://yourdomain.com/checkout/result` | Frontend/MVC Endpoint | Browser Redirect (GET) | URL where Paymob redirects the customer's browser after checkout finishes. |

> **RULE:** Never confuse **`Secret Key`** (`egy_sk_...`) with **`API Key`** (`ZXlK...`) or **`Public Key`** (`egy_pk_...`).
> - Intention API / Refund / Void / Capture → **`Authorization: Token <SecretKey>`** (notice the word **`Token`**, NOT `Bearer`!).
> - Classic Auth Token API → **`{ "api_key": "<ApiKey>" }`** in the JSON body.
> - Unified Checkout Browser URL → **`publicKey=<PublicKey>`** (NEVER put `SecretKey` in a URL!).

---

### 2.6 The Two Paymob API Eras: Modern Intention API vs. Classic 3-Step Accept API

Which one should you use in a new .NET 10 project? Look at the honest side-by-side comparison:

| Dimension | Modern Intention API + Unified Checkout (`POST /v1/intention/`) | Classic 3-Step Accept API (`/auth/tokens` → `/orders` → `/payment_keys`) |
| --- | --- | --- |
| **Backend HTTP Calls to Start Payment** | **1 call** (`POST /v1/intention/`) | **3 calls** (+ 4th call for Wallets/Kiosk) |
| **Authentication** | `Authorization: Token <SecretKey>` (stateless, no token expiry!) | Exchange `api_key` for 60-min `auth_token` (requires caching) |
| **Multiple Payment Methods on One Page** | **Yes!** Pass `payment_methods: [cardId, walletId, valuId]` — user picks on Paymob's Unified Checkout. | **No.** You must ask the user to choose method on *your* site first, then generate a method-specific `payment_key`. |
| **Dynamic Callback URLs per Request** | **Yes!** Pass `notification_url` and `redirection_url` directly inside the Intention JSON payload! | Configured statically per Integration ID in the Paymob Dashboard. |
| **Auth-Only / Direct Sale / Saved Cards** | Supported seamlessly (`special_reference`, `extras`, card saving). | Supported via dedicated Integration IDs and `POST /payments/pay`. |
| **Mobile Wallet Headless Flow** | Handled natively inside Unified Checkout UI. | Direct server-to-server `POST /acceptance/payments/pay` (useful if you want a custom wallet phone input on your own UI). |
| **Recommendation for New .NET 10 Apps** | **Default Choice (90% of use cases).** | Use when maintaining legacy apps, building custom headless wallet/kiosk flows, or MOTO charging. |

In this textbook, **Chapter 5** teaches the **Modern Intention API** exhaustively, and **Chapter 6** teaches the **Classic 3-Step API + Wallets + Kiosk** exhaustively — so you are 100% fluent in both!

---

### 2.7 Complete Payment Terminology Master Glossary (Core Vocabulary)

Before we touch code in Chapter 3, make sure every single one of these 15 core terms is crystal clear:

| Term | Plain-English Definition |
| --- | --- |
| **PAN** | Primary Account Number — the 16-digit card number. Never store or log it. |
| **BIN / IIN** | First 6–8 digits of a card, identifying the card network and issuing bank. |
| **CVV / CVC** | 3–4 digit security code on the card. Strictly forbidden to store after authorization. |
| **Intention** | Paymob's modern payment session object representing a merchant's intent to collect a specific amount in a specific currency. |
| **Client Secret** | Single-use session token (`egy_csk_...`) returned by `POST /v1/intention/` to open Unified Checkout for *one* payment attempt. |
| **Special Reference / Merchant Order ID** | Your internal unique reference string (e.g., `ORD-2026-00042-ATTEMPT-1`) sent to Paymob so you can correlate webhooks back to your SQL Server `PaymentTransaction`. |
| **Integration ID** | Numeric ID in Paymob Dashboard mapping to one payment method in one mode (Test or Live). |
| **Webhook (Processed Callback)** | Asynchronous HTTP `POST` sent directly from Paymob's servers to your backend when a transaction finishes. **Your source of truth.** |
| **Redirect (Response Callback)** | Browser HTTP `GET` redirect sending the user back to your thank-you/status page. **UX only — never your source of truth.** |
| **HMAC-SHA512** | Cryptographic signature proving a webhook or redirect genuinely came from Paymob and was not modified in transit. |
| **Idempotency** | Property where executing the same operation multiple times (e.g., receiving the same webhook 3 times) produces the **exact same state** as executing it once. |
| **Reconciliation** | Background verification process comparing your local database's `Pending` transactions against Paymob's Inquiry API to recover from missed webhooks. |
| **CIT / MIT** | **Customer-Initiated Transaction** (buyer is present at checkout) vs. **Merchant-Initiated Transaction** (automated recurring subscription charge while buyer is offline). |
| **MOTO** | Mail Order / Telephone Order — a Paymob integration type used to charge saved card tokens server-to-server without an interactive 3DS browser flow. |
| **Dunning** | Automated retry & notification schedule when a recurring subscription payment fails (e.g., retry on Day 1, Day 3, Day 7 before canceling). |

---

### 2.8 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist

#### Common Mistakes in Chapter 2
1. **Using `Authorization: Bearer <SecretKey>` instead of `Authorization: Token <SecretKey>`** → Paymob returns `401 Unauthorized` every single time!
2. **Mixing Test Integration IDs with Live Secret Keys (or vice versa)** → cryptic `404` or `Integration ID not found` errors.
3. **Putting your `Secret Key` or `HMAC Secret` into frontend JavaScript or Angular/React environment files** → anyone opening DevTools steals full refund and charge control over your merchant account!
4. **Hard-coding `https://accept.paymob.com`** → breaks when onboarding a KSA (`ksa.paymob.com`) or UAE (`uae.paymob.com`) client.

#### Self-Check Quiz

1. What is the exact HTTP `Authorization` header prefix required by Paymob's modern Intention API (`POST /v1/intention/`)?
2. Which two keys are **safe** to expose in a browser URL or HTML iframe, and which three must **never** leave your backend server?
3. Why does Paymob use the same base URL (`https://accept.paymob.com`) for both Test Mode and Live Mode?
4. Name two concrete advantages of Paymob's Modern Intention API over the Classic 3-Step Accept API.

<details><summary>Click to Reveal Answers</summary>

1. `Authorization: Token <your_secret_key>` (the word **`Token`** followed by a space — **not** `Bearer`).
2. **Safe on frontend/browser:** `Public Key` (`egy_pk_...`) and `Iframe ID` (and the single-use `client_secret` / `payment_key` for that customer's session). **Strictly backend-only:** `Secret Key` (`egy_sk_...`), `API Key`, and `HMAC Secret`.
3. Paymob routes requests to Sandbox vs. Production based on the credentials passed (`*_test_*` keys + Test Integration IDs vs. `*_live_*` keys + Live Integration IDs) on the same regional cluster.
4. (a) **Single HTTP call** instead of 3 sequential calls (lower latency, no 60-minute auth token caching); (b) **Unified Checkout** lets you pass multiple `payment_methods` (Card + Wallet + BNPL) in one checkout page, and supports per-request `notification_url` / `redirection_url`.

</details>

#### Hands-On Exercise

**Exercise 2.1 — Credential Security Audit.**
A junior developer shows you this Angular/Razor redirect code:
`https://accept.paymob.com/unifiedcheckout/?publicKey=egy_sk_test_99aa88bb&clientSecret=egy_csk_test_112233`
Spot the critical security incident and state the **two** actions you must take immediately if this ever ran in production.

<details><summary>Solution</summary>

- **Incident:** They placed the **Secret Key** (`egy_sk_...`) in the browser URL instead of the **Public Key** (`egy_pk_...`)! Browser URLs are exposed in browser history, DevTools, proxy logs, and `Referer` headers.
- **Immediate Actions:** (1) **Rotate/revoke** the leaked Secret Key immediately in the Paymob Dashboard; (2) fix the configuration to pass `PublicKey` (`egy_pk_...`) to the Unified Checkout URL and keep `SecretKey` exclusively inside backend secret storage.

</details>

#### Chapter 2 Mastery Checklist
- [ ] I know the difference between Paymob's Modern Intention API and Classic 3-Step Accept API.
- [ ] I know the exact role of `Secret Key`, `Public Key`, `API Key`, `HMAC Secret`, `Integration ID`, and `Iframe ID`.
- [ ] I remember `Authorization: Token <SecretKey>` (NOT `Bearer`).
- [ ] I know Paymob's regional base URLs and currency decimal scales (including OMR = 3 decimals).

---

## Chapter 3: Setting Up Your .NET 10 Payment Workshop & Local Webhook Tunnel

### 3.1 Prerequisites & Toolchain Verification

Everything in this guide targets **.NET 10 (LTS)** and **C# 14** on Windows (PowerShell), macOS, or Linux. Let's verify your environment first:

```powershell
dotnet --version            # Expect 10.0.xxx
dotnet ef --version         # If missing, install below
```

If `dotnet ef` is not installed yet, install the global EF Core 10 CLI tool:

```powershell
dotnet tool install --global dotnet-ef
```

---

### 3.2 Creating Your Paymob Sandbox Account & Collecting Credentials

1. Visit Paymob's regional portal (e.g., `https://accept.paymob.com/portal2/en/register` for Egypt) and sign up for a free developer/merchant account.
2. In the Dashboard header, ensure the mode switch is set to **Test Mode** (sandbox — zero real money!).
3. Navigate to **Settings → Account Info** and copy:
   - **Secret Key** (`egy_sk_test_...`)
   - **Public Key** (`egy_pk_test_...`)
   - **API Key** (used in Chapter 6 for the Classic API)
   - **HMAC Secret** (the long hexadecimal string)
4. Navigate to **Developers → Payment Integrations** and create/note your Test Integration IDs:
   - **Online Card (Test)** → e.g. `4812345`
   - **Mobile Wallet (Test)** → e.g. `4812346`
   - *(Optional for Chapter 6)* **Online Card Iframe ID** under **Developers → iFrames** → e.g. `876543`

> **TIP:** Never copy keys into a `.txt` file inside your Git repo! In Section 3.6 you will store them straight into `.NET User Secrets`, which lives outside your repository in `%APPDATA%\Microsoft\UserSecrets\`.

---

### 3.3 Scaffolding the `ShopPay` .NET 10 Solution

Throughout this book we will build **ShopPay** — a clean, modular .NET 10 e-commerce payment solution featuring both **ASP.NET Core Web API** endpoints and **ASP.NET Core MVC** checkout views, backed by **EF Core 10 + SQL Server** and an **xUnit** test suite.

Run these commands in PowerShell to scaffold the entire solution cleanly:

```powershell
mkdir ShopPay
cd ShopPay

# Create solution file
dotnet new sln -n ShopPay

# Create layered projects
dotnet new classlib -n ShopPay.Domain -o src/ShopPay.Domain
dotnet new classlib -n ShopPay.Application -o src/ShopPay.Application
dotnet new classlib -n ShopPay.Infrastructure -o src/ShopPay.Infrastructure
dotnet new mvc -n ShopPay.Web -o src/ShopPay.Web
dotnet new xunit -n ShopPay.Tests -o tests/ShopPay.Tests

# Add all projects to the solution
dotnet sln add src/ShopPay.Domain/ShopPay.Domain.csproj
dotnet sln add src/ShopPay.Application/ShopPay.Application.csproj
dotnet sln add src/ShopPay.Infrastructure/ShopPay.Infrastructure.csproj
dotnet sln add src/ShopPay.Web/ShopPay.Web.csproj
dotnet sln add tests/ShopPay.Tests/ShopPay.Tests.csproj

# Wire project references (Clean Architecture dependency direction!)
dotnet add src/ShopPay.Application reference src/ShopPay.Domain
dotnet add src/ShopPay.Infrastructure reference src/ShopPay.Application
dotnet add src/ShopPay.Web reference src/ShopPay.Application
dotnet add src/ShopPay.Web reference src/ShopPay.Infrastructure
dotnet add tests/ShopPay.Tests reference src/ShopPay.Web
```

Notice the **dependency arrows**: `ShopPay.Domain` references **nothing**; `ShopPay.Application` references only `Domain`; `ShopPay.Infrastructure` implements Paymob + EF Core; `ShopPay.Web` is the composition root (MVC + Web API + DI registration).

---

### 3.4 Anatomy of `ShopPay.Web.csproj` & NuGet Packages (Line by Line)

Install the exact NuGet packages we need across the layers:

```powershell
# Infrastructure packages: EF Core 10 + SQL Server + Resilient HttpClient + MemoryCache
dotnet add src/ShopPay.Infrastructure package Microsoft.EntityFrameworkCore.SqlServer
dotnet add src/ShopPay.Infrastructure package Microsoft.Extensions.Http.Resilience
dotnet add src/ShopPay.Infrastructure package Microsoft.Extensions.Caching.Memory
dotnet add src/ShopPay.Infrastructure package Microsoft.Extensions.Options.DataAnnotations

# Web host packages: EF Core Design tools + OpenTelemetry
dotnet add src/ShopPay.Web package Microsoft.EntityFrameworkCore.Design
dotnet add src/ShopPay.Web package OpenTelemetry.Extensions.Hosting
dotnet add src/ShopPay.Web package OpenTelemetry.Instrumentation.AspNetCore
dotnet add src/ShopPay.Web package OpenTelemetry.Instrumentation.Http

# Test packages: WebApplicationFactory + InMemory/Sqlite testing
dotnet add tests/ShopPay.Tests package Microsoft.AspNetCore.Mvc.Testing
dotnet add tests/ShopPay.Tests package Microsoft.EntityFrameworkCore.Sqlite
```

Here is what `src/ShopPay.Infrastructure/ShopPay.Infrastructure.csproj` looks like:

```xml
<Project Sdk="Microsoft.NET.Sdk">                                          <!-- 1 -->
  <PropertyGroup>                                                          <!-- 2 -->
    <TargetFramework>net10.0</TargetFramework>                             <!-- 3 -->
    <ImplicitUsings>enable</ImplicitUsings>                                <!-- 4 -->
    <Nullable>enable</Nullable>                                            <!-- 5 -->
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="10.0.0" /> <!-- 6 -->
    <PackageReference Include="Microsoft.Extensions.Http.Resilience" Version="10.0.0" />    <!-- 7 -->
    <PackageReference Include="Microsoft.Extensions.Caching.Memory" Version="10.0.0" />     <!-- 8 -->
    <PackageReference Include="Microsoft.Extensions.Options.DataAnnotations" Version="10.0.0" /> <!-- 9 -->
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\ShopPay.Application\ShopPay.Application.csproj" /> <!-- 10 -->
  </ItemGroup>
</Project>
```

- **Line 3 (`net10.0`):** Targets .NET 10 LTS and enables C# 14 language features automatically.
- **Line 5 (`<Nullable>enable</Nullable>`):** Enables nullable reference types — crucial for payments so the compiler forces you to handle optional webhook fields like `source_data.pan?` instead of crashing with `NullReferenceException` when Paymob fires a callback!
- **Line 7 (`Microsoft.Extensions.Http.Resilience`):** Microsoft's official Polly v8 integration for `IHttpClientFactory` (covered deeply in Chapter 4).
- **Line 9 (`Microsoft.Extensions.Options.DataAnnotations`):** Enables `.ValidateDataAnnotations().ValidateOnStart()` so a missing Paymob `SecretKey` or `HmacSecret` crashes immediately at app startup instead of silently failing on the first real customer checkout!

---

### 3.5 Exposing `localhost` to Paymob Webhooks (Visual Studio Dev Tunnels, ngrok & Cloudflare Tunnel)

Here is the very first roadblock every beginner hits:

> Your ASP.NET Core app runs on `https://localhost:7150`. Paymob's servers live on the public internet. When Paymob tries to `POST https://localhost:7150/api/webhooks/paymob`, Paymob tries to talk to *its own* `localhost` — and the webhook **never reaches your machine!**

You need a **secure HTTPS tunnel** that maps a public HTTPS URL directly to your local ASP.NET Core port:

```mermaid
flowchart LR
    PM["Paymob Cloud Servers<br/>(accept.paymob.com)"] -->|"HTTPS POST /api/webhooks/paymob"| TUN["Public Tunnel Endpoint<br/>(https://xyz.devtunnels.ms or ngrok)"]
    TUN -->|"Encrypted Tunnel"| LOC["Your Local Machine<br/>(https://localhost:7150)"]
```

You have **three great options** — pick whichever you prefer:

#### Option A (Easiest for .NET Developers): Visual Studio / CLI Dev Tunnels (Free, Built-in Microsoft Tool)
1. In **Visual Studio 2022/2026**: Click the dropdown next to the Run button → **Dev Tunnels** → **Create a Tunnel** → set Access to **Public** (required because Paymob's webhook servers are unauthenticated external callers!).
2. Or from PowerShell using the `devtunnel` CLI:
   ```powershell
   winget install Microsoft.devtunnel
   devtunnel user login
   devtunnel host -p 7150 --protocol https --allow-anonymous
   ```
   Copy the generated public URL (e.g., `https://abc123-7150.euw.devtunnels.ms`).

#### Option B (Industry Classic): `ngrok` (Includes an Amazing Local Request Inspector!)
```powershell
winget install ngrok.ngrok
ngrok config add-authtoken <YOUR_FREE_NGROK_TOKEN>
ngrok http https://localhost:7150
```
**Why `ngrok` is a superpower for learning payments:** Open **`http://127.0.0.1:4040`** in your browser while `ngrok` is running. You can inspect the **exact raw JSON body, headers, query string (`?hmac=...`), and response status** of every Paymob webhook — AND click **"Replay"** to re-fire the exact same Paymob webhook at your local debugger 10 times in a row while stepping through your HMAC & idempotency code!

#### Option C: Cloudflare Quick Tunnel (Zero Account Needed)
```powershell
winget install Cloudflare.cloudflared
cloudflared tunnel --url https://localhost:7150 --no-tls-verify
```

Once your tunnel is running, your two Paymob callback URLs during local development are:
- **Webhook (`notification_url` / Processed Callback):** `https://<your-tunnel-domain>/api/webhooks/paymob`
- **Redirect (`redirection_url` / Response Callback):** `https://<your-tunnel-domain>/checkout/result`

---

### 3.6 Secret Management in .NET: User Secrets, Environment Variables & Key Vault

**NEVER** paste your `SecretKey`, `ApiKey`, or `HmacSecret` into `appsettings.json` or `appsettings.Development.json`! Once committed to Git — even in a private repo — secrets leak through commit history, CI logs, and developer laptops.

Put ONLY **non-secret defaults** in `src/ShopPay.Web/appsettings.json`:

```json
{
  "Paymob": {
    "BaseUrl": "https://accept.paymob.com",
    "UnifiedCheckoutBaseUrl": "https://accept.paymob.com/unifiedcheckout/",
    "Currency": "EGP",
    "CardIntegrationId": 4812345,
    "WalletIntegrationId": 4812346,
    "KioskIntegrationId": 4812347,
    "MotoIntegrationId": 4812348,
    "CardIframeId": 876543,
    "ExpirationSeconds": 3600,
    "NotificationUrl": "https://YOUR-TUNNEL-URL/api/webhooks/paymob",
    "RedirectionUrl": "https://YOUR-TUNNEL-URL/checkout/result"
  }
}
```

Then store all **four secrets** safely in **.NET User Secrets** for local development:

```powershell
cd src/ShopPay.Web
dotnet user-secrets init

dotnet user-secrets set "Paymob:SecretKey" "egy_sk_test_REPLACE_WITH_YOURS"
dotnet user-secrets set "Paymob:PublicKey" "egy_pk_test_REPLACE_WITH_YOURS"
dotnet user-secrets set "Paymob:ApiKey" "REPLACE_WITH_YOUR_CLASSIC_API_KEY"
dotnet user-secrets set "Paymob:HmacSecret" "REPLACE_WITH_YOUR_HMAC_SECRET"
```

In **Staging / Production**, ASP.NET Core's configuration pipeline automatically overrides these values from:
1. **Environment variables** (using double underscores `__`, e.g., `Paymob__SecretKey`, `Paymob__HmacSecret`), OR
2. **Azure Key Vault / AWS Secrets Manager / Docker Secrets** (recommended for production).

---

### 3.7 Strongly-Typed Options Pattern with Startup Validation (Line by Line & Word by Word)

Never read raw strings like `_config["Paymob:SecretKey"]` scattered across 12 services! If someone makes a typo (`"Paymob:SecertKey"`), you won't discover it until a real customer fails at checkout at 2 AM. Instead, bind configuration to a validated `PaymobSettings` class that **fails fast on startup**:

```csharp
// File: src/ShopPay.Infrastructure/Payments/Paymob/Configuration/PaymobSettings.cs
using System.ComponentModel.DataAnnotations;                                     // 1

namespace ShopPay.Infrastructure.Payments.Paymob.Configuration;                  // 2

public sealed class PaymobSettings                                               // 3
{
    public const string SectionName = "Paymob";                                  // 4

    [Required, Url]                                                              // 5
    public string BaseUrl { get; init; } = "https://accept.paymob.com";          // 6

    [Required, Url]                                                              // 7
    public string UnifiedCheckoutBaseUrl { get; init; }                          // 8
        = "https://accept.paymob.com/unifiedcheckout/";                          // 9

    [Required, MinLength(10)]                                                    // 10
    public string SecretKey { get; init; } = string.Empty;                       // 11

    [Required, MinLength(10)]                                                    // 12
    public string PublicKey { get; init; } = string.Empty;                       // 13

    [Required, MinLength(10)]                                                    // 14
    public string ApiKey { get; init; } = string.Empty;                          // 15

    [Required, MinLength(16)]                                                    // 16
    public string HmacSecret { get; init; } = string.Empty;                      // 17

    [Required, StringLength(3, MinimumLength = 3)]                               // 18
    public string Currency { get; init; } = "EGP";                               // 19

    [Range(1, int.MaxValue)]                                                     // 20
    public int CardIntegrationId { get; init; }                                  // 21

    [Range(0, int.MaxValue)]                                                     // 22
    public int WalletIntegrationId { get; init; }                                // 23

    [Range(0, int.MaxValue)]                                                     // 24
    public int KioskIntegrationId { get; init; }                                 // 25

    [Range(0, int.MaxValue)]                                                     // 26
    public int MotoIntegrationId { get; init; }                                  // 27

    [Range(0, int.MaxValue)]                                                     // 28
    public int CardIframeId { get; init; }                                       // 29

    [Range(60, 86400)]                                                           // 30
    public int ExpirationSeconds { get; init; } = 3600;                          // 31

    [Required, Url]                                                              // 32
    public string NotificationUrl { get; init; } = string.Empty;                 // 33

    [Required, Url]                                                              // 34
    public string RedirectionUrl { get; init; } = string.Empty;                  // 35
}
```

And register it in your DI extension method:

```csharp
// File: src/ShopPay.Infrastructure/Payments/Paymob/DependencyInjection.cs
using Microsoft.Extensions.Configuration;                                        // 1
using Microsoft.Extensions.DependencyInjection;                                  // 2
using ShopPay.Infrastructure.Payments.Paymob.Configuration;                      // 3

namespace ShopPay.Infrastructure.Payments.Paymob;                                // 4

public static class PaymobServiceCollectionExtensions                            // 5
{
    public static IServiceCollection AddPaymobOptions(                           // 6
        this IServiceCollection services,                                        // 7
        IConfiguration configuration)                                            // 8
    {
        services                                                                 // 9
            .AddOptions<PaymobSettings>()                                        // 10
            .Bind(configuration.GetSection(PaymobSettings.SectionName))          // 11
            .ValidateDataAnnotations()                                           // 12
            .Validate(s => s.NotificationUrl.StartsWith("https://",              // 13
                    StringComparison.OrdinalIgnoreCase),                         // 14
                "Paymob:NotificationUrl MUST use HTTPS.")                        // 15
            .ValidateOnStart();                                                  // 16

        return services;                                                         // 17
    }
}
```

#### Line-by-Line & Word-by-Word Dissection

- **Line 3 (`PaymobSettings.cs`) — WORD BY WORD:** `public sealed class PaymobSettings`
  - `sealed`: nobody should inherit from a settings POCO; also enables JIT devirtualization.
  - `init;` on every property (Lines 6–35): properties can be populated by the configuration binder during startup, then become **immutable** afterward — no accidental runtime mutation!
- **Line 4:** `public const string SectionName = "Paymob";` prevents magic string duplication between `appsettings.json` and DI registration.
- **Lines 5–35:** DataAnnotations enforce real invariants: valid URLs, 3-letter ISO currency, non-zero `CardIntegrationId`, reasonable expiration window (`60` to `86400` seconds).
- **Lines 10–16 (`DependencyInjection.cs`):**
  - `.AddOptions<PaymobSettings>()`: registers `IOptions<PaymobSettings>` in DI.
  - `.Bind(...)`: maps JSON + User Secrets + Environment Variables into `PaymobSettings`.
  - `.ValidateDataAnnotations()`: checks every `[Required]`, `[Url]`, `[Range]` attribute.
  - `.Validate(s => s.NotificationUrl.StartsWith("https://", ...))`: custom business rule refusing insecure `http://` webhook URLs!
  - **`.ValidateOnStart()`:** **CRITICAL!** Without this line, validation does not run until the *first time* a service accesses `.Value`. With `.ValidateOnStart()`, ASP.NET Core validates `PaymobSettings` **before Kestrel even opens port 443**, throwing `OptionsValidationException` immediately in CI/CD or startup if any secret is missing!

---

### 3.8 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist

#### Common Mistakes in Chapter 3
1. **Committing `SecretKey` or `HmacSecret` to `appsettings.Development.json`** → permanent Git history leak. Always use `dotnet user-secrets`.
2. **Creating a Private (instead of Public/Anonymous) Dev Tunnel** → Paymob's webhook server gets redirected to a Microsoft login page (`302` / `401`) and your webhook never fires!
3. **Forgetting `.ValidateOnStart()`** → app starts cleanly in production with an empty `HmacSecret`, then rejects every single paying customer's webhook!
4. **Forgetting to update `NotificationUrl` when restarting free `ngrok`** → free `ngrok` generates a new random subdomain every restart; webhooks keep going to yesterday's dead URL!

#### Self-Check Quiz

1. Why does `devtunnel host` require `--allow-anonymous` when testing Paymob webhooks locally?
2. What is the difference between `.ValidateDataAnnotations()` alone versus `.ValidateDataAnnotations().ValidateOnStart()`?
3. How do you pass `Paymob:SecretKey` as a Linux/Docker/Azure App Service environment variable?

<details><summary>Click to Reveal Answers</summary>

1. Because Paymob's servers do not have your Microsoft/GitHub developer login cookie. Without `--allow-anonymous` (Public access), the tunnel intercepts Paymob's POST webhook with a `401`/`302` login challenge.
2. Without `.ValidateOnStart()`, validation is lazy — it only triggers when a request first injects `IOptions<PaymobSettings>.Value`. With `.ValidateOnStart()`, validation runs eagerly during `app.StartAsync()`, failing fast before the app accepts live traffic.
3. Replace the colon `:` with a double underscore `__`: `Paymob__SecretKey=egy_sk_live_...`.

</details>

#### Hands-On Exercise

**Exercise 3.1 — Add Live/Test Consistency Validation.**
Add a second `.Validate(...)` rule in `AddPaymobOptions` that guarantees you never accidentally pair a **Live Secret Key** (`_sk_live_`) with a **Test Public Key** (`_pk_test_`) or vice versa!

<details><summary>Solution</summary>

```csharp
.Validate(s =>
{
    bool secretIsTest = s.SecretKey.Contains("_test_", StringComparison.OrdinalIgnoreCase);
    bool publicIsTest = s.PublicKey.Contains("_test_", StringComparison.OrdinalIgnoreCase);
    return secretIsTest == publicIsTest;
}, "Paymob SecretKey and PublicKey environment mismatch: do not mix test and live keys!")
```

</details>

#### Chapter 3 Mastery Checklist
- [ ] I scaffolded the layered `ShopPay` .NET 10 solution (`Domain`, `Application`, `Infrastructure`, `Web`, `Tests`).
- [ ] I stored all Paymob secrets in `dotnet user-secrets` (never inside `appsettings.json`).
- [ ] I configured a public HTTPS local tunnel (`devtunnel` or `ngrok`) and verified it reaches my local ASP.NET Core app.
- [ ] I implemented `PaymobSettings` with `init`-only properties, DataAnnotations, custom HTTPS/key-consistency rules, and `.ValidateOnStart()`.

---
# Part II: Mastering Paymob's APIs (Modern & Classic)

With our mental model, credentials, and `.NET 10` workshop in place, it is time to talk to Paymob's servers like a seasoned distributed-systems engineer. Part II teaches you **three critical pillars**:
1. Building a resilient, leak-proof, secret-redacting HTTP client layer (Chapter 4).
2. Implementing Paymob's **modern Intention API + Unified Checkout** (Chapter 5 — recommended for all new apps).
3. Implementing Paymob's **classic 3-Step Accept API** including Card Iframes, Mobile Wallets, and Kiosk payments (Chapter 6 — essential for maintaining legacy apps and building custom headless flows).

---

## Chapter 4: Resilient HTTP Communication in .NET (`IHttpClientFactory`, Typed Clients & Resilience)

### 4.1 Why `new HttpClient()` Kills Payment Systems

Every month, a production ASP.NET Core checkout crashes during a Black Friday flash sale with `SocketException: Only one usage of each socket address is normally permitted`. Nine times out of ten, the culprit is this innocent-looking anti-pattern:

```csharp
// BAD: Never do this in a payment controller or service!
public async Task<string> CreateIntentionBadAsync(object payload)      // 1
{
    using var client = new HttpClient();                               // 2 -> Socket exhaustion!
    client.DefaultRequestHeaders.Add("Authorization", "Token ...");    // 3
    var response = await client.PostAsJsonAsync(                       // 4
        "https://accept.paymob.com/v1/intention/", payload);           // 5
    return await response.Content.ReadAsStringAsync();                 // 6
}                                                                      // 7 -> Socket stuck in TIME_WAIT!
```

**Why Line 2 is lethal under load:** When `using var client = new HttpClient()` disposes at Line 7, the underlying OS TCP socket does **not** close immediately — the TCP protocol forces it into a **`TIME_WAIT`** state for up to **120–240 seconds** to drain stray network packets. Under 500 checkouts per minute, you exhaust all ephemeral TCP ports on Windows/Linux and your entire server stops talking to Paymob (and SQL Server, and Redis!).

Conversely, storing one `static readonly HttpClient` forever fixes socket exhaustion — *until* Paymob rotates its load-balancer DNS IP address, at which point your static `HttpClient` keeps dialing the old dead IP forever (`DNS caching bug`).

**The .NET Solution:** **`IHttpClientFactory`** pools and reuses `SocketsHttpHandler` connections cleanly *and* recycles handlers automatically every 2 minutes (configurable via `HandlerLifetime`) so DNS updates are picked up with zero socket leaks!

---

### 4.2 Typed `HttpClient` Registration & Lifetime Rules

In ASP.NET Core, the cleanest pattern for external payment gateways is a **Typed Client** registered via `AddHttpClient<IPaymobClient, PaymobClient>(...)`:

- `IPaymobClient` / `PaymobClient` is registered as **Transient** (never inject a Typed Client directly into a Singleton service — that captures the `HttpClient` forever and breaks DNS rotation!).
- Every call to `AddHttpClient<TInterface, TImpl>` automatically configures `BaseAddress`, default headers (`Accept: application/json`), timeouts, custom `DelegatingHandler` pipelines, and resilience policies in one central place.

---

### 4.3 `System.Text.Json` Serialization Rules for Paymob (`snake_case` & Custom Converters)

Paymob's backend is built primarily on Python/Django REST Framework, which means **every JSON key uses `snake_case`** (`amount_cents`, `billing_data`, `client_secret`, `integration_id`, `special_reference`), whereas idiomatic C# uses **`PascalCase`** (`AmountCents`, `BillingData`, `ClientSecret`, `IntegrationId`, `SpecialReference`).

In .NET 8–10, `System.Text.Json` ships built-in **`JsonNamingPolicy.SnakeCaseLower`**! Even better, for absolute safety against Paymob quirks (such as occasionally returning numbers as JSON strings like `"10000"` in legacy endpoints, or explicit keys like `error_occured` with Paymob's famous single-`r` spelling!), we combine:
1. Explicit `[JsonPropertyName("...")]` attributes on every Paymob DTO property (100% immune to accidental refactoring renames!), AND
2. A shared `PaymobJsonOptions` instance with `JsonNumberHandling.AllowReadingFromString` and `PropertyNameCaseInsensitive = true`.

```csharp
// File: src/ShopPay.Infrastructure/Payments/Paymob/Serialization/PaymobJsonOptions.cs
using System.Text.Json;                                                  // 1
using System.Text.Json.Serialization;                                    // 2

namespace ShopPay.Infrastructure.Payments.Paymob.Serialization;          // 3

public static class PaymobJsonOptions                                    // 4
{
    public static readonly JsonSerializerOptions Default = new()         // 5
    {
        PropertyNamingPolicy = JsonNamingPolicy.SnakeCaseLower,          // 6
        PropertyNameCaseInsensitive = true,                              // 7
        DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull,    // 8
        NumberHandling = JsonNumberHandling.AllowReadingFromString       // 9
    };
}
```

- **Line 6:** Automatically maps `BillingData` ↔ `billing_data` if an attribute is omitted.
- **Line 8 (`WhenWritingNull`):** Omits optional `null` fields from outgoing requests. This is **crucial** for Paymob because sending `"expiration": null` or `"extras": null` causes validation errors (`400 Bad Request`) on several Paymob endpoints that expect either a valid value or the field omitted!
- **Line 9 (`AllowReadingFromString`):** Gracefully parses `"10000"` into `long` if a legacy Paymob endpoint serializes numeric IDs/amounts as strings.

---

### 4.4 Resilience with `Microsoft.Extensions.Http.Resilience` (And the Retry Danger Law)

Payment networks experience occasional transient blips — a 502 Bad Gateway from a load balancer, a 2-second network hiccup, or a TLS handshake timeout. In .NET 8–10, `Microsoft.Extensions.Http.Resilience` (powered by **Polly v8**) gives you battle-tested retries, timeouts, and circuit breakers in a few lines.

**HOWEVER — STOP AND MEMORIZE THE MOST IMPORTANT RETRY LAW IN PAYMENTS:**

> **RULE (The Retry Danger Law):**
> - **SAFE to auto-retry** on `5xx` / transient network timeout: **Read-only (`GET`)** calls (Transaction Inquiry, Card Token Inquiry) and **Idempotent creations** that carry a unique merchant reference (`special_reference`) or auth token fetches (`POST /api/auth/tokens`).
> - **DANGEROUS to blindly auto-retry on timeout:** **Direct money-moving mutations** (`POST /api/acceptance/payments/pay` for MOTO/Saved Cards, `POST /api/acceptance/capture`, `POST /api/acceptance/refund`)! If Paymob actually *succeeded* in charging the card, and only the HTTP *response* timed out on its way back to you, an automatic Polly retry could **charge or refund the customer TWICE**!

Therefore, we configure **two distinct resilience profiles**:
1. **`paymob-read` / `paymob-intention` policy:** Safe exponential backoff retry (up to 2 retries with jitter) on HTTP `5xx`, `408`, `429`, and `HttpRequestException`, with per-attempt timeout of 10s and total timeout of 30s.
2. **`paymob-mutation` policy (Capture / Void / Refund / MOTO Pay):** **Zero automatic blind retries** (`MaxRetryAttempts = 0`) + generous 30s timeout + Circuit Breaker. If a timeout occurs on a mutation, mark the operation as `Uncertain / PendingReconciliation` and verify via **Transaction Inquiry** (Chapter 10) before ever retrying!

---

### 4.5 Safe HTTP Logging & Secret Redaction via `DelegatingHandler`

When debugging Paymob integrations, you *must* see HTTP status codes, latencies, and error bodies — **without ever printing `Authorization: Token egy_sk_live_...` or `api_key` into Application Insights, Seq, or log files!**

Let's build a custom `PaymobLoggingAndRedactionHandler` (`DelegatingHandler`) that wraps every outgoing request to Paymob:

```csharp
// File: src/ShopPay.Infrastructure/Payments/Paymob/Http/PaymobLoggingHandler.cs
using System.Diagnostics;                                                // 1
using System.Text.RegularExpressions;                                    // 2
using Microsoft.Extensions.Logging;                                      // 3

namespace ShopPay.Infrastructure.Payments.Paymob.Http;                   // 4

public sealed partial class PaymobLoggingHandler : DelegatingHandler     // 5
{
    private readonly ILogger<PaymobLoggingHandler> _logger;              // 6

    public PaymobLoggingHandler(ILogger<PaymobLoggingHandler> logger)    // 7
    {
        _logger = logger;                                                // 8
    }

    protected override async Task<HttpResponseMessage> SendAsync(        // 9
        HttpRequestMessage request,                                      // 10
        CancellationToken cancellationToken)                             // 11
    {
        var sw = Stopwatch.StartNew();                                   // 12
        string method = request.Method.Method;                           // 13
        string path = request.RequestUri?.AbsolutePath ?? "unknown";     // 14

        _logger.LogInformation(                                          // 15
            "Paymob HTTP Request -> {Method} {Path}", method, path);     // 16

        HttpResponseMessage response = await base.SendAsync(             // 17
            request, cancellationToken);                                 // 18

        sw.Stop();                                                       // 19

        if (response.IsSuccessStatusCode)                                // 20
        {
            _logger.LogInformation(                                      // 21
                "Paymob HTTP Response <- {StatusCode} {Method} {Path} in {ElapsedMs}ms",
                (int)response.StatusCode, method, path, sw.ElapsedMilliseconds); // 22
        }
        else                                                             // 23
        {
            string rawError = await response.Content                     // 24
                .ReadAsStringAsync(cancellationToken);                   // 25
            string safeError = RedactSecrets(rawError);                  // 26
            if (safeError.Length > 1000) safeError = safeError[..1000];  // 27

            _logger.LogWarning(                                          // 28
                "Paymob HTTP Error <- {StatusCode} {Method} {Path} in {ElapsedMs}ms | Body: {ErrorBody}",
                (int)response.StatusCode, method, path,                  // 29
                sw.ElapsedMilliseconds, safeError);                      // 30
        }

        return response;                                                 // 31
    }

    private static string RedactSecrets(string input)                    // 32
    {
        if (string.IsNullOrEmpty(input)) return string.Empty;            // 33
        return SecretPattern().Replace(input, "$1\"[REDACTED]\"");       // 34
    }

    [GeneratedRegex(                                                     // 35
        "(\"(?:api_key|token|client_secret|auth_token|payment_token|pan)\"\\s*:\\s*)\"[^\"]+\"",
        RegexOptions.IgnoreCase)]                                        // 36
    private static partial Regex SecretPattern();                        // 37
}
```

#### Line-by-Line Dissection
- **Line 5 (`partial class`):** Required so C#'s compile-time `[GeneratedRegex]` source generator (Line 35) can generate a zero-allocation compiled regex at build time.
- **Line 14 (`AbsolutePath`):** Logs `/v1/intention/` instead of full URI with query strings — ensuring query tokens are never leaked into logs.
- **Lines 24–27:** On failure (`4xx`/`5xx`), reads the Paymob error body (Paymob returns detailed JSON validation messages like `{"billing_data": {"phone_number": ["This field is required."]}}`), runs `RedactSecrets`, truncates to 1,000 chars so massive HTML 502 error pages don't flood your logs, and logs as a warning. Notice in .NET 6+, `HttpContent.ReadAsStringAsync()` buffers the response stream automatically, so the caller can still read it afterward!
- **Lines 35–37:** Compile-time regex automatically scrubs `"api_key"`, `"token"`, `"client_secret"`, `"auth_token"`, `"payment_token"`, and `"pan"` before anything hits your log sink!

---

### 4.6 Building the Base `PaymobApiClient` (Line by Line & Word by Word)

Now let's create a clean domain exception (`PaymobApiException`) and register our resilient Typed `HttpClient` cleanly:

```csharp
// File: src/ShopPay.Infrastructure/Payments/Paymob/Exceptions/PaymobApiException.cs
using System.Net;                                                        // 1

namespace ShopPay.Infrastructure.Payments.Paymob.Exceptions;             // 2

public sealed class PaymobApiException : Exception                       // 3
{
    public HttpStatusCode StatusCode { get; }                            // 4
    public string Endpoint { get; }                                      // 5
    public string ResponseBody { get; }                                  // 6

    public PaymobApiException(                                           // 7
        string endpoint,                                                 // 8
        HttpStatusCode statusCode,                                       // 9
        string responseBody)                                             // 10
        : base($"Paymob API call to '{endpoint}' failed with HTTP {(int)statusCode} ({statusCode}).") // 11
    {
        Endpoint = endpoint;                                             // 12
        StatusCode = statusCode;                                         // 13
        ResponseBody = responseBody;                                     // 14
    }
}
```

And wire the resilient Typed `HttpClient` in `DependencyInjection.cs`:

```csharp
// File: src/ShopPay.Infrastructure/Payments/Paymob/DependencyInjection.cs (continued)
using System.Net.Http.Headers;                                           // 1
using Microsoft.Extensions.Http.Resilience;                              // 2
using Microsoft.Extensions.Options;                                      // 3
using Polly;                                                             // 4
using ShopPay.Infrastructure.Payments.Paymob.Configuration;              // 5
using ShopPay.Infrastructure.Payments.Paymob.Http;                       // 6

// Inside PaymobServiceCollectionExtensions:
public static IServiceCollection AddPaymobHttpClients(                   // 7
    this IServiceCollection services)                                    // 8
{
    services.AddTransient<PaymobLoggingHandler>();                       // 9

    services.AddHttpClient<PaymobIntentionClient>((sp, client) =>        // 10
    {
        PaymobSettings settings = sp                                     // 11
            .GetRequiredService<IOptions<PaymobSettings>>().Value;       // 12

        client.BaseAddress = new Uri(settings.BaseUrl.TrimEnd('/') + "/"); // 13
        client.DefaultRequestHeaders.Accept.Add(                         // 14
            new MediaTypeWithQualityHeaderValue("application/json"));    // 15
        client.DefaultRequestHeaders.Authorization =                     // 16
            new AuthenticationHeaderValue("Token", settings.SecretKey);  // 17
        client.Timeout = Timeout.InfiniteTimeSpan;                       // 18
    })
    .AddHttpMessageHandler<PaymobLoggingHandler>()                       // 19
    .AddResilienceHandler("paymob-safe-retry", builder =>                // 20
    {
        builder.AddRetry(new HttpRetryStrategyOptions                    // 21
        {
            MaxRetryAttempts = 2,                                        // 22
            Delay = TimeSpan.FromMilliseconds(500),                      // 23
            BackoffType = DelayBackoffType.Exponential,                  // 24
            UseJitter = true,                                            // 25
            ShouldHandle = new PredicateBuilder<HttpResponseMessage>()   // 26
                .Handle<HttpRequestException>()                          // 27
                .HandleResult(r => (int)r.StatusCode >= 500 ||           // 28
                                   r.StatusCode == System.Net.HttpStatusCode.TooManyRequests) // 29
        });
        builder.AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions  // 30
        {
            SamplingDuration = TimeSpan.FromSeconds(30),                 // 31
            FailureRatio = 0.5,                                          // 32
            MinimumThroughput = 10,                                      // 33
            BreakDuration = TimeSpan.FromSeconds(15)                     // 34
        });
        builder.AddTimeout(TimeSpan.FromSeconds(10));                    // 35
    });

    return services;                                                     // 36
}
```

#### Line-by-Line & Word-by-Word Dissection
- **Line 13 (`TrimEnd('/') + "/"`):** Subtle `Uri` rule in .NET! `HttpClient.BaseAddress` **must end with a trailing slash `/`** so relative paths like `"v1/intention/"` resolve to `https://accept.paymob.com/v1/intention/` instead of dropping the last path segment.
- **Lines 16–17 (WORD BY WORD):** `new AuthenticationHeaderValue("Token", settings.SecretKey)`
  - Creates the exact HTTP header: `Authorization: Token egy_sk_test_...`
  - Notice `"Token"`, **NOT** `"Bearer"`!
- **Line 18 (`client.Timeout = Timeout.InfiniteTimeSpan;`):** When using `Microsoft.Extensions.Http.Resilience`, disable `HttpClient`'s outer built-in timeout so Polly's per-attempt timeout (Line 35: 10s) controls timeouts cleanly without fighting `HttpClient`.
- **Lines 21–29:** Retries **only** transient server errors (`5xx`), `429 Too Many Requests`, and network exceptions — **never** retries `400 Bad Request`, `401 Unauthorized`, or `422 Unprocessable Entity` (retrying a bad payload just wastes time and trips rate limits!).
- **Lines 30–34 (Circuit Breaker):** If Paymob has a regional outage (>50% failures across ≥10 requests in 30s), the breaker opens for 15 seconds so your checkout fails fast with a friendly "Payment provider temporarily unavailable" message instead of hanging all Kestrel threads!

---

### 4.7 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist

#### Common Mistakes in Chapter 4
1. **Using `new HttpClient()` inside a controller** → TCP port exhaustion (`TIME_WAIT` leak).
2. **Using `AddStandardResilienceHandler()` blindly on `POST /api/acceptance/refund` or MOTO `POST /payments/pay`** → automatic retries on response timeout can **double-charge or double-refund** a customer!
3. **Logging raw `request.Headers` or full response JSON** → leaks `SecretKey` and `client_secret` straight into log storage.
4. **Sending `"expiration": null` in JSON** → forgetting `DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull`.

#### Self-Check Quiz
1. Why is it unsafe to automatically retry a `POST /api/acceptance/refund` request after an HTTP timeout?
2. Why did we set `client.Timeout = Timeout.InfiniteTimeSpan` when configuring `AddResilienceHandler`?
3. Why should `BaseAddress` always end with `/` and relative endpoint paths NOT start with `/`?

<details><summary>Click to Reveal Answers</summary>

1. Because a timeout is **ambiguous**: Paymob may have already processed the refund and only the HTTP response was lost in transit. Automatically retrying could issue a second refund (or double-charge on a MOTO payment). Always reconcile via Inquiry first.
2. Because Polly's resilience pipeline manages per-attempt and total timeouts. Leaving `HttpClient.Timeout` active can prematurely abort retries or produce confusing `TaskCanceledException` interactions.
3. Per RFC 3986 URI resolution used by `System.Uri`: `new Uri("https://accept.paymob.com/")` + `"v1/intention/"` yields `https://accept.paymob.com/v1/intention/`. A leading slash `"/v1/..."` strips any base path prefix if your base URL ever includes a path segment.

</details>

#### Chapter 4 Mastery Checklist
- [ ] I register Paymob clients via `AddHttpClient<T>()` (never `new HttpClient()`).
- [ ] I separate safe-retry policies (reads/intentions) from no-auto-retry policies (captures/refunds/MOTO charges).
- [ ] I redact secrets automatically via a `DelegatingHandler` before anything hits logs.
- [ ] I configure `System.Text.Json` with `WhenWritingNull` and `AllowReadingFromString`.

---

## Chapter 5: The Modern Way — Paymob Intention API & Unified Checkout

### 5.1 Introduction & Mental Model: One Call Instead of Three

Imagine checking into a hotel. In the old days (Paymob's Classic API), you had to visit Desk 1 to get a guest badge (`auth_token`), walk to Desk 2 to register your booking (`order_id`), walk to Desk 3 to request a room keycard (`payment_key`), and finally swipe the keycard at the door (`iframe`).

Paymob's modern **Intention API (`POST /v1/intention/`)** + **Unified Checkout** collapses all of that into **one single server-to-server call**:
1. Your `.NET 10` backend calls `POST /v1/intention/` with the order amount, currency, allowed payment methods (e.g., Card + Vodafone Cash + ValU), customer billing data, and your callback URLs.
2. Paymob responds with a single-use **`client_secret`** and an **`intention_order_id`**.
3. You redirect the customer's browser to Paymob's **Unified Checkout URL** with `?publicKey=...&clientSecret=...`.
4. The customer chooses Card, Wallet, Apple Pay, or BNPL on Paymob's PCI-DSS Level 1 hosted page, completes 3DS2 OTP, and Paymob fires your **Webhook** (truth) + **Redirect** (UX).

---

### 5.2 End-to-End Unified Checkout Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as Customer Browser
    participant Web as ShopPay (.NET 10 Web API / MVC)
    participant DB as SQL Server (EF Core 10)
    participant Paymob as Paymob API (accept.paymob.com)
    participant Checkout as Paymob Unified Checkout UI

    Buyer->>Web: POST /api/checkout (OrderId + IdempotencyKey)
    Web->>DB: Load Order, verify amount (server-side!), create Pending PaymentTransaction
    Web->>Paymob: POST /v1/intention/ [Authorization: Token <SecretKey>]
    Paymob-->>Web: 201 Created { id, client_secret, intention_order_id }
    Web->>DB: Save PaymobIntentionId & PaymobOrderId on PaymentTransaction
    Web-->>Buyer: 200 OK { checkoutUrl } (or 302 Redirect in MVC)
    Buyer->>Checkout: GET /unifiedcheckout/?publicKey=PK&clientSecret=CS
    Buyer->>Checkout: Picks Card / Wallet, enters credentials + 3DS2 OTP
    Checkout->>Paymob: Authorizes & Captures payment
    par Authoritative Server Webhook
        Paymob->>Web: POST /api/webhooks/paymob?hmac=...
        Web->>Web: Verify HMAC-SHA512 + Amount + Currency
        Web->>DB: Transition PaymentTransaction Pending -> Succeeded & Order -> Paid
        Web-->>Paymob: 200 OK
    and Browser Return Redirect
        Checkout-->>Buyer: 302 Redirect -> /checkout/result?id=...&success=true&hmac=...
        Buyer->>Web: GET /checkout/result
        Web->>DB: Read Order status (poll briefly if webhook still in flight)
        Web-->>Buyer: Render "Payment Confirmed — Receipt #..."
    end
```

---

### 5.3 Dissecting `POST /v1/intention/` Request & Response Payloads Field by Field

#### Exact HTTP Request
```http
POST https://accept.paymob.com/v1/intention/ HTTP/1.1
Authorization: Token egy_sk_test_YOUR_SECRET_KEY
Content-Type: application/json
Accept: application/json
```

#### Complete Request JSON Payload
```json
{
  "amount": 25000,
  "currency": "EGP",
  "payment_methods": [4812345, 4812346],
  "items": [
    {
      "name": "Mechanical Keyboard",
      "amount": 20000,
      "description": "Wireless RGB mechanical keyboard",
      "quantity": 1
    },
    {
      "name": "Shipping Fee",
      "amount": 5000,
      "description": "Cairo Express Delivery",
      "quantity": 1
    }
  ],
  "billing_data": {
    "apartment": "8",
    "first_name": "Aziz",
    "last_name": "Nader",
    "street": "Tahrir Street",
    "building": "12",
    "phone_number": "+201012345678",
    "city": "Cairo",
    "country": "EG",
    "email": "aziz@example.com",
    "floor": "3",
    "state": "Cairo"
  },
  "customer": {
    "first_name": "Aziz",
    "last_name": "Nader",
    "email": "aziz@example.com"
  },
  "special_reference": "ORD-2026-00042-ATT1",
  "expiration": 3600,
  "notification_url": "https://your-tunnel.devtunnels.ms/api/webhooks/paymob",
  "redirection_url": "https://your-tunnel.devtunnels.ms/checkout/result",
  "extras": {
    "internal_order_id": "42",
    "tenant_id": "eg-main"
  }
}
```

#### Every Field Explained
| Field | Required? | Critical Rules & Gotchas |
| --- | --- | --- |
| `amount` | **Yes** | Integer in **minor units** (`25000` = `250.00 EGP`). **MUST equal `SUM(item.amount * item.quantity)`** when `items` is provided! |
| `currency` | **Yes** | 3-letter ISO-4217 uppercase (`"EGP"`, `"SAR"`, `"AED"`, `"OMR"`). Must match your Integration ID's configured currency! |
| `payment_methods` | **Yes** | Array of your Dashboard **Integration IDs** (integers, e.g., `[4812345, 4812346]`) or integration names. Every ID listed appears as a tab/option on Unified Checkout! |
| `items` | Recommended | Line items shown on checkout receipt. **Trap:** `item.amount` is the **unit price in minor units**! If `quantity` is `2` and `amount` is `10000`, that line contributes `20000` toward total `amount`. |
| `billing_data` | **Yes** | `first_name`, `last_name`, `email`, and `phone_number` (E.164 format like `"+2010..."`) are strictly required. For digital/SaaS products without physical addresses, pass `"NA"` for `apartment`, `street`, `building`, `floor`, `city`, `state`, and `"EG"` for `country`. |
| `special_reference` | **Highly Recommended** | Your **unique** internal payment attempt reference (e.g., `ORD-42-ATT-1`). **Trap:** Paymob enforces uniqueness on `special_reference`! If a customer's card fails and they click "Try Again", generate a **new** attempt reference (`ORD-42-ATT-2`), NEVER reuse the old one! |
| `expiration` | Optional | Lifetime of the checkout link in seconds (default typically `3600` = 1 hour). |
| `notification_url` | **Yes (Best Practice)** | Overrides the dashboard webhook URL for *this* intention — awesome for staging/dev tunnels and multi-tenant apps! |
| `redirection_url` | **Yes (Best Practice)** | Where Paymob redirects the customer's browser after checkout finishes. |
| `extras` | Optional | Arbitrary key-value JSON object echoed back in webhooks — ideal for passing your `internal_order_id`, `user_id`, or `correlation_id`. |

#### Complete Response JSON (`201 Created`)
```json
{
  "id": "pi_test_94042f793419c5a0f14a4cad",
  "client_secret": "egy_csk_test_94042f793419c5a0f14a4cadfda9d626",
  "intention_order_id": 593881581,
  "payment_keys": [
    {
      "integration": 4812345,
      "key": "ZXlKaGJ...",
      "gateway_type": "VPC",
      "order_id": 593881581,
      "redirection_url": "https://your-tunnel.devtunnels.ms/checkout/result"
    }
  ],
  "intention_detail": {
    "amount": 25000,
    "currency": "EGP",
    "items": [ ... ]
  },
  "payment_methods": [
    {
      "integration_id": 4812345,
      "name": "Card-Test",
      "method_type": "card",
      "currency": "EGP",
      "live": false
    }
  ],
  "status": "intended",
  "confirmed": false,
  "created": "2026-12-06T11:30:00.123456Z"
}
```

Save **`id`** (`pi_test_...`) and **`intention_order_id`** (`593881581`) in your database immediately! When the webhook arrives later, `obj.order.id` equals `intention_order_id` and `obj.order.merchant_order_id` equals your `special_reference`.

---

### 5.4 Constructing the Unified Checkout URL Safely

Once you receive `client_secret`, build the checkout redirect URL using `Uri.EscapeDataString` (never raw string concatenation without escaping!):

```text
https://accept.paymob.com/unifiedcheckout/?publicKey={PUBLIC_KEY}&clientSecret={CLIENT_SECRET}
```

*(Note: Paymob Egypt also supports `https://eg.checkout.paymob.com/?publicKey={PUBLIC_KEY}&clientSecret={CLIENT_SECRET}`. Keeping `UnifiedCheckoutBaseUrl` in `PaymobSettings` lets you switch domains cleanly per region without recompiling.)*

---

### 5.5 Implementing Intention Creation in .NET 10 (DTOs, Client, Web API & MVC) — Line by Line

#### 1. Strongly-Typed Request & Response DTOs

```csharp
// File: src/ShopPay.Infrastructure/Payments/Paymob/Models/IntentionModels.cs
using System.Text.Json.Serialization;                                    // 1

namespace ShopPay.Infrastructure.Payments.Paymob.Models;                 // 2

public sealed record PaymobCreateIntentionRequest                        // 3
{
    [JsonPropertyName("amount")]                                         // 4
    public required long Amount { get; init; }                           // 5

    [JsonPropertyName("currency")]                                       // 6
    public required string Currency { get; init; }                       // 7

    [JsonPropertyName("payment_methods")]                                // 8
    public required IReadOnlyList<int> PaymentMethods { get; init; }     // 9

    [JsonPropertyName("items")]                                          // 10
    public IReadOnlyList<PaymobIntentionItem>? Items { get; init; }      // 11

    [JsonPropertyName("billing_data")]                                   // 12
    public required PaymobBillingData BillingData { get; init; }         // 13

    [JsonPropertyName("customer")]                                       // 14
    public PaymobCustomerData? Customer { get; init; }                   // 15

    [JsonPropertyName("special_reference")]                              // 16
    public required string SpecialReference { get; init; }               // 17

    [JsonPropertyName("expiration")]                                     // 18
    public int? Expiration { get; init; }                                // 19

    [JsonPropertyName("notification_url")]                               // 20
    public string? NotificationUrl { get; init; }                        // 21

    [JsonPropertyName("redirection_url")]                                // 22
    public string? RedirectionUrl { get; init; }                         // 23

    [JsonPropertyName("extras")]                                         // 24
    public Dictionary<string, object>? Extras { get; init; }             // 25
}

public sealed record PaymobIntentionItem                                 // 26
{
    [JsonPropertyName("name")]
    public required string Name { get; init; }                           // 27

    [JsonPropertyName("amount")]
    public required long Amount { get; init; }                           // 28

    [JsonPropertyName("description")]
    public string Description { get; init; } = string.Empty;             // 29

    [JsonPropertyName("quantity")]
    public required int Quantity { get; init; }                          // 30
}

public sealed record PaymobBillingData                                   // 31
{
    [JsonPropertyName("apartment")]    public string Apartment { get; init; } = "NA";    // 32
    [JsonPropertyName("first_name")]   public required string FirstName { get; init; }   // 33
    [JsonPropertyName("last_name")]    public required string LastName { get; init; }    // 34
    [JsonPropertyName("street")]       public string Street { get; init; } = "NA";       // 35
    [JsonPropertyName("building")]     public string Building { get; init; } = "NA";     // 36
    [JsonPropertyName("phone_number")] public required string PhoneNumber { get; init; } // 37
    [JsonPropertyName("city")]         public string City { get; init; } = "NA";         // 38
    [JsonPropertyName("country")]      public string Country { get; init; } = "EG";      // 39
    [JsonPropertyName("email")]        public required string Email { get; init; }       // 40
    [JsonPropertyName("floor")]        public string Floor { get; init; } = "NA";        // 41
    [JsonPropertyName("state")]        public string State { get; init; } = "NA";        // 42
}

public sealed record PaymobCustomerData                                  // 43
{
    [JsonPropertyName("first_name")] public required string FirstName { get; init; }
    [JsonPropertyName("last_name")]  public required string LastName { get; init; }
    [JsonPropertyName("email")]      public required string Email { get; init; }
}

public sealed record PaymobCreateIntentionResponse                       // 44
{
    [JsonPropertyName("id")]
    public string Id { get; init; } = string.Empty;                      // 45

    [JsonPropertyName("client_secret")]
    public string ClientSecret { get; init; } = string.Empty;            // 46

    [JsonPropertyName("intention_order_id")]
    public long IntentionOrderId { get; init; }                          // 47

    [JsonPropertyName("status")]
    public string Status { get; init; } = string.Empty;                  // 48
}
```

#### 2. The Typed `PaymobIntentionClient`

```csharp
// File: src/ShopPay.Infrastructure/Payments/Paymob/Http/PaymobIntentionClient.cs
using System.Net.Http.Json;                                              // 1
using Microsoft.Extensions.Options;                                      // 2
using ShopPay.Infrastructure.Payments.Paymob.Configuration;              // 3
using ShopPay.Infrastructure.Payments.Paymob.Exceptions;                 // 4
using ShopPay.Infrastructure.Payments.Paymob.Models;                     // 5
using ShopPay.Infrastructure.Payments.Paymob.Serialization;              // 6

namespace ShopPay.Infrastructure.Payments.Paymob.Http;                   // 7

public sealed class PaymobIntentionClient                                // 8
{
    private readonly HttpClient _httpClient;                             // 9
    private readonly PaymobSettings _settings;                           // 10

    public PaymobIntentionClient(                                        // 11
        HttpClient httpClient,                                           // 12
        IOptions<PaymobSettings> options)                                // 13
    {
        _httpClient = httpClient;                                        // 14
        _settings = options.Value;                                       // 15
    }

    public async Task<(PaymobCreateIntentionResponse Response, string CheckoutUrl)>
        CreateIntentionAsync(                                            // 16
            PaymobCreateIntentionRequest request,                        // 17
            CancellationToken cancellationToken = default)               // 18
    {
        ValidateItemsTotal(request);                                     // 19

        const string endpoint = "v1/intention/";                         // 20

        using HttpResponseMessage httpResponse = await _httpClient       // 21
            .PostAsJsonAsync(                                            // 22
                endpoint,                                                // 23
                request,                                                 // 24
                PaymobJsonOptions.Default,                               // 25
                cancellationToken);                                      // 26

        if (!httpResponse.IsSuccessStatusCode)                           // 27
        {
            string errorBody = await httpResponse.Content                // 28
                .ReadAsStringAsync(cancellationToken);                   // 29
            throw new PaymobApiException(                                // 30
                endpoint, httpResponse.StatusCode, errorBody);           // 31
        }

        PaymobCreateIntentionResponse? result = await httpResponse.Content // 32
            .ReadFromJsonAsync<PaymobCreateIntentionResponse>(           // 33
                PaymobJsonOptions.Default,                               // 34
                cancellationToken);                                      // 35

        if (result is null || string.IsNullOrWhiteSpace(result.ClientSecret)) // 36
        {
            throw new InvalidOperationException(                         // 37
                "Paymob returned a success status but an empty client_secret."); // 38
        }

        string checkoutUrl = BuildUnifiedCheckoutUrl(result.ClientSecret); // 39
        return (result, checkoutUrl);                                    // 40
    }

    public string BuildUnifiedCheckoutUrl(string clientSecret)           // 41
    {
        string baseUrl = _settings.UnifiedCheckoutBaseUrl.TrimEnd('/');  // 42
        string pk = Uri.EscapeDataString(_settings.PublicKey);           // 43
        string cs = Uri.EscapeDataString(clientSecret);                  // 44
        return $"{baseUrl}/?publicKey={pk}&clientSecret={cs}";           // 45
    }

    private static void ValidateItemsTotal(PaymobCreateIntentionRequest request) // 46
    {
        if (request.Items is null || request.Items.Count == 0) return;   // 47

        long itemsTotal = request.Items                                  // 48
            .Sum(i => checked(i.Amount * i.Quantity));                   // 49

        if (itemsTotal != request.Amount)                                // 50
        {
            throw new ArgumentException(                                 // 51
                $"Paymob intention amount ({request.Amount}) must equal sum of items ({itemsTotal}).",
                nameof(request));                                        // 52
        }
    }
}
```

#### Line-by-Line & Word-by-Word Dissection
- **Lines 3–48 (`IntentionModels.cs`):** Using C# 11+ `required` + `init` on `sealed record` guarantees at compile time that you can never forget `Amount`, `Currency`, `PaymentMethods`, `BillingData`, or `SpecialReference` — while optional address lines (`Apartment`, `Street`, `Building`, etc.) automatically default to `"NA"` so Paymob never rejects digital purchases!
- **Line 19 (`ValidateItemsTotal`):** Catches the #1 Paymob `400 Bad Request` bug **locally before even making an HTTP call** — checking `SUM(item.Amount * item.Quantity) == request.Amount` using `checked(...)` to guard against overflow.
- **Line 20 (`"v1/intention/"`):** Notice the **trailing slash `/`**. Django/DRF endpoints in Paymob sometimes respond with a `301 Moved Permanently` redirect if you omit the trailing slash, and `HttpClient` strips the `Authorization` header on cross-redirect or converts `POST` to `GET`! Always include the exact trailing slash `"v1/intention/"`.
- **Lines 41–45 (`BuildUnifiedCheckoutUrl`):** Uses `_settings.PublicKey` (NEVER `SecretKey`) and `Uri.EscapeDataString` on both query values.

#### 3. Calling It From an ASP.NET Core Web API Endpoint (and MVC Controller)

```csharp
// File: src/ShopPay.Web/Controllers/CheckoutApiController.cs
using Microsoft.AspNetCore.Mvc;                                          // 1
using Microsoft.Extensions.Options;                                      // 2
using ShopPay.Domain.ValueObjects;                                       // 3
using ShopPay.Infrastructure.Payments.Paymob.Configuration;              // 4
using ShopPay.Infrastructure.Payments.Paymob.Http;                       // 5
using ShopPay.Infrastructure.Payments.Paymob.Models;                     // 6

namespace ShopPay.Web.Controllers;                                       // 7

[ApiController]                                                          // 8
[Route("api/checkout")]                                                  // 9
public sealed class CheckoutApiController : ControllerBase               // 10
{
    private readonly PaymobIntentionClient _paymob;                      // 11
    private readonly PaymobSettings _settings;                           // 12

    public CheckoutApiController(                                        // 13
        PaymobIntentionClient paymob,                                    // 14
        IOptions<PaymobSettings> settings)                               // 15
    {
        _paymob = paymob;                                                // 16
        _settings = settings.Value;                                      // 17
    }

    [HttpPost("paymob-unified")]                                         // 18
    public async Task<IActionResult> StartUnifiedCheckout(               // 19
        [FromBody] StartCheckoutDto dto,                                 // 20
        CancellationToken ct)                                            // 21
    {
        // IMPORTANT: In production (Chapter 9), ALWAYS load price from SQL Server by OrderId!
        // NEVER trust a price sent from the browser!
        Money total = Money.FromMajor(dto.ServerVerifiedAmountEgp, _settings.Currency); // 22

        string attemptRef = $"ORD-{dto.OrderId}-{Guid.NewGuid():N}"[..28]; // 23

        var methods = new List<int> { _settings.CardIntegrationId };     // 24
        if (_settings.WalletIntegrationId > 0)                           // 25
            methods.Add(_settings.WalletIntegrationId);                  // 26

        var intentionRequest = new PaymobCreateIntentionRequest          // 27
        {
            Amount = total.MinorUnits,                                   // 28
            Currency = total.Currency,                                   // 29
            PaymentMethods = methods,                                    // 30
            SpecialReference = attemptRef,                               // 31
            Expiration = _settings.ExpirationSeconds,                    // 32
            NotificationUrl = _settings.NotificationUrl,                 // 33
            RedirectionUrl = _settings.RedirectionUrl,                   // 34
            Items =                                                      // 35
            [
                new PaymobIntentionItem
                {
                    Name = $"Order #{dto.OrderId}",
                    Description = "ShopPay Purchase",
                    Amount = total.MinorUnits,
                    Quantity = 1
                }
            ],
            BillingData = new PaymobBillingData                          // 36
            {
                FirstName = dto.FirstName,
                LastName = dto.LastName,
                Email = dto.Email,
                PhoneNumber = dto.PhoneNumber,
                City = dto.City ?? "Cairo",
                Country = "EG"
            },
            Customer = new PaymobCustomerData                            // 37
            {
                FirstName = dto.FirstName,
                LastName = dto.LastName,
                Email = dto.Email
            },
            Extras = new Dictionary<string, object>                      // 38
            {
                ["order_id"] = dto.OrderId
            }
        };

        var (response, checkoutUrl) = await _paymob                      // 39
            .CreateIntentionAsync(intentionRequest, ct);                 // 40

        return Ok(new                                                    // 41
        {
            intentionId = response.Id,                                   // 42
            paymobOrderId = response.IntentionOrderId,                   // 43
            specialReference = attemptRef,                               // 44
            checkoutUrl                                                  // 45
        });
    }
}

public sealed record StartCheckoutDto(                                   // 46
    long OrderId,
    decimal ServerVerifiedAmountEgp,
    string FirstName,
    string LastName,
    string Email,
    string PhoneNumber,
    string? City);
```

In an **ASP.NET Core MVC Controller**, instead of `return Ok(new { checkoutUrl })`, you simply execute **`return Redirect(checkoutUrl);`** (HTTP `302 Found`) so the browser immediately navigates to Paymob's Unified Checkout page!

---

### 5.6 Edge Cases: `items` Sum Validation, Single-Use `client_secret`, Expiration & Multi-Method Checkouts

1. **Discount Coupons & Shipping in `items`:** Paymob rejects negative item prices! If an order has 2 items (`200 EGP` + `100 EGP` = `300 EGP`) and a `-50 EGP` promo code (`Final Total = 250 EGP`), do **not** send a `-5000` discount item! Either:
   - Distribute the discount proportionally across line items so `SUM(items) == 25000`, OR
   - Send a single summary item `[{ name: "Order #42 (after promo SAVE50)", amount: 25000, quantity: 1 }]` (cleanest, zero rounding mismatch!).
2. **Single-Use `client_secret`:** Once a customer completes or fails a payment on Unified Checkout, that `client_secret` cannot be reused reliably for a new attempt. If the customer clicks **"Retry Payment"**, create a **brand-new Intention** with a new `special_reference` (`ORD-42-ATT-2`) and a new `PaymentTransaction` row!
3. **Currency Lock:** Every Integration ID inside `payment_methods` MUST support the `currency` you pass! Passing an EGP Card Integration ID with `"currency": "USD"` fails immediately with `400 Bad Request`.

---

### 5.7 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist

#### Common Mistakes in Chapter 5
1. **Omitting the trailing slash on `v1/intention/`** → Django redirects `301`, losing `POST` body or `Authorization` header.
2. **Trusting `amount` sent from the frontend request JSON** → attacker opens DevTools, changes `amount: 5000` to `amount: 1`, and buys a 5,000 EGP laptop for 1 EGP! **ALWAYS calculate `amount` on the server from your database prices.**
3. **Sending `items` whose sum does not match `amount`** (forgetting shipping, VAT, or coupons) → `400 Bad Request`.
4. **Reusing the same `special_reference` on payment retry** → Paymob rejects duplicate `special_reference`.

#### Self-Check Quiz
1. Why must `v1/intention/` include a trailing slash?
2. An order has two items at `150.00 EGP` each, `30.00 EGP` shipping, and a `50.00 EGP` discount coupon (`Total = 280.00 EGP`). What happens if you send a discount item with `"amount": -5000`? How should you represent `items` instead?
3. What happens if a customer's card declines and they try to pay again using the same `special_reference`?

<details><summary>Click to Reveal Answers</summary>

1. Paymob's Django REST backend expects the trailing slash; omitting it can trigger an HTTP `301` redirect which causes `HttpClient` to strip `Authorization` headers or convert `POST` into `GET`.
2. Paymob rejects negative item amounts with `400 Bad Request`. Either pass a single consolidated summary item (`amount: 28000, quantity: 1`) or apply the discount proportionally across items so every item is positive and `SUM(amount * quantity) == 28000`.
3. Paymob rejects duplicate `special_reference` values. Each payment *attempt* must generate a fresh `special_reference` (e.g., `ORD-42-ATT-2`) linked to the same `OrderId` in your database.

</details>

#### Chapter 5 Mastery Checklist
- [ ] I can call `POST /v1/intention/` with `Authorization: Token <SecretKey>` and parse `client_secret` + `intention_order_id`.
- [ ] I validate `SUM(item.Amount * item.Quantity) == request.Amount` before making the network call.
- [ ] I build the Unified Checkout URL using `PublicKey` + `clientSecret` with `Uri.EscapeDataString`.
- [ ] I generate a unique `special_reference` per payment *attempt* and compute all prices server-side.

---

## Chapter 6: The Classic 3-Step Accept API (Legacy Systems, Iframes, Mobile Wallets & Kiosk)

### 6.1 Why You Must Still Master the Classic 3-Step Flow

Even though the Intention API (Chapter 5) is Paymob's modern default, **you are NOT a master of Paymob in .NET until you master the Classic 3-Step Accept API too.** Here is why:

1. **90% of existing Egyptian/MENA `.NET` apps in production today** were written between 2018 and 2024 using the Classic 3-Step API — if you join a team or inherit a legacy codebase, you *will* debug and maintain it.
2. **Custom Headless Mobile Wallets & Kiosk Flows:** If your UX requires the customer to enter their Vodafone Cash number directly inside *your* own Razor/Angular modal (or get an Aman/Masary kiosk bill reference code inside your mobile app without redirecting to a browser page), you use `POST /api/acceptance/payments/pay` with a `payment_key` from the Classic flow!
3. **Embedded Card Iframes:** If your product embeds Paymob's checkout inside an `<iframe>` right inside your MVC page instead of a full-page redirect, you use the Classic Iframe URL.

---

### 6.2 The Complete Classic 3-Step + Execution Sequence

```mermaid
sequenceDiagram
    autonumber
    participant App as ShopPay (.NET 10 Backend)
    participant Cache as IMemoryCache (55-min TTL)
    participant Paymob as Paymob Classic API (/api)
    actor Buyer as Customer Browser / Mobile Wallet

    App->>Cache: TryGet("paymob_auth_token")
    alt Cache Miss or Expired
        App->>Paymob: Step 1: POST /api/auth/tokens { api_key }
        Paymob-->>App: 201 Created { token } (valid 60 mins)
        App->>Cache: Store token for 55 mins (under SemaphoreSlim lock)
    end
    App->>Paymob: Step 2: POST /api/ecommerce/orders { auth_token, amount_cents, merchant_order_id, items }
    Paymob-->>App: 201 Created { id: 987654321 } (Paymob Order ID)
    App->>Paymob: Step 3: POST /api/acceptance/payment_keys { auth_token, order_id, amount_cents, billing_data, integration_id }
    Paymob-->>App: 201 Created { token: "PAYMENT_KEY" }

    alt Method A: Online Card Iframe
        App-->>Buyer: Render <iframe src=".../api/acceptance/iframes/{iframeId}?payment_token={PAYMENT_KEY}">
    else Method B: Mobile Wallet (Vodafone Cash / Orange / e& / WE)
        App->>Paymob: Step 4B: POST /api/acceptance/payments/pay { source: { identifier: "010...", subtype: "WALLET" }, payment_token }
        Paymob-->>App: 200 OK { redirect_url: "https://..." }
        App-->>Buyer: Redirect to wallet OTP / MPIN confirmation URL
    else Method C: Kiosk (Aman / Masary)
        App->>Paymob: Step 4C: POST /api/acceptance/payments/pay { source: { identifier: "AGGREGATOR", subtype: "AGGREGATOR" }, payment_token }
        Paymob-->>App: 200 OK { data: { bill_reference: 84920144 } }
        App-->>Buyer: Display Bill Reference Code "84920144" to pay cash at any Aman/Masary kiosk
    end
```

---

### 6.3 Step 1: Authentication (`POST /api/auth/tokens`) & Thread-Safe 55-Minute Token Caching

**Endpoint:** `POST https://accept.paymob.com/api/auth/tokens`

```json
// Request
{
  "api_key": "ZXlKaGJHY2lPaUpJVXpJ..."
}

// Response (201 Created)
{
  "token": "ZXlKMGVYQWlPaUpKVTBJMU5pSXNJbUZ..."
}
```

**Why you MUST cache this token:** Paymob's `auth_token` is valid for **60 minutes**. Calling `/api/auth/tokens` on every single customer checkout wastes 200–400 ms per checkout and risks hitting Paymob's auth rate limit under load!

**How to cache it safely under high concurrency:** Cache it in `IMemoryCache` for **55 minutes** (a 5-minute safety buffer before expiry) guarded by a **`SemaphoreSlim(1, 1)`** (double-checked locking) so 50 concurrent checkouts arriving at minute 55 don't fire 50 duplicate auth requests (a *cache stampede*)!

---

### 6.4 Step 2: Order Registration (`POST /api/ecommerce/orders`) & `merchant_order_id`

**Endpoint:** `POST https://accept.paymob.com/api/ecommerce/orders`

```json
// Request
{
  "auth_token": "<STEP_1_TOKEN>",
  "delivery_needed": "false",
  "amount_cents": "25000",
  "currency": "EGP",
  "merchant_order_id": "ORD-2026-00042-ATT1",
  "items": [
    {
      "name": "Mechanical Keyboard",
      "amount_cents": "25000",
      "description": "Wireless RGB mechanical keyboard",
      "quantity": "1"
    }
  ]
}

// Response (201 Created)
{
  "id": 593881581,
  "amount_cents": 25000,
  "merchant_order_id": "ORD-2026-00042-ATT1"
}
```

**Critical Gotcha:** Always pass `merchant_order_id` with your **unique per-attempt** reference string (just like `special_reference` in Chapter 5). If you omit it, you must rely solely on `id` (`593881581`); if you repeat it, Paymob returns **`422 Unprocessable Entity: duplicate`**!

---

### 6.5 Step 3: Payment Key Generation (`POST /api/acceptance/payment_keys`) & The `"NA"` Billing Rule

**Endpoint:** `POST https://accept.paymob.com/api/acceptance/payment_keys`

```json
// Request
{
  "auth_token": "<STEP_1_TOKEN>",
  "amount_cents": "25000",
  "expiration": 3600,
  "order_id": "593881581",
  "billing_data": {
    "apartment": "NA",
    "email": "aziz@example.com",
    "floor": "NA",
    "first_name": "Aziz",
    "street": "NA",
    "building": "NA",
    "phone_number": "+201012345678",
    "shipping_method": "NA",
    "postal_code": "NA",
    "city": "Cairo",
    "country": "EG",
    "last_name": "Nader",
    "state": "NA"
  },
  "currency": "EGP",
  "integration_id": 4812345,
  "lock_order_when_paid": "true"
}

// Response (201 Created)
{
  "token": "ZXlKaGJHY2lPaUpJVXpJMU5pSjku..."
}
```

**Two Classic API Traps Explained:**
1. **The `"NA"` Billing Rule:** In Step 3, Paymob **requires ALL 13 keys** inside `billing_data` (`apartment`, `floor`, `street`, `building`, `shipping_method`, `postal_code`, `city`, `country`, `state`, `first_name`, `last_name`, `email`, `phone_number`). If even ONE key is missing or `null`, Paymob rejects with `400 Bad Request`! Pass `"NA"` for any physical address field you don't collect.
2. **`"lock_order_when_paid": "true"`:** Always enable this! It tells Paymob to automatically lock the order once one successful payment completes, preventing a customer from accidentally paying the same Paymob `order_id` twice in two open browser tabs!

---

### 6.6 Step 4A: Card Checkout via Paymob Hosted Iframe in MVC & SPAs

Construct the iframe URL:
```text
https://accept.paymob.com/api/acceptance/iframes/{CardIframeId}?payment_token={PAYMENT_KEY}
```

Render it cleanly in an ASP.NET Core MVC Razor view (`Views/Checkout/CardIframe.cshtml`):

```html
@model string  <!-- Payment iframe URL built on server -->

<div class="checkout-container">
    <h2>Complete Your Payment Securely</h2>
    <iframe
        src="@Model"
        width="100%"
        height="720"
        frameborder="0"
        allow="payment"
        title="Paymob Secure Card Checkout">
    </iframe>
</div>
```

> **Security Tip:** If your ASP.NET Core app sends a `Content-Security-Policy` (CSP) header, remember to allow `frame-src https://accept.paymob.com;` (or your regional domain) — otherwise the browser silently blocks the Paymob iframe with a blank white box!

---

### 6.7 Step 4B: Mobile Wallets (Vodafone Cash, Orange Cash, e& money, WE Pay)

For Mobile Wallets in the Classic flow, use your **Wallet Integration ID** in Step 3 (`_settings.WalletIntegrationId`), then execute **Step 4B** from your backend:

**Endpoint:** `POST https://accept.paymob.com/api/acceptance/payments/pay`

```json
// Request
{
  "source": {
    "identifier": "01010101010",
    "subtype": "WALLET"
  },
  "payment_token": "<PAYMENT_KEY_FROM_STEP_3>"
}

// Response (200 OK)
{
  "id": 99887766,
  "pending": true,
  "redirect_url": "https://accept.paymob.com/api/acceptance/iframes/...",
  "iframe_redirection_url": "https://accept.paymob.com/api/acceptance/iframes/..."
}
```

- **Normalize Egyptian wallet phone numbers!** Customers type `+20 101-234-5678` or `00201012345678`, whereas Egyptian wallet gateways expect the **11-digit local format `01XXXXXXXXX`** (`010...`, `011...`, `012...`, `015...`). Always sanitize and validate before calling Paymob!
- Redirect the customer to `redirect_url` (fallback to `iframe_redirection_url` if `redirect_url` is empty). The customer enters their Wallet MPIN + SMS OTP, and Paymob sends your authoritative **Transaction Processed Webhook**!

---

### 6.8 Step 4C: Kiosk Payments (Aman & Masary Bill Reference Codes)

Kiosk payments let unbanked customers buy online and pay **physical cash** at over 100,000 Egyptian corner stores (Aman / Masary). Use your **Kiosk Integration ID** in Step 3, then execute **Step 4C**:

**Endpoint:** `POST https://accept.paymob.com/api/acceptance/payments/pay`

```json
// Request
{
  "source": {
    "identifier": "AGGREGATOR",
    "subtype": "AGGREGATOR"
  },
  "payment_token": "<PAYMENT_KEY_FROM_STEP_3>"
}

// Response (200 OK)
{
  "id": 99887799,
  "pending": true,
  "success": false,
  "data": {
    "bill_reference": 84920144,
    "message": "Approved"
  }
}
```

**Important Kiosk Mental Model:** Notice `"pending": true, "success": false` immediately! That is **normal** — the customer hasn't walked to the Aman kiosk yet! Display **`bill_reference` (`84920144`)** to the customer, keep your order in **`Pending`** state, and hours later when the customer hands cash to the shopkeeper and gives them code `84920144`, Paymob fires your **POST Webhook** with `"pending": false, "success": true`!

---

### 6.9 Complete Classic Flow Implementation in .NET 10 (Line by Line & Word by Word)

```csharp
// File: src/ShopPay.Infrastructure/Payments/Paymob/Http/PaymobClassicClient.cs
using System.Net.Http.Json;                                              // 1
using System.Text.Json;                                                  // 2
using System.Text.Json.Serialization;                                    // 3
using System.Text.RegularExpressions;                                    // 4
using Microsoft.Extensions.Caching.Memory;                               // 5
using Microsoft.Extensions.Options;                                      // 6
using ShopPay.Infrastructure.Payments.Paymob.Configuration;              // 7
using ShopPay.Infrastructure.Payments.Paymob.Exceptions;                 // 8
using ShopPay.Infrastructure.Payments.Paymob.Serialization;              // 9

namespace ShopPay.Infrastructure.Payments.Paymob.Http;                   // 10

public sealed partial class PaymobClassicClient                          // 11
{
    private const string AuthCacheKey = "paymob:classic:auth_token";     // 12
    private static readonly SemaphoreSlim AuthLock = new(1, 1);          // 13

    private readonly HttpClient _httpClient;                             // 14
    private readonly IMemoryCache _cache;                                // 15
    private readonly PaymobSettings _settings;                           // 16

    public PaymobClassicClient(                                          // 17
        HttpClient httpClient,                                           // 18
        IMemoryCache cache,                                              // 19
        IOptions<PaymobSettings> options)                                // 20
    {
        _httpClient = httpClient;                                        // 21
        _cache = cache;                                                  // 22
        _settings = options.Value;                                       // 23
    }

    // STEP 1: Cached 55-minute Auth Token (thread-safe double-checked locking)
    public async Task<string> GetAuthTokenAsync(CancellationToken ct = default) // 24
    {
        if (_cache.TryGetValue(AuthCacheKey, out string? cached) &&      // 25
            !string.IsNullOrEmpty(cached))                               // 26
        {
            return cached;                                               // 27
        }

        await AuthLock.WaitAsync(ct);                                    // 28
        try                                                              // 29
        {
            if (_cache.TryGetValue(AuthCacheKey, out cached) &&          // 30
                !string.IsNullOrEmpty(cached))                           // 31
            {
                return cached;                                           // 32
            }

            const string endpoint = "api/auth/tokens";                   // 33
            using var resp = await _httpClient.PostAsJsonAsync(          // 34
                endpoint,                                                // 35
                new { api_key = _settings.ApiKey },                      // 36
                PaymobJsonOptions.Default, ct);                          // 37

            await EnsureSuccessAsync(endpoint, resp, ct);                // 38

            using var doc = await JsonDocument.ParseAsync(               // 39
                await resp.Content.ReadAsStreamAsync(ct), cancellationToken: ct);
            string token = doc.RootElement.GetProperty("token").GetString() // 40
                ?? throw new InvalidOperationException("Paymob auth token missing.");

            _cache.Set(AuthCacheKey, token, TimeSpan.FromMinutes(55));   // 41
            return token;                                                // 42
        }
        finally                                                          // 43
        {
            AuthLock.Release();                                          // 44
        }
    }

    // STEP 2: Order Registration
    public async Task<long> RegisterOrderAsync(                          // 45
        string authToken,                                                // 46
        long amountCents,                                                // 47
        string currency,                                                 // 48
        string merchantOrderId,                                          // 49
        CancellationToken ct = default)                                  // 50
    {
        const string endpoint = "api/ecommerce/orders";                  // 51
        var payload = new                                                // 52
        {
            auth_token = authToken,                                      // 53
            delivery_needed = "false",                                   // 54
            amount_cents = amountCents.ToString(),                       // 55
            currency,                                                    // 56
            merchant_order_id = merchantOrderId,                         // 57
            items = Array.Empty<object>()                                // 58
        };

        using var resp = await _httpClient.PostAsJsonAsync(              // 59
            endpoint, payload, PaymobJsonOptions.Default, ct);           // 60
        await EnsureSuccessAsync(endpoint, resp, ct);                    // 61

        using var doc = await JsonDocument.ParseAsync(                   // 62
            await resp.Content.ReadAsStreamAsync(ct), cancellationToken: ct);
        return doc.RootElement.GetProperty("id").GetInt64();             // 63
    }

    // STEP 3: Payment Key Generation
    public async Task<string> RequestPaymentKeyAsync(                    // 64
        string authToken,                                                // 65
        long paymobOrderId,                                              // 66
        long amountCents,                                                // 67
        string currency,                                                 // 68
        int integrationId,                                               // 69
        ClassicBillingData billing,                                      // 70
        CancellationToken ct = default)                                  // 71
    {
        const string endpoint = "api/acceptance/payment_keys";           // 72
        var payload = new                                                // 73
        {
            auth_token = authToken,                                      // 74
            amount_cents = amountCents.ToString(),                       // 75
            expiration = _settings.ExpirationSeconds,                    // 76
            order_id = paymobOrderId.ToString(),                         // 77
            billing_data = billing,                                      // 78
            currency,                                                    // 79
            integration_id = integrationId,                              // 80
            lock_order_when_paid = "true"                                // 81
        };

        using var resp = await _httpClient.PostAsJsonAsync(              // 82
            endpoint, payload, PaymobJsonOptions.Default, ct);           // 83
        await EnsureSuccessAsync(endpoint, resp, ct);                    // 84

        using var doc = await JsonDocument.ParseAsync(                   // 85
            await resp.Content.ReadAsStreamAsync(ct), cancellationToken: ct);
        return doc.RootElement.GetProperty("token").GetString()          // 86
            ?? throw new InvalidOperationException("Paymob payment key missing.");
    }

    // STEP 4A: Card Iframe URL
    public string BuildCardIframeUrl(string paymentKey)                  // 87
    {
        string baseUrl = _settings.BaseUrl.TrimEnd('/');                 // 88
        string encoded = Uri.EscapeDataString(paymentKey);               // 89
        return $"{baseUrl}/api/acceptance/iframes/{_settings.CardIframeId}?payment_token={encoded}"; // 90
    }

    // STEP 4B: Mobile Wallet Pay (Vodafone Cash / Orange / e& / WE)
    public async Task<(long TransactionId, string RedirectUrl)> PayWithWalletAsync( // 91
        string paymentKey,                                               // 92
        string rawPhoneNumber,                                           // 93
        CancellationToken ct = default)                                  // 94
    {
        string normalizedPhone = NormalizeEgyptianWalletNumber(rawPhoneNumber); // 95

        const string endpoint = "api/acceptance/payments/pay";           // 96
        var payload = new                                                // 97
        {
            source = new { identifier = normalizedPhone, subtype = "WALLET" }, // 98
            payment_token = paymentKey                                   // 99
        };

        using var resp = await _httpClient.PostAsJsonAsync(              // 100
            endpoint, payload, PaymobJsonOptions.Default, ct);           // 101
        await EnsureSuccessAsync(endpoint, resp, ct);                    // 102

        using var doc = await JsonDocument.ParseAsync(                   // 103
            await resp.Content.ReadAsStreamAsync(ct), cancellationToken: ct);
        JsonElement root = doc.RootElement;                              // 104

        long txId = root.GetProperty("id").GetInt64();                   // 105
        string redirectUrl = TryGetNonEmpty(root, "redirect_url")        // 106
            ?? TryGetNonEmpty(root, "iframe_redirection_url")            // 107
            ?? throw new InvalidOperationException(                      // 108
                "Paymob wallet response did not contain a redirect URL.");

        return (txId, redirectUrl);                                      // 109
    }

    // STEP 4C: Kiosk Pay (Aman / Masary)
    public async Task<(long TransactionId, long BillReference)> PayWithKioskAsync( // 110
        string paymentKey,                                               // 111
        CancellationToken ct = default)                                  // 112
    {
        const string endpoint = "api/acceptance/payments/pay";           // 113
        var payload = new                                                // 114
        {
            source = new { identifier = "AGGREGATOR", subtype = "AGGREGATOR" }, // 115
            payment_token = paymentKey                                   // 116
        };

        using var resp = await _httpClient.PostAsJsonAsync(              // 117
            endpoint, payload, PaymobJsonOptions.Default, ct);           // 118
        await EnsureSuccessAsync(endpoint, resp, ct);                    // 119

        using var doc = await JsonDocument.ParseAsync(                   // 120
            await resp.Content.ReadAsStreamAsync(ct), cancellationToken: ct);
        JsonElement root = doc.RootElement;                              // 121

        long txId = root.GetProperty("id").GetInt64();                   // 122
        long billRef = root.GetProperty("data")                          // 123
            .GetProperty("bill_reference").GetInt64();                   // 124

        return (txId, billRef);                                          // 125
    }

    public static string NormalizeEgyptianWalletNumber(string input)     // 126
    {
        string digits = NonDigits().Replace(input ?? string.Empty, "");  // 127
        if (digits.StartsWith("0020")) digits = digits[3..];             // 128
        else if (digits.StartsWith("20") && digits.Length == 12)         // 129
            digits = digits[2..];                                        // 130
        if (!digits.StartsWith('0') && digits.Length == 10)              // 131
            digits = "0" + digits;                                       // 132

        if (!EgyptianMobileRegex().IsMatch(digits))                      // 133
            throw new ArgumentException(                                 // 134
                $"Invalid Egyptian mobile wallet number: '{input}'. Expected 010/011/012/015 + 8 digits.",
                nameof(input));

        return digits;                                                   // 135
    }

    private static string? TryGetNonEmpty(JsonElement el, string prop)   // 136
        => el.TryGetProperty(prop, out var v) && !string.IsNullOrWhiteSpace(v.GetString())
            ? v.GetString() : null;

    private static async Task EnsureSuccessAsync(                        // 137
        string endpoint, HttpResponseMessage resp, CancellationToken ct)
    {
        if (resp.IsSuccessStatusCode) return;
        string body = await resp.Content.ReadAsStringAsync(ct);
        throw new PaymobApiException(endpoint, resp.StatusCode, body);
    }

    [GeneratedRegex("[^0-9]")] private static partial Regex NonDigits(); // 138
    [GeneratedRegex("^01[0125][0-9]{8}$")] private static partial Regex EgyptianMobileRegex(); // 139
}

public sealed record ClassicBillingData                                  // 140
{
    [JsonPropertyName("apartment")]       public string Apartment { get; init; } = "NA";
    [JsonPropertyName("email")]           public required string Email { get; init; }
    [JsonPropertyName("floor")]           public string Floor { get; init; } = "NA";
    [JsonPropertyName("first_name")]      public required string FirstName { get; init; }
    [JsonPropertyName("street")]          public string Street { get; init; } = "NA";
    [JsonPropertyName("building")]        public string Building { get; init; } = "NA";
    [JsonPropertyName("phone_number")]    public required string PhoneNumber { get; init; }
    [JsonPropertyName("shipping_method")] public string ShippingMethod { get; init; } = "NA";
    [JsonPropertyName("postal_code")]     public string PostalCode { get; init; } = "NA";
    [JsonPropertyName("city")]            public string City { get; init; } = "NA";
    [JsonPropertyName("country")]         public string Country { get; init; } = "EG";
    [JsonPropertyName("last_name")]       public required string LastName { get; init; }
    [JsonPropertyName("state")]           public string State { get; init; } = "NA";
}
```

#### Line-by-Line Highlights
- **Lines 13 & 24–44 (`SemaphoreSlim` + Double-Checked Locking):** Fast path (Lines 25–27) checks `_cache` with zero locking overhead. Only on a cache miss does a thread enter `await AuthLock.WaitAsync(ct)` (async-safe! Unlike C#'s `lock`, `SemaphoreSlim.WaitAsync` never blocks a thread pool thread during `await`). Inside `try`, it checks the cache *a second time* (Line 30) in case another thread just refreshed the token while we waited!
- **Lines 106–108 (`TryGetNonEmpty`):** Paymob's wallet response sometimes populates `redirect_url` and leaves `iframe_redirection_url` empty, or vice versa depending on wallet provider. Checking both makes your code resilient to provider differences!
- **Lines 126–135 & 138–139:** Cleanly normalizes `+20 101-010-1010`, `00201010101010`, `201010101010`, and `01010101010` all into `01010101010` and rejects malformed numbers *before* hitting Paymob!

---

### 6.10 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist

#### Common Mistakes in Chapter 6
1. **Using `lock (_syncObj)` around `await _httpClient.PostAsync(...)`** → doesn't even compile in C#, or if wrapped synchronously with `.Result` causes **thread-pool starvation**! Always use `SemaphoreSlim.WaitAsync`.
2. **Using `CardIntegrationId` in Step 3 and then calling `PayWithWalletAsync` in Step 4B** → Paymob rejects with `Integration does not support WALLET`. Step 3's `integration_id` MUST match Step 4's payment method!
3. **Treating Kiosk's immediate `pending: true, success: false` response as a payment failure** → Kiosk payments are asynchronous cash payments; `bill_reference` means "show code to user and wait for webhook."
4. **Omitting `"shipping_method"` or `"postal_code"` from `billing_data` in Step 3** → instant `400 Bad Request`. Always default unused fields to `"NA"`.

#### Self-Check Quiz
1. Why do we cache Paymob's Classic `auth_token` for **55 minutes** instead of 60 minutes?
2. What is the purpose of `"lock_order_when_paid": "true"` in `POST /api/acceptance/payment_keys`?
3. If a customer pays via Aman Kiosk, why does `POST /api/acceptance/payments/pay` return `success: false` and `pending: true` even when everything worked?

<details><summary>Click to Reveal Answers</summary>

1. Paymob expires the token after 60 minutes. A 55-minute TTL provides a 5-minute safety margin against clock skew and in-flight requests so a token never expires mid-checkout between Step 2 and Step 3.
2. It prevents a customer from accidentally paying the same registered Paymob order twice across multiple tabs or retries once a payment succeeds.
3. Because no cash has been paid yet! Paymob simply issued a `bill_reference` number for the customer to take to a physical Aman/Masary store. Once cash is collected, Paymob fires your Transaction Processed Webhook with `pending: false, success: true`.

</details>

#### Hands-On Exercise
**Exercise 6.1 — Automatic 401 Token Refresh.**
Suppose Paymob invalidates your cached Classic `auth_token` early (at minute 20) due to a key rotation, and Step 2 returns `401 Unauthorized`. Write a helper method `InvalidateAuthToken()` and show how to retry Step 2 *once* with a fresh token.

<details><summary>Solution</summary>

```csharp
public void InvalidateAuthToken() => _cache.Remove(AuthCacheKey);

// Caller pattern:
string token = await _classicClient.GetAuthTokenAsync(ct);
try
{
    return await _classicClient.RegisterOrderAsync(token, amount, currency, refId, ct);
}
catch (PaymobApiException ex) when (ex.StatusCode == System.Net.HttpStatusCode.Unauthorized)
{
    _classicClient.InvalidateAuthToken();
    token = await _classicClient.GetAuthTokenAsync(ct);
    return await _classicClient.RegisterOrderAsync(token, amount, currency, refId, ct);
}
```

</details>

#### Chapter 6 Mastery Checklist
- [ ] I understand all 3 Classic steps (`auth/tokens`, `ecommerce/orders`, `acceptance/payment_keys`) plus Step 4A (Iframe), 4B (Wallet), and 4C (Kiosk).
- [ ] I cache the 60-minute `auth_token` safely for 55 minutes using `IMemoryCache` + `SemaphoreSlim`.
- [ ] I normalize Egyptian wallet phone numbers (`01[0125]XXXXXXXX`) and include all 13 `billing_data` fields with `"NA"` defaults.

---
# Part III: Security, Webhooks, Database Integrity & State Management

Anyone can redirect a browser to a checkout page in 20 minutes. What separates a junior tutorial from a **battle-hardened production payment system** happens *after* the customer clicks "Pay": verifying cryptographic signatures without subtle bugs, surviving duplicate or out-of-order webhooks, preventing attackers from forging `success=true`, and keeping your SQL Server financial ledger mathematically consistent under concurrency. Part III teaches you every single one of those defenses from first principles.

---

## Chapter 7: Webhooks vs. Redirects — The Golden Rule of Payment Truth

### 7.1 Why You Must Never Trust the Browser Redirect Alone

When a customer finishes paying on Paymob Unified Checkout (or a Card Iframe), Paymob does **two completely independent things**:

1. **Transaction Response Callback (Browser Redirect — `GET`):** Paymob redirects the *customer's browser* to your `redirection_url` (e.g., `https://shoppay.com/checkout/result?id=99887766&success=true&amount_cents=25000&hmac=...`).
2. **Transaction Processed Callback (Server-to-Server Webhook — `POST`):** Paymob's backend server opens a direct HTTPS connection to your `notification_url` (e.g., `https://shoppay.com/api/webhooks/paymob?hmac=...`) and POSTs the full JSON transaction payload.

Here is the **#1 beginner mistake** that causes real financial loss in production:

```csharp
// BAD: Updating order status inside the browser redirect endpoint!
[HttpGet("/checkout/result")]                                            // 1
public async Task<IActionResult> Result(bool success, long orderId)      // 2
{
    if (success)                                                         // 3 -> DISASTER #1!
    {
        await _orders.MarkAsPaidAsync(orderId);                          // 4 -> Free stuff for hackers!
        return View("ThankYou");
    }
    return View("Failed");
}
```

**Why this destroys your business in THREE different ways:**
1. **The Free-Shopping Attack (Forgery):** Any attacker can open Chrome and manually type `https://shoppay.com/checkout/result?success=true&orderId=42` — marking their unpaid order as **Paid** without ever paying a single piastre! *(Even if you verify HMAC on the GET redirect, keep reading!)*
2. **The Dead-Battery / Closed-Tab Disaster:** The customer submits their 3DS2 OTP, their bank **debits 2,000 EGP** from their card, and 0.5 seconds later their 4G drops or they close Safari before the redirect finishes. Your `GET /checkout/result` **never runs!** You took the customer's money, yet your database still says `Pending`, and the customer never receives their order!
3. **Asynchronous Payment Methods (Kiosk / Delayed Wallets):** When a customer pays cash at an Aman kiosk 6 hours after checkout, their browser is closed — **there is NO browser redirect at all!** Only the server-to-server webhook fires!

> **RULE (The Golden Rule of Payment Truth):**
> - **The Browser Redirect (`GET /checkout/result`) is strictly for User Experience (UI).** It MUST NEVER mutate order fulfillment state (marking orders paid, granting course access, shipping inventory).
> - **The Server-to-Server Webhook (`POST /api/webhooks/paymob`, cryptographically verified via HMAC-SHA512) + Transaction Inquiry Reconciliation are your ONLY sources of financial truth.**

---

### 7.2 Paymob's Three Callback Types Compared

| Callback Name | HTTP Method | Caller | Payload Format | Primary Purpose | HMAC Fields |
| --- | --- | --- | --- | --- | --- |
| **Transaction Processed Callback** | `POST` | Paymob Backend → Your API | JSON body (`{ "type": "TRANSACTION", "obj": { ... } }`) + `?hmac=...` | **Authoritative financial truth** for payments, voids, captures, refunds. | **20 fields** from `obj` |
| **Transaction Response Callback** | `GET` | Customer Browser (Redirect) | Flat query string (`?id=...&success=true&order=...&hmac=...`) | **Customer UX** — land user back on your site's order status page. | **20 fields** from query string |
| **Card Token Callback** | `POST` | Paymob Backend → Your API | JSON body (`{ "type": "TOKEN", "obj": { ... } }`) + `?hmac=...` | Delivers tokenized saved card (`token`, `masked_pan`, `card_subtype`). | **8 fields** from `obj` |

---

### 7.3 The Dual-Flow UX Pattern: Polling Return Page + Authoritative Webhook

Wait — what if the customer's browser arrives at `GET /checkout/result` **500 milliseconds BEFORE** Paymob's `POST /api/webhooks/paymob` finishes updating SQL Server? If `/checkout/result` reads SQL Server and sees `Status == Pending`, you must NOT show "Payment Failed"!

Here is the **industry-standard Dual-Flow UX Pattern** used by Stripe, Shopify, and every top engineering team:

```mermaid
flowchart TD
    A["Customer lands on GET /checkout/result"] --> B["Verify GET query HMAC (optional quick UX hint)"]
    B --> C["Read Order & PaymentTransaction from SQL Server"]
    C --> D{"DB Status?"}
    D -->|"Succeeded / Paid"| E["Show 'Order Confirmed!' Receipt"]
    D -->|"Failed / Declined"| F["Show 'Payment Declined' + 'Try Again' button"]
    D -->|"Still Pending (Webhook in flight)"| G["Show 'Confirming your payment...' spinner"]
    G --> H["Frontend polls GET /api/orders/{id}/payment-status every 1.5s (max 15s)"]
    H --> I{"Webhook updated DB?"}
    I -->|"Yes: Paid"| E
    I -->|"Yes: Failed"| F
    I -->|"Still Pending after 15s"| J["Show 'Payment processing — we will email you' + Background Reconciliation verifies via Inquiry API"]
```

Notice how clean that is:
- If the webhook arrived first (most common) → customer sees **"Order Confirmed!"** instantly on page load.
- If the browser arrived 500 ms early → customer sees a smooth 1-second **"Confirming your payment..."** spinner, then auto-flips to **"Order Confirmed!"** the instant the webhook commits to SQL Server.
- If the customer closed their browser → the webhook *still* arrives, fulfills the order, and sends a confirmation email!

---

### 7.4 Anatomy of a Real Paymob Transaction Processed Webhook Payload

Every time a card charge, wallet payment, kiosk cash payment, capture, void, or refund completes, Paymob sends a `POST` request to your webhook URL with `?hmac=<128-hex-chars>` in the query string and a JSON body structured like this:

```json
{
  "type": "TRANSACTION",
  "obj": {
    "id": 214908371,
    "pending": false,
    "amount_cents": 25000,
    "success": true,
    "is_auth": false,
    "is_capture": false,
    "is_standalone_payment": true,
    "is_voided": false,
    "is_refunded": false,
    "is_3d_secure": true,
    "integration_id": 4812345,
    "profile_id": 192837,
    "has_parent_transaction": false,
    "parent_transaction": null,
    "order": {
      "id": 593881581,
      "created_at": "2026-12-06T11:30:00.123456",
      "delivery_needed": false,
      "merchant": { "id": 192837 },
      "amount_cents": 25000,
      "currency": "EGP",
      "merchant_order_id": "ORD-2026-00042-ATT1"
    },
    "created_at": "2026-12-06T11:31:12.654321",
    "currency": "EGP",
    "error_occured": false,
    "owner": 318944,
    "source_data": {
      "pan": "2346",
      "type": "card",
      "sub_type": "MasterCard"
    },
    "data": {
      "message": "Approved",
      "txn_response_code": "APPROVED",
      "acq_response_code": "00"
    }
  }
}
```

#### Critical Fields You Must Understand
- **`type`:** `"TRANSACTION"` for payment events, `"TOKEN"` for saved-card tokenization events! Always branch on `type` first!
- **`obj.id`:** Paymob's unique **Transaction ID** (`214908371`). Save this! You need it for Refunds, Voids, Captures, and deduplicating duplicate webhooks!
- **`obj.order.id` & `obj.order.merchant_order_id`:** Maps back to the `PaymobOrderId` (`593881581`) and `SpecialReference` (`ORD-2026-00042-ATT1`) saved in your database!
- **`obj.success`, `obj.pending`, `obj.error_occured`:** **CHECK ALL THREE!** A payment is truly succeeded ONLY when `success == true && pending == false && error_occured == false && is_voided == false && is_refunded == false`! Notice Paymob's exact spelling: **`error_occured`** (ONE `r`, not two!).
- **`obj.is_voided` / `obj.is_refunded` / `obj.is_auth` / `obj.is_capture` / `obj.parent_transaction`:** Tells you whether this webhook represents a direct sale, an auth hold, a capture of a parent auth, a void, or a refund!
- **`obj.source_data`:** Contains the last 4 digits (`pan`: `"2346"`, or phone number for wallets), `type` (`"card"`, `"wallet"`, `"aggregator"`), and `sub_type` (`"Visa"`, `"MasterCard"`, `"Meeza"`, `"WALLET"`).

---

### 7.5 Implementing Webhook & Redirect Endpoints in ASP.NET Core (Line by Line)

Notice **two critical ASP.NET Core pipeline rules** for webhook endpoints:
1. **`[AllowAnonymous]` & `[IgnoreAntiforgeryToken]`:** Paymob's servers do not send user JWTs, session cookies, or MVC CSRF tokens. Authentication is cryptographic **HMAC-SHA512** (Chapter 8), NOT cookies!
2. **Read the raw JSON string once (`StreamReader`)** and parse via `JsonDocument` so HMAC verification inspects the **exact wire values** Paymob sent before any C# serializer normalizes types or drops fields!

```csharp
// File: src/ShopPay.Web/Controllers/PaymobWebhookController.cs
using System.Text.Json;                                                  // 1
using Microsoft.AspNetCore.Authorization;                                // 2
using Microsoft.AspNetCore.Mvc;                                          // 3
using ShopPay.Infrastructure.Payments.Paymob.Security;                   // 4
using ShopPay.Infrastructure.Payments.Paymob.Webhooks;                   // 5

namespace ShopPay.Web.Controllers;                                       // 6

[ApiController]                                                          // 7
[Route("api/webhooks/paymob")]                                           // 8
public sealed class PaymobWebhookController : ControllerBase             // 9
{
    private readonly IPaymobHmacValidator _hmacValidator;                // 10
    private readonly IPaymobWebhookQueue _webhookQueue;                  // 11
    private readonly ILogger<PaymobWebhookController> _logger;           // 12

    public PaymobWebhookController(                                      // 13
        IPaymobHmacValidator hmacValidator,                              // 14
        IPaymobWebhookQueue webhookQueue,                                // 15
        ILogger<PaymobWebhookController> logger)                         // 16
    {
        _hmacValidator = hmacValidator;                                  // 17
        _webhookQueue = webhookQueue;                                    // 18
        _logger = logger;                                                // 19
    }

    [HttpPost]                                                           // 20
    [AllowAnonymous]                                                     // 21
    [IgnoreAntiforgeryToken]                                             // 22
    [RequestSizeLimit(1_048_576)] // 1 MB max safety cap                 // 23
    public async Task<IActionResult> ReceiveWebhook(                     // 24
        [FromQuery(Name = "hmac")] string? receivedHmac,                 // 25
        CancellationToken ct)                                            // 26
    {
        if (string.IsNullOrWhiteSpace(receivedHmac))                     // 27
        {
            _logger.LogWarning("Rejected Paymob webhook: missing hmac query parameter."); // 28
            return Unauthorized();                                       // 29
        }

        string rawBody;                                                  // 30
        using (var reader = new StreamReader(Request.Body))              // 31
        {
            rawBody = await reader.ReadToEndAsync(ct);                   // 32
        }

        if (string.IsNullOrWhiteSpace(rawBody))                          // 33
            return BadRequest("Empty webhook payload.");                 // 34

        JsonDocument doc;                                                // 35
        try                                                              // 36
        {
            doc = JsonDocument.Parse(rawBody);                           // 37
        }
        catch (JsonException)                                            // 38
        {
            return BadRequest("Malformed JSON payload.");                // 39
        }

        using (doc)                                                      // 40
        {
            string eventType = doc.RootElement                           // 41
                .TryGetProperty("type", out var typeProp)                // 42
                ? typeProp.GetString() ?? "TRANSACTION"                  // 43
                : "TRANSACTION";                                         // 44

            bool isValid = eventType.Equals("TOKEN", StringComparison.OrdinalIgnoreCase) // 45
                ? _hmacValidator.VerifyTokenCallback(doc.RootElement, receivedHmac)      // 46
                : _hmacValidator.VerifyTransactionPost(doc.RootElement, receivedHmac);   // 47

            if (!isValid)                                                // 48
            {
                _logger.LogWarning(                                      // 49
                    "SECURITY ALERT: Invalid Paymob HMAC for event type {EventType}.",
                    eventType);                                          // 50
                return Unauthorized();                                   // 51
            }

            // Enqueue verified event for fast, durable background processing
            await _webhookQueue.EnqueueAsync(                            // 52
                new VerifiedPaymobWebhook(eventType, rawBody, receivedHmac, DateTimeOffset.UtcNow),
                ct);                                                     // 53
        }

        return Ok(); // Fast 200 OK within milliseconds!                 // 54
    }
}
```

#### Line-by-Line Dissection
- **Line 23 (`[RequestSizeLimit(1_048_576)]`):** Protects your anonymous public webhook endpoint against memory-exhaustion DoS attacks sending 500 MB garbage bodies!
- **Lines 25–29:** Extracts `?hmac=...` from the query string; rejects immediately with `401 Unauthorized` if absent.
- **Lines 30–32:** Reads raw body cleanly into `rawBody` so we can (a) validate HMAC against the exact original JSON tokens and (b) persist the raw audit payload into our `PaymentWebhookEvent` table (Chapter 9).
- **Lines 45–51:** Branches HMAC validation cleanly between `"TOKEN"` (8 fields) and `"TRANSACTION"` (20 fields). Notice we NEVER return the expected HMAC in the `401` error message (doing so would hand attackers a free signing oracle!).
- **Lines 52–54:** Once cryptographically verified, enqueues the event and immediately returns **`200 OK`**!

---

### 7.6 Fast `200 OK` Acknowledgement & Async Processing with `Channel<T>` + `BackgroundService`

**Why you MUST return `200 OK` fast (under 2–3 seconds):**
If your webhook handler synchronously updates SQL Server, generates a PDF invoice, sends 2 emails over SMTP, calls a shipping courier API, and takes 12 seconds to reply, **Paymob times out**, assumes your server missed the webhook, and **retries sending the same webhook repeatedly** (a *retry storm*)!

Using .NET's built-in high-performance **`System.Threading.Channels.Channel<T>`** + **`BackgroundService`** decouples fast webhook reception from heavy fulfillment work (and for multi-instance production durability across crashes, persist the verified `PaymentWebhookEvent` row to SQL Server *before* returning `200 OK`, then process it via the background worker — the **Transactional Inbox Pattern**!):

```csharp
// File: src/ShopPay.Infrastructure/Payments/Paymob/Webhooks/PaymobWebhookQueue.cs
using System.Threading.Channels;                                         // 1

namespace ShopPay.Infrastructure.Payments.Paymob.Webhooks;               // 2

public sealed record VerifiedPaymobWebhook(                              // 3
    string EventType,
    string RawJson,
    string Hmac,
    DateTimeOffset ReceivedAtUtc);

public interface IPaymobWebhookQueue                                     // 4
{
    ValueTask EnqueueAsync(VerifiedPaymobWebhook item, CancellationToken ct);
    IAsyncEnumerable<VerifiedPaymobWebhook> DequeueAllAsync(CancellationToken ct);
}

public sealed class PaymobWebhookQueue : IPaymobWebhookQueue             // 5
{
    private readonly Channel<VerifiedPaymobWebhook> _channel =           // 6
        Channel.CreateBounded<VerifiedPaymobWebhook>(                    // 7
            new BoundedChannelOptions(capacity: 2_000)                   // 8
            {
                FullMode = BoundedChannelFullMode.Wait,                  // 9
                SingleReader = true,                                     // 10
                SingleWriter = false                                     // 11
            });

    public ValueTask EnqueueAsync(                                       // 12
        VerifiedPaymobWebhook item, CancellationToken ct)
        => _channel.Writer.WriteAsync(item, ct);                         // 13

    public IAsyncEnumerable<VerifiedPaymobWebhook> DequeueAllAsync(      // 14
        CancellationToken ct)
        => _channel.Reader.ReadAllAsync(ct);                             // 15
}
```

- **Line 7 (`CreateBounded(2_000)`):** Bounds memory under extreme webhook bursts (`FullMode.Wait` applies gentle backpressure instead of crashing with `OutOfMemoryException`).
- **Lines 10–11:** `SingleWriter = false` because many Kestrel HTTP threads enqueue simultaneously; `SingleReader = true` enables internal lock-free optimizations for our single `BackgroundService` consumer (which creates a fresh `IServiceScope` per message to resolve scoped EF Core `DbContext`!).

---

### 7.7 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist

#### Common Mistakes in Chapter 7
1. **Fulfilling orders inside `GET /checkout/result`** → vulnerable to tampering AND misses every customer whose phone drops connection before redirect.
2. **Forgetting `[AllowAnonymous]` on `/api/webhooks/paymob`** when global fallback auth policy is enabled → Paymob gets `401`/`302` to login page on every webhook!
3. **Only checking `obj.success == true`** without checking `pending == false && error_occured == false && is_voided == false && is_refunded == false`.
4. **Sending emails or generating PDFs synchronously inside the webhook HTTP action** → Paymob times out and triggers duplicate retry waves.

#### Self-Check Quiz
1. A customer pays 1,500 EGP, approves the bank OTP, and immediately closes the browser tab before returning to your website. Which Paymob callback still arrives at your server?
2. Why does the Dual-Flow UX page poll `/api/orders/{id}/payment-status` instead of trusting `?success=true` in the URL?
3. Why must our `BackgroundService` webhook worker create an `IServiceScope` (`_scopeFactory.CreateScope()`) for each dequeued webhook?

<details><summary>Click to Reveal Answers</summary>

1. The **Transaction Processed Callback (`POST /api/webhooks/paymob`)** — because it is sent directly server-to-server from Paymob's backend to your backend, independent of the customer's browser.
2. Because the database state updated by the HMAC-verified server-to-server webhook is the **single source of truth**. Polling bridges the tiny 200ms–2s race window where the browser redirect arrives slightly ahead of the webhook.
3. Because `BackgroundService` is a **Singleton**, whereas EF Core's `DbContext` and payment services are **Scoped**. Creating a fresh `IServiceScope` per webhook guarantees clean unit-of-work isolation and proper disposal of `DbContext`.

</details>

#### Chapter 7 Mastery Checklist
- [ ] I never mutate order payment state inside browser redirect endpoints (`GET /checkout/result`).
- [ ] I separate `TRANSACTION` and `TOKEN` callbacks and acknowledge webhooks fast with `200 OK`.
- [ ] I understand and implement the Dual-Flow UX polling pattern for the return page.

---

## Chapter 8: Cryptographic Security & HMAC-SHA512 Verification From First Principles

### 8.1 What Is HMAC? (Hash vs. Encryption vs. Keyed MAC)

Before writing a single line of verification code, let's destroy the #1 cryptography misconception among developers:

| Primitive | Reversible? | Needs a Secret Key? | What It Proves |
| --- | --- | --- | --- |
| **Encryption** (AES-256) | **Yes** (decrypt with key) | Yes | **Confidentiality** (hides data from eavesdroppers). |
| **Plain Hash** (SHA-512) | **No** (one-way fingerprint) | **No** | **Accidental integrity only** — an attacker who edits the JSON can simply recompute SHA-512! |
| **HMAC** (HMAC-SHA512) | **No** (one-way keyed MAC) | **Yes** (`HmacSecret`) | **Authenticity + Integrity** — proves the payload came from someone holding `HmacSecret` (Paymob) AND that not even 1 character was altered! |

**How Paymob uses HMAC-SHA512:**
1. Paymob takes 20 exact fields from the transaction, glues their values together into one plain string $M$ (with **no separator**), and computes:
   $$\text{hmac} = \text{HexLower}\Big(\text{HMAC-SHA512}\big(\text{UTF8}(\text{HmacSecret}),\; \text{UTF8}(M)\big)\Big)$$
2. Paymob sends the JSON body + `?hmac=<128 lowercase hex chars>` to your server.
3. Your `.NET 10` server runs the **exact same formula** using your own secret copy of `HmacSecret`.
4. If your computed 128-character hex digest matches Paymob's `hmac` byte-for-byte, **mathematical certainty**: nobody without `HmacSecret` could have forged or modified even a single digit of `amount_cents` or flipped `success` from `false` to `true`!

---

### 8.2 Timing Attacks & Why `==` Is Dangerous for Secrets

Look at this naive C# comparison:

```csharp
// BAD: Vulnerable to timing side-channel attacks!
bool isValid = computedHex == receivedHmac.ToLowerInvariant(); // 1
```

**Why `==` is a cryptographic vulnerability:** Standard string equality compares character-by-character from index `0` and **returns `false` immediately on the very first mismatched character**. If character `0` is wrong, `==` takes ~2 nanoseconds; if characters `0..15` are right and character `16` is wrong, `==` takes slightly longer. Over thousands of statistical timing measurements, an attacker can deduce your valid HMAC byte-by-byte!

**The .NET Production Fix:** **`CryptographicOperations.FixedTimeEquals(ReadOnlySpan<byte> left, ReadOnlySpan<byte> right)`**! It compares **every single byte** in constant time regardless of where the first mismatch occurs, completely eliminating timing side-channels!

---

### 8.3 The Exact 20-Field Concatenation Spec for Transaction POST & GET Callbacks

Print this table and tape it to your wall. Every field is ordered **strictly lexicographically (alphabetically by key name)** and concatenated back-to-back with **NO spaces, NO commas, NO separators**:

| # | POST Webhook JSON Path (`obj.*`) | GET Redirect Query Param | Type / String Conversion Rule |
| --- | --- | --- | --- |
| 1 | `obj.amount_cents` | `amount_cents` | Integer as string (`"25000"`) |
| 2 | `obj.created_at` | `created_at` | Exact string (`"2026-12-06T11:31:12.654321"`) |
| 3 | `obj.currency` | `currency` | Exact string (`"EGP"`) |
| 4 | `obj.error_occured` *(note single `r`!)* | `error_occured` | **Lowercase** `"true"` or `"false"` |
| 5 | `obj.has_parent_transaction` | `has_parent_transaction` | **Lowercase** `"true"` or `"false"` |
| 6 | `obj.id` | `id` | Integer as string (`"214908371"`) |
| 7 | `obj.integration_id` | `integration_id` | Integer as string (`"4812345"`) |
| 8 | `obj.is_3d_secure` | `is_3d_secure` | **Lowercase** `"true"` or `"false"` |
| 9 | `obj.is_auth` | `is_auth` | **Lowercase** `"true"` or `"false"` |
| 10 | `obj.is_capture` | `is_capture` | **Lowercase** `"true"` or `"false"` |
| 11 | `obj.is_refunded` | `is_refunded` | **Lowercase** `"true"` or `"false"` |
| 12 | `obj.is_standalone_payment` | `is_standalone_payment` | **Lowercase** `"true"` or `"false"` |
| 13 | `obj.is_voided` | `is_voided` | **Lowercase** `"true"` or `"false"` |
| 14 | `obj.order.id` | `order` *(or `order_id`)* | Integer as string (`"593881581"`) |
| 15 | `obj.owner` | `owner` | Integer as string (`"318944"`) |
| 16 | `obj.pending` | `pending` | **Lowercase** `"true"` or `"false"` |
| 17 | `obj.source_data.pan` | `source_data.pan` | Exact string (`"2346"`, or `""` if null/absent!) |
| 18 | `obj.source_data.sub_type` | `source_data.sub_type` | Exact string (`"MasterCard"`, `"WALLET"`, etc.) |
| 19 | `obj.source_data.type` | `source_data.type` | Exact string (`"card"`, `"wallet"`, `"aggregator"`) |
| 20 | `obj.success` | `success` | **Lowercase** `"true"` or `"false"` |

> **CRITICAL C# GOTCHA (Check #4, #5, #8–#13, #16, #20!):**
> In C#, `true.ToString()` returns **`"True"`** (capital `T`!) and `false.ToString()` returns **`"False"`** (capital `F`!) — whereas Paymob calculates HMAC using **lowercase `"true"` and `"false"`**! Calling `boolValue.ToString()` without `.ToLowerInvariant()` (or `value ? "true" : "false"`) breaks **100% of Paymob HMAC checks in C#!**

---

### 8.4 The Exact 8-Field Concatenation Spec for Card Token (`TOKEN`) Callbacks

When Paymob fires a Saved Card callback (`"type": "TOKEN"`), it uses **8 fields** from `obj` in strict alphabetical order:

| # | POST JSON Path (`obj.*`) | Example Value |
| --- | --- | --- |
| 1 | `obj.card_subtype` | `"MasterCard"` |
| 2 | `obj.created_at` | `"2026-12-06T11:31:15.102938"` |
| 3 | `obj.email` | `"aziz@example.com"` |
| 4 | `obj.id` | `"17233884"` |
| 5 | `obj.masked_pan` | `"xxxx-xxxx-xxxx-2346"` |
| 6 | `obj.merchant_id` | `"192837"` |
| 7 | `obj.order_id` | `"593881581"` |
| 8 | `obj.token` | `"50c045bd5330aa3d666d..."` |

---

### 8.5 The 7 Edge Cases That Break 90% of Paymob HMAC Implementations

Developers waste *days* staring at `"HMAC mismatch!"` because of these 7 silent traps. Our validator eliminates ALL SEVEN:

1. **C# Capitalized Booleans (`"True"` vs. `"true"`):** Always convert booleans to `"true"` / `"false"`.
2. **Deserializing `created_at` into C# `DateTime`:** **FATAL BUG!** If you deserialize `"2026-12-06T11:31:12.654321"` into a `DateTime` and call `.ToString("O")`, .NET turns it into `"2026-12-06T11:31:12.6543210"` (adding a trailing `0` or timezone offset!) — **instantly changing the HMAC!** Always read `created_at` as a **raw `string` from `JsonElement`**!
3. **`null` `source_data.pan` (e.g., Kiosk / ValU / failed attempts):** If `source_data.pan` is JSON `null` or missing, concatenate **`""`** (empty string), NOT `"null"`!
4. **GET Redirect `order` vs `order_id`:** Paymob's GET redirect query string historically sends `order=593881581` (and in newer flows `order_id=593881581`). Check `order` first, fallback to `order_id`!
5. **Hex Case Sensitivity:** Paymob sends lowercase hex (`a3f9...`), while .NET's `Convert.ToHexString(...)` returns **UPPERCASE** (`A3F9...`)! In .NET 9–10, use **`Convert.ToHexStringLower(...)`** OR decode both hex strings to raw `byte[]` with `Convert.FromHexString(...)` and compare raw bytes via `CryptographicOperations.FixedTimeEquals`! (Decoding to raw `byte[64]` is even cleaner — case-insensitive AND rejects malformed non-hex attacker input immediately!)
6. **Whitespace or Wrong Secret Key:** Accidentally pasting `SecretKey` (`egy_sk_...`) or `ApiKey` into `HmacSecret`, or leaving a trailing newline/space when copying from the dashboard. Always `.Trim()` or validate.
7. **Spelling of `error_occured`:** Paymob spells it **`error_occured`** (single `r`), NOT `error_occurred`!

---

### 8.6 Building a Bulletproof `PaymobHmacValidator` in C# (Line by Line & Word by Word)

```csharp
// File: src/ShopPay.Infrastructure/Payments/Paymob/Security/PaymobHmacValidator.cs
using System.Security.Cryptography;                                      // 1
using System.Text;                                                       // 2
using System.Text.Json;                                                  // 3
using Microsoft.AspNetCore.Http;                                         // 4
using Microsoft.Extensions.Options;                                      // 5
using ShopPay.Infrastructure.Payments.Paymob.Configuration;              // 6

namespace ShopPay.Infrastructure.Payments.Paymob.Security;               // 7

public interface IPaymobHmacValidator                                    // 8
{
    bool VerifyTransactionPost(JsonElement root, string receivedHmac);   // 9
    bool VerifyTransactionGet(IQueryCollection query, string receivedHmac); // 10
    bool VerifyTokenCallback(JsonElement root, string receivedHmac);     // 11
    string ComputeHmacHexLower(string concatenatedPayload);              // 12
}

public sealed class PaymobHmacValidator : IPaymobHmacValidator           // 13
{
    private readonly byte[] _hmacSecretBytes;                            // 14

    public PaymobHmacValidator(IOptions<PaymobSettings> options)         // 15
    {
        string secret = options.Value.HmacSecret.Trim();                 // 16
        _hmacSecretBytes = Encoding.UTF8.GetBytes(secret);               // 17
    }

    public bool VerifyTransactionPost(JsonElement root, string receivedHmac) // 18
    {
        if (!root.TryGetProperty("obj", out JsonElement obj) ||          // 19
            obj.ValueKind != JsonValueKind.Object)                       // 20
        {
            return false;                                                // 21
        }

        // Exact 20 fields in strict Paymob lexicographical order!
        var sb = new StringBuilder(256);                                 // 22
        sb.Append(ExtractRawValue(obj, "amount_cents"));                 // 23 (#1)
        sb.Append(ExtractRawValue(obj, "created_at"));                   // 24 (#2)
        sb.Append(ExtractRawValue(obj, "currency"));                     // 25 (#3)
        sb.Append(ExtractRawValue(obj, "error_occured"));                // 26 (#4 - single 'r'!)
        sb.Append(ExtractRawValue(obj, "has_parent_transaction"));       // 27 (#5)
        sb.Append(ExtractRawValue(obj, "id"));                           // 28 (#6 - obj.id)
        sb.Append(ExtractRawValue(obj, "integration_id"));               // 29 (#7)
        sb.Append(ExtractRawValue(obj, "is_3d_secure"));                 // 30 (#8)
        sb.Append(ExtractRawValue(obj, "is_auth"));                      // 31 (#9)
        sb.Append(ExtractRawValue(obj, "is_capture"));                   // 32 (#10)
        sb.Append(ExtractRawValue(obj, "is_refunded"));                  // 33 (#11)
        sb.Append(ExtractRawValue(obj, "is_standalone_payment"));        // 34 (#12)
        sb.Append(ExtractRawValue(obj, "is_voided"));                    // 35 (#13)
        sb.Append(ExtractNestedValue(obj, "order", "id"));               // 36 (#14 - order.id)
        sb.Append(ExtractRawValue(obj, "owner"));                        // 37 (#15)
        sb.Append(ExtractRawValue(obj, "pending"));                      // 38 (#16)
        sb.Append(ExtractNestedValue(obj, "source_data", "pan"));        // 39 (#17)
        sb.Append(ExtractNestedValue(obj, "source_data", "sub_type"));   // 40 (#18)
        sb.Append(ExtractNestedValue(obj, "source_data", "type"));       // 41 (#19)
        sb.Append(ExtractRawValue(obj, "success"));                      // 42 (#20)

        return VerifyConstantTime(sb.ToString(), receivedHmac);          // 43
    }

    public bool VerifyTransactionGet(IQueryCollection query, string receivedHmac) // 44
    {
        static string Q(IQueryCollection q, string key)                  // 45
            => q.TryGetValue(key, out var val) ? val.ToString() : string.Empty; // 46

        string orderVal = query.ContainsKey("order")                     // 47
            ? Q(query, "order")                                          // 48
            : Q(query, "order_id");                                      // 49

        var sb = new StringBuilder(256);                                 // 50
        sb.Append(Q(query, "amount_cents"));                             // 51 (#1)
        sb.Append(Q(query, "created_at"));                               // 52 (#2)
        sb.Append(Q(query, "currency"));                                 // 53 (#3)
        sb.Append(Q(query, "error_occured"));                            // 54 (#4)
        sb.Append(Q(query, "has_parent_transaction"));                   // 55 (#5)
        sb.Append(Q(query, "id"));                                       // 56 (#6)
        sb.Append(Q(query, "integration_id"));                           // 57 (#7)
        sb.Append(Q(query, "is_3d_secure"));                             // 58 (#8)
        sb.Append(Q(query, "is_auth"));                                  // 59 (#9)
        sb.Append(Q(query, "is_capture"));                               // 60 (#10)
        sb.Append(Q(query, "is_refunded"));                              // 61 (#11)
        sb.Append(Q(query, "is_standalone_payment"));                    // 62 (#12)
        sb.Append(Q(query, "is_voided"));                                // 63 (#13)
        sb.Append(orderVal);                                             // 64 (#14)
        sb.Append(Q(query, "owner"));                                    // 65 (#15)
        sb.Append(Q(query, "pending"));                                  // 66 (#16)
        sb.Append(Q(query, "source_data.pan"));                          // 67 (#17)
        sb.Append(Q(query, "source_data.sub_type"));                     // 68 (#18)
        sb.Append(Q(query, "source_data.type"));                         // 69 (#19)
        sb.Append(Q(query, "success"));                                  // 70 (#20)

        return VerifyConstantTime(sb.ToString(), receivedHmac);          // 71
    }

    public bool VerifyTokenCallback(JsonElement root, string receivedHmac) // 72
    {
        if (!root.TryGetProperty("obj", out JsonElement obj) ||          // 73
            obj.ValueKind != JsonValueKind.Object)                       // 74
        {
            return false;                                                // 75
        }

        // Exact 8 fields in strict Paymob lexicographical order!
        var sb = new StringBuilder(256);                                 // 76
        sb.Append(ExtractRawValue(obj, "card_subtype"));                 // 77 (#1)
        sb.Append(ExtractRawValue(obj, "created_at"));                   // 78 (#2)
        sb.Append(ExtractRawValue(obj, "email"));                        // 79 (#3)
        sb.Append(ExtractRawValue(obj, "id"));                           // 80 (#4)
        sb.Append(ExtractRawValue(obj, "masked_pan"));                   // 81 (#5)
        sb.Append(ExtractRawValue(obj, "merchant_id"));                  // 82 (#6)
        sb.Append(ExtractRawValue(obj, "order_id"));                     // 83 (#7)
        sb.Append(ExtractRawValue(obj, "token"));                        // 84 (#8)

        return VerifyConstantTime(sb.ToString(), receivedHmac);          // 85
    }

    public string ComputeHmacHexLower(string concatenatedPayload)        // 86
    {
        byte[] payloadBytes = Encoding.UTF8.GetBytes(concatenatedPayload); // 87
        byte[] hashBytes = HMACSHA512.HashData(_hmacSecretBytes, payloadBytes); // 88
        return Convert.ToHexStringLower(hashBytes);                      // 89
    }

    private bool VerifyConstantTime(string concatenatedPayload, string receivedHmac) // 90
    {
        if (string.IsNullOrWhiteSpace(receivedHmac)) return false;       // 91

        byte[] receivedBytes;                                            // 92
        try                                                              // 93
        {
            receivedBytes = Convert.FromHexString(receivedHmac.Trim());  // 94
        }
        catch (FormatException)                                          // 95
        {
            return false;                                                // 96
        }

        byte[] payloadBytes = Encoding.UTF8.GetBytes(concatenatedPayload); // 97
        byte[] computedBytes = HMACSHA512.HashData(_hmacSecretBytes, payloadBytes); // 98

        return CryptographicOperations.FixedTimeEquals(                  // 99
            computedBytes, receivedBytes);                               // 100
    }

    private static string ExtractNestedValue(                            // 101
        JsonElement parent, string outerProp, string innerProp)
    {
        if (!parent.TryGetProperty(outerProp, out JsonElement child) ||  // 102
            child.ValueKind != JsonValueKind.Object)                     // 103
        {
            return string.Empty;                                         // 104
        }
        return ExtractRawValue(child, innerProp);                        // 105
    }

    private static string ExtractRawValue(JsonElement obj, string propertyName) // 106
    {
        if (!obj.TryGetProperty(propertyName, out JsonElement value))    // 107
            return string.Empty;                                         // 108

        return value.ValueKind switch                                    // 109
        {
            JsonValueKind.String => value.GetString() ?? string.Empty,   // 110
            JsonValueKind.Number => value.GetRawText(),                  // 111
            JsonValueKind.True   => "true",                              // 112
            JsonValueKind.False  => "false",                             // 113
            JsonValueKind.Null   => string.Empty,                        // 114
            _                    => value.GetRawText()                   // 115
        };
    }
}
```

#### Line-by-Line & Word-by-Word Dissection
- **Line 88 (`HMACSHA512.HashData(_hmacSecretBytes, payloadBytes)`):** .NET's modern one-shot static API! Thread-safe, zero `IDisposable` allocation overhead, and faster than `using var hmac = new HMACSHA512(...)`.
- **Line 89 (`Convert.ToHexStringLower(hashBytes)`):** Introduced in .NET 9 and standard in .NET 10 — converts 64 raw SHA-512 bytes directly into a 128-character lowercase hex string without allocating an extra uppercase string + `.ToLowerInvariant()` copy!
- **Lines 92–100 (WORD BY WORD):** `CryptographicOperations.FixedTimeEquals(computedBytes, receivedBytes)`
  - First decodes `receivedHmac` from hex to raw bytes (`Convert.FromHexString`), immediately rejecting any malformed/non-hex attacker garbage with `false` (Line 96).
  - Then compares the 64-byte `computedBytes` against `receivedBytes` in **strict constant time**! Zero timing side-channel, and naturally handles upper/lower hex casing cleanly!
- **Lines 106–115 (`ExtractRawValue`):** The secret weapon of this entire class!
  - `JsonValueKind.String` → returns exact verbatim string (`created_at` is NEVER mangled by `DateTime` parsing!).
  - `JsonValueKind.Number` → `GetRawText()` returns exact wire digits (`"25000"`).
  - `JsonValueKind.True` / `False` → guarantees lowercase `"true"` / `"false"` (defeating C#'s `"True"` bug!).
  - `JsonValueKind.Null` or missing property → returns `string.Empty` (`""`), defeating the `source_data.pan: null` crash!

---

### 8.7 Defense in Depth: Amount, Currency, Integration ID & Replay Protection

HMAC verification proves *"Paymob genuinely sent this transaction."* It is **necessary, but NOT sufficient!** Always run **4 additional business-level security checks** inside your webhook processor before marking an Order Paid:

1. **Amount Match Check:** Verify `webhook.AmountCents == dbPayment.AmountCents`! Never mark a `25,000`-piastre order as Paid if a valid Paymob webhook arrives for `100` piastres!
2. **Currency Match Check:** Verify `webhook.Currency == dbPayment.Currency` (e.g., `"EGP"` == `"EGP"`).
3. **Integration ID Allowlist Check:** Verify `webhook.IntegrationId` belongs to one of *your* configured Integration IDs in `PaymobSettings` (prevents cross-environment test/live confusion).
4. **Replay & Duplicate Protection:** Store `(PaymobTransactionId, EventActionType)` with a **SQL `UNIQUE` constraint** so replaying the exact same valid webhook 50 times executes fulfillment **exactly once** (built in Chapter 9!).

---

### 8.8 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist

#### Common Mistakes in Chapter 8
1. **Using `obj.Success.ToString()` in C#** → emits `"True"` instead of `"true"`, failing 100% of HMAC checks!
2. **Deserializing `created_at` into `DateTime` before HMAC calculation** → silently alters fractional seconds/timezone format and breaks HMAC!
3. **Comparing HMAC strings with `==` or `string.Equals`** → vulnerable to timing side-channel attacks. Always use `CryptographicOperations.FixedTimeEquals`.
4. **Checking HMAC only and skipping Amount/Currency comparison** → misses edge cases like partial payments or misconfigured checkout sessions.

#### Self-Check Quiz
1. Why did `ExtractRawValue` use `JsonElement` instead of deserializing the webhook into a C# class with `DateTime CreatedAt` and `bool Success` first?
2. How many fields are concatenated for a Paymob `TRANSACTION` callback versus a `TOKEN` callback?
3. What is the exact spelling of field #4 in Paymob's HMAC specification?
4. Why is `CryptographicOperations.FixedTimeEquals` required instead of `==`?

<details><summary>Click to Reveal Answers</summary>

1. Because strongly-typed deserialization can alter formatting (`DateTime` fractional digits/timezone, `bool.ToString()` capital `"True"`, numeric formatting), whereas `JsonElement` reads the exact verbatim wire representation Paymob signed.
2. **20 fields** for `TRANSACTION` (both POST and GET) and **8 fields** for `TOKEN` callbacks.
3. `error_occured` (with a **single `r`**).
4. `==` short-circuits on the first differing byte, leaking timing information that lets attackers guess valid HMAC bytes over many requests; `FixedTimeEquals` always inspects every byte in constant time.

</details>

#### Chapter 8 Mastery Checklist
- [ ] I know all 20 Transaction HMAC fields and all 8 Token HMAC fields in exact lexicographical order.
- [ ] I extract raw JSON values via `JsonElement` (`"true"`/`"false"`, verbatim `created_at`, `""` for null).
- [ ] I compare HMAC digests with `CryptographicOperations.FixedTimeEquals`.
- [ ] I enforce defense-in-depth checks on Amount, Currency, Integration ID, and Replay deduplication.

---

## Chapter 9: Database Design, State Machines, Idempotency & Concurrency Control

### 9.1 Why Payment Tables Are Financial Ledgers (Never `DELETE`, Always Audit)

In a blog app, `DELETE FROM Posts WHERE Id = 5` is fine. In a payment system, **`DELETE` on financial records is a career-limiting mistake.** Six months from now, when finance reconciles Paymob bank payouts against SQL Server, or a customer files a chargeback with their bank, you MUST be able to answer:
- Every checkout attempt created for Order #42 (Attempts 1 & 2 failed; Attempt 3 succeeded!).
- Every raw webhook Paymob delivered (with exact timestamp and HMAC verification status).
- Every state transition (`Pending → Succeeded → PartiallyRefunded`) and *who/what* triggered it.

**Golden Ledger Design Rule:** Separate **`Order`** (what the customer wants to buy — 1 row) from **`PaymentTransaction`** (each payment attempt — 1-to-Many rows!). One Order can have **multiple** PaymentTransactions (e.g., Attempt 1 card declined, Attempt 2 switched to Vodafone Cash and succeeded!).

---

### 9.2 The Payment State Machine & Legal Transitions

Never let arbitrary code overwrite `payment.Status = newStatus` blindly! Suppose Paymob delivers an out-of-order delayed `"Failed"` webhook from an earlier attempt or a duplicate `"Pending"` event **after** the transaction already reached `"Succeeded"`. If you blindly overwrite status, you just **un-paid a paid order!**

Enforce a **strict finite state machine**:

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Pending: Intention / PaymentKey created
    Created --> Failed: Gateway rejected creation

    Pending --> Authorized: Auth-Only webhook succeeded
    Pending --> Succeeded: Sale webhook succeeded
    Pending --> Failed: Declined / Error webhook
    Pending --> Expired: Expiration window passed

    Authorized --> Succeeded: Capture succeeded
    Authorized --> Voided: Void succeeded
    Authorized --> Expired: Auth hold expired

    Succeeded --> Voided: Same-day Void succeeded
    Succeeded --> PartiallyRefunded: Partial Refund succeeded
    Succeeded --> Refunded: Full Refund succeeded

    PartiallyRefunded --> PartiallyRefunded: Another Partial Refund
    PartiallyRefunded --> Refunded: Final Refund reaches 100%

    Failed --> [*]
    Expired --> [*]
    Voided --> [*]
    Refunded --> [*]
```

**Terminal states** (`Failed`, `Expired`, `Voided`, `Refunded`) can **NEVER** transition backward! `Succeeded` can NEVER move back to `Pending` or `Failed`!

---

### 9.3 Designing the EF Core 10 Financial Schema

Here are our **5 clean, normalized financial entities**:

1. **`Order`:** The merchant purchase (`Id`, `CustomerEmail`, `TotalMinorUnits`, `Currency`, `OrderStatus`, `RowVersion`).
2. **`PaymentTransaction`:** Each individual payment attempt (`Id`, `OrderId`, `Provider`, `SpecialReference` [UNIQUE], `IdempotencyKey` [UNIQUE], `PaymobIntentionId`, `PaymobOrderId`, `PaymobTransactionId` [UNIQUE filtered index], `AmountMinorUnits`, `CapturedMinorUnits`, `RefundedMinorUnits`, `Currency`, `Status`, `PaymentMethodType`, `MaskedPan`, `FailureReason`, `RowVersion`).
3. **`PaymentWebhookEvent`:** Immutable Transactional Inbox & audit log of every received webhook (`Id`, `Provider`, `EventType`, `ExternalEventKey` [UNIQUE — e.g. `TX:214908371:SALE`], `RawPayloadJson`, `IsProcessed`, `ProcessedAtUtc`, `ErrorMessage`).
4. **`SavedPaymentMethod`:** Tokenized Card-on-File records (`Id`, `CustomerId`, `Provider`, `CardToken`, `MaskedPan`, `CardSubtype`, `IsDefault`, `IsActive` — built out further in Chapter 11).
5. **`PaymentAuditLog`:** Append-only history of every state change (`Id`, `PaymentTransactionId`, `FromStatus`, `ToStatus`, `Trigger`, `MetadataJson`, `CreatedAtUtc`).

---

### 9.4 Idempotency Keys: Preventing Double-Charges on Retries and Double-Clicks

What happens when a customer on shaky mobile 4G clicks **"Pay Now"** twice in 200ms, or their mobile app retries `POST /api/checkout` because the response timed out?

Without **Idempotency Keys**: your server creates **two** `PaymentTransaction` rows and **two** Paymob Intentions — risking double-charging the user!

With **Idempotency Keys**:
1. The client generates a UUID (`Idempotency-Key: 9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d`) per checkout button click and sends it as an HTTP header.
2. Before calling Paymob, your server looks up `PaymentTransactions` by `IdempotencyKey` (backed by a SQL **`UNIQUE` index**).
3. If a `Pending` transaction with that exact `IdempotencyKey` already exists, **do NOT call Paymob again** — return the **exact same `CheckoutUrl`** immediately!

---

### 9.5 Webhook Deduplication & Concurrency: Surviving Parallel Callbacks

What happens if Paymob delivers the **exact same `TRANSACTION` webhook twice in the same millisecond** (two parallel HTTP POSTs hitting two Kestrel threads simultaneously)?

Naive `if (!await _db.Webhooks.AnyAsync(...))` fails under concurrency because **both threads pass `AnyAsync == false` at the same microsecond** and both proceed to fulfill the order twice (sending two shipment orders / crediting the user's wallet balance twice!).

**The Bulletproof Two-Layer Defense:**
1. **Database-Enforced Unique Constraint on `PaymentWebhookEvent.ExternalEventKey`:** Compute a deterministic key per distinct event outcome, e.g., `$"{eventType}:{paymobTxId}:{action}"` (`TRANSACTION:214908371:CAPTURE`). When Thread 2 tries `SaveChangesAsync()`, SQL Server throws a unique key violation (`SqlException` 2601 / 2627) — Thread 2 catches it cleanly, logs *"Duplicate webhook ignored"*, and returns **`200 OK`**!
2. **EF Core Optimistic Concurrency Token (`byte[] RowVersion`):** Both `Order` and `PaymentTransaction` carry a SQL `rowversion` timestamp column. If two concurrent events ever touch the same `PaymentTransaction` simultaneously, EF Core throws `DbUpdateConcurrencyException`, preventing silent lost updates!

---

### 9.6 Full EF Core Entities, Fluent API & `PaymentStateService` (Line by Line)

#### 1. Domain Entities & State Machine Guard

```csharp
// File: src/ShopPay.Domain/Entities/PaymentEntities.cs
namespace ShopPay.Domain.Entities;                                       // 1

public enum OrderStatus                                                  // 2
{
    PendingPayment = 0,
    Paid = 1,
    PartiallyRefunded = 2,
    Refunded = 3,
    Cancelled = 4
}

public enum PaymentStatus                                                // 3
{
    Created = 0,
    Pending = 1,
    Authorized = 2,
    Succeeded = 3,
    Failed = 4,
    Expired = 5,
    Voided = 6,
    PartiallyRefunded = 7,
    Refunded = 8
}

public sealed class Order                                                // 4
{
    public long Id { get; set; }                                         // 5
    public required string CustomerId { get; set; }                      // 6
    public required string CustomerEmail { get; set; }                   // 7
    public long TotalMinorUnits { get; set; }                            // 8
    public string Currency { get; set; } = "EGP";                        // 9
    public OrderStatus Status { get; set; } = OrderStatus.PendingPayment;// 10
    public DateTimeOffset CreatedAtUtc { get; set; } = DateTimeOffset.UtcNow; // 11
    public byte[] RowVersion { get; set; } = [];                         // 12
    public List<PaymentTransaction> Payments { get; set; } = [];         // 13
}

public sealed class PaymentTransaction                                   // 14
{
    public long Id { get; set; }                                         // 15
    public long OrderId { get; set; }                                    // 16
    public Order Order { get; set; } = null!;                            // 17

    public string Provider { get; set; } = "Paymob";                     // 18
    public required string SpecialReference { get; set; }                // 19
    public required string IdempotencyKey { get; set; }                  // 20

    public string? PaymobIntentionId { get; set; }                       // 21
    public long? PaymobOrderId { get; set; }                             // 22
    public long? PaymobTransactionId { get; set; }                       // 23
    public int? PaymobIntegrationId { get; set; }                        // 24
    public string? CheckoutUrl { get; set; }                             // 25

    public long AmountMinorUnits { get; set; }                           // 26
    public long CapturedMinorUnits { get; set; }                         // 27
    public long RefundedMinorUnits { get; set; }                         // 28
    public string Currency { get; set; } = "EGP";                        // 29

    public PaymentStatus Status { get; set; } = PaymentStatus.Created;   // 30
    public string? PaymentMethodType { get; set; }                       // 31
    public string? MaskedPan { get; set; }                               // 32
    public bool Is3DSecure { get; set; }                                 // 33
    public string? FailureReason { get; set; }                           // 34

    public DateTimeOffset CreatedAtUtc { get; set; } = DateTimeOffset.UtcNow; // 35
    public DateTimeOffset UpdatedAtUtc { get; set; } = DateTimeOffset.UtcNow; // 36
    public byte[] RowVersion { get; set; } = [];                         // 37

    public bool CanTransitionTo(PaymentStatus target) => (Status, target) switch // 38
    {
        (PaymentStatus.Created, PaymentStatus.Pending)           => true,
        (PaymentStatus.Created, PaymentStatus.Failed)            => true,
        (PaymentStatus.Pending, PaymentStatus.Authorized)        => true,
        (PaymentStatus.Pending, PaymentStatus.Succeeded)         => true,
        (PaymentStatus.Pending, PaymentStatus.Failed)            => true,
        (PaymentStatus.Pending, PaymentStatus.Expired)           => true,
        (PaymentStatus.Authorized, PaymentStatus.Succeeded)      => true,
        (PaymentStatus.Authorized, PaymentStatus.Voided)         => true,
        (PaymentStatus.Authorized, PaymentStatus.Expired)        => true,
        (PaymentStatus.Succeeded, PaymentStatus.Voided)          => true,
        (PaymentStatus.Succeeded, PaymentStatus.PartiallyRefunded) => true,
        (PaymentStatus.Succeeded, PaymentStatus.Refunded)        => true,
        (PaymentStatus.PartiallyRefunded, PaymentStatus.PartiallyRefunded) => true,
        (PaymentStatus.PartiallyRefunded, PaymentStatus.Refunded) => true,
        _ => false                                                       // 39
    };
}

public sealed class PaymentWebhookEvent                                  // 40
{
    public long Id { get; set; }
    public string Provider { get; set; } = "Paymob";
    public required string EventType { get; set; }
    public required string ExternalEventKey { get; set; }                // 41 -> UNIQUE!
    public required string RawPayloadJson { get; set; }
    public bool IsProcessed { get; set; }
    public DateTimeOffset ReceivedAtUtc { get; set; } = DateTimeOffset.UtcNow;
    public DateTimeOffset? ProcessedAtUtc { get; set; }
    public string? ErrorMessage { get; set; }
}

public sealed class PaymentAuditLog                                      // 42
{
    public long Id { get; set; }
    public long PaymentTransactionId { get; set; }
    public PaymentStatus FromStatus { get; set; }
    public PaymentStatus ToStatus { get; set; }
    public required string Trigger { get; set; }
    public string? Notes { get; set; }
    public DateTimeOffset CreatedAtUtc { get; set; } = DateTimeOffset.UtcNow;
}
```

#### 2. EF Core 10 `ShopPayDbContext` with Unique Constraints & Concurrency Tokens

```csharp
// File: src/ShopPay.Infrastructure/Persistence/ShopPayDbContext.cs
using Microsoft.EntityFrameworkCore;                                     // 1
using ShopPay.Domain.Entities;                                           // 2

namespace ShopPay.Infrastructure.Persistence;                            // 3

public sealed class ShopPayDbContext : DbContext                         // 4
{
    public ShopPayDbContext(DbContextOptions<ShopPayDbContext> options)  // 5
        : base(options) { }

    public DbSet<Order> Orders => Set<Order>();                          // 6
    public DbSet<PaymentTransaction> PaymentTransactions => Set<PaymentTransaction>(); // 7
    public DbSet<PaymentWebhookEvent> PaymentWebhookEvents => Set<PaymentWebhookEvent>(); // 8
    public DbSet<PaymentAuditLog> PaymentAuditLogs => Set<PaymentAuditLog>(); // 9

    protected override void OnModelCreating(ModelBuilder modelBuilder)   // 10
    {
        modelBuilder.Entity<Order>(e =>                                  // 11
        {
            e.HasKey(x => x.Id);
            e.Property(x => x.Currency).HasMaxLength(3).IsFixedLength(); // 12
            e.Property(x => x.RowVersion).IsRowVersion();                // 13
        });

        modelBuilder.Entity<PaymentTransaction>(e =>                     // 14
        {
            e.HasKey(x => x.Id);
            e.Property(x => x.Currency).HasMaxLength(3).IsFixedLength();
            e.Property(x => x.SpecialReference).HasMaxLength(64);
            e.Property(x => x.IdempotencyKey).HasMaxLength(128);
            e.Property(x => x.RowVersion).IsRowVersion();                // 15

            e.HasIndex(x => x.SpecialReference).IsUnique();              // 16
            e.HasIndex(x => x.IdempotencyKey).IsUnique();                // 17
            e.HasIndex(x => x.PaymobOrderId);                            // 18
            e.HasIndex(x => x.PaymobTransactionId)                       // 19
                .IsUnique()                                              // 20
                .HasFilter("[PaymobTransactionId] IS NOT NULL");         // 21

            e.HasOne(x => x.Order)                                       // 22
                .WithMany(o => o.Payments)
                .HasForeignKey(x => x.OrderId)
                .OnDelete(DeleteBehavior.Restrict);                      // 23 -> NEVER cascade delete payments!
        });

        modelBuilder.Entity<PaymentWebhookEvent>(e =>                    // 24
        {
            e.HasKey(x => x.Id);
            e.Property(x => x.ExternalEventKey).HasMaxLength(128);
            e.HasIndex(x => x.ExternalEventKey).IsUnique();              // 25 -> Atomic webhook deduplication!
        });
    }
}
```

#### Line-by-Line Highlights
- **Lines 13 & 15 (`IsRowVersion()`):** Maps `byte[] RowVersion` to SQL Server's `rowversion` column — every `UPDATE` automatically adds `WHERE Id = @id AND RowVersion = @originalVersion`, catching race conditions atomically!
- **Lines 19–21 (Filtered Unique Index):** Many `Pending` payment attempts initially have `PaymobTransactionId = NULL`. A standard unique index in SQL Server allows only *one* `NULL`! `.HasFilter("[PaymobTransactionId] IS NOT NULL")` allows unlimited `NULL` pending rows while strictly forbidding duplicate non-null Paymob transaction IDs!
- **Line 23 (`DeleteBehavior.Restrict`):** Enforces our **Financial Ledger Law** at the database engine level — SQL Server will refuse to delete an `Order` that has payment records attached!
- **Line 25 (`ExternalEventKey` Unique Index):** Atomically prevents duplicate webhook execution even when two Paymob callbacks arrive in the exact same millisecond!

#### 3. Idempotent Webhook Processor (`PaymobWebhookProcessorWorker`)

```csharp
// File: src/ShopPay.Infrastructure/Payments/Paymob/Webhooks/PaymobWebhookProcessorWorker.cs
using System.Text.Json;                                                  // 1
using Microsoft.EntityFrameworkCore;                                     // 2
using Microsoft.Extensions.DependencyInjection;                          // 3
using Microsoft.Extensions.Hosting;                                      // 4
using Microsoft.Extensions.Logging;                                      // 5
using Microsoft.Extensions.Options;                                      // 6
using ShopPay.Domain.Entities;                                           // 7
using ShopPay.Infrastructure.Payments.Paymob.Configuration;              // 8
using ShopPay.Infrastructure.Persistence;                                // 9

namespace ShopPay.Infrastructure.Payments.Paymob.Webhooks;               // 10

public sealed class PaymobWebhookProcessorWorker : BackgroundService     // 11
{
    private readonly IPaymobWebhookQueue _queue;                         // 12
    private readonly IServiceScopeFactory _scopeFactory;                 // 13
    private readonly ILogger<PaymobWebhookProcessorWorker> _logger;      // 14

    public PaymobWebhookProcessorWorker(                                 // 15
        IPaymobWebhookQueue queue,
        IServiceScopeFactory scopeFactory,
        ILogger<PaymobWebhookProcessorWorker> logger)
    {
        _queue = queue;
        _scopeFactory = scopeFactory;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken) // 16
    {
        await foreach (var item in _queue.DequeueAllAsync(stoppingToken)) // 17
        {
            try                                                          // 18
            {
                using IServiceScope scope = _scopeFactory.CreateScope(); // 19
                var db = scope.ServiceProvider.GetRequiredService<ShopPayDbContext>(); // 20
                var settings = scope.ServiceProvider
                    .GetRequiredService<IOptions<PaymobSettings>>().Value; // 21

                if (item.EventType.Equals("TRANSACTION", StringComparison.OrdinalIgnoreCase)) // 22
                {
                    await ProcessTransactionAsync(db, settings, item, stoppingToken); // 23
                }
            }
            catch (Exception ex)                                         // 24
            {
                _logger.LogError(ex, "Unhandled error processing Paymob webhook."); // 25
            }
        }
    }

    private async Task ProcessTransactionAsync(                          // 26
        ShopPayDbContext db,
        PaymobSettings settings,
        VerifiedPaymobWebhook webhook,
        CancellationToken ct)
    {
        using JsonDocument doc = JsonDocument.Parse(webhook.RawJson);    // 27
        JsonElement obj = doc.RootElement.GetProperty("obj");            // 28

        long paymobTxId = obj.GetProperty("id").GetInt64();              // 29
        long amountCents = obj.GetProperty("amount_cents").GetInt64();   // 30
        string currency = obj.GetProperty("currency").GetString() ?? ""; // 31
        int integrationId = obj.GetProperty("integration_id").GetInt32();// 32
        bool success = obj.GetProperty("success").GetBoolean();          // 33
        bool pending = obj.GetProperty("pending").GetBoolean();          // 34
        bool errorOccured = obj.GetProperty("error_occured").GetBoolean();// 35
        bool isAuth = obj.GetProperty("is_auth").GetBoolean();           // 36
        bool isCapture = obj.GetProperty("is_capture").GetBoolean();     // 37
        bool isVoided = obj.GetProperty("is_voided").GetBoolean();       // 38
        bool isRefunded = obj.GetProperty("is_refunded").GetBoolean();   // 39
        bool is3ds = obj.GetProperty("is_3d_secure").GetBoolean();       // 40

        JsonElement orderEl = obj.GetProperty("order");                  // 41
        long paymobOrderId = orderEl.GetProperty("id").GetInt64();       // 42
        string? merchantOrderId = orderEl.TryGetProperty("merchant_order_id", out var mo)
            ? mo.GetString() : null;                                     // 43

        string actionTag = (isVoided, isRefunded, isAuth, isCapture, success) switch // 44
        {
            (true, _, _, _, _)     => "VOID",
            (_, true, _, _, _)     => "REFUND",
            (_, _, true, false, true) => "AUTH",
            (_, _, _, true, true)  => "CAPTURE",
            (_, _, _, _, true)     => "SALE_OK",
            _                      => "FAIL"
        };

        string dedupKey = $"TX:{paymobTxId}:{actionTag}";                // 45

        // Step 1: Atomic deduplication via UNIQUE index on ExternalEventKey
        var webhookRecord = new PaymentWebhookEvent                      // 46
        {
            EventType = webhook.EventType,
            ExternalEventKey = dedupKey,
            RawPayloadJson = webhook.RawJson,
            ReceivedAtUtc = webhook.ReceivedAtUtc
        };
        db.PaymentWebhookEvents.Add(webhookRecord);                      // 47

        try
        {
            await db.SaveChangesAsync(ct);                               // 48
        }
        catch (DbUpdateException)                                        // 49
        {
            _logger.LogInformation("Duplicate Paymob webhook ignored: {Key}", dedupKey); // 50
            return;                                                      // 51
        }

        // Step 2: Locate local PaymentTransaction
        PaymentTransaction? payment = await db.PaymentTransactions       // 52
            .Include(p => p.Order)                                       // 53
            .FirstOrDefaultAsync(p =>
                p.PaymobOrderId == paymobOrderId ||
                (merchantOrderId != null && p.SpecialReference == merchantOrderId), ct); // 54

        if (payment is null)                                             // 55
        {
            webhookRecord.ErrorMessage = $"No matching PaymentTransaction for PaymobOrderId={paymobOrderId}.";
            await db.SaveChangesAsync(ct);
            return;                                                      // 56
        }

        // Step 3: Defense-in-Depth Validation (Amount, Currency, Integration ID)
        if (!isRefunded && !isCapture && amountCents != payment.AmountMinorUnits) // 57
        {
            webhookRecord.ErrorMessage = $"AMOUNT MISMATCH: webhook={amountCents}, expected={payment.AmountMinorUnits}";
            _logger.LogCritical("SECURITY: {Msg}", webhookRecord.ErrorMessage); // 58
            await db.SaveChangesAsync(ct);
            return;                                                      // 59
        }

        if (!string.Equals(currency, payment.Currency, StringComparison.OrdinalIgnoreCase)) // 60
        {
            webhookRecord.ErrorMessage = $"CURRENCY MISMATCH: webhook={currency}, expected={payment.Currency}";
            await db.SaveChangesAsync(ct);
            return;                                                      // 61
        }

        // Step 4: Determine target state using our strict State Machine
        if (pending)                                                     // 62
        {
            webhookRecord.IsProcessed = true;
            webhookRecord.ProcessedAtUtc = DateTimeOffset.UtcNow;
            await db.SaveChangesAsync(ct);
            return;                                                      // 63 -> Still pending (e.g., Kiosk)
        }

        PaymentStatus targetStatus = (success, errorOccured, isVoided, isRefunded, isAuth) switch // 64
        {
            (_, _, true, _, _)          => PaymentStatus.Voided,
            (_, _, _, true, _)          => (payment.RefundedMinorUnits + amountCents >= payment.CapturedMinorUnits)
                                            ? PaymentStatus.Refunded
                                            : PaymentStatus.PartiallyRefunded,
            (true, false, false, false, true)  => PaymentStatus.Authorized,
            (true, false, false, false, false) => PaymentStatus.Succeeded,
            _                           => PaymentStatus.Failed
        };

        if (!payment.CanTransitionTo(targetStatus))                      // 65
        {
            _logger.LogWarning(
                "Ignored illegal state transition {From} -> {To} for Payment {Id}",
                payment.Status, targetStatus, payment.Id);               // 66
            webhookRecord.IsProcessed = true;
            webhookRecord.ProcessedAtUtc = DateTimeOffset.UtcNow;
            await db.SaveChangesAsync(ct);
            return;                                                      // 67
        }

        // Step 5: Apply transition + audit log in ONE atomic SQL transaction
        PaymentStatus previousStatus = payment.Status;                   // 68
        payment.Status = targetStatus;                                   // 69
        payment.PaymobTransactionId ??= paymobTxId;                      // 70
        payment.PaymobIntegrationId = integrationId;                     // 71
        payment.Is3DSecure = is3ds;                                      // 72
        payment.UpdatedAtUtc = DateTimeOffset.UtcNow;                    // 73

        if (targetStatus == PaymentStatus.Succeeded)                     // 74
        {
            payment.CapturedMinorUnits = amountCents;
            payment.Order.Status = OrderStatus.Paid;                     // 75
        }
        else if (targetStatus == PaymentStatus.Voided)                   // 76
        {
            payment.Order.Status = OrderStatus.Cancelled;
        }
        else if (targetStatus is PaymentStatus.PartiallyRefunded or PaymentStatus.Refunded) // 77
        {
            payment.RefundedMinorUnits += amountCents;
            payment.Order.Status = targetStatus == PaymentStatus.Refunded
                ? OrderStatus.Refunded
                : OrderStatus.PartiallyRefunded;
        }
        else if (targetStatus == PaymentStatus.Failed)                   // 78
        {
            payment.FailureReason = obj.TryGetProperty("data", out var d) &&
                d.TryGetProperty("message", out var msg) ? msg.GetString() : "Declined";
        }

        db.PaymentAuditLogs.Add(new PaymentAuditLog                      // 79
        {
            PaymentTransactionId = payment.Id,
            FromStatus = previousStatus,
            ToStatus = targetStatus,
            Trigger = $"PaymobWebhook:{dedupKey}",
            Notes = $"PaymobTxId={paymobTxId}, Amount={amountCents} {currency}"
        });

        webhookRecord.IsProcessed = true;                                // 80
        webhookRecord.ProcessedAtUtc = DateTimeOffset.UtcNow;            // 81
        await db.SaveChangesAsync(ct);                                   // 82 -> Single atomic commit!
    }
}
```

#### Line-by-Line Highlights
- **Lines 44–51:** Deduplication happens **atomically at SQL Server** via `ExternalEventKey` (`TX:214908371:SALE_OK`). Even if Paymob fires 5 identical callbacks simultaneously, only 1 succeeds in inserting `webhookRecord`; the other 4 exit gracefully on Line 51!
- **Lines 57–61:** Enforces Amount & Currency match before fulfilling! Notice `!isRefunded && !isCapture` on Line 57 — because a *partial* refund or *partial* capture legitimately has a smaller `amount_cents` than the original order total!
- **Lines 65–67:** Enforces `payment.CanTransitionTo(targetStatus)` so an out-of-order stale webhook can NEVER downgrade a `Succeeded` payment back to `Failed`!
- **Lines 68–82:** Updates `PaymentTransaction`, updates `Order.Status`, appends an immutable `PaymentAuditLog`, and marks `PaymentWebhookEvent.IsProcessed = true` inside **one single atomic `SaveChangesAsync()` transaction**!

---

### 9.7 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist

#### Common Mistakes in Chapter 9
1. **Storing payment fields directly on the `Orders` table (1-to-1)** → breaks the moment a user's first card declines and they retry with a second card! Always model `Order` **1-to-Many** `PaymentTransaction`.
2. **Using `if (!await db.Events.AnyAsync(...))` without a SQL `UNIQUE` index** → fails under parallel duplicate webhooks (classic check-then-act race condition).
3. **Allowing `DeleteBehavior.Cascade` from `Order` to `PaymentTransaction`** → accidental deletion wipes out your financial audit trail.
4. **Creating a standard non-filtered unique index on nullable `PaymobTransactionId`** → SQL Server throws a unique violation on the second `Pending` order because both have `NULL`! Always add `.HasFilter("[PaymobTransactionId] IS NOT NULL")`.

#### Self-Check Quiz
1. Why must `Order` and `PaymentTransaction` be a **1-to-Many** relationship instead of 1-to-1?
2. Why does a SQL `UNIQUE` constraint on `ExternalEventKey` beat an `if (!AnyAsync(...))` check for webhook deduplication?
3. What happens if an out-of-order `Failed` webhook arrives *after* a payment is already marked `Succeeded` in our code above?

<details><summary>Click to Reveal Answers</summary>

1. Because one customer Order often requires multiple payment attempts (e.g., Attempt 1 Visa declined → Attempt 2 Vodafone Cash succeeded). Each attempt needs its own `SpecialReference`, `PaymobOrderId`, and status audit trail.
2. `AnyAsync` followed by `Insert` has a race window where two concurrent HTTP requests both read `false` and both fulfill the order twice. A database `UNIQUE` constraint enforces mutual exclusion atomically inside the database engine.
3. `payment.CanTransitionTo(PaymentStatus.Failed)` returns **`false`** (because `(Succeeded, Failed)` is illegal), so the worker logs a warning, marks the webhook processed, and refuses to corrupt the paid order!

</details>

#### Chapter 9 Mastery Checklist
- [ ] I separate `Order` (1) from `PaymentTransaction` (Many) and never delete financial records.
- [ ] I enforce legal transitions via a finite state machine (`CanTransitionTo`).
- [ ] I use `IdempotencyKey` on checkout creation and `ExternalEventKey` unique index on webhooks.
- [ ] I use EF Core `RowVersion` optimistic concurrency tokens and filtered unique indexes on nullable transaction IDs.

---
# Part IV: Advanced Payment Operations & Enterprise Architecture

Accepting a customer's payment is only **half** of running a real commerce or SaaS platform. What happens when a customer cancels an order 10 minutes after paying? What happens when 1 of 3 items in a box is out of stock and you need to refund only 120 EGP out of 500 EGP? What happens if Paymob's webhook was dropped during a 30-second server restart? What happens when your SaaS needs monthly recurring subscriptions? And what happens when your CEO walks in and says *"We are launching in Europe next quarter — add Stripe alongside Paymob"*?

Part IV answers every single one of those senior engineering problems cleanly.

---

## Chapter 10: Post-Payment Operations — Capture, Void, Full/Partial Refunds & Transaction Inquiry

### 10.1 Auth-Only vs. Direct Sale (When and Why to Hold Funds First)

In a standard e-commerce store, you use **Direct Sale (Auth + Auto-Capture)** — funds are authorized and queued for settlement immediately. However, **Auth-Only** (configured via an Auth/Capture Integration ID on your Paymob Dashboard) is essential in industries where the *final amount* or *fulfillment confirmation* isn't known at checkout time:

- **Hotels & Car Rentals:** Hold `5,000 EGP` security deposit on check-in; release (Void) if no damage, or partially capture `800 EGP` for minibar charges.
- **Ridesharing / Food Delivery:** Hold `150 EGP` estimated fare; capture `135 EGP` once the trip ends.
- **Custom / High-Value Inventory:** Hold funds while warehouse verifies stock; capture only when the courier scans the package!

---

### 10.2 Implementing Full & Partial Capture (`POST /api/acceptance/capture`)

When your Paymob transaction is in `PaymentStatus.Authorized` (`is_auth: true, is_capture: false`), claim the held funds (full or partial — `amount_cents <= authorizedAmount`) by calling:

```http
POST https://accept.paymob.com/api/acceptance/capture HTTP/1.1
Authorization: Token egy_sk_test_YOUR_SECRET_KEY
Content-Type: application/json

{
  "transaction_id": 214908371,
  "amount_cents": 20000
}
```

- **Full Capture:** Pass the full authorized amount (`25000`).
- **Partial Capture:** Pass a lesser amount (`20000`) — the remaining `5000` hold automatically releases back to the customer's card!
- **Response:** Returns a **new capture transaction object** with `is_capture: true`, `has_parent_transaction: true`, `parent_transaction: 214908371`, and `success: true`.

---

### 10.3 Void vs. Refund: The Settlement Cutoff Window

Memorize this decision matrix — calling Refund when you should call Void (or vice versa) causes immediate gateway rejections:

| Dimension | **Void** (`POST /api/acceptance/void`) | **Refund** (`POST /api/acceptance/refund`) |
| --- | --- | --- |
| **When Allowed** | **Before** daily bank batch settlement (typically same business day before cutoff) OR on any uncaptured `Authorized` hold. | **After** the transaction has been captured/settled (days or weeks later). |
| **Partial Amount Supported?** | **No!** A Void always cancels **100%** of the transaction. | **Yes!** Supports **Full Refund** AND **Multiple Partial Refunds** up to `CapturedMinorUnits`. |
| **Customer Experience** | Pending hold vanishes cleanly (usually within minutes to 24h). | Refund credit posts in **3–14 business days** depending on issuing bank. |
| **Gateway Fees** | Usually **zero fee** / reversed cleanly. | Acquiring/gateway processing fees are often non-refundable. |

---

### 10.4 Implementing Void (`POST /api/acceptance/void`)

```http
POST https://accept.paymob.com/api/acceptance/void HTTP/1.1
Authorization: Token egy_sk_test_YOUR_SECRET_KEY
Content-Type: application/json

{
  "transaction_id": 214908371
}
```

Upon success, Paymob returns a void transaction (`is_voided: true`, `parent_transaction: 214908371`) and also fires a Transaction Processed Webhook with `is_voided: true`.

---

### 10.5 Implementing Full & Partial Refunds (`POST /api/acceptance/refund`) & Balance Invariants

```http
POST https://accept.paymob.com/api/acceptance/refund HTTP/1.1
Authorization: Token egy_sk_test_YOUR_SECRET_KEY
Content-Type: application/json

{
  "transaction_id": 214908371,
  "amount_cents": 10000
}
```

**CRITICAL INVARIANT (The Refund Ceiling Rule):**
Before calling Paymob's `/api/acceptance/refund`, **ALWAYS enforce this mathematical invariant locally in SQL Server**:

$$\text{requestedRefundMinorUnits} > 0 \quad \land \quad (\text{payment.RefundedMinorUnits} + \text{requestedRefundMinorUnits} \le \text{payment.CapturedMinorUnits})$$

If an admin accidentally clicks "Refund 150 EGP" twice on a 250 EGP order (`150 + 150 = 300 > 250`), your local invariant immediately rejects the second request with `400 Bad Request` *before* touching Paymob!

---

### 10.6 Transaction Inquiry & Automated Reconciliation Workers

**Why Webhooks Alone Are Never 100% Enough:**
Suppose your production server restarts for a Windows security patch, your DNS hiccups for 4 minutes, or a misconfigured firewall blocks Paymob's IP for 10 minutes. During that window, 3 customers paid successfully — Paymob's webhooks failed to deliver, and those 3 orders sit stuck in `PaymentStatus.Pending` in SQL Server!

**The Enterprise Safety Net: A Background Reconciliation Worker!**
Every **5 minutes**, a `.NET 10` `BackgroundService` (`PeriodicTimer`) queries SQL Server for any `PaymentTransaction` that:
- Has `Status == PaymentStatus.Pending`, AND
- Is older than **10 minutes** (giving normal webhooks plenty of time first) and younger than **48 hours** (older ones are marked `Expired`).

For each stale pending row, it calls Paymob's **Transaction Inquiry API** (`GET /api/acceptance/transactions/{transaction_id}` or order inquiry) to fetch Paymob's live authoritative status and reconcile the local state machine automatically!

---

### 10.7 Complete `PaymobOperationsService` & `PaymentReconciliationWorker` (Line by Line)

> **Reminder from Chapter 4:** Register `PaymobOperationsClient` with **ZERO automatic retries** on Capture, Void, and Refund (`MaxRetryAttempts = 0`) so a network timeout NEVER causes a duplicate refund!

```csharp
// File: src/ShopPay.Infrastructure/Payments/Paymob/Operations/PaymobOperationsService.cs
using System.Net.Http.Json;                                              // 1
using System.Text.Json;                                                  // 2
using Microsoft.EntityFrameworkCore;                                     // 3
using Microsoft.Extensions.Logging;                                      // 4
using ShopPay.Domain.Entities;                                           // 5
using ShopPay.Infrastructure.Payments.Paymob.Exceptions;                 // 6
using ShopPay.Infrastructure.Payments.Paymob.Serialization;              // 7
using ShopPay.Infrastructure.Persistence;                                // 8

namespace ShopPay.Infrastructure.Payments.Paymob.Operations;             // 9

public sealed class PaymobOperationsService                              // 10
{
    private readonly HttpClient _httpClient; // Registered with Authorization: Token <SecretKey> & NO blind retries! // 11
    private readonly ShopPayDbContext _db;                               // 12
    private readonly ILogger<PaymobOperationsService> _logger;           // 13

    public PaymobOperationsService(                                      // 14
        HttpClient httpClient,
        ShopPayDbContext db,
        ILogger<PaymobOperationsService> logger)
    {
        _httpClient = httpClient;
        _db = db;
        _logger = logger;
    }

    // 1. CAPTURE (Full or Partial)
    public async Task CaptureAsync(                                      // 15
        long localPaymentId, long amountMinorUnits, CancellationToken ct = default)
    {
        PaymentTransaction payment = await LoadPaymentAsync(localPaymentId, ct); // 16

        if (payment.Status != PaymentStatus.Authorized || payment.PaymobTransactionId is null) // 17
            throw new InvalidOperationException("Only Authorized payments with a PaymobTransactionId can be captured.");

        if (amountMinorUnits <= 0 || amountMinorUnits > payment.AmountMinorUnits) // 18
            throw new ArgumentOutOfRangeException(nameof(amountMinorUnits),
                "Capture amount must be > 0 and <= authorized amount.");

        const string endpoint = "api/acceptance/capture";                // 19
        var payload = new                                                // 20
        {
            transaction_id = payment.PaymobTransactionId.Value,          // 21
            amount_cents = amountMinorUnits                              // 22
        };

        using var resp = await _httpClient.PostAsJsonAsync(              // 23
            endpoint, payload, PaymobJsonOptions.Default, ct);
        await EnsureSuccessAsync(endpoint, resp, ct);                    // 24

        PaymentStatus prev = payment.Status;                             // 25
        payment.Status = PaymentStatus.Succeeded;                        // 26
        payment.CapturedMinorUnits = amountMinorUnits;                   // 27
        payment.Order.Status = OrderStatus.Paid;                         // 28
        payment.UpdatedAtUtc = DateTimeOffset.UtcNow;                    // 29

        _db.PaymentAuditLogs.Add(new PaymentAuditLog                     // 30
        {
            PaymentTransactionId = payment.Id,
            FromStatus = prev,
            ToStatus = payment.Status,
            Trigger = "AdminCaptureApi",
            Notes = $"Captured {amountMinorUnits} {payment.Currency}"
        });

        await _db.SaveChangesAsync(ct);                                  // 31
    }

    // 2. VOID (Before Settlement)
    public async Task VoidAsync(long localPaymentId, CancellationToken ct = default) // 32
    {
        PaymentTransaction payment = await LoadPaymentAsync(localPaymentId, ct); // 33

        if (!payment.CanTransitionTo(PaymentStatus.Voided) || payment.PaymobTransactionId is null) // 34
            throw new InvalidOperationException($"Payment in state {payment.Status} cannot be voided.");

        const string endpoint = "api/acceptance/void";                   // 35
        var payload = new { transaction_id = payment.PaymobTransactionId.Value }; // 36

        using var resp = await _httpClient.PostAsJsonAsync(              // 37
            endpoint, payload, PaymobJsonOptions.Default, ct);
        await EnsureSuccessAsync(endpoint, resp, ct);                    // 38

        PaymentStatus prev = payment.Status;                             // 39
        payment.Status = PaymentStatus.Voided;                           // 40
        payment.Order.Status = OrderStatus.Cancelled;                    // 41
        payment.UpdatedAtUtc = DateTimeOffset.UtcNow;

        _db.PaymentAuditLogs.Add(new PaymentAuditLog
        {
            PaymentTransactionId = payment.Id,
            FromStatus = prev,
            ToStatus = PaymentStatus.Voided,
            Trigger = "AdminVoidApi"
        });

        await _db.SaveChangesAsync(ct);                                  // 42
    }

    // 3. REFUND (Full or Partial)
    public async Task RefundAsync(                                       // 43
        long localPaymentId, long refundAmountMinorUnits, CancellationToken ct = default)
    {
        PaymentTransaction payment = await LoadPaymentAsync(localPaymentId, ct); // 44

        if (payment.Status is not (PaymentStatus.Succeeded or PaymentStatus.PartiallyRefunded) ||
            payment.PaymobTransactionId is null)                         // 45
        {
            throw new InvalidOperationException($"Payment in state {payment.Status} cannot be refunded.");
        }

        long refundableRemaining = payment.CapturedMinorUnits - payment.RefundedMinorUnits; // 46
        if (refundAmountMinorUnits <= 0 || refundAmountMinorUnits > refundableRemaining) // 47
        {
            throw new ArgumentOutOfRangeException(nameof(refundAmountMinorUnits),
                $"Refund {refundAmountMinorUnits} exceeds remaining refundable balance {refundableRemaining}.");
        }

        const string endpoint = "api/acceptance/refund";                 // 48
        var payload = new                                                // 49
        {
            transaction_id = payment.PaymobTransactionId.Value,          // 50
            amount_cents = refundAmountMinorUnits                        // 51
        };

        using var resp = await _httpClient.PostAsJsonAsync(              // 52
            endpoint, payload, PaymobJsonOptions.Default, ct);
        await EnsureSuccessAsync(endpoint, resp, ct);                    // 53

        PaymentStatus prev = payment.Status;                             // 54
        payment.RefundedMinorUnits += refundAmountMinorUnits;            // 55
        bool isFullRefund = payment.RefundedMinorUnits >= payment.CapturedMinorUnits; // 56

        payment.Status = isFullRefund ? PaymentStatus.Refunded : PaymentStatus.PartiallyRefunded; // 57
        payment.Order.Status = isFullRefund ? OrderStatus.Refunded : OrderStatus.PartiallyRefunded; // 58
        payment.UpdatedAtUtc = DateTimeOffset.UtcNow;

        _db.PaymentAuditLogs.Add(new PaymentAuditLog
        {
            PaymentTransactionId = payment.Id,
            FromStatus = prev,
            ToStatus = payment.Status,
            Trigger = "AdminRefundApi",
            Notes = $"Refunded {refundAmountMinorUnits} (Total refunded: {payment.RefundedMinorUnits}/{payment.CapturedMinorUnits})"
        });

        await _db.SaveChangesAsync(ct);                                  // 59
        _logger.LogInformation("Refunded {Amount} {Currency} for Payment {Id}",
            refundAmountMinorUnits, payment.Currency, payment.Id);       // 60
    }

    // 4. TRANSACTION INQUIRY (Read-only)
    public async Task<JsonDocument> GetTransactionByIdAsync(             // 61
        long paymobTransactionId, CancellationToken ct = default)
    {
        string endpoint = $"api/acceptance/transactions/{paymobTransactionId}"; // 62
        using var resp = await _httpClient.GetAsync(endpoint, ct);       // 63
        await EnsureSuccessAsync(endpoint, resp, ct);                    // 64
        return await JsonDocument.ParseAsync(
            await resp.Content.ReadAsStreamAsync(ct), cancellationToken: ct); // 65
    }

    private async Task<PaymentTransaction> LoadPaymentAsync(long id, CancellationToken ct) // 66
        => await _db.PaymentTransactions
            .Include(p => p.Order)
            .FirstOrDefaultAsync(p => p.Id == id, ct)
            ?? throw new KeyNotFoundException($"PaymentTransaction {id} not found.");

    private static async Task EnsureSuccessAsync(
        string endpoint, HttpResponseMessage resp, CancellationToken ct)
    {
        if (resp.IsSuccessStatusCode) return;
        string body = await resp.Content.ReadAsStringAsync(ct);
        throw new PaymobApiException(endpoint, resp.StatusCode, body);
    }
}
```

#### Automated `PaymentReconciliationWorker` (`PeriodicTimer` — Modern .NET Pattern)

```csharp
// File: src/ShopPay.Infrastructure/Payments/Paymob/Operations/PaymentReconciliationWorker.cs
using Microsoft.EntityFrameworkCore;                                     // 1
using Microsoft.Extensions.DependencyInjection;                          // 2
using Microsoft.Extensions.Hosting;                                      // 3
using Microsoft.Extensions.Logging;                                      // 4
using ShopPay.Domain.Entities;                                           // 5
using ShopPay.Infrastructure.Persistence;                                // 6

namespace ShopPay.Infrastructure.Payments.Paymob.Operations;             // 7

public sealed class PaymentReconciliationWorker : BackgroundService      // 8
{
    private readonly IServiceScopeFactory _scopeFactory;                 // 9
    private readonly ILogger<PaymentReconciliationWorker> _logger;       // 10

    public PaymentReconciliationWorker(
        IServiceScopeFactory scopeFactory,
        ILogger<PaymentReconciliationWorker> logger)
    {
        _scopeFactory = scopeFactory;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken) // 11
    {
        using var timer = new PeriodicTimer(TimeSpan.FromMinutes(5));    // 12

        while (await timer.WaitForNextTickAsync(stoppingToken))          // 13
        {
            try                                                          // 14
            {
                await ReconcileStalePendingPaymentsAsync(stoppingToken); // 15
            }
            catch (Exception ex) when (ex is not OperationCanceledException) // 16
            {
                _logger.LogError(ex, "Error during Paymob reconciliation sweep."); // 17
            }
        }
    }

    private async Task ReconcileStalePendingPaymentsAsync(CancellationToken ct) // 18
    {
        using IServiceScope scope = _scopeFactory.CreateScope();         // 19
        var db = scope.ServiceProvider.GetRequiredService<ShopPayDbContext>(); // 20
        var ops = scope.ServiceProvider.GetRequiredService<PaymobOperationsService>(); // 21

        DateTimeOffset now = DateTimeOffset.UtcNow;                      // 22
        DateTimeOffset staleCutoff = now.AddMinutes(-10);                // 23
        DateTimeOffset expiryCutoff = now.AddHours(-48);                 // 24

        List<PaymentTransaction> stale = await db.PaymentTransactions    // 25
            .Include(p => p.Order)
            .Where(p => p.Status == PaymentStatus.Pending && p.CreatedAtUtc <= staleCutoff)
            .OrderBy(p => p.CreatedAtUtc)
            .Take(50) // Bounded batch size!                             // 26
            .ToListAsync(ct);

        foreach (PaymentTransaction payment in stale)                    // 27
        {
            if (payment.CreatedAtUtc <= expiryCutoff && payment.PaymobTransactionId is null) // 28
            {
                payment.Status = PaymentStatus.Expired;                  // 29
                payment.UpdatedAtUtc = now;
                db.PaymentAuditLogs.Add(new PaymentAuditLog
                {
                    PaymentTransactionId = payment.Id,
                    FromStatus = PaymentStatus.Pending,
                    ToStatus = PaymentStatus.Expired,
                    Trigger = "ReconciliationExpiry"
                });
                continue;                                                // 30
            }

            if (payment.PaymobTransactionId is null) continue;           // 31

            using var doc = await ops.GetTransactionByIdAsync(           // 32
                payment.PaymobTransactionId.Value, ct);
            var root = doc.RootElement;                                  // 33

            bool pending = root.GetProperty("pending").GetBoolean();     // 34
            bool success = root.GetProperty("success").GetBoolean();     // 35
            bool isVoided = root.GetProperty("is_voided").GetBoolean();  // 36
            if (pending) continue;                                       // 37

            PaymentStatus target = isVoided ? PaymentStatus.Voided       // 38
                : success ? PaymentStatus.Succeeded : PaymentStatus.Failed;

            if (!payment.CanTransitionTo(target)) continue;              // 39

            payment.Status = target;                                     // 40
            payment.UpdatedAtUtc = now;
            if (target == PaymentStatus.Succeeded)
            {
                payment.CapturedMinorUnits = root.GetProperty("amount_cents").GetInt64();
                payment.Order.Status = OrderStatus.Paid;
            }
            db.PaymentAuditLogs.Add(new PaymentAuditLog
            {
                PaymentTransactionId = payment.Id,
                FromStatus = PaymentStatus.Pending,
                ToStatus = target,
                Trigger = "ReconciliationInquiry"
            });
        }

        await db.SaveChangesAsync(ct);                                   // 41
    }
}
```

---

### 10.8 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist

#### Common Mistakes in Chapter 10
1. **Calling Refund when the transaction is still unsettled on the same day** → gateway error; offer Void pre-settlement and Refund post-settlement (or implement smart fallback: try Void first if same-day full cancellation, otherwise Refund).
2. **Allowing unbounded partial refunds without checking `RefundedMinorUnits + requested <= CapturedMinorUnits`** → double-refunding more than the customer paid!
3. **Never reconciling stale `Pending` payments** → customers whose webhooks were lost during a server deploy remain permanently stuck in `Pending` until angry support tickets arrive.

#### Self-Check Quiz
1. Can you perform a **partial Void** in Paymob?
2. Why does `PaymentReconciliationWorker` wait until a `Pending` payment is at least **10 minutes old** before polling Paymob's Inquiry API?
3. Why did we cap the reconciliation query with `.Take(50)`?

<details><summary>Click to Reveal Answers</summary>

1. **No.** Void cancels 100% of an unsettled transaction. For partial cancellations after capture/settlement, you must use **Partial Refund** (or Partial Capture on an Auth-Only hold).
2. Because normal customers take 1–5 minutes to enter their card and bank 3DS2 OTP; polling too early wastes API calls and races against legitimate live webhooks.
3. Bounding batch size prevents a sudden spike of abandoned checkouts from exhausting memory, SQL connections, or Paymob API rate limits in a single sweep.

</details>

#### Chapter 10 Mastery Checklist
- [ ] I know when to use Auth+Capture vs. Direct Sale, and Void vs. Full/Partial Refund.
- [ ] I enforce the Refund Ceiling Invariant locally before calling Paymob.
- [ ] I run a bounded `PeriodicTimer` reconciliation worker to heal any missed webhooks automatically.

---

## Chapter 11: Saved Cards (Tokenization), MOTO & Recurring Subscriptions

### 11.1 How Card-on-File Works Without Entering PCI-DSS Scope

Every SaaS app (Netflix, Spotify, Notion) and delivery app (Talabat, Breadfast) lets customers check **"Save my card for future purchases"** and later pay with **1 click** — or get billed automatically every month on the 1st.

How do they do this **without storing raw 16-digit card numbers**? **Paymob Card Tokenization!**

```mermaid
sequenceDiagram
    autonumber
    actor User as Customer
    participant App as ShopPay (.NET 10)
    participant Paymob as Paymob Vault (PCI-DSS Level 1)
    participant DB as SQL Server

    User->>Paymob: First purchase (checks "Save Card" on Checkout + completes 3DS2)
    Paymob->>Paymob: Stores real PAN in encrypted HSM vault -> generates opaque token "50c045bd..."
    par Transaction Webhook + Token Webhook
        Paymob->>App: POST Webhook type="TRANSACTION" (Order Paid)
    and
        Paymob->>App: POST Webhook type="TOKEN" { token, masked_pan: "xxxx-xxxx-xxxx-2346", card_subtype: "MasterCard", email }
        App->>App: Verify 8-Field HMAC-SHA512!
        App->>DB: Save SavedPaymentMethod (CustomerId, CardToken, MaskedPan, CardSubtype)
    end

    Note over User,Paymob: 30 Days Later (Monthly Renewal — MIT via MOTO)
    App->>Paymob: Create Intention/PaymentKey using MOTO Integration ID
    App->>Paymob: POST /api/acceptance/payments/pay { source: { identifier: "50c045bd...", subtype: "Token" }, payment_token }
    Paymob-->>App: 200 OK (Charged silently without user browser!)
```

Even if someone dumps your entire SQL Server database, `SavedPaymentMethod` holds **only**:
- `CardToken`: `"50c045bd5330aa3d666d..."` (useless without your Paymob Secret Key!)
- `MaskedPan`: `"xxxx-xxxx-xxxx-2346"` (last 4 digits for UI display!)
- `CardSubtype`: `"MasterCard"` / `"Visa"` / `"Meeza"`

**Zero PAN. Zero CVV. You remain 100% in PCI-DSS SAQ-A!**

---

### 11.2 Handling the `TOKEN` Callback & Storing `SavedPaymentMethod` Safely

When a customer saves their card during checkout, Paymob fires a `POST` webhook with `"type": "TOKEN"` and `?hmac=...`:

```json
{
  "type": "TOKEN",
  "obj": {
    "id": 17233884,
    "token": "50c045bd5330aa3d666d72830d4bcf0e60e10902df9fb2340af978bbf",
    "masked_pan": "xxxx-xxxx-xxxx-2346",
    "merchant_id": 192837,
    "card_subtype": "MasterCard",
    "created_at": "2026-12-06T11:31:15.102938",
    "email": "aziz@example.com",
    "order_id": "593881581",
    "user_added": false
  }
}
```

Remember Chapter 8.4: `PaymobWebhookController` already verifies this webhook using **`_hmacValidator.VerifyTokenCallback(...)`** (the exact 8 alphabetical fields: `card_subtype`, `created_at`, `email`, `id`, `masked_pan`, `merchant_id`, `order_id`, `token`)!

Inside your worker, map `obj.order_id` back to your `PaymentTransaction.PaymobOrderId` → `Order.CustomerId` (safer than matching purely by `email`, because users can edit emails or mistype them at checkout!), then upsert `SavedPaymentMethod`!

---

### 11.3 Querying Saved Tokens (`POST /api/acceptance/order_card_tokens`)

If you ever miss a `TOKEN` callback, Paymob also provides an inquiry endpoint to retrieve saved card tokens linked to an order:

```http
POST https://accept.paymob.com/api/acceptance/order_card_tokens HTTP/1.1
Content-Type: application/json

{
  "auth_token": "<STEP_1_AUTH_TOKEN>",
  "order_id": 593881581
}
```

---

### 11.4 Charging a Saved Card: CIT vs. MIT & MOTO Integration

There are **two distinct legal & technical modes** for charging a saved card token:

| Mode | Full Name | Customer Present? | Paymob Integration Needed | 3DS2 / CVV Required? |
| --- | --- | --- | --- | --- |
| **CIT** | **Customer-Initiated Transaction** (One-Click Checkout) | **Yes** (actively clicking "Pay with saved Visa •••• 2346") | Standard Online Card Integration ID | Usually requires CVV or 3DS2 challenge depending on bank rules. |
| **MIT** | **Merchant-Initiated Transaction** (Automated Subscription Renewal / Usage Billing) | **No** (customer is asleep at 3 AM on billing day) | **MOTO Integration ID** (must be explicitly requested & approved by Paymob Risk/Compliance team!) | **No interactive 3DS browser flow** — executes headless server-to-server! |

> **IMPORTANT BUSINESS NOTE:** You **cannot** just turn on MOTO in Test Mode and expect it in Live Mode without approval! Because MOTO bypasses interactive 3DS2 OTP, Paymob's Risk & Compliance team requires merchants to formally enable a **MOTO Integration ID** on their live account (typically with Terms of Service disclosing recurring billing and an easy customer cancellation flow).

---

### 11.5 Designing a Recurring Subscription Billing & Dunning Engine in .NET 10

Real subscriptions fail ~8–15% of the time on renewal day (insufficient balance, expired card, temporary bank limit). Never cancel a paying customer on the first failed renewal! Implement a **Dunning Schedule**:

1. **Billing Day (Attempt 1):** Charge saved token via MOTO.
   - If `Succeeded` → extend `CurrentPeriodEndUtc` by 1 month, send receipt email.
   - If `Failed` → move subscription to **`PastDue`**, schedule `NextRetryAtUtc = +2 days`, email customer *"Payment failed — please update your card or top up."*
2. **Day +2 (Attempt 2) & Day +5 (Attempt 3):** Retry charge.
3. **Day +7 (Grace Period Exhausted):** Move subscription to **`Suspended / Unpaid`** and downgrade access cleanly.
4. **Proactive Expiry Alert:** 15 days before a saved card expires, email the customer a link to update their card via Unified Checkout!

---

### 11.6 Complete Tokenization & MOTO Charging Implementation (Line by Line)

```csharp
// File: src/ShopPay.Domain/Entities/SavedPaymentMethod.cs
namespace ShopPay.Domain.Entities;                                       // 1

public sealed class SavedPaymentMethod                                   // 2
{
    public long Id { get; set; }                                         // 3
    public required string CustomerId { get; set; }                      // 4
    public string Provider { get; set; } = "Paymob";                     // 5
    public required string CardToken { get; set; }                       // 6 -> Unique per customer!
    public required string MaskedPan { get; set; }                       // 7 -> "xxxx-xxxx-xxxx-2346"
    public required string CardSubtype { get; set; }                     // 8 -> "MasterCard" / "Visa"
    public long SourcePaymobOrderId { get; set; }                        // 9
    public bool IsDefault { get; set; }                                  // 10
    public bool IsActive { get; set; } = true;                           // 11
    public DateTimeOffset CreatedAtUtc { get; set; } = DateTimeOffset.UtcNow; // 12
}
```

And the **MOTO Saved-Card Charger** (`PayWithSavedTokenAsync`):

```csharp
// File: src/ShopPay.Infrastructure/Payments/Paymob/Operations/PaymobMotoService.cs
using System.Net.Http.Json;                                              // 1
using System.Text.Json;                                                  // 2
using Microsoft.Extensions.Options;                                      // 3
using ShopPay.Infrastructure.Payments.Paymob.Configuration;              // 4
using ShopPay.Infrastructure.Payments.Paymob.Exceptions;                 // 5
using ShopPay.Infrastructure.Payments.Paymob.Http;                       // 6
using ShopPay.Infrastructure.Payments.Paymob.Serialization;              // 7

namespace ShopPay.Infrastructure.Payments.Paymob.Operations;             // 8

public sealed record MotoChargeResult(                                   // 9
    long PaymobTransactionId,
    bool Success,
    bool Pending,
    string Message);

public sealed class PaymobMotoService                                    // 10
{
    private readonly PaymobClassicClient _classicClient;                 // 11
    private readonly HttpClient _mutationHttpClient; // Zero auto-retries! // 12
    private readonly PaymobSettings _settings;                           // 13

    public PaymobMotoService(                                            // 14
        PaymobClassicClient classicClient,
        HttpClient mutationHttpClient,
        IOptions<PaymobSettings> options)
    {
        _classicClient = classicClient;
        _mutationHttpClient = mutationHttpClient;
        _settings = options.Value;
    }

    public async Task<MotoChargeResult> ChargeSavedCardAsync(            // 15
        string cardToken,                                                // 16
        long amountMinorUnits,                                           // 17
        string currency,                                                 // 18
        string uniqueAttemptRef,                                         // 19
        ClassicBillingData billing,                                      // 20
        CancellationToken ct = default)                                  // 21
    {
        if (_settings.MotoIntegrationId <= 0)                            // 22
            throw new InvalidOperationException("Paymob:MotoIntegrationId is not configured.");

        // Steps 1-3: Obtain payment key tied specifically to MOTO Integration ID
        string authToken = await _classicClient.GetAuthTokenAsync(ct);   // 23
        long paymobOrderId = await _classicClient.RegisterOrderAsync(    // 24
            authToken, amountMinorUnits, currency, uniqueAttemptRef, ct);
        string paymentKey = await _classicClient.RequestPaymentKeyAsync( // 25
            authToken, paymobOrderId, amountMinorUnits, currency,
            _settings.MotoIntegrationId, billing, ct);

        // Step 4: Headless server-to-server charge using saved card token
        const string endpoint = "api/acceptance/payments/pay";           // 26
        var payload = new                                                // 27
        {
            source = new                                                 // 28
            {
                identifier = cardToken,                                  // 29
                subtype = "Token"                                        // 30 -> Exact casing!
            },
            payment_token = paymentKey                                   // 31
        };

        using var resp = await _mutationHttpClient.PostAsJsonAsync(      // 32
            endpoint, payload, PaymobJsonOptions.Default, ct);

        if (!resp.IsSuccessStatusCode)                                   // 33
        {
            string body = await resp.Content.ReadAsStringAsync(ct);
            throw new PaymobApiException(endpoint, resp.StatusCode, body);
        }

        using var doc = await JsonDocument.ParseAsync(                   // 34
            await resp.Content.ReadAsStreamAsync(ct), cancellationToken: ct);
        JsonElement root = doc.RootElement;                              // 35

        long txId = root.GetProperty("id").GetInt64();                   // 36
        bool success = root.GetProperty("success").GetBoolean();         // 37
        bool pending = root.GetProperty("pending").GetBoolean();         // 38
        string message = root.TryGetProperty("data", out var data) &&    // 39
                         data.TryGetProperty("message", out var msg)
            ? msg.GetString() ?? string.Empty
            : string.Empty;

        return new MotoChargeResult(txId, success, pending, message);    // 40
    }
}
```

- **Line 12 (`_mutationHttpClient`):** Uses our **zero-auto-retry** HTTP client so a timeout on `POST api/acceptance/payments/pay` NEVER double-charges a subscriber!
- **Lines 28–30:** `subtype = "Token"` + `identifier = cardToken` tells Paymob to resolve the card from its PCI-DSS HSM vault and charge it directly against `_settings.MotoIntegrationId`.

---

### 11.7 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist

#### Common Mistakes in Chapter 11
1. **Using a regular 3DS Card Integration ID for background recurring billing** → fails because background jobs have no browser to solve a 3DS2 SMS OTP challenge! You MUST use an approved **MOTO Integration ID**.
2. **Matching `TOKEN` callbacks purely by `obj.email`** → fails when a user changes their email or checks out as a guest. Always join via `obj.order_id` → `PaymentTransaction.PaymobOrderId` → `Order.CustomerId`!
3. **Retrying a failed MOTO charge 10 times in a tight `for` loop** → card networks (Visa/Mastercard) penalize excessive retry spam with **excessive-retry fines** and hard-block your merchant ID! Use spaced Dunning intervals (Day +2, Day +5).

#### Self-Check Quiz
1. What is the difference between **CIT** and **MIT** when charging a saved card token?
2. Why does storing `SavedPaymentMethod.CardToken` and `MaskedPan` keep your .NET app in PCI-DSS SAQ-A?

<details><summary>Click to Reveal Answers</summary>

1. **CIT (Customer-Initiated Transaction)** happens while the customer is actively present at checkout (e.g., 1-click buy, may trigger CVV/3DS). **MIT (Merchant-Initiated Transaction)** happens offline on a schedule (recurring subscriptions) using an approved **MOTO** integration.
2. Because `CardToken` is an opaque merchant-scoped surrogate token and `MaskedPan` reveals only the last 4 digits — neither is a real PAN or CVV, so cardholder data never enters your server or database.

</details>

#### Chapter 11 Mastery Checklist
- [ ] I verify incoming `TOKEN` webhooks with the 8-field HMAC-SHA512 spec and persist only `CardToken`, `MaskedPan`, and `CardSubtype`.
- [ ] I understand CIT vs. MIT, why recurring billing requires a MOTO Integration ID, and how to design spaced Dunning retries.

---

## Chapter 12: Clean Architecture & Multi-Gateway Abstraction (Paymob, Stripe, Fawry, Tap)

### 12.1 Why Hard-Coding Paymob Inside Controllers Traps Your Business

Look at what happens in real companies:
- **Month 1:** You launch in Egypt with **Paymob** (EGP Cards + Vodafone Cash).
- **Month 8:** Your Egyptian customers ask for **Fawry Pay** reference codes too.
- **Month 14:** You expand to Saudi Arabia & UAE (Paymob KSA/UAE or **Tap / Moyasar**), plus international USD customers using **Stripe**.

If your `CheckoutController` and `OrderService` directly inject `PaymobIntentionClient`, reference `PaymobBillingData`, and inspect `obj.amount_cents`, adding Stripe requires tearing apart **every single controller, service, and unit test in your codebase!**

Instead, apply the **Dependency Inversion Principle (DIP)** + **Strategy Pattern** + **.NET 8–10 Keyed Dependency Injection (`AddKeyedScoped`)**:
- `ShopPay.Application` defines ONE clean, provider-agnostic **`IPaymentGateway`** contract.
- `PaymobPaymentGateway`, `StripePaymentGateway`, and `FawryPaymentGateway` live in `ShopPay.Infrastructure` and translate canonical domain models into provider-specific HTTP calls!

```mermaid
flowchart TB
    subgraph Web["ShopPay.Web (API & MVC)"]
        CC["CheckoutController"]
        WC["UniversalWebhookController<br/>POST /api/webhooks/payments/{provider}"]
    end
    subgraph App["ShopPay.Application (Zero Paymob References!)"]
        R["IPaymentGatewayRouter"]
        IG["IPaymentGateway"]
    end
    subgraph Infra["ShopPay.Infrastructure"]
        PG["PaymobPaymentGateway<br/>Key: 'paymob'"]
        SG["StripePaymentGateway<br/>Key: 'stripe'"]
        FG["FawryPaymentGateway<br/>Key: 'fawry'"]
    end

    CC --> R
    WC --> R
    R -->|Keyed DI Lookup| PG
    R -->|Keyed DI Lookup| SG
    R -->|Keyed DI Lookup| FG
    PG -. implements .-> IG
    SG -. implements .-> IG
    FG -. implements .-> IG
```

---

### 12.2 Designing a Gateway-Agnostic `IPaymentGateway` Contract & Canonical Models

```csharp
// File: src/ShopPay.Application/Payments/Abstractions/IPaymentGateway.cs
using ShopPay.Domain.ValueObjects;                                       // 1

namespace ShopPay.Application.Payments.Abstractions;                     // 2

public sealed record CheckoutInitiationRequest(                          // 3
    long OrderId,
    string SpecialReference,
    Money Amount,
    string CustomerFirstName,
    string CustomerLastName,
    string CustomerEmail,
    string CustomerPhone,
    IReadOnlyList<string> PreferredMethods);                             // e.g. ["card", "wallet"]

public sealed record CheckoutInitiationResult(                           // 4
    string Provider,
    string ExternalSessionId,
    long? ExternalOrderId,
    string RedirectOrCheckoutUrl);

public sealed record RefundRequest(                                      // 5
    string ExternalTransactionId,
    Money Amount,
    string Reason);

public sealed record GatewayWebhookVerificationResult(                   // 6
    bool IsAuthentic,
    string EventType,
    string ExternalEventKey,
    string? FailureReason = null);

public interface IPaymentGateway                                         // 7
{
    string ProviderKey { get; }                                          // 8 -> "paymob", "stripe", "fawry"

    Task<CheckoutInitiationResult> InitiateCheckoutAsync(                // 9
        CheckoutInitiationRequest request,
        CancellationToken ct = default);

    Task RefundAsync(                                                    // 10
        RefundRequest request,
        CancellationToken ct = default);

    Task VoidAsync(                                                      // 11
        string externalTransactionId,
        CancellationToken ct = default);

    GatewayWebhookVerificationResult VerifyWebhook(                      // 12
        string rawBody,
        IReadOnlyDictionary<string, string> headers,
        IReadOnlyDictionary<string, string> queryParams);
}
```

Notice **zero Paymob-specific types** anywhere in `ShopPay.Application`! `Money`, `CheckoutInitiationRequest`, `RefundRequest`, and `GatewayWebhookVerificationResult` work identically for Paymob, Stripe, Fawry, Tap, and Moyasar!

---

### 12.3 Strategy + Keyed Dependency Injection (`AddKeyedScoped`) for Multi-Provider Routing

Introduced in .NET 8 and refined through .NET 10, **Keyed Services** make multi-gateway routing effortless — no ugly `IEnumerable<IPaymentGateway>` loops or manual `switch` factories!

```csharp
// File: src/ShopPay.Application/Payments/Routing/PaymentGatewayRouter.cs
using Microsoft.Extensions.DependencyInjection;                          // 1
using ShopPay.Application.Payments.Abstractions;                         // 2

namespace ShopPay.Application.Payments.Routing;                          // 3

public interface IPaymentGatewayRouter                                   // 4
{
    IPaymentGateway ResolveByKey(string providerKey);                    // 5
    IPaymentGateway SelectForCurrency(string currency);                  // 6
}

public sealed class PaymentGatewayRouter : IPaymentGatewayRouter         // 7
{
    private readonly IServiceProvider _serviceProvider;                  // 8

    public PaymentGatewayRouter(IServiceProvider serviceProvider)        // 9
        => _serviceProvider = serviceProvider;

    public IPaymentGateway ResolveByKey(string providerKey)              // 10
    {
        string normalized = providerKey.Trim().ToLowerInvariant();       // 11
        return _serviceProvider.GetKeyedService<IPaymentGateway>(normalized) // 12
            ?? throw new NotSupportedException(                          // 13
                $"Payment provider '{providerKey}' is not registered.");
    }

    public IPaymentGateway SelectForCurrency(string currency)            // 14
    {
        string key = currency.ToUpperInvariant() switch                  // 15
        {
            "EGP" or "SAR" or "AED" or "OMR" => "paymob",                // 16 -> MENA currencies -> Paymob!
            "USD" or "EUR" or "GBP"          => "stripe",                // 17 -> Global currencies -> Stripe!
            _ => "paymob"                                                // 18
        };
        return ResolveByKey(key);                                        // 19
    }
}
```

And in DI registration (`Program.cs` / `DependencyInjection.cs`):

```csharp
services.AddKeyedScoped<IPaymentGateway, PaymobPaymentGateway>("paymob"); // 1
services.AddKeyedScoped<IPaymentGateway, StripePaymentGateway>("stripe"); // 2 (plug in later!)
services.AddScoped<IPaymentGatewayRouter, PaymentGatewayRouter>();        // 3
```

---

### 12.4 Clean Architecture Folder Layout & Dependency Rule

```text
ShopPay/
├── src/
│   ├── ShopPay.Domain/                    # ZERO external NuGet dependencies!
│   │   ├── ValueObjects/Money.cs
│   │   └── Entities/{Order, PaymentTransaction, PaymentWebhookEvent, SavedPaymentMethod, PaymentAuditLog}.cs
│   ├── ShopPay.Application/               # References ONLY Domain!
│   │   └── Payments/
│   │       ├── Abstractions/IPaymentGateway.cs
│   │       ├── Routing/PaymentGatewayRouter.cs
│   │       └── Services/CheckoutOrchestrator.cs
│   ├── ShopPay.Infrastructure/            # References Application + EF Core + Paymob HTTP!
│   │   ├── Persistence/ShopPayDbContext.cs
│   │   └── Payments/Paymob/
│   │       ├── Configuration/PaymobSettings.cs
│   │       ├── Http/{PaymobLoggingHandler, PaymobIntentionClient, PaymobClassicClient}.cs
│   │       ├── Security/PaymobHmacValidator.cs
│   │       ├── Operations/{PaymobOperationsService, PaymobMotoService, PaymentReconciliationWorker}.cs
│   │       ├── Webhooks/{PaymobWebhookQueue, PaymobWebhookProcessorWorker}.cs
│   │       └── PaymobPaymentGateway.cs    # Adapter implementing IPaymentGateway!
│   └── ShopPay.Web/                       # Composition Root (MVC + Web API + Program.cs)
└── tests/
    └── ShopPay.Tests/                     # xUnit Unit + Integration Tests
```

---

### 12.5 Unified Webhook Routing (`POST /api/webhooks/payments/{provider}`)

With `IPaymentGatewayRouter`, one unified endpoint dispatches webhooks for **every** payment gateway cleanly:
- Paymob posts to: `POST /api/webhooks/payments/paymob?hmac=...`
- Stripe posts to: `POST /api/webhooks/payments/stripe` (verified via `Stripe-Signature` header)
- Fawry posts to: `POST /api/webhooks/payments/fawry` (verified via SHA-256 signature)

Each adapter's `VerifyWebhook(rawBody, headers, queryParams)` speaks its own provider's cryptographic dialect while exposing a uniform `GatewayWebhookVerificationResult` to your Application layer!

---

### 12.6 Complete `PaymobPaymentGateway` Adapter (Line by Line)

```csharp
// File: src/ShopPay.Infrastructure/Payments/Paymob/PaymobPaymentGateway.cs
using System.Text.Json;                                                  // 1
using Microsoft.Extensions.Options;                                      // 2
using ShopPay.Application.Payments.Abstractions;                         // 3
using ShopPay.Infrastructure.Payments.Paymob.Configuration;              // 4
using ShopPay.Infrastructure.Payments.Paymob.Http;                       // 5
using ShopPay.Infrastructure.Payments.Paymob.Models;                     // 6
using ShopPay.Infrastructure.Payments.Paymob.Security;                   // 7

namespace ShopPay.Infrastructure.Payments.Paymob;                        // 8

public sealed class PaymobPaymentGateway : IPaymentGateway               // 9
{
    private readonly PaymobIntentionClient _intentionClient;             // 10
    private readonly IPaymobHmacValidator _hmacValidator;                // 11
    private readonly PaymobSettings _settings;                           // 12

    public string ProviderKey => "paymob";                               // 13

    public PaymobPaymentGateway(                                         // 14
        PaymobIntentionClient intentionClient,
        IPaymobHmacValidator hmacValidator,
        IOptions<PaymobSettings> options)
    {
        _intentionClient = intentionClient;
        _hmacValidator = hmacValidator;
        _settings = options.Value;
    }

    public async Task<CheckoutInitiationResult> InitiateCheckoutAsync(   // 15
        CheckoutInitiationRequest request,
        CancellationToken ct = default)
    {
        List<int> methodIds = MapIntegrationIds(request.PreferredMethods); // 16

        var intentionReq = new PaymobCreateIntentionRequest              // 17
        {
            Amount = request.Amount.MinorUnits,
            Currency = request.Amount.Currency,
            PaymentMethods = methodIds,
            SpecialReference = request.SpecialReference,
            Expiration = _settings.ExpirationSeconds,
            NotificationUrl = _settings.NotificationUrl,
            RedirectionUrl = _settings.RedirectionUrl,
            Items =
            [
                new PaymobIntentionItem
                {
                    Name = $"Order #{request.OrderId}",
                    Description = "ShopPay Order",
                    Amount = request.Amount.MinorUnits,
                    Quantity = 1
                }
            ],
            BillingData = new PaymobBillingData
            {
                FirstName = request.CustomerFirstName,
                LastName = request.CustomerLastName,
                Email = request.CustomerEmail,
                PhoneNumber = request.CustomerPhone
            }
        };

        var (resp, checkoutUrl) = await _intentionClient                 // 18
            .CreateIntentionAsync(intentionReq, ct);

        return new CheckoutInitiationResult(                             // 19
            Provider: ProviderKey,
            ExternalSessionId: resp.Id,
            ExternalOrderId: resp.IntentionOrderId,
            RedirectOrCheckoutUrl: checkoutUrl);
    }

    public GatewayWebhookVerificationResult VerifyWebhook(               // 20
        string rawBody,
        IReadOnlyDictionary<string, string> headers,
        IReadOnlyDictionary<string, string> queryParams)
    {
        if (!queryParams.TryGetValue("hmac", out string? hmac) ||
            string.IsNullOrWhiteSpace(hmac))                             // 21
        {
            return new GatewayWebhookVerificationResult(false, "UNKNOWN", "", "Missing hmac.");
        }

        using JsonDocument doc = JsonDocument.Parse(rawBody);            // 22
        string type = doc.RootElement.TryGetProperty("type", out var t)
            ? t.GetString() ?? "TRANSACTION" : "TRANSACTION";

        bool valid = type.Equals("TOKEN", StringComparison.OrdinalIgnoreCase) // 23
            ? _hmacValidator.VerifyTokenCallback(doc.RootElement, hmac)
            : _hmacValidator.VerifyTransactionPost(doc.RootElement, hmac);

        long id = doc.RootElement.TryGetProperty("obj", out var obj) &&
                  obj.TryGetProperty("id", out var idEl)
            ? idEl.GetInt64() : 0;

        return new GatewayWebhookVerificationResult(                     // 24
            IsAuthentic: valid,
            EventType: type,
            ExternalEventKey: $"PAYMOB:{type}:{id}",
            FailureReason: valid ? null : "Invalid HMAC-SHA512 signature.");
    }

    public Task RefundAsync(RefundRequest request, CancellationToken ct = default)
        => throw new NotImplementedException("Wire directly to PaymobOperationsService (Chapter 10)."); // 25

    public Task VoidAsync(string externalTransactionId, CancellationToken ct = default)
        => throw new NotImplementedException("Wire directly to PaymobOperationsService (Chapter 10)."); // 26

    private List<int> MapIntegrationIds(IReadOnlyList<string> preferred) // 27
    {
        var ids = new List<int>();
        foreach (string method in preferred)
        {
            if (method.Equals("card", StringComparison.OrdinalIgnoreCase) && _settings.CardIntegrationId > 0)
                ids.Add(_settings.CardIntegrationId);
            else if (method.Equals("wallet", StringComparison.OrdinalIgnoreCase) && _settings.WalletIntegrationId > 0)
                ids.Add(_settings.WalletIntegrationId);
        }
        if (ids.Count == 0) ids.Add(_settings.CardIntegrationId);        // 28
        return ids;
    }
}
```

---

### 12.7 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist

#### Common Mistakes in Chapter 12
1. **Leaking Paymob-specific concepts (`IframeId`, `AuthToken`, `IntentionOrderId`) into `IPaymentGateway`** → breaks abstraction the second you add Stripe or Fawry! Keep the interface expressed in universal domain concepts (`CheckoutInitiationResult.RedirectOrCheckoutUrl`).
2. **Putting `switch (provider)` inside every controller** → violates the Open-Closed Principle (OCP); use Keyed DI + `IPaymentGatewayRouter`.

#### Self-Check Quiz
1. How does `.NET`'s `AddKeyedScoped<IPaymentGateway, PaymobPaymentGateway>("paymob")` help us satisfy the **Open-Closed Principle (OCP)**?
2. Why does `ShopPay.Application` reference `ShopPay.Domain` but NOT `ShopPay.Infrastructure`?

<details><summary>Click to Reveal Answers</summary>

1. Adding a new gateway (e.g., Stripe or Fawry) requires only adding a new adapter class and registering one `AddKeyedScoped<IPaymentGateway, StripePaymentGateway>("stripe")` line — zero edits to existing controllers or Paymob code!
2. That is Clean Architecture's **Dependency Rule**: business use cases depend only on abstractions (`IPaymentGateway`), while volatile external SDKs, HTTP clients, and EF Core providers live in `Infrastructure` and depend *inward* on `Application`.

</details>

#### Chapter 12 Mastery Checklist
- [ ] My domain and application layers have zero references to Paymob DTOs or HTTP clients.
- [ ] I route multiple gateways cleanly via .NET Keyed DI (`AddKeyedScoped` + `IPaymentGatewayRouter`).
- [ ] I can onboard a second gateway (Stripe/Fawry/Tap) without touching my Checkout or Order domain logic.

---
# Part V: Testing, Observability, Capstone Project & Production Mastery

Shipping untested payment code is gambling with real customer money and your company's reputation. Part V gives you the complete testing discipline, OpenTelemetry monitoring, a 20-point Sandbox-to-Live Go-Live Playbook, and the complete end-to-end **ShopPay** capstone wiring every single chapter together into one runnable `.NET 10` application.

---

## Chapter 13: Testing Payment Integrations Without Spending a Single Piastre

### 13.1 The Testing Pyramid for Payment Systems

Never rely solely on manually typing a test card into Chrome before every release! Build a **3-tier automated test pyramid**:

```mermaid
flowchart TB
    E2E["Tier 3: Manual & Sandbox E2E<br/>(Real Paymob Test Cards + Wallet + ngrok)"]
    INT["Tier 2: Integration Tests (WebApplicationFactory + SQLite)<br/>(Webhook Endpoint + HMAC + Idempotency + Duplicate Race)"]
    UNIT["Tier 1: Fast Unit Tests (xUnit, ~2ms each)<br/>(Money Math, State Machine, HMAC Vectors, Mocked HttpMessageHandler)"]

    E2E --> INT --> UNIT
```

- **Tier 1 (Unit Tests):** Run in milliseconds on every `dotnet test` in CI — zero internet, zero Paymob account needed. Verify `Money` minor units, `CanTransitionTo` state machine rules, `PaymobHmacValidator` deterministic vectors, Egyptian phone normalization, and `PaymobIntentionClient` HTTP payload serialization!
- **Tier 2 (Integration Tests):** Spin up your actual ASP.NET Core pipeline in-memory via `WebApplicationFactory<Program>` and fire real HTTP POSTs at `/api/webhooks/paymob` — proving `401` on forged HMAC, `200` on valid HMAC, and **exactly-once** order fulfillment when identical webhooks arrive twice!
- **Tier 3 (Paymob Sandbox E2E):** Run real browser checkouts against Paymob Test Mode using official test cards & test mobile wallets over your Dev Tunnel / `ngrok`.

---

### 13.2 Paymob Sandbox Reference: Official Test Cards, Mobile Wallets & Decline Scenarios

Use these **official Paymob Sandbox credentials** (Test Mode Integration IDs only — never work in Live Mode!):

#### Online Card Test Numbers
| Card Scheme | Card Number | Cardholder Name | Expiry | CVV | Expected Behavior |
| --- | --- | --- | --- | --- | --- |
| **Mastercard #1** | `5123 4567 8901 2346` | `Test Account` | `01 / 39` (any future date) | `123` | Approved (standard 3DS2 sandbox flow) |
| **Mastercard #2** | `5123 4500 0000 0008` | `Test Account` | `01 / 39` | `123` | Approved |
| **Visa** | `4111 1111 1111 1111` | `Test Account` | `01 / 39` | `123` | Approved |

*(On Paymob's 3DS sandbox simulator screen, you can choose **Authenticated / Success** or **Failed / Cancel** to test both `success: true` and `success: false` webhook paths!)*

#### Mobile Wallet Test Credentials (Vodafone Cash / Wallet Sandbox)
| Field | Official Sandbox Value |
| --- | --- |
| **Wallet Mobile Number** | `01010101010` |
| **MPIN Code** | `123456` |
| **SMS OTP** | `123456` |

---

### 13.3 Unit Testing `PaymobHmacValidator` with Deterministic Test Vectors

Cryptographic bugs are silent killers: if a developer accidentally swaps field #13 (`is_voided`) and field #14 (`order.id`) during a refactor, your code still compiles cleanly — and then rejects 100% of real paying customers in production!

To lock our HMAC implementation forever, we test **five deterministic test vectors** in `PaymobHmacValidatorTests.cs` (shown in full in Section 13.6):
1. **Valid 20-Field Transaction POST:** Manually concatenates all 20 Paymob fields in exact alphabetical order (`amount_cents` through `success`) so any accidental reordering fails CI immediately.
2. **Tampered Amount / Status Attack:** Alters `amount_cents` from `25000` to `100` while reusing the original valid HMAC — proves tampering returns `false`.
3. **Null `source_data.pan` (Kiosk / Aggregator Edge Case):** Proves JSON `null` is concatenated as `""` (empty string), never `"null"`.
4. **Valid 8-Field Card `TOKEN` Callback:** Locks the exact 8-field alphabetical order (`card_subtype` through `token`).
5. **Malformed Non-Hex Attacker Input:** Passes `"NOT-VALID-HEX!!!"` — proves `Convert.FromHexString` is caught cleanly and returns `false` instead of throwing an unhandled `500 FormatException`.

---

### 13.4 Unit Testing `PaymobApiClient` by Mocking `HttpMessageHandler`

Never hit live Paymob servers from unit tests — tests become slow, flaky, and fail offline. Because `HttpClient` delegates every outgoing HTTP call to its inner `HttpMessageHandler.SendAsync` (`protected virtual`), creating a tiny 15-line `StubHttpHandler : HttpMessageHandler` lets us verify **four critical contracts offline in ~2 milliseconds**:
- Outgoing `Authorization` header scheme is literally `"Token"` (never `"Bearer"`) with `SecretKey`.
- Request URI ends with the exact trailing slash `/v1/intention/`.
- Returned Unified Checkout URL contains `publicKey` + `clientSecret` and **NEVER** leaks `SecretKey`.
- Client-side `ValidateItemsTotal` throws `ArgumentException` **before** any HTTP request leaves the process when `SUM(items) != amount`.

---

### 13.5 End-to-End Webhook & Idempotency Integration Testing with `WebApplicationFactory`

Unit tests prove individual classes work; **integration tests** prove your entire ASP.NET Core HTTP pipeline — routing, `[AllowAnonymous]`, `[RequestSizeLimit]`, HMAC verification, `Channel<T>` queueing, EF Core SQL unique indexes, and state transitions — works together as one unit!

```csharp
// File: tests/ShopPay.Tests/PaymobWebhookIntegrationTests.cs
using System.Net;                                                        // 1
using System.Text;                                                       // 2
using Microsoft.AspNetCore.Mvc.Testing;                                  // 3
using Microsoft.EntityFrameworkCore;                                     // 4
using Microsoft.Extensions.DependencyInjection;                          // 5
using ShopPay.Domain.Entities;                                           // 6
using ShopPay.Infrastructure.Payments.Paymob.Security;                   // 7
using ShopPay.Infrastructure.Persistence;                                // 8

namespace ShopPay.Tests;                                                 // 9

public sealed class PaymobWebhookIntegrationTests                        // 10
    : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly WebApplicationFactory<Program> _factory;            // 11

    public PaymobWebhookIntegrationTests(WebApplicationFactory<Program> factory) // 12
    {
        _factory = factory.WithWebHostBuilder(builder =>                 // 13
        {
            builder.UseSetting("Paymob:HmacSecret", "INTEGRATION_TEST_HMAC_SECRET_123456"); // 14
            builder.UseSetting("Paymob:SecretKey", "egy_sk_test_1234567890");
            builder.UseSetting("Paymob:PublicKey", "egy_pk_test_1234567890");
            builder.UseSetting("Paymob:ApiKey", "api_key_test_1234567890");
            builder.UseSetting("Paymob:CardIntegrationId", "4812345");
            builder.UseSetting("Paymob:NotificationUrl", "https://test.local/api/webhooks/paymob");
            builder.UseSetting("Paymob:RedirectionUrl", "https://test.local/checkout/result");

            builder.ConfigureServices(services =>                        // 15
            {
                var descriptor = services.SingleOrDefault(               // 16
                    d => d.ServiceType == typeof(DbContextOptions<ShopPayDbContext>));
                if (descriptor is not null) services.Remove(descriptor); // 17

                services.AddDbContext<ShopPayDbContext>(opt =>           // 18
                    opt.UseSqlite("DataSource=ShopPayTestDb;Mode=Memory;Cache=Shared"));
            });
        });
    }

    [Fact]                                                               // 19
    public async Task WebhookEndpoint_ForgedHmac_Returns401Unauthorized()
    {
        using HttpClient client = _factory.CreateClient();               // 20
        using var content = new StringContent(                           // 21
            """{"type":"TRANSACTION","obj":{"id":1}}""",
            Encoding.UTF8, "application/json");

        HttpResponseMessage resp = await client.PostAsync(               // 22
            "/api/webhooks/paymob?hmac=deadbeef0000", content);

        Assert.Equal(HttpStatusCode.Unauthorized, resp.StatusCode);      // 23
    }

    [Fact]                                                               // 24
    public async Task WebhookEndpoint_DuplicateValidWebhooks_FulfillOrderExactlyOnce()
    {
        using IServiceScope scope = _factory.Services.CreateScope();     // 25
        var db = scope.ServiceProvider.GetRequiredService<ShopPayDbContext>();
        var hmacValidator = scope.ServiceProvider.GetRequiredService<IPaymobHmacValidator>();
        await db.Database.EnsureCreatedAsync();                          // 26

        var order = new Order                                            // 27
        {
            CustomerId = "cust-1",
            CustomerEmail = "aziz@example.com",
            TotalMinorUnits = 25000,
            Currency = "EGP"
        };
        db.Orders.Add(order);
        await db.SaveChangesAsync();

        db.PaymentTransactions.Add(new PaymentTransaction                // 28
        {
            OrderId = order.Id,
            SpecialReference = "ORD-INT-1",
            IdempotencyKey = "idem-int-1",
            PaymobOrderId = 593881581,
            AmountMinorUnits = 25000,
            Currency = "EGP",
            Status = PaymentStatus.Pending
        });
        await db.SaveChangesAsync();

        const string payload = """
        {
          "type": "TRANSACTION",
          "obj": {
            "id": 214908371, "pending": false, "amount_cents": 25000, "success": true,
            "is_auth": false, "is_capture": false, "is_standalone_payment": true,
            "is_voided": false, "is_refunded": false, "is_3d_secure": true,
            "integration_id": 4812345, "has_parent_transaction": false,
            "order": { "id": 593881581, "merchant_order_id": "ORD-INT-1" },
            "created_at": "2026-12-06T11:31:12.654321", "currency": "EGP",
            "error_occured": false, "owner": 318944,
            "source_data": { "pan": "2346", "sub_type": "MasterCard", "type": "card" }
          }
        }
        """;

        string validHmac = hmacValidator.ComputeHmacHexLower(            // 29
            "250002026-12-06T11:31:12.654321EGPfalsefalse2149083714812345truefalsefalsefalsetruefalse593881581318944false2346MasterCardcardtrue");

        using HttpClient client = _factory.CreateClient();

        // Fire TWO identical valid webhooks back-to-back!
        var r1 = await client.PostAsync($"/api/webhooks/paymob?hmac={validHmac}",
            new StringContent(payload, Encoding.UTF8, "application/json")); // 30
        var r2 = await client.PostAsync($"/api/webhooks/paymob?hmac={validHmac}",
            new StringContent(payload, Encoding.UTF8, "application/json")); // 31

        Assert.Equal(HttpStatusCode.OK, r1.StatusCode);                  // 32
        Assert.Equal(HttpStatusCode.OK, r2.StatusCode);                  // 33

        await Task.Delay(300); // Allow BackgroundService worker to drain Channel<T> // 34

        using IServiceScope verifyScope = _factory.Services.CreateScope();
        var verifyDb = verifyScope.ServiceProvider.GetRequiredService<ShopPayDbContext>();

        Order updatedOrder = await verifyDb.Orders.SingleAsync(o => o.Id == order.Id);
        int auditCount = await verifyDb.PaymentAuditLogs.CountAsync();   // 35

        Assert.Equal(OrderStatus.Paid, updatedOrder.Status);             // 36
        Assert.Equal(1, auditCount); // Proves EXACTLY-ONCE fulfillment! // 37
    }
}
```

### 13.6 Complete xUnit Test Suite (Line by Line)

#### Test File 1: `PaymobHmacValidatorTests.cs`

```csharp
// File: tests/ShopPay.Tests/PaymobHmacValidatorTests.cs
using System.Text.Json;                                                  // 1
using Microsoft.AspNetCore.Http;                                         // 2
using Microsoft.Extensions.Options;                                      // 3
using Microsoft.Extensions.Primitives;                                   // 4
using ShopPay.Infrastructure.Payments.Paymob.Configuration;              // 5
using ShopPay.Infrastructure.Payments.Paymob.Security;                   // 6

namespace ShopPay.Tests;                                                 // 7

public sealed class PaymobHmacValidatorTests                             // 8
{
    private const string TestSecret = "TEST_HMAC_SECRET_9876543210ABCDEF"; // 9

    private static PaymobHmacValidator CreateSut()                       // 10
        => new(Options.Create(new PaymobSettings                         // 11
        {
            HmacSecret = TestSecret,
            SecretKey = "egy_sk_test_1234567890",
            PublicKey = "egy_pk_test_1234567890",
            ApiKey = "api_key_test_1234567890",
            CardIntegrationId = 4812345,
            NotificationUrl = "https://example.com/webhook",
            RedirectionUrl = "https://example.com/result"
        }));

    [Fact]                                                               // 12
    public void VerifyTransactionPost_ValidPayloadAndHmac_ReturnsTrue()  // 13
    {
        var sut = CreateSut();                                           // 14
        const string json = """
        {
          "type": "TRANSACTION",
          "obj": {
            "id": 214908371,
            "pending": false,
            "amount_cents": 25000,
            "success": true,
            "is_auth": false,
            "is_capture": false,
            "is_standalone_payment": true,
            "is_voided": false,
            "is_refunded": false,
            "is_3d_secure": true,
            "integration_id": 4812345,
            "has_parent_transaction": false,
            "order": { "id": 593881581 },
            "created_at": "2026-12-06T11:31:12.654321",
            "currency": "EGP",
            "error_occured": false,
            "owner": 318944,
            "source_data": {
              "pan": "2346",
              "sub_type": "MasterCard",
              "type": "card"
            }
          }
        }
        """;                                                             // 15

        // Exact 20-field manual concatenation vector to lock field order forever!
        const string expectedConcat =                                    // 16
            "25000" +                        // 1. amount_cents
            "2026-12-06T11:31:12.654321" +   // 2. created_at
            "EGP" +                          // 3. currency
            "false" +                        // 4. error_occured
            "false" +                        // 5. has_parent_transaction
            "214908371" +                    // 6. obj.id
            "4812345" +                      // 7. integration_id
            "true" +                         // 8. is_3d_secure
            "false" +                        // 9. is_auth
            "false" +                        // 10. is_capture
            "false" +                        // 11. is_refunded
            "true" +                         // 12. is_standalone_payment
            "false" +                        // 13. is_voided
            "593881581" +                    // 14. order.id
            "318944" +                       // 15. owner
            "false" +                        // 16. pending
            "2346" +                         // 17. source_data.pan
            "MasterCard" +                   // 18. source_data.sub_type
            "card" +                         // 19. source_data.type
            "true";                          // 20. success

        string validHmac = sut.ComputeHmacHexLower(expectedConcat);      // 17

        using var doc = JsonDocument.Parse(json);                        // 18
        Assert.True(sut.VerifyTransactionPost(doc.RootElement, validHmac)); // 19
    }

    [Fact]                                                               // 20
    public void VerifyTransactionPost_TamperedAmount_ReturnsFalse()      // 21
    {
        var sut = CreateSut();                                           // 22
        const string originalConcat =
            "250002026-12-06T11:31:12.654321EGPfalsefalse2149083714812345truefalsefalsefalsetruefalse593881581318944false2346MasterCardcardtrue";
        string hmacFor25000 = sut.ComputeHmacHexLower(originalConcat);   // 23

        // Attacker alters amount_cents from 25000 to 100!
        const string tamperedJson = """
        {
          "type": "TRANSACTION",
          "obj": {
            "id": 214908371, "pending": false, "amount_cents": 100, "success": true,
            "is_auth": false, "is_capture": false, "is_standalone_payment": true,
            "is_voided": false, "is_refunded": false, "is_3d_secure": true,
            "integration_id": 4812345, "has_parent_transaction": false,
            "order": { "id": 593881581 }, "created_at": "2026-12-06T11:31:12.654321",
            "currency": "EGP", "error_occured": false, "owner": 318944,
            "source_data": { "pan": "2346", "sub_type": "MasterCard", "type": "card" }
          }
        }
        """;

        using var doc = JsonDocument.Parse(tamperedJson);
        Assert.False(sut.VerifyTransactionPost(doc.RootElement, hmacFor25000)); // 24
    }

    [Fact]                                                               // 25
    public void VerifyTransactionPost_NullSourcePan_HandledAsEmptyString() // 26
    {
        var sut = CreateSut();
        const string concat =
            "100002026-12-06T11:31:12EGPfalsefalse1014812345falsefalsefalsefalsetruefalse202303falseAGGREGATORaggregatorfalse";
        string hmac = sut.ComputeHmacHexLower(concat);

        const string kioskJson = """
        {
          "type": "TRANSACTION",
          "obj": {
            "id": 101, "pending": false, "amount_cents": 10000, "success": false,
            "is_auth": false, "is_capture": false, "is_standalone_payment": true,
            "is_voided": false, "is_refunded": false, "is_3d_secure": false,
            "integration_id": 4812345, "has_parent_transaction": false,
            "order": { "id": 202 }, "created_at": "2026-12-06T11:31:12",
            "currency": "EGP", "error_occured": false, "owner": 303,
            "source_data": { "pan": null, "sub_type": "AGGREGATOR", "type": "aggregator" }
          }
        }
        """;

        using var doc = JsonDocument.Parse(kioskJson);
        Assert.True(sut.VerifyTransactionPost(doc.RootElement, hmac));   // 27
    }

    [Fact]                                                               // 28
    public void VerifyTokenCallback_Exact8Fields_ReturnsTrue()           // 29
    {
        var sut = CreateSut();
        const string expectedConcat =
            "MasterCard" +
            "2026-12-06T11:31:15.102938" +
            "aziz@example.com" +
            "17233884" +
            "xxxx-xxxx-xxxx-2346" +
            "192837" +
            "593881581" +
            "50c045bd5330aa3d";

        string validHmac = sut.ComputeHmacHexLower(expectedConcat);

        const string tokenJson = """
        {
          "type": "TOKEN",
          "obj": {
            "card_subtype": "MasterCard",
            "created_at": "2026-12-06T11:31:15.102938",
            "email": "aziz@example.com",
            "id": 17233884,
            "masked_pan": "xxxx-xxxx-xxxx-2346",
            "merchant_id": 192837,
            "order_id": "593881581",
            "token": "50c045bd5330aa3d"
          }
        }
        """;

        using var doc = JsonDocument.Parse(tokenJson);
        Assert.True(sut.VerifyTokenCallback(doc.RootElement, validHmac)); // 30
    }

    [Fact]                                                               // 31
    public void VerifyTransactionPost_NonHexGarbageHmac_ReturnsFalseWithoutThrowing()
    {
        var sut = CreateSut();
        using var doc = JsonDocument.Parse("""{"type":"TRANSACTION","obj":{}}""");
        Assert.False(sut.VerifyTransactionPost(doc.RootElement, "NOT-VALID-HEX!!!")); // 32
    }
}
```

#### Test File 2: Mocking `HttpMessageHandler` (`PaymobIntentionClientTests.cs`)

```csharp
// File: tests/ShopPay.Tests/PaymobIntentionClientTests.cs
using System.Net;                                                        // 1
using System.Net.Http.Headers;                                           // 2
using System.Text;                                                       // 3
using Microsoft.Extensions.Options;                                      // 4
using ShopPay.Infrastructure.Payments.Paymob.Configuration;              // 5
using ShopPay.Infrastructure.Payments.Paymob.Http;                       // 6
using ShopPay.Infrastructure.Payments.Paymob.Models;                     // 7

namespace ShopPay.Tests;                                                 // 8

public sealed class PaymobIntentionClientTests                           // 9
{
    private sealed class StubHttpHandler(                                // 10
        Func<HttpRequestMessage, HttpResponseMessage> handler) : HttpMessageHandler
    {
        public HttpRequestMessage? LastRequest { get; private set; }     // 11
        public string? LastRequestBody { get; private set; }             // 12

        protected override async Task<HttpResponseMessage> SendAsync(    // 13
            HttpRequestMessage request, CancellationToken ct)
        {
            LastRequest = request;                                       // 14
            if (request.Content is not null)
                LastRequestBody = await request.Content.ReadAsStringAsync(ct); // 15
            return handler(request);                                     // 16
        }
    }

    [Fact]                                                               // 17
    public async Task CreateIntentionAsync_SendsTokenHeader_AndBuildsCheckoutUrl()
    {
        var stub = new StubHttpHandler(_ => new HttpResponseMessage(HttpStatusCode.Created) // 18
        {
            Content = new StringContent(
                """{"id":"pi_test_1","client_secret":"egy_csk_test_abc","intention_order_id":777}""",
                Encoding.UTF8, "application/json")
        });

        var settings = new PaymobSettings                                // 19
        {
            BaseUrl = "https://accept.paymob.com",
            UnifiedCheckoutBaseUrl = "https://accept.paymob.com/unifiedcheckout/",
            SecretKey = "egy_sk_test_SECRET123",
            PublicKey = "egy_pk_test_PUBLIC456",
            ApiKey = "api_key_1234567890",
            HmacSecret = "hmac_secret_1234567890",
            CardIntegrationId = 4812345,
            NotificationUrl = "https://shop.test/webhook",
            RedirectionUrl = "https://shop.test/result"
        };

        var httpClient = new HttpClient(stub)                            // 20
        {
            BaseAddress = new Uri(settings.BaseUrl + "/")
        };
        httpClient.DefaultRequestHeaders.Authorization =                 // 21
            new AuthenticationHeaderValue("Token", settings.SecretKey);

        var sut = new PaymobIntentionClient(httpClient, Options.Create(settings)); // 22

        var (resp, url) = await sut.CreateIntentionAsync(new PaymobCreateIntentionRequest // 23
        {
            Amount = 25000,
            Currency = "EGP",
            PaymentMethods = [4812345],
            SpecialReference = "ORD-42-ATT1",
            Items = [new PaymobIntentionItem { Name = "Item", Amount = 25000, Quantity = 1 }],
            BillingData = new PaymobBillingData
            {
                FirstName = "Aziz", LastName = "Nader",
                Email = "aziz@example.com", PhoneNumber = "+201012345678"
            }
        });

        Assert.Equal("Token", stub.LastRequest!.Headers.Authorization!.Scheme); // 24
        Assert.Equal("egy_sk_test_SECRET123", stub.LastRequest.Headers.Authorization.Parameter); // 25
        Assert.EndsWith("/v1/intention/", stub.LastRequest.RequestUri!.ToString()); // 26
        Assert.Equal(777, resp.IntentionOrderId);                        // 27
        Assert.Contains("publicKey=egy_pk_test_PUBLIC456", url);         // 28
        Assert.Contains("clientSecret=egy_csk_test_abc", url);           // 29
        Assert.DoesNotContain("egy_sk_test", url);                       // 30 -> Secret NEVER in URL!
    }

    [Fact]                                                               // 31
    public async Task CreateIntentionAsync_MismatchedItemsSum_ThrowsBeforeNetworkCall()
    {
        bool networkCalled = false;                                      // 32
        var stub = new StubHttpHandler(_ => { networkCalled = true; return new(HttpStatusCode.OK); });
        var httpClient = new HttpClient(stub) { BaseAddress = new Uri("https://accept.paymob.com/") };
        var sut = new PaymobIntentionClient(httpClient, Options.Create(new PaymobSettings()));

        await Assert.ThrowsAsync<ArgumentException>(() => sut.CreateIntentionAsync( // 33
            new PaymobCreateIntentionRequest
            {
                Amount = 25000,
                Currency = "EGP",
                PaymentMethods = [4812345],
                SpecialReference = "ORD-42-BAD",
                Items = [new PaymobIntentionItem { Name = "Item", Amount = 20000, Quantity = 1 }],
                BillingData = new PaymobBillingData
                {
                    FirstName = "Aziz", LastName = "Nader",
                    Email = "a@b.com", PhoneNumber = "+201012345678"
                }
            }));

        Assert.False(networkCalled);                                     // 34
    }
}
```

Look at Line 30 (`Assert.DoesNotContain("egy_sk_test", url)`) and Line 34 (`Assert.False(networkCalled)`) — your test suite permanently guards against leaking Secret Keys into URLs and against broken item math!

---

### 13.7 Common Mistakes, Cheat Sheet, Quiz, Exercises, Interview Q&As & Checklist

#### Self-Check Quiz
1. Why is `StubHttpHandler : HttpMessageHandler` better than trying to mock `HttpClient` with Moq?
2. What is Paymob's official Sandbox Mobile Wallet phone number, MPIN, and OTP?

<details><summary>Click to Reveal Answers</summary>

1. `HttpClient`'s methods like `PostAsJsonAsync` are extension methods / non-virtual, whereas `HttpMessageHandler.SendAsync` IS `protected virtual` — subclassing `HttpMessageHandler` lets you inspect exact headers, URI, and JSON body cleanly with zero third-party mocking magic.
2. Phone: `01010101010`, MPIN: `123456`, OTP: `123456`.

</details>

#### Chapter 13 Mastery Checklist
- [ ] I test all 20 Transaction HMAC fields and 8 Token HMAC fields with deterministic xUnit tests.
- [ ] I test `PaymobIntentionClient` offline via a stub `HttpMessageHandler`.
- [ ] I know Paymob's official Sandbox test cards and test mobile wallet credentials.

---

## Chapter 14: Observability, Production Hardening & The Go-Live Playbook

### 14.1 Structured Logging & OpenTelemetry Metrics for Payments

When real money is flowing, you should **know** about a Paymob outage or an HMAC attack **within 60 seconds** — not 3 hours later when a customer tweets at you! .NET 10's built-in **`System.Diagnostics.Metrics.Meter`** integrates directly with OpenTelemetry, Prometheus, Grafana, and Azure Monitor with zero external SDK lock-in:

```csharp
// File: src/ShopPay.Infrastructure/Payments/Observability/PaymentMetrics.cs
using System.Diagnostics.Metrics;                                        // 1

namespace ShopPay.Infrastructure.Payments.Observability;                 // 2

public sealed class PaymentMetrics                                       // 3
{
    public const string MeterName = "ShopPay.Payments";                  // 4

    private readonly Counter<long> _initiatedCounter;                    // 5
    private readonly Counter<long> _succeededCounter;                    // 6
    private readonly Counter<long> _failedCounter;                       // 7
    private readonly Counter<long> _hmacRejectedCounter;                 // 8
    private readonly Histogram<double> _gatewayLatencyMs;                // 9

    public PaymentMetrics(IMeterFactory meterFactory)                    // 10
    {
        Meter meter = meterFactory.Create(MeterName);                    // 11
        _initiatedCounter    = meter.CreateCounter<long>("shoppay.payments.initiated");
        _succeededCounter    = meter.CreateCounter<long>("shoppay.payments.succeeded");
        _failedCounter       = meter.CreateCounter<long>("shoppay.payments.failed");
        _hmacRejectedCounter = meter.CreateCounter<long>("shoppay.webhooks.hmac_rejected");
        _gatewayLatencyMs    = meter.CreateHistogram<double>("shoppay.gateway.duration_ms", "ms");
    }

    public void RecordInitiated(string provider, string currency)        // 12
        => _initiatedCounter.Add(1,
            new KeyValuePair<string, object?>("provider", provider),
            new KeyValuePair<string, object?>("currency", currency));

    public void RecordSucceeded(string provider, string method)          // 13
        => _succeededCounter.Add(1,
            new KeyValuePair<string, object?>("provider", provider),
            new KeyValuePair<string, object?>("method", method));

    public void RecordFailed(string provider, string reason)             // 14
        => _failedCounter.Add(1,
            new KeyValuePair<string, object?>("provider", provider),
            new KeyValuePair<string, object?>("reason", reason));

    public void RecordHmacRejected(string provider)                      // 15
        => _hmacRejectedCounter.Add(1,
            new KeyValuePair<string, object?>("provider", provider));

    public void RecordGatewayLatency(string provider, string operation, double ms) // 16
        => _gatewayLatencyMs.Record(ms,
            new KeyValuePair<string, object?>("provider", provider),
            new KeyValuePair<string, object?>("operation", operation));
}
```

**Three High-Signal Alerts to Configure on Day 1:**
1. **`shoppay.webhooks.hmac_rejected > 5 in 5 mins`** → Either someone is probing/spoofing your webhook endpoint, OR someone deployed a mismatched `HmacSecret`! Page on-call immediately!
2. **Payment Success Rate drops below 60% over 15 mins** (when volume ≥ 10) → Possible acquiring bank / 3DS2 outage in region.
3. **Stale `Pending` count > 20** → Webhook endpoint might be blocked by a firewall/WAF/Cloudflare rule! *(Watch out for Cloudflare Bot Fight Mode — it loves blocking Paymob's server-to-server webhook POSTs unless you add a WAF bypass rule for `/api/webhooks/paymob`!)*

---

### 14.2 PCI-DSS Hardening Checklist for .NET Engineers

- [ ] **Zero raw PAN / CVV endpoints:** Your ASP.NET Core app never receives raw 16-digit card numbers or CVVs.
- [ ] **TLS 1.2 / 1.3 enforced everywhere:** `app.UseHsts()` + `app.UseHttpsRedirection()` in Production.
- [ ] **Strict `Content-Security-Policy`:** If using Classic Iframe, allow only Paymob's exact regional origin in `frame-src`.
- [ ] **Secret Redaction:** `PaymobLoggingHandler` scrubs `api_key`, `token`, `client_secret`, `auth_token`, `payment_token`, and `pan`.
- [ ] **Least-Privilege Admin Endpoints:** Capture, Void, and Refund endpoints require `[Authorize(Roles = "FinanceAdmin")]` + full `PaymentAuditLog` attribution!

---

### 14.3 Handling Outages, Timeouts, Rate Limits & Discrepancies

- **Before Intention Creation:** If Paymob's Circuit Breaker is open (`BrokenCircuitException`), show a graceful UX message (*"Card payments are temporarily experiencing delays. Please try again in a minute or select Cash on Delivery"*) — never dump an unhandled `500` stack trace!
- **Timeout on Capture / Refund / MOTO:** Never auto-retry blindly. Mark the operation `PendingVerification`, alert ops, and query Paymob's Transaction Inquiry API before re-attempting.
- **Cloudflare / WAF Rules:** Always explicitly allowlist `POST /api/webhooks/paymob` from bot-challenge / JavaScript-challenge rules! Paymob's backend cannot solve a Cloudflare Turnstile JS challenge!

---

### 14.4 Switching From Sandbox to Live: The 20-Point Go-Live Checklist

Before taking your first real customer pound/riyal/dirham, walk through **every single item**:

1. [ ] Paymob merchant KYB/KYC legal onboarding approved and **Live Mode** enabled on Dashboard.
2. [ ] Swapped **Test** `SecretKey` (`_sk_test_`) → **Live** `SecretKey` (`_sk_live_`) in Key Vault / Production Env Vars.
3. [ ] Swapped **Test** `PublicKey` (`_pk_test_`) → **Live** `PublicKey` (`_pk_live_`).
4. [ ] Swapped **Test** `ApiKey` → **Live** `ApiKey` (if using Classic / MOTO).
5. [ ] Verified **Live `HmacSecret`** matches Paymob Dashboard Live Settings (no trailing whitespace!).
6. [ ] Swapped ALL Integration IDs (`CardIntegrationId`, `WalletIntegrationId`, `KioskIntegrationId`, `MotoIntegrationId`) from Test IDs to **Live IDs**!
7. [ ] Swapped `CardIframeId` to your branded **Live Iframe ID** (if using Classic Iframe).
8. [ ] Verified `BaseUrl` & `UnifiedCheckoutBaseUrl` match your exact legal region (`accept.paymob.com` / `ksa.paymob.com` / `uae.paymob.com` / `oman.paymob.com`).
9. [ ] Updated `NotificationUrl` and `RedirectionUrl` from dev tunnel to your real **HTTPS production domain**.
10. [ ] Updated **Transaction Processed Callback** & **Transaction Response Callback** URLs inside Paymob Live Dashboard for every Live Integration ID!
11. [ ] Confirmed Cloudflare / Azure WAF / Nginx does **NOT** block or bot-challenge `POST /api/webhooks/paymob`.
12. [ ] Verified `PaymobSettings` startup validation (`.ValidateOnStart()` + Test/Live mismatch guard) passes cleanly.
13. [ ] Confirmed EF Core production migrations applied (`PaymentTransactions`, `PaymentWebhookEvents`, `PaymentAuditLogs`, `SavedPaymentMethods` + all unique indexes!).
14. [ ] Verified `PaymentReconciliationWorker` is registered and running.
15. [ ] Verified OpenTelemetry metrics & HMAC-rejection alerts are wired to Slack/Email/PagerDuty.
16. [ ] Verified `[Authorize]` protects Admin Capture/Void/Refund endpoints AND `[AllowAnonymous]` is on `/api/webhooks/paymob`.
17. [ ] Verified `Order.TotalMinorUnits` is ALWAYS calculated server-side from database catalog prices (never trusted from client JSON).
18. [ ] Executed **one real live smoke test** with your own personal card for **10 EGP** (watch webhook arrive, HMAC pass, order turn `Paid`, DB ledger record cleanly).
19. [ ] Immediately **Voided** (or Refunded) that 10 EGP live smoke-test transaction and verified the Void/Refund webhook updated SQL Server cleanly!
20. [ ] Confirmed zero secrets appear in production logs or Git repository history.

---

### 14.5 Paymob Error & Troubleshooting Playbook

| Symptom / HTTP Error | Exact Root Cause | Instant Fix |
| --- | --- | --- |
| `401 Unauthorized` on `POST /v1/intention/` | Sent `Authorization: Bearer ...` OR sent `ApiKey` instead of `SecretKey`. | Use **`Authorization: Token <SecretKey>`**. |
| `400 Bad Request`: items/amount mismatch | `SUM(item.amount * item.quantity) != amount` or negative discount line item. | Run `ValidateItemsTotal` before call; consolidate discounts cleanly. |
| `422 Unprocessable Entity: duplicate` | Reused `special_reference` or `merchant_order_id` on payment retry. | Generate a unique attempt reference per attempt (`ORD-{id}-{guid}`). |
| `401 Unauthorized` on your webhook (`HMAC mismatch`) | C# `"True"` instead of `"true"`, `DateTime` parsed `created_at`, `error_occurred` double-`r` typo, `null` `pan` turned into `"null"`, or wrong `HmacSecret`. | Use `PaymobHmacValidator` from Chapter 8 reading raw `JsonElement`. |
| Webhook NEVER reaches your server locally | Used `https://localhost:7150` or Private Dev Tunnel. | Use **Public** Dev Tunnel (`--allow-anonymous`) or `ngrok`. |
| Webhook works locally, NEVER arrives in Production | Cloudflare Bot Fight Mode / WAF blocking Paymob server POSTs, or `[Authorize]` blocking anonymous POST. | Add WAF skip rule for `/api/webhooks/paymob` + `[AllowAnonymous]`. |
| Classic Iframe renders blank white box | `Content-Security-Policy` blocking `frame-src` or invalid/expired `payment_token`. | Add `frame-src https://accept.paymob.com;` to CSP header. |
| `POST /api/acceptance/void` fails next day | Transaction already cleared into bank settlement batch. | Use **`POST /api/acceptance/refund`** for settled transactions. |
| Wallet Pay rejected | Phone formatted as `+2010...` instead of `010...`, or Card Integration ID used instead of Wallet ID. | Normalize to `01[0125]XXXXXXXX` and pass `WalletIntegrationId`. |

---

## Chapter 15: The Grand Capstone — Building `ShopPay` End-to-End (.NET 10 Web API + MVC + Paymob)

Now let's tie **every single chapter (1–14)** together into our runnable, production-ready **`ShopPay`** `.NET 10` application!

### 15.1 Complete Architecture & Project File Tree

```mermaid
flowchart LR
    Browser["Customer Browser<br/>(MVC Checkout & Result Page)"]
    Admin["Finance Admin<br/>(Capture / Void / Refund API)"]
    Paymob["Paymob Cloud<br/>(Unified Checkout + Webhooks)"]

    subgraph ShopPay["ShopPay (.NET 10 Web Host)"]
        MVC["CheckoutController (MVC)<br/>+ OrdersStatusApi"]
        WH["PaymobWebhookController<br/>(HMAC-SHA512 + Fast 200 OK)"]
        OPS["AdminPaymentsController<br/>(Capture / Void / Refund)"]
        Q["Channel<VerifiedPaymobWebhook>"]
        W1["PaymobWebhookProcessorWorker"]
        W2["PaymentReconciliationWorker"]
        SVC["PaymobIntentionClient<br/>PaymobClassicClient<br/>PaymobOperationsService"]
    end

    SQL[("SQL Server<br/>Orders | PaymentTransactions<br/>PaymentWebhookEvents<br/>PaymentAuditLogs | SavedPaymentMethods")]

    Browser --> MVC
    MVC --> SVC
    SVC --> Paymob
    Paymob -->|HTTPS POST + HMAC| WH
    WH --> Q --> W1 --> SQL
    W2 -->|Every 5 min Inquiry| Paymob
    W2 --> SQL
    Admin --> OPS --> SVC
    OPS --> SQL
    Browser -->|Poll Status| MVC --> SQL
```

---

### 15.2 `Program.cs` Wiring & Middleware Pipeline (Line by Line)

```csharp
// File: src/ShopPay.Web/Program.cs
using System.Net.Http.Headers;                                           // 1
using Microsoft.EntityFrameworkCore;                                     // 2
using Microsoft.Extensions.Options;                                      // 3
using OpenTelemetry.Metrics;                                             // 4
using ShopPay.Application.Payments.Abstractions;                         // 5
using ShopPay.Application.Payments.Routing;                              // 6
using ShopPay.Infrastructure.Payments.Observability;                     // 7
using ShopPay.Infrastructure.Payments.Paymob;                            // 8
using ShopPay.Infrastructure.Payments.Paymob.Configuration;              // 9
using ShopPay.Infrastructure.Payments.Paymob.Http;                       // 10
using ShopPay.Infrastructure.Payments.Paymob.Operations;                 // 11
using ShopPay.Infrastructure.Payments.Paymob.Security;                   // 12
using ShopPay.Infrastructure.Payments.Paymob.Webhooks;                   // 13
using ShopPay.Infrastructure.Persistence;                                // 14

WebApplicationBuilder builder = WebApplication.CreateBuilder(args);      // 15

// 1. MVC + Web API Controllers
builder.Services.AddControllersWithViews();                              // 16

// 2. EF Core 10 + SQL Server Financial Ledger
builder.Services.AddDbContext<ShopPayDbContext>(opt =>                   // 17
    opt.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

// 3. Memory Cache (for Classic 55-min auth token)
builder.Services.AddMemoryCache();                                       // 18

// 4. Strongly-Typed Validated Paymob Settings (fails fast on startup!)
builder.Services.AddPaymobOptions(builder.Configuration);                // 19

// 5. Resilient Paymob HTTP Clients
builder.Services.AddPaymobHttpClients(); // IntentionClient (safe retry) // 20

builder.Services.AddHttpClient<PaymobClassicClient>((sp, client) =>      // 21
{
    var s = sp.GetRequiredService<IOptions<PaymobSettings>>().Value;
    client.BaseAddress = new Uri(s.BaseUrl.TrimEnd('/') + "/");
    client.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
})
.AddHttpMessageHandler<PaymobLoggingHandler>();

// Operations client (Capture / Void / Refund / Inquiry) -> NO blind auto-retries!
builder.Services.AddHttpClient<PaymobOperationsService>((sp, client) =>  // 22
{
    var s = sp.GetRequiredService<IOptions<PaymobSettings>>().Value;
    client.BaseAddress = new Uri(s.BaseUrl.TrimEnd('/') + "/");
    client.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
    client.DefaultRequestHeaders.Authorization =
        new AuthenticationHeaderValue("Token", s.SecretKey);
    client.Timeout = TimeSpan.FromSeconds(30);
})
.AddHttpMessageHandler<PaymobLoggingHandler>();

// 6. Security, Observability, Multi-Gateway Keyed DI & Background Workers
builder.Services.AddSingleton<IPaymobHmacValidator, PaymobHmacValidator>(); // 23
builder.Services.AddSingleton<IPaymobWebhookQueue, PaymobWebhookQueue>();   // 24
builder.Services.AddSingleton<PaymentMetrics>();                            // 25

builder.Services.AddKeyedScoped<IPaymentGateway, PaymobPaymentGateway>("paymob"); // 26
builder.Services.AddScoped<IPaymentGatewayRouter, PaymentGatewayRouter>();  // 27

builder.Services.AddHostedService<PaymobWebhookProcessorWorker>();       // 28
builder.Services.AddHostedService<PaymentReconciliationWorker>();        // 29

// 7. OpenTelemetry Payment Metrics
builder.Services.AddOpenTelemetry()                                      // 30
    .WithMetrics(metrics => metrics
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddMeter(PaymentMetrics.MeterName));

WebApplication app = builder.Build();                                    // 31

if (!app.Environment.IsDevelopment())                                    // 32
{
    app.UseExceptionHandler("/Home/Error");
    app.UseHsts();                                                       // 33
}

app.UseHttpsRedirection();                                               // 34
app.UseStaticFiles();
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();                                                    // 35
app.MapDefaultControllerRoute();                                         // 36

app.Run();                                                               // 37

// Expose Program for WebApplicationFactory integration tests!
public partial class Program { }                                         // 38
```

---

### 15.3 ASP.NET Core MVC Checkout & Live Order-Status Views

#### MVC Controller (`CheckoutController.cs`) Implementing Server-Side Pricing + Idempotency + Dual-Flow Return Page

```csharp
// File: src/ShopPay.Web/Controllers/CheckoutController.cs
using Microsoft.AspNetCore.Mvc;                                          // 1
using Microsoft.EntityFrameworkCore;                                     // 2
using ShopPay.Application.Payments.Abstractions;                         // 3
using ShopPay.Application.Payments.Routing;                              // 4
using ShopPay.Domain.Entities;                                           // 5
using ShopPay.Domain.ValueObjects;                                       // 6
using ShopPay.Infrastructure.Payments.Observability;                     // 7
using ShopPay.Infrastructure.Persistence;                                // 8

namespace ShopPay.Web.Controllers;                                       // 9

public sealed class CheckoutController : Controller                      // 10
{
    private readonly ShopPayDbContext _db;                               // 11
    private readonly IPaymentGatewayRouter _router;                      // 12
    private readonly PaymentMetrics _metrics;                            // 13

    public CheckoutController(
        ShopPayDbContext db,
        IPaymentGatewayRouter router,
        PaymentMetrics metrics)
    {
        _db = db;
        _router = router;
        _metrics = metrics;
    }

    // POST /Checkout/Pay -> Server calculates price, enforces Idempotency, redirects to Paymob Unified Checkout
    [HttpPost]                                                           // 14
    [ValidateAntiForgeryToken]                                           // 15
    public async Task<IActionResult> Pay(                                // 16
        long orderId,
        string idempotencyKey,
        string firstName,
        string lastName,
        string phoneNumber,
        CancellationToken ct)
    {
        Order? order = await _db.Orders.FirstOrDefaultAsync(o => o.Id == orderId, ct); // 17
        if (order is null) return NotFound();                            // 18
        if (order.Status == OrderStatus.Paid)                            // 19
            return RedirectToAction(nameof(Result), new { orderId });    // 20 -> Already paid!

        // Idempotency guard: if this click already created a Pending payment, reuse CheckoutUrl!
        PaymentTransaction? existing = await _db.PaymentTransactions     // 21
            .FirstOrDefaultAsync(p => p.IdempotencyKey == idempotencyKey, ct);
        if (existing is { Status: PaymentStatus.Pending, CheckoutUrl: not null }) // 22
            return Redirect(existing.CheckoutUrl);                       // 23

        IPaymentGateway gateway = _router.SelectForCurrency(order.Currency); // 24
        string specialRef = $"ORD-{order.Id}-{Guid.NewGuid():N}"[..28];  // 25
        Money amount = Money.FromMinor(order.TotalMinorUnits, order.Currency); // 26

        var payment = new PaymentTransaction                             // 27
        {
            OrderId = order.Id,
            Provider = gateway.ProviderKey,
            SpecialReference = specialRef,
            IdempotencyKey = idempotencyKey,
            AmountMinorUnits = amount.MinorUnits,
            Currency = amount.Currency,
            Status = PaymentStatus.Created
        };
        _db.PaymentTransactions.Add(payment);                            // 28
        await _db.SaveChangesAsync(ct);                                  // 29 -> Persist BEFORE external call!

        CheckoutInitiationResult init = await gateway.InitiateCheckoutAsync( // 30
            new CheckoutInitiationRequest(
                OrderId: order.Id,
                SpecialReference: specialRef,
                Amount: amount,
                CustomerFirstName: firstName,
                CustomerLastName: lastName,
                CustomerEmail: order.CustomerEmail,
                CustomerPhone: phoneNumber,
                PreferredMethods: ["card", "wallet"]),
            ct);

        payment.PaymobIntentionId = init.ExternalSessionId;              // 31
        payment.PaymobOrderId = init.ExternalOrderId;                    // 32
        payment.CheckoutUrl = init.RedirectOrCheckoutUrl;                // 33
        payment.Status = PaymentStatus.Pending;                          // 34
        payment.UpdatedAtUtc = DateTimeOffset.UtcNow;
        await _db.SaveChangesAsync(ct);                                  // 35

        _metrics.RecordInitiated(gateway.ProviderKey, amount.Currency);  // 36
        return Redirect(init.RedirectOrCheckoutUrl);                     // 37 -> Sends browser to Paymob!
    }

    // GET /checkout/result -> UX ONLY! Never marks orders Paid!
    [HttpGet("/checkout/result")]                                        // 38
    public async Task<IActionResult> Result(                             // 39
        [FromQuery(Name = "order")] long? paymobOrderId,
        [FromQuery] long? orderId,
        CancellationToken ct)
    {
        PaymentTransaction? payment = paymobOrderId.HasValue             // 40
            ? await _db.PaymentTransactions.Include(p => p.Order)
                .FirstOrDefaultAsync(p => p.PaymobOrderId == paymobOrderId, ct)
            : await _db.PaymentTransactions.Include(p => p.Order)
                .Where(p => p.OrderId == orderId)
                .OrderByDescending(p => p.CreatedAtUtc)
                .FirstOrDefaultAsync(ct);

        if (payment is null) return View("NotFound");                    // 41
        return View(payment);                                            // 42 -> Razor view polls /api/orders/{id}/status if Pending!
    }

    // GET /api/orders/{orderId}/payment-status -> Lightweight polling endpoint for Result.cshtml
    [HttpGet("/api/orders/{orderId:long}/payment-status")]                // 43
    public async Task<IActionResult> GetOrderPaymentStatus(long orderId, CancellationToken ct)
    {
        Order? order = await _db.Orders.AsNoTracking()                   // 44
            .FirstOrDefaultAsync(o => o.Id == orderId, ct);
        if (order is null) return NotFound();

        return Ok(new                                                    // 45
        {
            orderId = order.Id,
            status = order.Status.ToString(),
            isPaid = order.Status == OrderStatus.Paid
        });
    }
}
```

#### Live Polling Razor View (`Views/Checkout/Result.cshtml`)

```html
@model ShopPay.Domain.Entities.PaymentTransaction

<div id="status-box" data-order-id="@Model.OrderId" data-status="@Model.Order.Status">
    @if (Model.Order.Status == ShopPay.Domain.Entities.OrderStatus.Paid)
    {
        <h2>Payment Confirmed!</h2>
        <p>Order #@Model.OrderId has been paid securely. Reference: @Model.SpecialReference</p>
    }
    else if (Model.Status == ShopPay.Domain.Entities.PaymentStatus.Failed)
    {
        <h2>Payment Declined</h2>
        <p>Reason: @(Model.FailureReason ?? "Your bank declined the transaction.")</p>
        <a href="/Checkout/Retry/@Model.OrderId">Try Another Payment Method</a>
    }
    else
    {
        <h2 id="heading">Confirming your payment...</h2>
        <p id="subtext">Please wait a moment while we receive bank confirmation.</p>
    }
</div>

<script>
    const box = document.getElementById("status-box");
    if (box.dataset.status === "PendingPayment") {
        let attempts = 0;
        const timer = setInterval(async () => {
            attempts++;
            const res = await fetch(`/api/orders/${box.dataset.orderId}/payment-status`);
            if (res.ok) {
                const data = await res.json();
                if (data.status !== "PendingPayment") {
                    clearInterval(timer);
                    window.location.reload();
                }
            }
            if (attempts >= 10) {
                clearInterval(timer);
                document.getElementById("heading").textContent = "Payment Processing";
                document.getElementById("subtext").textContent =
                    "Your bank is still confirming. We will email your receipt automatically.";
            }
        }, 1500);
    }
</script>
```

---

### 15.4 Admin Operations API (Capture, Void, Partial Refund)

```csharp
// File: src/ShopPay.Web/Controllers/AdminPaymentsController.cs
using Microsoft.AspNetCore.Authorization;                                // 1
using Microsoft.AspNetCore.Mvc;                                          // 2
using ShopPay.Infrastructure.Payments.Paymob.Operations;                 // 3

namespace ShopPay.Web.Controllers;                                       // 4

[ApiController]                                                          // 5
[Route("api/admin/payments")]                                            // 6
[Authorize(Roles = "FinanceAdmin")]                                      // 7 -> Strictly Admin Only!
public sealed class AdminPaymentsController(PaymobOperationsService ops) : ControllerBase
{
    [HttpPost("{paymentId:long}/capture")]                               // 8
    public async Task<IActionResult> Capture(long paymentId, [FromBody] AmountDto dto, CancellationToken ct)
    {
        await ops.CaptureAsync(paymentId, dto.AmountMinorUnits, ct);
        return Ok(new { message = "Captured successfully." });
    }

    [HttpPost("{paymentId:long}/void")]                                  // 9
    public async Task<IActionResult> Void(long paymentId, CancellationToken ct)
    {
        await ops.VoidAsync(paymentId, ct);
        return Ok(new { message = "Voided successfully." });
    }

    [HttpPost("{paymentId:long}/refund")]                                // 10
    public async Task<IActionResult> Refund(long paymentId, [FromBody] AmountDto dto, CancellationToken ct)
    {
        await ops.RefundAsync(paymentId, dto.AmountMinorUnits, ct);
        return Ok(new { message = "Refunded successfully." });
    }
}

public sealed record AmountDto(long AmountMinorUnits);                   // 11
```

---

### 15.5 Complete Live Sandbox Walkthrough (Order → Pay → Webhook → Partial Refund)

Run this exact 7-step verification right on your machine:

1. **Create Database:**
   ```powershell
   dotnet ef migrations add InitialPaymentLedger -p src/ShopPay.Infrastructure -s src/ShopPay.Web
   dotnet ef database update -p src/ShopPay.Infrastructure -s src/ShopPay.Web
   ```
2. **Start Tunnel:** `ngrok http https://localhost:7150` → copy `https://xxxx.ngrok-free.app` into `Paymob:NotificationUrl` and `Paymob:RedirectionUrl`, and open `http://127.0.0.1:4040`.
3. **Run App:** `dotnet run --project src/ShopPay.Web`.
4. **Create & Pay Order:** Submit checkout for a `250.00 EGP` order (`25000` piastres). Watch browser redirect to Paymob Unified Checkout.
5. **Enter Sandbox Visa:** `4111 1111 1111 1111`, Expiry `01/39`, CVV `123`, approve 3DS simulator.
6. **Inspect Everything:**
   - Check `http://127.0.0.1:4040`: see Paymob's `POST /api/webhooks/paymob?hmac=...` returning **`200 OK`** in < 50ms!
   - Click **"Replay"** in `ngrok` Inspector 3 times → verify SQL Server `PaymentAuditLogs` still recorded only **ONE** `Pending → Succeeded` transition (idempotency proven live!).
   - Query SQL Server: `Orders.Status == Paid`, `PaymentTransactions.Status == Succeeded`, `CapturedMinorUnits == 25000`, `PaymentWebhookEvents.IsProcessed == 1`.
7. **Issue Partial Refund:** Call `POST /api/admin/payments/{id}/refund` with `{ "amountMinorUnits": 10000 }` (`100.00 EGP`) → verify `Status == PartiallyRefunded`, `RefundedMinorUnits == 10000`, and attempting to refund `20000` more is cleanly blocked by your Refund Ceiling Invariant!

---

### 15.6 Capstone Portfolio Extensions

Ready to push even further? Try implementing these three upgrades on top of `ShopPay`:
1. **Transactional Outbox for Order Fulfillment Emails:** Publish an `OrderPaidDomainEvent` in the same SQL transaction as `Order.Status = Paid`, and send receipts asynchronously via a dedicated worker.
2. **Plug in a Second Gateway (`StripePaymentGateway`):** Implement `IPaymentGateway` for Stripe USD checkout and register `AddKeyedScoped<IPaymentGateway, StripePaymentGateway>("stripe")` — watch `PaymentGatewayRouter` automatically route USD orders to Stripe and EGP/SAR/AED orders to Paymob!
3. **Admin Financial Dashboard (MVC/Blazor):** Display daily gross volume, success rate, refund ratio, and a "Manual Reconcile" button for any stale `Pending` row.

---

# Appendices

## Appendix A: The Complete Paymob & .NET Payment Master Cheat Sheet

### 1. Regional Base URLs & Currencies
| Region | Currency | Minor Scale | Base URL |
| --- | --- | --- | --- |
| Egypt | `EGP` | `100` (piastres) | `https://accept.paymob.com` |
| KSA | `SAR` | `100` (halalas) | `https://ksa.paymob.com` |
| UAE | `AED` | `100` (fils) | `https://uae.paymob.com` |
| Oman | `OMR` | `1000` (baisa!) | `https://oman.paymob.com` |

### 2. Every Paymob Endpoint at a Glance
| Operation | Method & Path | Auth Mechanism |
| --- | --- | --- |
| **Create Intention (Modern)** | `POST /v1/intention/` | Header: `Authorization: Token <SecretKey>` |
| **Unified Checkout Redirect** | `GET /unifiedcheckout/?publicKey=<PK>&clientSecret=<CS>` | Public Key + Single-Use Client Secret |
| **Classic Step 1: Auth Token** | `POST /api/auth/tokens` | Body: `{ "api_key": "<ApiKey>" }` (valid 60m; cache 55m) |
| **Classic Step 2: Register Order** | `POST /api/ecommerce/orders` | Body: `auth_token` |
| **Classic Step 3: Payment Key** | `POST /api/acceptance/payment_keys` | Body: `auth_token` |
| **Classic Card Iframe** | `GET /api/acceptance/iframes/{iframeId}?payment_token={key}` | Payment Key |
| **Wallet / Kiosk / MOTO Pay** | `POST /api/acceptance/payments/pay` | Body: `payment_token` + `source` (`WALLET` / `AGGREGATOR` / `Token`) |
| **Capture Authorized Payment** | `POST /api/acceptance/capture` | Header: `Authorization: Token <SecretKey>` |
| **Void Unsettled Payment** | `POST /api/acceptance/void` | Header: `Authorization: Token <SecretKey>` |
| **Refund Settled Payment** | `POST /api/acceptance/refund` | Header: `Authorization: Token <SecretKey>` |
| **Transaction Inquiry** | `GET /api/acceptance/transactions/{id}` | Header: `Authorization: Token <SecretKey>` |
| **Order Card Tokens Inquiry** | `POST /api/acceptance/order_card_tokens` | Body: `auth_token`, `order_id` |

### 3. HMAC-SHA512 Exact Concatenation Orders
- **Transaction POST / GET (20 fields, NO separator, lowercase booleans):**
  `amount_cents` + `created_at` + `currency` + `error_occured` + `has_parent_transaction` + `id` *(obj.id)* + `integration_id` + `is_3d_secure` + `is_auth` + `is_capture` + `is_refunded` + `is_standalone_payment` + `is_voided` + `order.id` *(`order`/`order_id` on GET)* + `owner` + `pending` + `source_data.pan` + `source_data.sub_type` + `source_data.type` + `success`
- **Card Token Callback `TOKEN` (8 fields, NO separator):**
  `card_subtype` + `created_at` + `email` + `id` + `masked_pan` + `merchant_id` + `order_id` + `token`
- **Comparison:** `CryptographicOperations.FixedTimeEquals(HMACSHA512.HashData(secret, msg), Convert.FromHexString(receivedHmac))`

### 4. Sandbox Test Credentials
- **Visa:** `4111 1111 1111 1111` | **Mastercard:** `5123 4567 8901 2346` / `5123 4500 0000 0008` | **Exp:** `01/39` | **CVV:** `123`
- **Mobile Wallet:** Phone `01010101010` | MPIN `123456` | OTP `123456`

---

## Appendix B: Master Payment & Paymob Glossary (A–Z)

- **3D Secure 2 (3DS2):** EMV protocol verifying cardholder identity (frictionless or SMS/app OTP) and shifting fraud liability to the issuing bank.
- **Acquiring Bank (Acquirer):** Merchant's licensed financial institution that settles card funds into merchant payouts.
- **Authorization (Auth):** Instant approval + temporary hold on customer card funds prior to capture/settlement.
- **Capture:** Finalizing an authorized hold (full or partial) so funds enter bank settlement.
- **Chargeback:** Bank-initiated forced reversal triggered when a cardholder disputes a charge with their issuing bank.
- **CIT / MIT:** Customer-Initiated Transaction (buyer present) vs. Merchant-Initiated Transaction (background recurring billing).
- **Client Secret (`egy_csk_...`):** Single-use session token returned by Paymob `POST /v1/intention/` to open Unified Checkout.
- **Dunning:** Spaced retry + notification workflow for recovering failed recurring subscription charges.
- **HMAC-SHA512:** Keyed cryptographic authentication tag proving Paymob sent an unmodified callback.
- **Idempotency Key:** Client-generated unique key ensuring retries/double-clicks execute a financial action at most once.
- **Integration ID:** Paymob numeric identifier mapping to one specific payment method in either Test or Live mode.
- **Issuing Bank (Issuer):** Customer's bank that issued the card and approves/declines transactions.
- **Minor Units:** Smallest indivisible integer unit of a currency (piastres for EGP, halalas for SAR, fils for AED, baisa/1000 for OMR).
- **MOTO:** Mail Order / Telephone Order — Paymob integration enabling headless server-to-server charges against saved card tokens.
- **PAN:** Primary Account Number (the 16-digit card number — never store or log!).
- **PayFac (Payment Facilitator):** Aggregator like Paymob onboarding sub-merchants under master acquiring agreements.
- **PCI-DSS (SAQ-A):** Security standard for card data; SAQ-A is the lightest compliance level achieved by hosted checkouts/iframes.
- **Reconciliation:** Periodic background job querying Paymob's Inquiry API to resolve stale `Pending` transactions if webhooks were dropped.
- **Settlement:** End-of-day/T+N actual inter-bank transfer of captured funds to the merchant's payout account.
- **Special Reference / Merchant Order ID:** Unique merchant-generated per-attempt reference linking Paymob webhooks to local `PaymentTransaction` rows.
- **Tokenization:** Replacing sensitive PAN data with a merchant-scoped opaque surrogate token in Paymob's PCI vault.
- **Void:** Canceling 100% of an authorized or unsettled transaction *before* bank batch settlement.

---

## Appendix C: Senior .NET Payment Integration Interview Bank (20 Questions & Model Answers)

1. **Q: Why should you never mark an order Paid inside the browser redirect URL (`GET /checkout/result`)?**
   - *A:* First, browser redirects can be forged/replayed; second, if the customer's connection drops or they close the tab right after 3DS approval, the redirect never fires even though their card was debited; third, async methods like Kiosk have no browser redirect. Only HMAC-verified server-to-server webhooks + reconciliation inquiry are authoritative.
2. **Q: Explain what happens when a customer's browser arrives at `/checkout/result` BEFORE the Paymob webhook arrives.**
   - *A:* The return page reads SQL Server, sees `PendingPayment`, renders a "Confirming your payment..." spinner, and polls a lightweight `GET /api/orders/{id}/payment-status` endpoint every ~1.5s until the webhook commits the `Paid` status.
3. **Q: Why does C#'s `bool.ToString()` break Paymob HMAC verification?**
   - *A:* C# emits `"True"` / `"False"` (capitalized), whereas Paymob signs lowercase `"true"` / `"false"`. Reading raw `JsonElement` values and emitting `"true"` / `"false"` fixes it permanently.
4. **Q: Why should you NEVER deserialize `created_at` into `DateTime` before verifying Paymob's HMAC?**
   - *A:* Re-formatting a parsed `DateTime` can alter fractional second precision or append timezone markers (`Z` / `+00:00`), changing the concatenated string and breaking HMAC verification.
5. **Q: Why use `CryptographicOperations.FixedTimeEquals` instead of `==` for HMAC comparison?**
   - *A:* `==` short-circuits on the first mismatched character, leaking timing side-channel information. `FixedTimeEquals` always compares all bytes in constant time.
6. **Q: How do you prevent duplicate order fulfillment if Paymob sends the exact same webhook twice in parallel?**
   - *A:* Insert into `PaymentWebhookEvents` with a database-enforced `UNIQUE` index on `ExternalEventKey` (`TX:{id}:{action}`) before applying changes, catching unique violation cleanly and returning `200 OK`.
7. **Q: Why should `Order` have a 1-to-Many relationship with `PaymentTransaction` instead of storing payment fields on `Order`?**
   - *A:* A single order often has multiple attempts (card declined → retry with another card or wallet). Each attempt needs its own `SpecialReference`, `PaymobOrderId`, and audit history.
8. **Q: Why is `double` forbidden for money in .NET payment systems?**
   - *A:* `double` is binary floating point (IEEE-754) and cannot represent base-10 decimals like `0.10` or `19.99` accurately (`(int)(2.30 * 100) == 229`). Use integer `long` minor units + ISO-4217 currency scale (`decimal` for major display/tax math).
9. **Q: What is the difference between Void and Refund?**
   - *A:* Void cancels 100% of an authorized/unsettled transaction *before* daily bank batch settlement (fast, typically fee-free). Refund reverses a *settled* transaction (supports full or partial amounts, takes 3–14 business days).
10. **Q: Why should Polly automatic retries be DISABLED on Refund, Capture, and MOTO Pay endpoints?**
    - *A:* HTTP timeouts are ambiguous — Paymob may have already processed the money transfer while only the response was lost. Retrying blindly risks double-charging or double-refunding.
11. **Q: How does Paymob's Modern Intention API differ from the Classic 3-Step Accept API?**
    - *A:* Intention API takes 1 call (`POST /v1/intention/` with `Authorization: Token <SecretKey>`), supports multiple payment methods in Unified Checkout, and allows dynamic callback URLs per request. Classic requires 3 calls (`/auth/tokens` → `/orders` → `/payment_keys`) plus caching the 60-min auth token.
12. **Q: How do you safely cache Paymob's 60-minute Classic `auth_token` under high concurrency?**
    - *A:* Store in `IMemoryCache` for 55 minutes using double-checked locking with `SemaphoreSlim.WaitAsync` to prevent cache stampedes without blocking thread-pool threads.
13. **Q: How do you stay in PCI-DSS SAQ-A when implementing Saved Cards ("Remember my card")?**
    - *A:* Let Paymob collect the card on its hosted checkout, receive the verified 8-field `TOKEN` webhook, and store only Paymob's opaque `token`, `masked_pan`, and `card_subtype` — never raw PAN or CVV.
14. **Q: What is the difference between CIT and MIT saved-card charges?**
    - *A:* CIT (Customer-Initiated) occurs during interactive checkout with the buyer present; MIT (Merchant-Initiated) occurs offline for recurring subscriptions via an approved MOTO integration.
15. **Q: What happens if your production server is down for 5 minutes and misses 3 Paymob webhooks?**
    - *A:* Your `PaymentReconciliationWorker` (`BackgroundService` + `PeriodicTimer`) sweeps stale `Pending` transactions (>10 min old) and polls Paymob's Transaction Inquiry API to heal local state automatically.
16. **Q: Why should webhook handlers acknowledge `200 OK` fast and offload heavy work to a queue/background worker?**
    - *A:* Long synchronous handlers (PDF generation, SMTP emails) cause Paymob's webhook HTTP call to time out, triggering duplicate retry storms.
17. **Q: Why must `special_reference` / `merchant_order_id` be unique per payment *attempt*, not per `OrderId`?**
    - *A:* Paymob enforces uniqueness on `special_reference`/`merchant_order_id`. If attempt 1 declines and you reuse `ORD-42`, Paymob rejects attempt 2 with `422 duplicate`.
18. **Q: How do you validate `PaymobSettings` so a missing `HmacSecret` never silently reaches production?**
    - *A:* Bind to a strongly-typed `PaymobSettings` class with `[Required]` DataAnnotations, custom HTTPS & Test/Live key consistency validators, and `.ValidateOnStart()`.
19. **Q: How do you architect a `.NET 10` app to support Paymob today and Stripe/Fawry tomorrow without rewriting controllers?**
    - *A:* Define a provider-agnostic `IPaymentGateway` in `Application`, implement adapters in `Infrastructure`, register via `.AddKeyedScoped<IPaymentGateway, ...>(key)`, and route dynamically via `IPaymentGatewayRouter`.
20. **Q: What are the top 3 production metrics/alerts you configure on Day 1 for a payment system?**
    - *A:* (1) HMAC rejection spike (`shoppay.webhooks.hmac_rejected`) indicating attack or misconfigured secret; (2) sudden drop in payment success rate indicating gateway/bank outage; (3) growth in stale `Pending` transactions indicating blocked webhooks (e.g., WAF/Cloudflare rule).

---

## Appendix D: Official Documentation & Further Reading

- **Paymob Official Developer Documentation:** https://developers.paymob.com/
- **Paymob Regional Merchant Portals:** Egypt (`https://accept.paymob.com`), KSA (`https://ksa.paymob.com`), UAE (`https://uae.paymob.com`), Oman (`https://oman.paymob.com`)
- **Microsoft Docs — `IHttpClientFactory` & `Microsoft.Extensions.Http.Resilience`:** https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience
- **Microsoft Docs — `CryptographicOperations.FixedTimeEquals`:** https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.cryptographicoperations.fixedtimeequals
- **Microsoft Docs — Keyed Dependency Injection in .NET:** https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection
- **Microsoft Docs — Visual Studio Dev Tunnels:** https://learn.microsoft.com/en-us/connectors/custom-connectors/port-tunneling
- **PCI Security Standards Council (SAQ-A Overview):** https://www.pcisecuritystandards.org/

---

*End of Guide — Congratulations! You now hold the complete, production-grade blueprint for integrating Paymob (and any modern payment gateway) into `.NET 10` applications from absolute zero to enterprise mastery.*
