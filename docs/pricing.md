<!-- # Pricing

Simple and predictable. You pay a one-time base fee to get onboarded and connected, then a recurring subscription sized to how much of your estate you bring into the platform.

## How pricing works

**1. Base fee: onboarding and access**

A one-time fee of **€13,400** that covers standing up your tenant, connecting your first assets, harmonizing your data into the canonical model, and giving your team access to the portal and APIs. This is what gets you live.

**2. Subscription: sized by registered fields**

Your recurring price is based on the number of **fields registered** in the platform. A field is a group of assets you manage together, for example a solar site, a wind park, or a portfolio cluster. The more fields you bring into the platform, the more of your estate it covers, so pricing scales in clear bands rather than per individual asset or per user.

## Subscription tiers

| Tier | Registered fields | Best for | Price (EUR / month) |
|------|-------------------|----------|---------------------|
| **Starter** | Up to 5 | A single site or a focused proof of value | €1,350 |
| **Growth** | Up to 20 | A small portfolio with core production and availability metrics | €2,000 |
| **Scale** | Up to 50 | A growing portfolio tracking richer performance and event data | €3,350 |
| **Enterprise** | Up to 100 | A large estate with many asset groups under monitoring | €6,700 |
| **Custom** | 100+ | Large enterprises and portfolios | Let's talk |

### Every tier includes the full platform

<div class="checklist">

- Field gateways and connectors
- Automatic harmonization into one canonical model
- The management portal
- GraphQL and REST APIs
- Role-based access with single sign-on
- White-label branding

</div>

> Tiers differ only in how many fields you register, not in what the platform can do.

## Estimate your price

<div id="price-calculator" class="price-calc">
  <label for="pc-fields">How many fields do you plan to register?</label>
  <input id="pc-fields" type="number" min="1" step="1" value="5" inputmode="numeric" />
  <div class="pc-result" id="pc-result"></div>
  <p class="pc-note">Indicative monthly subscription. A one-time base fee applies to get you live. Final quote confirmed with us.</p>
</div>

## Grows with your business

Asset Insights Portal grows with your business. Add the properties you need and install the applications your teams rely on, right in the portal, so the platform keeps pace as your estate and your operation expand.

## What counts as a field?

A field is a group of assets you manage together, such as a solar site, a wind park, or a portfolio cluster. You register the field once and the platform tracks every asset within it. You only pay for the fields you actually bring into the platform.

## Hosting

Prefer not to run the platform yourself? We can host it for you as a fully managed service, so your team gets the value without operating any infrastructure. Hosting is priced by the size and demands of your deployment, from **€270 to €13,400 per month**. Tell us about your estate and we will quote the right fit.

## What it costs to run on Azure

If you run the platform in your own Azure subscription, the cloud bill is yours, and you should know that number before you commit. Tell us how many field gateways you plan to connect and how often each one reports, and the calculator sizes the deployment from our reference architecture and prices it at Azure list rates.

<div id="infra-calculator" class="price-calc">
  <label for="ic-gateways">How many field gateways will you connect?</label>
  <input id="ic-gateways" type="number" min="1" step="1" value="400" inputmode="numeric" />
  <label for="ic-readings">How often does each gateway report?</label>
  <select id="ic-readings">
    <option value="1">Every minute</option>
    <option value="0.2" selected>Every 5 minutes</option>
    <option value="0.0667">Every 15 minutes</option>
    <option value="0.0167">Every hour</option>
  </select>
  <div class="pc-result" id="ic-result"></div>
  <p class="pc-note">Azure list prices for West Europe in EUR on a pay-as-you-go subscription, retrieved August 2026. Deployment sizes come from our reference architecture, so treat them as a starting point for your own capacity planning rather than a measured benchmark for your estate. Your Azure agreement, retention policy and outbound traffic will move the total. This is separate from your Asset Insights Portal subscription above.</p>
</div>

Two things drive the bill. The first is how much compute the deployment needs, which follows the volume of readings your gateways send. The second is storage, which follows how long you keep data. Bringing your own message broker or database into the deployment removes those lines from the estimate, and a reserved instance commitment takes a large share off the compute line.

Prefer to skip all of this? Our managed hosting covers it, and you get one predictable invoice instead of a cloud bill to reconcile.

## Support agreements

Need guaranteed response times, priority handling, or a dedicated point of contact? We offer support agreements tailored to how critical the platform is to your operation. **Talk with us** and we will size a support plan around your needs.

## Custom extensions

Need something specific to how you operate? Our team can build extensions with you, from an ERP connector to a bespoke dashboard widget, so the platform fits your business rather than the other way around. We scope the work together and price it by what you need built. **Talk with us** and tell us what you have in mind.

## Not sure which tier fits?

Most customers start with a focused pilot, see the value on their own data, then grow into the tier that matches their estate. We will help you map your assets and fields to the right band before you commit.

<div class="cta">

[Talk with us](mailto:hello@antire.com?subject=Asset%20Insights%20Portal%20-%20Pricing 'class=primary')
[See how we start](get-in-touch.md)

</div>

> Pay for the data you use. Grow when the value is clear.

You know what it costs. Next, how we get you live: [get in touch](get-in-touch.md).
-->
