# Pricing and upgrading your plan

This page covers the Shuffle plans, how app runs are counted, what you see on your Billing & Stats page, and how to upgrade.

For the full feature comparison, see the [pricing page](https://shuffler.io/pricing).

## Table of contents
* [Plans](#plans)
* [How app runs are counted](#how-app-runs-are-counted)
* [What happens when you hit your limit](#what-happens-when-you-hit-your-limit)
* [Your Billing & Stats page](#your-billing--stats-page)
  * [License card](#license-card)
  * [App runs hard limit](#app-runs-hard-limit)
  * [Billing alerts](#billing-alerts)
  * [Usage and statistics](#usage-and-statistics)
* [How to upgrade](#how-to-upgrade)
* [FAQ](#faq)

## Plans

Shuffle runs on Cloud (shuffler.io) or on your own infrastructure (self-hosted / onPrem).

### Limits on Free, Open Source and Scale

The free plans and Scale share the same limits, on both Cloud and self-hosted:

- 3 tenants and 1 location
- Limits on branding
- A hard limit on app runs. See [What happens when you hit your limit](#what-happens-when-you-hit-your-limit).
- Documentation and community support

There is no limit on the number of users. Business and Enterprise lift the tenant and location limits.

### Cloud

- **Free:** 2k app runs a month.
- **Scale:** you pick an amount on the slider (10k to 150k) and pay by card through Stripe. For current prices, see the [pricing page](https://shuffler.io/pricing). The free 2k stays on top of what you buy, so if you pick 20k on the slider you get 22k app runs a month.
- **Business & Enterprise:** custom pricing. To get started, click Contact Us on the [pricing page](https://shuffler.io/pricing).
  - **Business:** starts at 300k app runs with a soft limit, and includes unlimited tenants and locations and email support with an SLA.
  - **Enterprise:** everything in Business, plus on-call support, emergency alerts and professional services.

### Self-hosted / onPrem

- **Open Source:** free up to 25k app runs a month.
- **Scale onPrem:** if you move the slider past 25k (50k to 150k), the plan becomes Scale onPrem. You pay by card through Stripe. For current prices, see the [pricing page](https://shuffler.io/pricing). The free 25k stays on top of what you buy, so if you pick 20k on the slider you get 45k app runs a month.
- **Business & Enterprise:** custom pricing, same as Cloud. Click Contact Us on the [pricing page](https://shuffler.io/pricing).

## How app runs are counted

Your Shuffle license is based on app runs. An app run is one action running in a workflow.

Some features are converted into app runs:

- 1 SMS = 3 app runs
- 1 email = 2 app runs
- 1M AI tokens = 300 app runs

These conversions apply on both Cloud and self-hosted. Usage resets on the 1st of every month.

Cloud and self-hosted usage are tracked separately, so app runs on one don't count against the other.

**On Cloud,** usage is tracked automatically. Your total is your parent tenant plus all child tenants plus AI tokens. Stats can be up to 24 hours behind.

**On self-hosted,** app runs are counted on your own instance. To link that usage to your license, turn on SLS (Shuffle Licensing System), which connects your instance to your shuffler.io account. Once SLS is on, the license you bought on shuffler.io activates on your instance, and your on-prem usage shows up on your Cloud Billing & Stats page under the "On-Prem — SLS" tab. Without SLS, your instance stays on the free Open Source limits. See [Onprem Licensing](/docs/tenants#onprem-licensing) for setup.

## What happens when you hit your limit

If you're not on Enterprise:

Workflow executions stop, on both Cloud and self-hosted, until your limit is raised or the month resets.

To avoid this, set up [billing alerts](#billing-alerts) and upgrade before you run out.

## Your Billing & Stats page

Go to **Admin > Billing & Stats** to see your license and usage.

![Billing & Stats license card](https://raw.githubusercontent.com/Shuffle/shuffle-docs/master/assets/billing-license-card-3.png)

### License card

The license card shows:

- Your current plan, for example "Scale License (Cloud Trial)"
- App runs used this month compared to your limit
- Your tenants, locations, features and support level

It also has these buttons:

- **Upgrade License:** opens the pricing page so you can pick a bigger plan.
- **Get Training:** book training with the Shuffle team.
- **Contact Us:** talk to us about Business or Enterprise.
- **Edit Billing:** opens Stripe, where you can update your card, see invoices and manage your subscription. Shuffle doesn't store your card details.

### App runs hard limit

Below the license card you can set your own hard limit on app runs. This is useful if you want to cap usage below your plan limit. When the hard limit is reached, all workflow executions stop until you raise the limit or the month resets.

To set or change it, click the pencil icon next to "App runs hard limit", enter the number of app runs, and click **Apply Limit**. Set it to 0 to turn the hard limit off.

![Set App Run Limit](https://raw.githubusercontent.com/Shuffle/shuffle-docs/master/assets/set_app_run_limit.png)

### Billing alerts

Under **Manage Billing**, you can get an email when your usage reaches a certain point. Set the threshold as a percentage (for example 75%) or as a number of app runs, then click Save. You can add as many thresholds as you like.

All admins in the tenant get the email. For a parent tenant, the alert is based on the total usage of the parent and all its sub-tenants. For a sub-tenant, it's based on that sub-tenant's usage only.

![Manage Billing](https://raw.githubusercontent.com/Shuffle/shuffle-docs/master/assets/billing-manage-billing.png)

### Usage and statistics

At the bottom of the page, you can see your usage broken down by tab:

- **All Stats:** total usage across everything
- **Parent Tenant / Child Tenant:** usage per tenant
- **AI Tokens:** AI usage and how much of it was converted into app runs
- **On-Prem — SLS:** usage from your self-hosted instances, if SLS is turned on
- **Other Stats:** everything else

By default the usage view covers the last 3 months, so its total can be higher than the app runs on your license card, which only counts the current month. Use the date filters to narrow it to a single month. You can also switch between Cloud and on-prem usage.

![Usage and Statistics](https://raw.githubusercontent.com/Shuffle/shuffle-docs/master/assets/billing-usage-stats-2.png)

## How to upgrade

### Cloud (Scale)

1. Go to **Admin > Billing & Stats** and click **Upgrade License**.
2. On the pricing page, make sure the **Cloud** tab is selected.
3. Choose monthly or yearly billing.
4. Move the slider on the Scale plan to the number of app runs you need.
5. Click **Select Plan**. You'll be taken to Stripe to pay.
6. After you pay, your new limit shows on your Billing & Stats page.

![Pricing page, Scale plan](https://raw.githubusercontent.com/Shuffle/shuffle-docs/master/assets/pricing_page.png)

If you aren't logged in when you click Select Plan, you'll be asked to sign up or log in first.

### Self-hosted (Scale onPrem)

1. Open the [pricing page](https://shuffler.io/pricing) and select the **onPrem** tab. You can also get there with the Upgrade License button on your instance's Billing & Stats page.
2. Choose monthly or yearly billing.
3. Move the slider past 25k to the number of app runs you need, then pay through Stripe.
4. Make sure SLS is turned on for your instance so the license activates. See [Onprem Licensing](/docs/tenants#onprem-licensing).

### Business or Enterprise

Click **Contact Us** on the Business or Enterprise plan on the pricing page. Our team will get in touch to go over what you need and set up a contract.

### Already have a paid plan?

On the pricing page, the button on your current plan shows **Manage current plan**. Clicking it opens Stripe, where you can change your plan, update your card or see invoices. You can also get there through **Edit Billing** on your Billing & Stats page.

If you already have a Business or Enterprise plan, contact your Shuffle Sales Rep to discuss upgrades.

## FAQ

**I hit my app run limit. What now?**
Workflows stop, on both Cloud and self-hosted, until you upgrade or the month resets. To get going again, upgrade your plan from the Billing & Stats page.

**Do child tenants share my app runs?**
Yes. On Cloud, app runs from all child tenants count toward the parent's total.

**Do Cloud and self-hosted share the same app runs?**
No. They're tracked separately.

**When does my usage reset?**
On the 1st of every month.

**Can I switch from monthly to yearly?**
Yes. Go to Edit Billing on your Billing & Stats page to manage your subscription in Stripe.

**How do I get an invoice?**
Go to Edit Billing on your Billing & Stats page. Your invoices are in Stripe. If you need a PO or a custom procurement process, contact us.

**Who can upgrade the plan?**
Only admins in your organization can see the Billing & Stats page and upgrade.
