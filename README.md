# 💳 Payment Integration Guide: Stripe & Razorpay
### Complete Reference — JavaScript & TypeScript

---

## 📚 Table of Contents

1. [Overview & Theory](#1-overview--theory)
2. [How Payment Gateways Work](#2-how-payment-gateways-work)
3. [Environment Setup](#3-environment-setup)
4. [Stripe Integration — JavaScript](#4-stripe-integration--javascript)
5. [Stripe Integration — TypeScript](#5-stripe-integration--typescript)
6. [Razorpay Integration — JavaScript](#6-razorpay-integration--javascript)
7. [Razorpay Integration — TypeScript](#7-razorpay-integration--typescript)
8. [Webhook Handling](#8-webhook-handling)
9. [Frontend Integration](#9-frontend-integration)
10. [Error Handling](#10-error-handling)
11. [Security Best Practices](#11-security-best-practices)
12. [Testing Guide](#12-testing-guide)
13. [Comparison: Stripe vs Razorpay](#13-comparison-stripe-vs-razorpay)
14. [Common Patterns & FAQs](#14-common-patterns--faqs)

---

## 1. Overview & Theory

### What is a Payment Gateway?

A **payment gateway** is a technology that captures and transfers payment data from the customer to the acquiring bank. It acts as the middleman between your application and the financial institutions.

```
Customer → Your App → Payment Gateway → Bank Network → Acquiring Bank
                              ↕
                     Card Networks (Visa/MC)
```

### Key Concepts

| Term | Meaning |
|------|---------|
| **Charge / Payment Intent** | A record of money movement from customer to merchant |
| **Customer** | A stored entity with billing info (card, address) |
| **Webhook** | HTTP callbacks triggered by payment events |
| **Idempotency Key** | Prevents duplicate charges on retried requests |
| **3D Secure (3DS)** | Extra authentication layer (OTP/redirect) for card payments |
| **Capture vs Authorize** | Authorize = reserve funds; Capture = actually charge |
| **Refund** | Return money to customer after a charge |
| **Subscription** | Recurring billing on a schedule |

### PCI DSS Compliance

Both Stripe and Razorpay are **PCI DSS Level 1** compliant (highest level). This means:
- You should **never** send raw card numbers to your own server.
- Use their hosted elements/dropins so card data goes directly to their servers.
- Your server only sees a **token** or **payment method ID**, never actual card numbers.

---

## 2. How Payment Gateways Work

### Stripe Payment Flow

```
1. Frontend loads Stripe.js
2. User enters card details in Stripe Elements (card data never touches your server)
3. Stripe.js tokenizes card → returns PaymentMethod ID
4. Frontend sends PaymentMethod ID to YOUR backend
5. Backend calls Stripe API to create PaymentIntent
6. If 3DS required → redirect/popup for authentication
7. Frontend confirms payment
8. Stripe sends webhook → your server updates order status
```

### Razorpay Payment Flow

```
1. Backend creates an Order via Razorpay API
2. Frontend loads Razorpay checkout with Order ID
3. User pays (card/UPI/netbanking/wallet)
4. Razorpay returns payment_id, order_id, signature
5. Frontend sends all three to YOUR backend
6. Backend VERIFIES the signature (HMAC SHA256)
7. If valid → mark order as paid in your DB
8. Razorpay sends webhook for async confirmation
```

---

## 3. Environment Setup

### Prerequisites

```bash
Node.js >= 16.x
npm or yarn
Express.js (for backend examples)
```

### Install Dependencies

**JavaScript:**
```bash
# Stripe
npm install stripe @stripe/stripe-js express dotenv body-parser

# Razorpay
npm install razorpay express dotenv body-parser crypto
```

**TypeScript:**
```bash
# Stripe
npm install stripe @stripe/stripe-js express dotenv body-parser
npm install --save-dev typescript @types/node @types/express ts-node

# Razorpay
npm install razorpay express dotenv body-parser crypto
npm install --save-dev typescript @types/node @types/express ts-node
# Note: Razorpay has its own types bundled
```

### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### .env File

```env
# ---- STRIPE ----
STRIPE_SECRET_KEY=sk_test_YOUR_STRIPE_SECRET_KEY_HERE
STRIPE_PUBLISHABLE_KEY=publishable key here
STRIPE_WEBHOOK_SECRET=secret here

# ---- RAZORPAY ----
RAZORPAY_KEY_ID=here
RAZORPAY_KEY_SECRET=
RAZORPAY_WEBHOOK_SECRET=your_webhook_secret

# ---- APP ----
PORT=3000
NODE_ENV=development
```

> ⚠️ **Never commit `.env` to version control.** Add it to `.gitignore`.

---

## 4. Stripe Integration — JavaScript

### 4.1 Backend — Create Payment Intent

```javascript
// stripe-backend.js
const express = require('express');
const Stripe = require('stripe');
require('dotenv').config();

const app = express();
app.use(express.json());

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY, {
  apiVersion: '2023-10-16',
});

/**
 * POST /create-payment-intent
 * Creates a PaymentIntent on Stripe and returns client_secret to frontend.
 * The frontend uses this client_secret to confirm the payment.
 */
app.post('/create-payment-intent', async (req, res) => {
  const { amount, currency = 'usd', metadata = {} } = req.body;

  // amount must be in the smallest currency unit (cents for USD, paise for INR)
  // e.g., $10.00 = 1000 cents

  try {
    const paymentIntent = await stripe.paymentIntents.create({
      amount,            // e.g., 1000 for $10.00
      currency,          // 'usd', 'inr', 'gbp', etc.
      automatic_payment_methods: { enabled: true },
      metadata,          // optional key-value pairs you want to store
    });

    res.json({ clientSecret: paymentIntent.client_secret });
  } catch (error) {
    console.error('Stripe PaymentIntent error:', error.message);
    res.status(500).json({ error: error.message });
  }
});

app.listen(process.env.PORT || 3000, () => {
  console.log('Server running on port', process.env.PORT || 3000);
});
```

---

### 4.2 Backend — Create a Customer

```javascript
// A Stripe Customer lets you save cards and reuse them
app.post('/create-customer', async (req, res) => {
  const { email, name, phone } = req.body;

  try {
    const customer = await stripe.customers.create({
      email,
      name,
      phone,
      metadata: { source: 'my-app' },
    });

    // Store customer.id in your database linked to the user
    res.json({ customerId: customer.id });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

---

### 4.3 Backend — Charge Existing Customer

```javascript
// Attach payment method to customer and create intent
app.post('/charge-customer', async (req, res) => {
  const { customerId, paymentMethodId, amount, currency = 'usd' } = req.body;

  try {
    // Attach the payment method to the customer (first time only)
    await stripe.paymentMethods.attach(paymentMethodId, {
      customer: customerId,
    });

    // Set as default payment method
    await stripe.customers.update(customerId, {
      invoice_settings: { default_payment_method: paymentMethodId },
    });

    // Create and confirm the payment intent immediately
    const paymentIntent = await stripe.paymentIntents.create({
      amount,
      currency,
      customer: customerId,
      payment_method: paymentMethodId,
      confirm: true, // Confirm immediately
      return_url: 'https://yoursite.com/payment-success', // For 3DS redirect
    });

    res.json({ paymentIntent });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

---

### 4.4 Backend — Refund a Charge

```javascript
// POST /refund
app.post('/refund', async (req, res) => {
  const { paymentIntentId, amount } = req.body;
  // amount is optional — omit to refund the full charge

  try {
    const refund = await stripe.refunds.create({
      payment_intent: paymentIntentId,
      amount, // partial refund if provided (in cents)
    });

    res.json({ refundId: refund.id, status: refund.status });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

---

### 4.5 Backend — Create Subscription

```javascript
// POST /create-subscription
app.post('/create-subscription', async (req, res) => {
  const { customerId, priceId } = req.body;
  // priceId is created in your Stripe Dashboard or via API

  try {
    const subscription = await stripe.subscriptions.create({
      customer: customerId,
      items: [{ price: priceId }],
      payment_behavior: 'default_incomplete',
      payment_settings: {
        save_default_payment_method: 'on_subscription',
      },
      expand: ['latest_invoice.payment_intent'], // Get client_secret for frontend
    });

    const clientSecret =
      subscription.latest_invoice.payment_intent.client_secret;

    res.json({
      subscriptionId: subscription.id,
      clientSecret,
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

---

## 5. Stripe Integration — TypeScript

### 5.1 Types & Interfaces

```typescript
// src/types/stripe.types.ts

export interface CreatePaymentIntentRequest {
  amount: number;           // in smallest currency unit (cents, paise)
  currency: string;         // 'usd' | 'inr' | 'gbp' | etc.
  customerId?: string;      // optional Stripe customer ID
  metadata?: Record<string, string>;
}

export interface CreatePaymentIntentResponse {
  clientSecret: string;
  paymentIntentId: string;
}

export interface CreateCustomerRequest {
  email: string;
  name: string;
  phone?: string;
}

export interface CreateCustomerResponse {
  customerId: string;
}

export interface RefundRequest {
  paymentIntentId: string;
  amount?: number; // partial refund amount in cents; omit for full refund
}

export interface RefundResponse {
  refundId: string;
  status: string;
  amount: number;
}

export interface SubscriptionRequest {
  customerId: string;
  priceId: string;
}

export interface SubscriptionResponse {
  subscriptionId: string;
  clientSecret: string;
  status: string;
}
```

---

### 5.2 Stripe Service Class (TypeScript)

```typescript
// src/services/stripe.service.ts
import Stripe from 'stripe';
import {
  CreatePaymentIntentRequest,
  CreatePaymentIntentResponse,
  CreateCustomerRequest,
  CreateCustomerResponse,
  RefundRequest,
  RefundResponse,
  SubscriptionRequest,
  SubscriptionResponse,
} from '../types/stripe.types';

export class StripeService {
  private stripe: Stripe;

  constructor(secretKey: string) {
    this.stripe = new Stripe(secretKey, {
      apiVersion: '2023-10-16',
      typescript: true,
    });
  }

  /**
   * Creates a PaymentIntent.
   * Returns a client_secret that the frontend uses to confirm the payment.
   */
  async createPaymentIntent(
    data: CreatePaymentIntentRequest
  ): Promise<CreatePaymentIntentResponse> {
    const { amount, currency, customerId, metadata } = data;

    const params: Stripe.PaymentIntentCreateParams = {
      amount,
      currency,
      automatic_payment_methods: { enabled: true },
    };

    if (customerId) params.customer = customerId;
    if (metadata) params.metadata = metadata;

    const paymentIntent = await this.stripe.paymentIntents.create(params);

    return {
      clientSecret: paymentIntent.client_secret!,
      paymentIntentId: paymentIntent.id,
    };
  }

  /**
   * Creates a Stripe Customer record.
   * Store the returned customerId in your database.
   */
  async createCustomer(
    data: CreateCustomerRequest
  ): Promise<CreateCustomerResponse> {
    const customer = await this.stripe.customers.create({
      email: data.email,
      name: data.name,
      phone: data.phone,
    });

    return { customerId: customer.id };
  }

  /**
   * Retrieves a customer by ID.
   */
  async getCustomer(customerId: string): Promise<Stripe.Customer | Stripe.DeletedCustomer> {
    return this.stripe.customers.retrieve(customerId);
  }

  /**
   * Issues a refund for a PaymentIntent.
   */
  async refundPayment(data: RefundRequest): Promise<RefundResponse> {
    const params: Stripe.RefundCreateParams = {
      payment_intent: data.paymentIntentId,
    };

    if (data.amount !== undefined) {
      params.amount = data.amount;
    }

    const refund = await this.stripe.refunds.create(params);

    return {
      refundId: refund.id,
      status: refund.status ?? 'unknown',
      amount: refund.amount,
    };
  }

  /**
   * Creates a Subscription for a customer.
   */
  async createSubscription(
    data: SubscriptionRequest
  ): Promise<SubscriptionResponse> {
    const subscription = await this.stripe.subscriptions.create({
      customer: data.customerId,
      items: [{ price: data.priceId }],
      payment_behavior: 'default_incomplete',
      payment_settings: {
        save_default_payment_method: 'on_subscription',
      },
      expand: ['latest_invoice.payment_intent'],
    });

    const latestInvoice = subscription.latest_invoice as Stripe.Invoice;
    const paymentIntent = latestInvoice.payment_intent as Stripe.PaymentIntent;

    return {
      subscriptionId: subscription.id,
      clientSecret: paymentIntent.client_secret!,
      status: subscription.status,
    };
  }

  /**
   * Cancels a subscription immediately.
   */
  async cancelSubscription(subscriptionId: string): Promise<{ canceled: boolean }> {
    const subscription = await this.stripe.subscriptions.cancel(subscriptionId);
    return { canceled: subscription.status === 'canceled' };
  }

  /**
   * Verifies a Stripe webhook signature.
   * Always use this before processing webhook events!
   */
  constructWebhookEvent(
    payload: Buffer,
    signature: string,
    webhookSecret: string
  ): Stripe.Event {
    return this.stripe.webhooks.constructEvent(payload, signature, webhookSecret);
  }
}
```

---

### 5.3 Express Router (TypeScript)

```typescript
// src/routes/stripe.routes.ts
import { Router, Request, Response } from 'express';
import { StripeService } from '../services/stripe.service';

const router = Router();
const stripeService = new StripeService(process.env.STRIPE_SECRET_KEY!);

// POST /stripe/payment-intent
router.post('/payment-intent', async (req: Request, res: Response) => {
  try {
    const result = await stripeService.createPaymentIntent(req.body);
    res.json(result);
  } catch (error: unknown) {
    const message = error instanceof Error ? error.message : 'Unknown error';
    res.status(500).json({ error: message });
  }
});

// POST /stripe/customer
router.post('/customer', async (req: Request, res: Response) => {
  try {
    const result = await stripeService.createCustomer(req.body);
    res.json(result);
  } catch (error: unknown) {
    const message = error instanceof Error ? error.message : 'Unknown error';
    res.status(500).json({ error: message });
  }
});

// POST /stripe/refund
router.post('/refund', async (req: Request, res: Response) => {
  try {
    const result = await stripeService.refundPayment(req.body);
    res.json(result);
  } catch (error: unknown) {
    const message = error instanceof Error ? error.message : 'Unknown error';
    res.status(500).json({ error: message });
  }
});

// POST /stripe/subscription
router.post('/subscription', async (req: Request, res: Response) => {
  try {
    const result = await stripeService.createSubscription(req.body);
    res.json(result);
  } catch (error: unknown) {
    const message = error instanceof Error ? error.message : 'Unknown error';
    res.status(500).json({ error: message });
  }
});

export default router;
```

---

## 6. Razorpay Integration — JavaScript

### 6.1 Theory: Razorpay Order & Signature Verification

Razorpay's security model is different from Stripe's:

1. **You create an Order** on your backend first → get `order_id`
2. **Frontend opens checkout** using `order_id`
3. **After payment**, Razorpay returns 3 values: `razorpay_payment_id`, `razorpay_order_id`, `razorpay_signature`
4. **You MUST verify the signature** on your backend using HMAC-SHA256:

```
HMAC_SHA256(order_id + "|" + payment_id, your_key_secret) === razorpay_signature
```

If the signature doesn't match → payment is forged. Reject it.

---

### 6.2 Backend — Create Order

```javascript
// razorpay-backend.js
const express = require('express');
const Razorpay = require('razorpay');
const crypto = require('crypto');
require('dotenv').config();

const app = express();
app.use(express.json());

const razorpay = new Razorpay({
  key_id: process.env.RAZORPAY_KEY_ID,
  key_secret: process.env.RAZORPAY_KEY_SECRET,
});

/**
 * POST /razorpay/create-order
 * Creates a Razorpay Order.
 * The order_id is passed to frontend to initialize checkout.
 */
app.post('/razorpay/create-order', async (req, res) => {
  const { amount, currency = 'INR', receipt, notes = {} } = req.body;

  // amount must be in PAISE for INR (smallest unit)
  // e.g., ₹500 = 50000 paise

  const options = {
    amount,             // e.g., 50000 for ₹500
    currency,           // 'INR', 'USD', 'SGD', etc.
    receipt,            // your internal order/receipt ID string
    notes,              // optional metadata object
  };

  try {
    const order = await razorpay.orders.create(options);
    res.json({
      orderId: order.id,            // pass this to frontend
      amount: order.amount,
      currency: order.currency,
    });
  } catch (error) {
    console.error('Razorpay order error:', error);
    res.status(500).json({ error: error.message });
  }
});
```

---

### 6.3 Backend — Verify Payment Signature

```javascript
/**
 * POST /razorpay/verify-payment
 * MUST be called after frontend completes payment.
 * Verifies the HMAC-SHA256 signature to confirm authenticity.
 */
app.post('/razorpay/verify-payment', (req, res) => {
  const {
    razorpay_order_id,
    razorpay_payment_id,
    razorpay_signature,
  } = req.body;

  // Recreate the signature using your secret key
  const body = razorpay_order_id + '|' + razorpay_payment_id;

  const expectedSignature = crypto
    .createHmac('sha256', process.env.RAZORPAY_KEY_SECRET)
    .update(body)
    .digest('hex');

  const isValid = expectedSignature === razorpay_signature;

  if (isValid) {
    // ✅ Signature verified — update your DB, fulfill order
    res.json({ verified: true, paymentId: razorpay_payment_id });
  } else {
    // ❌ Signature mismatch — reject the payment
    res.status(400).json({ verified: false, error: 'Invalid payment signature' });
  }
});
```

---

### 6.4 Backend — Fetch Payment Details

```javascript
// GET /razorpay/payment/:paymentId
app.get('/razorpay/payment/:paymentId', async (req, res) => {
  try {
    const payment = await razorpay.payments.fetch(req.params.paymentId);
    res.json({
      id: payment.id,
      amount: payment.amount,
      currency: payment.currency,
      status: payment.status,   // 'created' | 'authorized' | 'captured' | 'refunded' | 'failed'
      method: payment.method,   // 'card' | 'upi' | 'netbanking' | 'wallet'
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

---

### 6.5 Backend — Capture Payment

```javascript
// Razorpay payments can be in 'authorized' state (card payments)
// You need to CAPTURE them to actually deduct money

// POST /razorpay/capture
app.post('/razorpay/capture', async (req, res) => {
  const { paymentId, amount, currency = 'INR' } = req.body;

  try {
    const payment = await razorpay.payments.capture(paymentId, amount, currency);
    res.json({ status: payment.status, paymentId: payment.id });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

---

### 6.6 Backend — Refund Payment

```javascript
// POST /razorpay/refund
app.post('/razorpay/refund', async (req, res) => {
  const { paymentId, amount, notes = {} } = req.body;
  // amount is optional; omit for full refund (in paise)

  try {
    const refund = await razorpay.payments.refund(paymentId, {
      amount,  // partial refund amount in paise; omit for full refund
      notes,
    });

    res.json({
      refundId: refund.id,
      status: refund.status,    // 'pending' | 'processed' | 'failed'
      amount: refund.amount,
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

---

### 6.7 Backend — Razorpay Subscription

```javascript
// Razorpay Subscriptions require a Plan ID created in the dashboard

// POST /razorpay/subscription
app.post('/razorpay/subscription', async (req, res) => {
  const { planId, totalCount, quantity = 1, startAt, notes = {} } = req.body;

  try {
    const subscription = await razorpay.subscriptions.create({
      plan_id: planId,       // created in Razorpay Dashboard
      total_count: totalCount, // number of billing cycles (e.g., 12 for 1 year monthly)
      quantity,
      start_at: startAt,     // Unix timestamp; null = immediately
      notes,
    });

    res.json({
      subscriptionId: subscription.id,
      status: subscription.status,
      shortUrl: subscription.short_url, // sharable payment link
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

---

## 7. Razorpay Integration — TypeScript

### 7.1 Types & Interfaces

```typescript
// src/types/razorpay.types.ts

export interface CreateRazorpayOrderRequest {
  amount: number;          // in smallest unit (paise for INR)
  currency?: string;       // default 'INR'
  receipt: string;         // your internal reference ID
  notes?: Record<string, string>;
}

export interface CreateRazorpayOrderResponse {
  orderId: string;
  amount: number;
  currency: string;
}

export interface VerifyPaymentRequest {
  razorpay_order_id: string;
  razorpay_payment_id: string;
  razorpay_signature: string;
}

export interface VerifyPaymentResponse {
  verified: boolean;
  paymentId?: string;
  error?: string;
}

export interface RazorpayPaymentDetails {
  id: string;
  amount: number;
  currency: string;
  status: 'created' | 'authorized' | 'captured' | 'refunded' | 'failed';
  method: 'card' | 'upi' | 'netbanking' | 'wallet' | 'emi';
  orderId: string;
}

export interface RazorpayRefundRequest {
  paymentId: string;
  amount?: number;
  notes?: Record<string, string>;
}

export interface RazorpayRefundResponse {
  refundId: string;
  status: string;
  amount: number;
}

export interface RazorpaySubscriptionRequest {
  planId: string;
  totalCount: number;
  quantity?: number;
  startAt?: number;        // Unix timestamp
  notes?: Record<string, string>;
}

export interface RazorpaySubscriptionResponse {
  subscriptionId: string;
  status: string;
  shortUrl: string;
}
```

---

### 7.2 Razorpay Service Class (TypeScript)

```typescript
// src/services/razorpay.service.ts
import Razorpay from 'razorpay';
import crypto from 'crypto';
import {
  CreateRazorpayOrderRequest,
  CreateRazorpayOrderResponse,
  VerifyPaymentRequest,
  VerifyPaymentResponse,
  RazorpayPaymentDetails,
  RazorpayRefundRequest,
  RazorpayRefundResponse,
  RazorpaySubscriptionRequest,
  RazorpaySubscriptionResponse,
} from '../types/razorpay.types';

export class RazorpayService {
  private razorpay: Razorpay;
  private keySecret: string;

  constructor(keyId: string, keySecret: string) {
    this.razorpay = new Razorpay({ key_id: keyId, key_secret: keySecret });
    this.keySecret = keySecret;
  }

  /**
   * Creates a Razorpay Order.
   * The order ID is passed to the frontend to initialize checkout.
   */
  async createOrder(
    data: CreateRazorpayOrderRequest
  ): Promise<CreateRazorpayOrderResponse> {
    const order = await this.razorpay.orders.create({
      amount: data.amount,
      currency: data.currency ?? 'INR',
      receipt: data.receipt,
      notes: data.notes ?? {},
    });

    return {
      orderId: order.id,
      amount: order.amount as number,
      currency: order.currency,
    };
  }

  /**
   * Verifies the Razorpay payment signature using HMAC-SHA256.
   * This MUST be called after every payment to confirm authenticity.
   */
  verifyPayment(data: VerifyPaymentRequest): VerifyPaymentResponse {
    const body = `${data.razorpay_order_id}|${data.razorpay_payment_id}`;

    const expectedSignature = crypto
      .createHmac('sha256', this.keySecret)
      .update(body)
      .digest('hex');

    const isValid = expectedSignature === data.razorpay_signature;

    if (isValid) {
      return { verified: true, paymentId: data.razorpay_payment_id };
    } else {
      return { verified: false, error: 'Signature mismatch — payment may be forged' };
    }
  }

  /**
   * Fetches payment details from Razorpay by payment ID.
   */
  async getPayment(paymentId: string): Promise<RazorpayPaymentDetails> {
    const payment = await this.razorpay.payments.fetch(paymentId);

    return {
      id: payment.id,
      amount: payment.amount as number,
      currency: payment.currency,
      status: payment.status as RazorpayPaymentDetails['status'],
      method: payment.method as RazorpayPaymentDetails['method'],
      orderId: payment.order_id as string,
    };
  }

  /**
   * Captures an authorized payment.
   * Required for card payments if auto-capture is disabled.
   */
  async capturePayment(
    paymentId: string,
    amount: number,
    currency = 'INR'
  ): Promise<{ status: string; paymentId: string }> {
    const payment = await this.razorpay.payments.capture(paymentId, amount, currency);
    return { status: payment.status, paymentId: payment.id };
  }

  /**
   * Issues a refund for a payment.
   */
  async refundPayment(data: RazorpayRefundRequest): Promise<RazorpayRefundResponse> {
    const refund = await this.razorpay.payments.refund(data.paymentId, {
      amount: data.amount,
      notes: data.notes ?? {},
    });

    return {
      refundId: refund.id,
      status: refund.status,
      amount: refund.amount as number,
    };
  }

  /**
   * Creates a Razorpay Subscription.
   */
  async createSubscription(
    data: RazorpaySubscriptionRequest
  ): Promise<RazorpaySubscriptionResponse> {
    const subscription = await this.razorpay.subscriptions.create({
      plan_id: data.planId,
      total_count: data.totalCount,
      quantity: data.quantity ?? 1,
      start_at: data.startAt,
      notes: data.notes ?? {},
    });

    return {
      subscriptionId: subscription.id,
      status: subscription.status,
      shortUrl: subscription.short_url as string,
    };
  }

  /**
   * Verifies a webhook signature from Razorpay.
   */
  verifyWebhookSignature(
    body: string,
    signature: string,
    webhookSecret: string
  ): boolean {
    const expectedSignature = crypto
      .createHmac('sha256', webhookSecret)
      .update(body)
      .digest('hex');

    return expectedSignature === signature;
  }
}
```

---

### 7.3 Express Router (TypeScript)

```typescript
// src/routes/razorpay.routes.ts
import { Router, Request, Response } from 'express';
import { RazorpayService } from '../services/razorpay.service';

const router = Router();
const razorpayService = new RazorpayService(
  process.env.RAZORPAY_KEY_ID!,
  process.env.RAZORPAY_KEY_SECRET!
);

// POST /razorpay/create-order
router.post('/create-order', async (req: Request, res: Response) => {
  try {
    const result = await razorpayService.createOrder(req.body);
    res.json(result);
  } catch (error: unknown) {
    const message = error instanceof Error ? error.message : 'Unknown error';
    res.status(500).json({ error: message });
  }
});

// POST /razorpay/verify-payment
router.post('/verify-payment', (req: Request, res: Response) => {
  try {
    const result = razorpayService.verifyPayment(req.body);
    if (result.verified) {
      res.json(result);
    } else {
      res.status(400).json(result);
    }
  } catch (error: unknown) {
    const message = error instanceof Error ? error.message : 'Unknown error';
    res.status(500).json({ error: message });
  }
});

// GET /razorpay/payment/:paymentId
router.get('/payment/:paymentId', async (req: Request, res: Response) => {
  try {
    const result = await razorpayService.getPayment(req.params.paymentId);
    res.json(result);
  } catch (error: unknown) {
    const message = error instanceof Error ? error.message : 'Unknown error';
    res.status(500).json({ error: message });
  }
});

// POST /razorpay/refund
router.post('/refund', async (req: Request, res: Response) => {
  try {
    const result = await razorpayService.refundPayment(req.body);
    res.json(result);
  } catch (error: unknown) {
    const message = error instanceof Error ? error.message : 'Unknown error';
    res.status(500).json({ error: message });
  }
});

export default router;
```

---

## 8. Webhook Handling

Webhooks are HTTP callbacks sent by Stripe/Razorpay when events happen (payment succeeded, subscription cancelled, etc.). You must verify their authenticity before processing.

### 8.1 Stripe Webhooks

```javascript
// IMPORTANT: Use express.raw() BEFORE express.json() for webhook routes
// because signature verification requires the raw Buffer, not parsed JSON

const express = require('express');
const Stripe = require('stripe');
const app = express();

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

// ✅ Webhook route uses raw body
app.post(
  '/webhooks/stripe',
  express.raw({ type: 'application/json' }),
  (req, res) => {
    const sig = req.headers['stripe-signature'];

    let event;
    try {
      event = stripe.webhooks.constructEvent(
        req.body,                                 // Buffer (raw)
        sig,                                      // Stripe-Signature header
        process.env.STRIPE_WEBHOOK_SECRET         // from Stripe Dashboard
      );
    } catch (err) {
      console.error('Webhook signature verification failed:', err.message);
      return res.status(400).send(`Webhook Error: ${err.message}`);
    }

    // ✅ Signature verified — safe to process the event
    switch (event.type) {
      case 'payment_intent.succeeded': {
        const paymentIntent = event.data.object;
        console.log('Payment succeeded:', paymentIntent.id);
        // Update order status in your DB to "paid"
        break;
      }

      case 'payment_intent.payment_failed': {
        const paymentIntent = event.data.object;
        console.log('Payment failed:', paymentIntent.id);
        // Notify user, update DB status to "failed"
        break;
      }

      case 'customer.subscription.deleted': {
        const subscription = event.data.object;
        console.log('Subscription cancelled:', subscription.id);
        // Revoke access for user in your DB
        break;
      }

      case 'invoice.payment_succeeded': {
        const invoice = event.data.object;
        console.log('Invoice paid:', invoice.id);
        // Extend subscription access in your DB
        break;
      }

      default:
        console.log(`Unhandled event type: ${event.type}`);
    }

    res.json({ received: true });
  }
);
```

---

### 8.2 Razorpay Webhooks

```javascript
// POST /webhooks/razorpay
const crypto = require('crypto');

app.post(
  '/webhooks/razorpay',
  express.raw({ type: 'application/json' }),
  (req, res) => {
    const signature = req.headers['x-razorpay-signature'];
    const body = req.body.toString(); // raw string

    // Verify the signature
    const expectedSig = crypto
      .createHmac('sha256', process.env.RAZORPAY_WEBHOOK_SECRET)
      .update(body)
      .digest('hex');

    if (expectedSig !== signature) {
      return res.status(400).json({ error: 'Invalid webhook signature' });
    }

    const event = JSON.parse(body);

    switch (event.event) {
      case 'payment.captured': {
        const payment = event.payload.payment.entity;
        console.log('Payment captured:', payment.id, 'Amount:', payment.amount);
        // Mark order as paid in your DB
        break;
      }

      case 'payment.failed': {
        const payment = event.payload.payment.entity;
        console.log('Payment failed:', payment.id, 'Reason:', payment.error_description);
        // Update order status to failed
        break;
      }

      case 'refund.processed': {
        const refund = event.payload.refund.entity;
        console.log('Refund processed:', refund.id, 'Amount:', refund.amount);
        // Update refund status in DB
        break;
      }

      case 'subscription.charged': {
        const subscription = event.payload.subscription.entity;
        console.log('Subscription charged:', subscription.id);
        // Extend subscription period in DB
        break;
      }

      default:
        console.log('Unhandled Razorpay event:', event.event);
    }

    res.json({ status: 'ok' });
  }
);
```

---

## 9. Frontend Integration

### 9.1 Stripe — Frontend (HTML + Vanilla JS)

```html
<!DOCTYPE html>
<html>
<head>
  <!-- Load Stripe.js from Stripe's CDN — NEVER self-host this script -->
  <script src="https://js.stripe.com/v3/"></script>
</head>
<body>
  <form id="payment-form">
    <div id="card-element"><!-- Stripe injects card input here --></div>
    <button type="submit" id="pay-btn">Pay $10</button>
    <div id="error-message"></div>
  </form>

  <script>
    // Initialize Stripe with your publishable key (NOT secret key)
    const stripe = Stripe('pk_test_YOUR_PUBLISHABLE_KEY');
    const elements = stripe.elements();

    // Create a Card Element and mount it into the DOM
    const cardElement = elements.create('card', {
      style: {
        base: { fontSize: '16px', color: '#32325d' },
        invalid: { color: '#fa755a' },
      },
    });
    cardElement.mount('#card-element');

    const form = document.getElementById('payment-form');

    form.addEventListener('submit', async (event) => {
      event.preventDefault();

      // 1. Create PaymentIntent on your backend
      const response = await fetch('/create-payment-intent', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ amount: 1000, currency: 'usd' }), // $10.00
      });
      const { clientSecret } = await response.json();

      // 2. Confirm the payment with the card element
      const { error, paymentIntent } = await stripe.confirmCardPayment(clientSecret, {
        payment_method: { card: cardElement },
      });

      if (error) {
        document.getElementById('error-message').textContent = error.message;
      } else if (paymentIntent.status === 'succeeded') {
        alert('Payment successful! ID: ' + paymentIntent.id);
      }
    });
  </script>
</body>
</html>
```

---

### 9.2 Stripe — Frontend (React + TypeScript)

```tsx
// StripeCheckout.tsx
import React, { useState, useEffect } from 'react';
import {
  loadStripe,
  StripeCardElement,
  Stripe,
  StripeElements,
} from '@stripe/stripe-js';
import {
  Elements,
  CardElement,
  useStripe,
  useElements,
} from '@stripe/react-stripe-js';

// Load Stripe OUTSIDE the component (important for performance)
const stripePromise = loadStripe(process.env.REACT_APP_STRIPE_PUBLISHABLE_KEY!);

// ---- Inner form component ----
const CheckoutForm: React.FC<{ amount: number }> = ({ amount }) => {
  const stripe = useStripe();
  const elements = useElements();
  const [loading, setLoading] = useState(false);
  const [message, setMessage] = useState<string | null>(null);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!stripe || !elements) return;

    setLoading(true);

    // 1. Get client secret from your backend
    const res = await fetch('/create-payment-intent', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ amount, currency: 'usd' }),
    });
    const { clientSecret } = await res.json();

    // 2. Confirm card payment
    const { error, paymentIntent } = await stripe.confirmCardPayment(clientSecret, {
      payment_method: { card: elements.getElement(CardElement)! },
    });

    if (error) {
      setMessage(error.message ?? 'Payment failed');
    } else if (paymentIntent?.status === 'succeeded') {
      setMessage(`Payment successful! ID: ${paymentIntent.id}`);
    }

    setLoading(false);
  };

  return (
    <form onSubmit={handleSubmit}>
      <CardElement options={{ style: { base: { fontSize: '16px' } } }} />
      <button type="submit" disabled={!stripe || loading}>
        {loading ? 'Processing...' : `Pay $${amount / 100}`}
      </button>
      {message && <p>{message}</p>}
    </form>
  );
};

// ---- Parent component wraps with Elements provider ----
const StripeCheckout: React.FC = () => (
  <Elements stripe={stripePromise}>
    <CheckoutForm amount={1000} />
  </Elements>
);

export default StripeCheckout;
```

---

### 9.3 Razorpay — Frontend (HTML + Vanilla JS)

```html
<!DOCTYPE html>
<html>
<head>
  <!-- Load Razorpay checkout.js from Razorpay's CDN -->
  <script src="https://checkout.razorpay.com/v1/checkout.js"></script>
</head>
<body>
  <button id="pay-btn">Pay ₹500</button>

  <script>
    document.getElementById('pay-btn').addEventListener('click', async () => {
      // 1. Create order on your backend
      const res = await fetch('/razorpay/create-order', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          amount: 50000,           // ₹500 in paise
          currency: 'INR',
          receipt: 'receipt_001',
        }),
      });
      const { orderId, amount, currency } = await res.json();

      // 2. Open Razorpay checkout
      const options = {
        key: 'rzp_test_YOUR_KEY_ID',  // Publishable key (NOT secret)
        amount,
        currency,
        name: 'My Store',
        description: 'Order #001',
        order_id: orderId,            // REQUIRED: links payment to your order

        // 3. On success: send to backend for signature verification
        handler: async function (response) {
          const verifyRes = await fetch('/razorpay/verify-payment', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
              razorpay_order_id: response.razorpay_order_id,
              razorpay_payment_id: response.razorpay_payment_id,
              razorpay_signature: response.razorpay_signature,
            }),
          });
          const result = await verifyRes.json();
          if (result.verified) {
            alert('Payment verified! ID: ' + result.paymentId);
          } else {
            alert('Payment verification failed!');
          }
        },

        prefill: {
          name: 'John Doe',
          email: 'john@example.com',
          contact: '9999999999',
        },

        theme: { color: '#3399cc' },
      };

      const rzp = new Razorpay(options);
      rzp.on('payment.failed', (response) => {
        alert('Payment failed: ' + response.error.description);
      });
      rzp.open();
    });
  </script>
</body>
</html>
```

---

### 9.4 Razorpay — Frontend (React + TypeScript)

```tsx
// RazorpayCheckout.tsx
import React, { useCallback } from 'react';

// Razorpay doesn't have an official React wrapper, so we load the script dynamically

declare global {
  interface Window {
    Razorpay: any;
  }
}

interface RazorpayOptions {
  key: string;
  amount: number;
  currency: string;
  name: string;
  order_id: string;
  handler: (response: RazorpayResponse) => void;
  prefill?: { name?: string; email?: string; contact?: string };
  theme?: { color?: string };
}

interface RazorpayResponse {
  razorpay_payment_id: string;
  razorpay_order_id: string;
  razorpay_signature: string;
}

const loadRazorpayScript = (): Promise<boolean> => {
  return new Promise((resolve) => {
    const script = document.createElement('script');
    script.src = 'https://checkout.razorpay.com/v1/checkout.js';
    script.onload = () => resolve(true);
    script.onerror = () => resolve(false);
    document.body.appendChild(script);
  });
};

const RazorpayCheckout: React.FC = () => {
  const handlePayment = useCallback(async () => {
    // 1. Load Razorpay SDK
    const isLoaded = await loadRazorpayScript();
    if (!isLoaded) {
      alert('Failed to load payment gateway. Check your internet connection.');
      return;
    }

    // 2. Create order on backend
    const res = await fetch('/razorpay/create-order', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ amount: 50000, currency: 'INR', receipt: 'rcpt_001' }),
    });
    const { orderId, amount, currency } = await res.json();

    // 3. Open Razorpay checkout
    const options: RazorpayOptions = {
      key: process.env.REACT_APP_RAZORPAY_KEY_ID!,
      amount,
      currency,
      name: 'My Store',
      order_id: orderId,
      handler: async (response: RazorpayResponse) => {
        // 4. Verify payment on backend
        const verifyRes = await fetch('/razorpay/verify-payment', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(response),
        });
        const data = await verifyRes.json();
        if (data.verified) {
          alert(`Payment successful! ID: ${data.paymentId}`);
        } else {
          alert('Payment verification failed!');
        }
      },
      prefill: { name: 'Test User', email: 'test@example.com' },
      theme: { color: '#3399cc' },
    };

    const rzp = new window.Razorpay(options);
    rzp.open();
  }, []);

  return <button onClick={handlePayment}>Pay ₹500</button>;
};

export default RazorpayCheckout;
```

---

## 10. Error Handling

### 10.1 Stripe Error Types

```typescript
// src/utils/stripe-errors.ts
import Stripe from 'stripe';

export function handleStripeError(error: unknown): { statusCode: number; message: string } {
  if (error instanceof Stripe.errors.StripeError) {
    switch (error.type) {
      case 'StripeCardError':
        // Card was declined
        // error.code: 'card_declined', 'insufficient_funds', 'expired_card', etc.
        return { statusCode: 402, message: error.message };

      case 'StripeRateLimitError':
        // Too many requests to Stripe API
        return { statusCode: 429, message: 'Too many requests. Please retry later.' };

      case 'StripeInvalidRequestError':
        // Invalid parameter in API call
        return { statusCode: 400, message: error.message };

      case 'StripeAPIError':
        // Internal Stripe server error
        return { statusCode: 502, message: 'Payment provider error. Please retry.' };

      case 'StripeConnectionError':
        // Network problem connecting to Stripe
        return { statusCode: 503, message: 'Could not connect to payment provider.' };

      case 'StripeAuthenticationError':
        // Invalid API key
        return { statusCode: 401, message: 'Authentication error with payment provider.' };

      default:
        return { statusCode: 500, message: 'An unexpected payment error occurred.' };
    }
  }

  // Non-Stripe error
  const message = error instanceof Error ? error.message : 'Unknown error';
  return { statusCode: 500, message };
}
```

---

### 10.2 Razorpay Error Handling

```typescript
// src/utils/razorpay-errors.ts

interface RazorpayErrorResponse {
  error: {
    code: string;
    description: string;
    source: string;
    step: string;
    reason: string;
    metadata?: {
      order_id?: string;
      payment_id?: string;
    };
  };
}

export function handleRazorpayError(error: unknown): { statusCode: number; message: string } {
  // Razorpay throws objects with .error property
  if (error && typeof error === 'object' && 'error' in error) {
    const rzpError = (error as RazorpayErrorResponse).error;

    switch (rzpError.code) {
      case 'BAD_REQUEST_ERROR':
        return { statusCode: 400, message: rzpError.description };

      case 'GATEWAY_ERROR':
        return { statusCode: 502, message: 'Payment gateway error. Please retry.' };

      case 'SERVER_ERROR':
        return { statusCode: 503, message: 'Payment server error. Please retry.' };

      default:
        return { statusCode: 500, message: rzpError.description || 'Payment error' };
    }
  }

  const message = error instanceof Error ? error.message : 'Unknown error';
  return { statusCode: 500, message };
}
```

---

## 11. Security Best Practices

### ✅ Must Do

```text
1. NEVER expose your secret keys (STRIPE_SECRET_KEY, RAZORPAY_KEY_SECRET) on the frontend.
   - Only publishable/public keys go to the client.
   - Secret keys stay on the server in environment variables.

2. ALWAYS verify webhook signatures before processing any event.
   - Stripe: stripe.webhooks.constructEvent()
   - Razorpay: HMAC-SHA256 of request body

3. ALWAYS verify Razorpay payment signature after checkout.
   - Without this step, anyone can fake a payment_id and claim success.

4. Use HTTPS in production.
   - Webhooks and API calls must use TLS.

5. Store only necessary payment data.
   - Never store raw card numbers.
   - Store only payment IDs, order IDs, and statuses.

6. Use idempotency keys for Stripe API calls to prevent double charges.
```

```typescript
// Stripe idempotency key usage
const paymentIntent = await stripe.paymentIntents.create(
  { amount: 1000, currency: 'usd' },
  { idempotencyKey: `order_${orderId}_${userId}` } // unique per charge attempt
);
```

### ❌ Never Do

```text
1. Never put sk_live_* or rzp_live_* keys in frontend code or git repositories.
2. Never skip signature verification (Razorpay) or webhook verification (Stripe).
3. Never trust payment status from the frontend — always verify server-side.
4. Never store CVV, full card numbers, or expiry dates in your database.
5. Never use test keys in production.
```

---

## 12. Testing Guide

### 12.1 Stripe Test Cards

| Scenario | Card Number | Notes |
|----------|-------------|-------|
| Successful payment | `4242 4242 4242 4242` | Any future expiry, any CVV |
| Authentication required (3DS) | `4000 0025 0000 3155` | Triggers 3D Secure flow |
| Decline — insufficient funds | `4000 0000 0000 9995` | Always declined |
| Decline — lost card | `4000 0000 0000 9987` | Always declined |
| Dispute (chargeback) | `4000 0000 0000 2685` | Immediately disputed |

**Always use Expiry: any future date (e.g., 12/34), CVV: any 3 digits.**

---

### 12.2 Razorpay Test Credentials

In **Test Mode**, use these credentials:

**UPI:** `success@razorpay` (success) / `failure@razorpay` (failure)

**Test Cards:**

| Scenario | Card Number | CVV | Expiry |
|----------|-------------|-----|--------|
| Success | `4111 1111 1111 1111` | any | any future |
| Failure | `4000 0000 0000 0002` | any | any future |

**Netbanking:** Select any bank in test mode — they all simulate success.

---

### 12.3 Testing Webhooks Locally

**Stripe CLI:**
```bash
# Install Stripe CLI
# macOS: brew install stripe/stripe-cli/stripe
# Windows: winget install Stripe.StripeCLI

# Login
stripe login

# Forward webhooks to local server
stripe listen --forward-to localhost:3000/webhooks/stripe

# Trigger a test event
stripe trigger payment_intent.succeeded
```

**Razorpay:** Use the Razorpay Dashboard > Webhooks > Test section, or use `ngrok`:
```bash
ngrok http 3000
# Use the ngrok URL as your webhook URL in Razorpay Dashboard
```

---

## 13. Comparison: Stripe vs Razorpay

| Feature | Stripe | Razorpay |
|---------|--------|----------|
| **Best for** | Global / International | India / South Asia |
| **Supported countries** | 46+ countries | India, Malaysia, UAE |
| **Currencies** | 135+ currencies | INR + 100+ |
| **Payment methods** | Cards, wallets, bank | Cards, UPI, Netbanking, Wallets, EMI |
| **UPI support** | ❌ No | ✅ Yes (very important for India) |
| **Setup complexity** | Medium | Easy |
| **Transaction fees (India)** | 2% + ₹2 (intl) | 2% domestic, 3% intl |
| **Dashboard** | Excellent | Good |
| **Docs quality** | Excellent | Good |
| **Webhook reliability** | Excellent | Good |
| **Subscriptions** | Full-featured | Available |
| **3D Secure** | Automatic (Radar) | Manual/Auto |
| **Fraud protection** | Stripe Radar (AI) | Basic |
| **Payout speed** | 2-7 days | T+1 (next day) |

### When to Use Which?

- **Choose Stripe** if: your users are global, you need advanced fraud protection, or you want the best developer experience.
- **Choose Razorpay** if: your users are primarily in India, you need UPI/Netbanking, or you want faster payouts.
- **Use Both** if: you serve both Indian and international customers (common pattern: Razorpay for INR, Stripe for USD/EUR).

---

## 14. Common Patterns & FAQs

### Pattern 1: Idempotent Order Creation

Always use idempotency keys when creating charges to prevent double billing on network retries:

```typescript
// Stripe
const paymentIntent = await stripe.paymentIntents.create(
  { amount: 1000, currency: 'usd' },
  { idempotencyKey: `pi_${userId}_${orderId}` }
);

// Razorpay
const order = await razorpay.orders.create({
  amount: 50000,
  currency: 'INR',
  receipt: `receipt_${orderId}`, // acts as idempotency key in Razorpay
});
```

---

### Pattern 2: Save Card for Future Use

```typescript
// Stripe — save card to customer
const setupIntent = await stripe.setupIntents.create({
  customer: customerId,
  payment_method_types: ['card'],
});
// Frontend confirms with stripe.confirmCardSetup(setupIntent.client_secret)
// Card is saved to customer for future charges
```

---

### Pattern 3: Amount Conversion Helper

```typescript
// src/utils/currency.ts

/**
 * Converts a human-readable amount to the smallest currency unit.
 * e.g., 10.00 USD → 1000 cents
 *       500 INR → 50000 paise
 */
export function toSmallestUnit(amount: number, currency: string): number {
  const zeroCurrencies = ['JPY', 'KRW', 'VND']; // These have no subunit
  if (zeroCurrencies.includes(currency.toUpperCase())) {
    return Math.round(amount);
  }
  return Math.round(amount * 100);
}

/**
 * Converts from smallest currency unit back to human-readable.
 */
export function fromSmallestUnit(amount: number, currency: string): number {
  const zeroCurrencies = ['JPY', 'KRW', 'VND'];
  if (zeroCurrencies.includes(currency.toUpperCase())) {
    return amount;
  }
  return amount / 100;
}
```

---

### FAQ

**Q: My webhook is receiving duplicate events. What should I do?**
A: Store processed event IDs in your database and check before processing. Both Stripe and Razorpay can send the same webhook more than once — your handler must be **idempotent** (processing the same event twice produces the same result).

```typescript
const processedEvents = new Set<string>(); // Use DB in production

app.post('/webhooks/stripe', express.raw({ type: 'application/json' }), (req, res) => {
  const event = stripe.webhooks.constructEvent(/* ... */);

  if (processedEvents.has(event.id)) {
    return res.json({ received: true }); // Already processed
  }

  // Process event...
  processedEvents.add(event.id);
  res.json({ received: true });
});
```

**Q: How do I handle 3D Secure (OTP) with Stripe?**
A: Stripe handles 3DS automatically when you use `confirmCardPayment` on the frontend. If 3DS is required, Stripe shows a popup/redirect automatically.

**Q: Can I use Razorpay outside India?**
A: Razorpay supports international cards and currencies, but the platform account must be India-based. For non-Indian businesses, use Stripe.

**Q: What's the difference between `authorize` and `capture`?**
A: Authorize = reserve the funds on the card (no money moved). Capture = actually move the money. This is useful for e-commerce where you authorize at checkout but capture only when the item ships. By default, Stripe auto-captures immediately. Razorpay requires manual capture unless auto-capture is enabled in settings.

---

## 📁 Suggested File Structure

```
payment-integration/
├── .env                          # Environment variables (never commit)
├── .env.example                  # Template for .env
├── package.json
├── tsconfig.json
│
├── src/                          # TypeScript source
│   ├── types/
│   │   ├── stripe.types.ts
│   │   └── razorpay.types.ts
│   ├── services/
│   │   ├── stripe.service.ts
│   │   └── razorpay.service.ts
│   ├── routes/
│   │   ├── stripe.routes.ts
│   │   └── razorpay.routes.ts
│   ├── utils/
│   │   ├── currency.ts
│   │   ├── stripe-errors.ts
│   │   └── razorpay-errors.ts
│   └── app.ts                    # Express app entry point
│
├── js/                           # JavaScript equivalents
│   ├── stripe-backend.js
│   └── razorpay-backend.js
│
└── frontend/
    ├── stripe-checkout.html      # Vanilla JS Stripe frontend
    ├── razorpay-checkout.html    # Vanilla JS Razorpay frontend
    ├── StripeCheckout.tsx        # React TypeScript component
    └── RazorpayCheckout.tsx      # React TypeScript component
```

---

## 🔗 Official Resources

| Resource | URL |
|----------|-----|
| Stripe API Docs | https://stripe.com/docs/api |
| Stripe Testing | https://stripe.com/docs/testing |
| Stripe CLI | https://stripe.com/docs/stripe-cli |
| Stripe Dashboard | https://dashboard.stripe.com |
| Razorpay API Docs | https://razorpay.com/docs/api |
| Razorpay Dashboard | https://dashboard.razorpay.com |
| Razorpay Test Mode | https://razorpay.com/docs/payments/payments/test-card-upi-details |
| Stripe npm | https://www.npmjs.com/package/stripe |
| Razorpay npm | https://www.npmjs.com/package/razorpay |

---

*Last updated: May 2026 | Stripe API version: 2023-10-16 | Razorpay SDK: latest*