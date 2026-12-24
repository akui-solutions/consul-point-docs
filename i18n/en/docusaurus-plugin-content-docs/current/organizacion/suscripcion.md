---
id: suscripcion
title: Subscription
sidebar_label: Subscription
sidebar_position: 6
description: The organization's subscription in ConsulPoint, its AI credits and vouchers, the requests, the referral codes and how to compare and request a subscription.
---

# Subscription

<PageMeta route="/settings/billing">administrator</PageMeta>

In **Settings → Subscription** you see the organization's subscription and its AI credits, and you request a new one. Only administrators see it.

Subscriptions are not paid from the platform: you **request** them, and the ConsulPoint team gets in touch to activate them.

It has two parts in the Settings menu: **Overview** and **Subscriptions**.

## Overview {#resumen}

The overview has four tabs: **My subscription**, **Credit vouchers**, **Requests** and **Referral codes**.

### My subscription {#mi-suscripción}

<Screenshot src="/img/en/configuracion/mi-suscripcion.png" alt="My subscription tab in ConsulPoint Settings" caption="Subscription → Overview → My subscription (sample data)" />

The tab shows two cards.

**Current subscription**: the subscription's name and description, its status and its price.

| Item | Meaning |
|---|---|
| Status | **Active**; **Renewal pending** when the period has ended and the organization is in its grace days; **Expired** |
| Price | Per month or per year. If a discount code was applied, the original price appears crossed out with **With code …** |
| **Billing cycle** | **Monthly** or **Yearly**. During a trial, **Trial · N days left** |
| **Next renewal** | The date the period ends. During the grace days it becomes **Expires on** |

**AI credits**: the organization's balance.

| Item | Meaning |
|---|---|
| **Available balance** | The credits left. If there are additional vouchers, **Total available balance**, split between **Subscription credits** and **Extra vouchers** |
| **Usage this period** | The percentage of the period's credits already used, with **Used** and **Assigned**. The bar changes color from 80 % |
| **Credits cycle** | How often they are topped up. Yearly subscriptions also top up credits every month |
| **Next top-up** | The date of the next top-up. It does not appear during a trial or in the grace days |

**View usage** opens the usage reports. Only people who can see [Audit & reports](/control/auditoria-y-reportes) get it.

If the organization has no subscription, the tab shows **No active subscription**.

#### Subscription details {#detalles-de-la-suscripción}

**View details** opens the subscription's resources grouped by module, with the **Current usage** against the **Limit** of each one. A resource with no limit shows **∞**. If the subscription applies a discount, it also appears under **Discount applied**.

<Screenshot src="/img/en/configuracion/detalle-suscripcion.png" alt="Subscription details with each resource's usage against its limit" caption="My subscription → View details (sample data)" maxWidth={720} />

An icon flags the resources that are **close to the limit**, at the limit or **over the subscription limit**. If any is over the limit, a notice at the top names them: **N resources are over the subscription limit**. What happens when you reach a limit is explained in [Credits and limits](/organizacion/creditos-y-limites).

### Credit vouchers {#bonos-de-créditos}

Credits come in **vouchers**, and each voucher expires on a date.

Each subscription cycle generates a voucher with the credits for the period, which expires at the end of the cycle. You see that voucher in **My subscription**, as **Subscription credits**.

This tab shows the **additional vouchers** that ConsulPoint assigns.

<Screenshot src="/img/en/configuracion/bonos.png" alt="The organization's AI credit vouchers" caption="Subscription → Overview → Credit vouchers (sample data)" />

- At the top, **Credits available in vouchers** adds up what is left in all of them, and **Available vouchers** counts the ones that can still be used.
- Each voucher shows its **Available balance**, its **Usage** and when it expires.
  - Its status is **Available**, **Expiring soon** (7 days or fewer left), **Used up** or **Expired**.
  - The ones that can be used come first, from the one that expires soonest to the one that expires last.
- The **All**, **Available**, **Expired** and **Used up** filters narrow the list. By default you see the available ones.
- **View details** opens the voucher's **Credit breakdown** (used, expired unused and available), its **Voucher validity** and its description.

When the subscription changes, the cycle voucher from the previous subscription is deactivated. Additional vouchers are kept.

### Requests {#solicitudes}

The organization's subscription requests.

<Screenshot src="/img/en/configuracion/solicitudes.png" alt="Subscription requests with one request in progress" caption="Subscription → Overview → Requests (sample data)" />

- If there is a pending request, it appears at the top as **Request in progress**, with the requested subscription, the date and the **Cancel request** and **View details** buttons.
- Below, **Subscription requests** lists the history with the **Subscription**, the **Status**, who asked for it (**Requested by**) and the **Request date**.
- The **All**, **Pending**, **Approved**, **Rejected** and **Cancelled** filters narrow the list.
- Clicking a row opens the request's details: its status, the dates, the note, the **Rejection reason** if it was rejected and, if a discount code was used, the **Requested amount**. That amount does not prove a payment was made.

You withdraw a pending request with **Cancel request**, from the card, the row's menu or the details. It stays in the history as **Cancelled**.

The platform also opens requests on its own:

- **Renewal**: 7 days before the period of an active subscription ends, if there is no other pending request.
- **End of trial**: as a trial nears its end, a request for the subscription ConsulPoint recommends.

Under **Requested by**, these requests show **Automatic**, with **Period renewal** or **End of trial**. While they are pending, they count as the request in progress.

### Referral codes {#códigos-de-recomendación}

The discount codes ConsulPoint assigns to the organization so you can **share them with other organizations**. Whoever requests a subscription with one of them gets the discount. Your own organization cannot use its codes.

<Screenshot src="/img/en/configuracion/codigos-de-recomendacion.png" alt="The organization's referral codes" caption="Subscription → Overview → Referral codes (sample data)" />

The table shows, for each code:

| Column | Content |
|---|---|
| **Code** | With a button to copy it, if it can still be used |
| **Status** | **Active**, **Expiring soon**, **Expired**, **Used up** or **Disabled** |
| **Discount** | Percentage or amount |
| **Uses** | How many times it has been used and how many uses are left, or **No limit** |
| **Applies to** | The subscription it applies to, or **All subscriptions** |
| **Expiration** | The date, or **No expiration** |

Clicking a code opens its details:

- the code, with **Copy code**;
- the **Code conditions**: the usage limit and how long the discount lasts, in billing periods;
- the **Usage history**: which organizations used it in approved requests, and when.

## Subscriptions {#suscripciones}

<Screenshot src="/img/en/configuracion/planes.png" alt="Available subscriptions in ConsulPoint Settings" caption="Subscription → Subscriptions (sample subscriptions and prices)" />

The catalogue sorts subscriptions by price, from lowest to highest. Those with price on request go last.

Each card shows:

- the price, per month or per year;
- the **AI credits**: with **Monthly top-up**, or **Included in the subscription**. On yearly subscriptions, the figure is the monthly one;
- the **Key features**: users, agents, conversations, storage and folders, with their maximum or **Unlimited**. Those the subscription does not include do not appear.

The **Current subscription**, **Request pending** and **Recommended** labels mark the organization's subscription, the one that has been requested and the one ConsulPoint suggests.

### Compare subscriptions {#comparar-suscripciones}

The comparison puts up to **3 subscriptions** side by side.

- If the catalogue has 3 or fewer, **Compare subscriptions** compares them all.
- If it has more, you select them with each card's **Compare** checkbox. A bar at the bottom shows the ones you picked, and **Compare subscriptions** opens the comparison with 2 or 3.

<Screenshot src="/img/en/configuracion/comparar-suscripciones.png" alt="Comparison of three subscriptions" caption="Subscriptions → Subscription comparison (sample data)" />

The **Subscription comparison** shows:

- each one's price and credits;
- every resource grouped by module, with its maximum, **Unlimited** or **Not included**.

**Show differences only** hides what is the same in all of them. In **Subscriptions compared** you can swap any of them. The header with the buttons to request them stays fixed as you scroll down.

### Request a subscription {#solicitar-una-suscripción}

1. On the subscription you want, click **Request subscription**, or **Request change** if the organization already has one.
2. Optionally, write a **Note for the team** (up to 500 characters) and a **Discount code**. With a valid code you see the **Catalogue price**, the discount and the **Final price**.
3. Click **Send request**.

<Screenshot src="/img/en/configuracion/solicitar-plan.png" alt="Dialog to request a subscription" caption="Request a subscription" maxWidth={560} />

The request is not a payment. The ConsulPoint team reviews it and gets in touch with the organization. When it is resolved, administrators receive a notification:

- **Subscription request approved**: the subscription becomes active and the credit voucher for the new cycle is generated.
- **Subscription request rejected**.

There can only be one pending request at a time. While there is one, the other subscriptions cannot be requested, and the requested one shows **View request**. To ask for another, you first have to cancel the one under review.

If the discount code is not accepted, the dialog shows **This code is not valid, has expired, or has no uses left.** It may also be that the code does not apply to that subscription or that it belongs to your own organization.
