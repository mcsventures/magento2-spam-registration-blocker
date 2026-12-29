# Magento 2 Spam Registration Blocker

Free Magento 2 module from M-Connect Media. It stops bots from creating fake customer accounts through the storefront registration form and the GraphQL sign-up mutations.

- Product page: [mconnectmedia.com/magento-2-spam-registration-blocker.html](https://www.mconnectmedia.com/magento-2-spam-registration-blocker.html)
- Background and how to clean up existing fake accounts: [Stop spam customer registrations in Magento](https://www.mconnectmedia.com/blog/magento-spam-customer-registration/)

## The problem

Bots post to the Magento registration form and to the GraphQL `createCustomer` mutation all day. The result is hundreds or thousands of fake customers with throwaway email addresses, names that contain links such as `www.example.com`, or template text such as `{{var ...}}`. Each sign-up can trigger a welcome email, so the store also sends mail to addresses nobody reads, which hurts sender reputation.

CAPTCHA helps, but many stores turn it off because it annoys real shoppers.

## What this module does

On the storefront registration form (`/customer/account/create/`):

- **Honeypot field.** A text field placed off-screen with `aria-hidden`, `tabindex="-1"` and `autocomplete="off"`. People never see it. A post with any text in it is refused.
- **Signed form timer.** The form gets a hidden timestamp signed with an HMAC (SHA-256) keyed by your store's crypt key from `app/etc/env.php`. A post is refused when the timestamp is missing, forged, older than 24 hours, or when the form was sent faster than the minimum time (default 3 seconds). A bot that posts straight to `/customer/account/createpost/` without loading the form has no valid timestamp.

On the storefront form and on the GraphQL `createCustomer` and `createCustomerV2` mutations:

- **Disposable email domains.** A bundled list of 211 throwaway mail services (`etc/disposable_domains.txt`), such as mailinator.com, guerrillamail.com, yopmail.com and 10minutemail.com. Subdomains are matched too. You can add your own domains and allow domains in the admin. The allow list wins.
- **Accounts per IP address.** Default 5 new accounts per IP in 60 minutes. The count is kept in the Magento cache.
- **Links in names.** A first or last name that contains `http:`, `https:`, `www.`, `{{`, a link such as `example.de/page`, or a domain with one of 17 common endings (`.com`, `.net`, `.org`, `.ru`, `.shop` and so on) is refused. A bare domain with another ending, such as `example.de`, is not caught.

A refused storefront post goes back to the registration page with the message "We could not create your account. Please try again." A refused GraphQL call gets the same text as a GraphQL input error. The message is the same for every reason, so bots learn nothing from it.

Each refusal is written to `var/log/spam_registration_blocker.log` with the reason, the channel (storefront or graphql), the IP address and the email domain. The full email address is not logged.

The module also adds a read-only report:

```bash
bin/magento mconnect:spam:list --days=30
```

It lists customers created in the last N days (default 30) that have no orders and either use a disposable email domain or have a link in their name. It prints the customer ID, creation date, email domain and reason. It does not change or delete anything. Review the list, then delete the accounts you are sure about from **Customers > All Customers** in the admin.

## What it does not do

- **The honeypot and the timer do not apply to GraphQL.** A headless or PWA front end would have to send those fields, so they are left out on purpose. GraphQL sign-ups get the domain, name and IP checks only.
- **The REST API is not covered.** `POST /V1/customers` is open to guests by default and does not go through these checks. If you do not use it, restrict it at your web server or firewall.
- **Full page cache.** The signed timestamp has to be fresh on every page view, so the module's form block is marked `cacheable="false"`. That keeps the registration page out of the full page cache (built-in or Varnish) while the module is enabled. On a standard install this changes nothing, because the `Magento_Captcha` module already adds a non-cacheable block to the same page. It only makes a difference if you have disabled `Magento_Captcha`. When this module is switched off in the admin, its block is not added and the page caches as before.
- **Your theme must print the `form.additional.info` container** inside the registration form. Luma does, and so do themes based on it. Check the page source after install (see below). If the timer is enabled and the hidden fields are missing from your form, every storefront sign-up will be refused.
- **Other registration forms are refused too** if they post to `customer/account/createpost` without the hidden fields, for example a pop-up sign-up form from another extension. Turn off the timer for those stores, or add the fields to that form.
- **The per-IP count is approximate.** It uses fixed windows aligned to the clock (with 60 minutes, the count resets at the start of each hour) and resets when the Magento cache is flushed. Many shoppers behind one office or mobile network share an IP address; raise the limit if that applies to your customers. If your store is behind a proxy or CDN, Magento must be set up to read the real client IP, otherwise every visitor shares the proxy's IP. When you set the client IP header, also pass the exact IP addresses of your proxies as `trustedProxies` to `Magento\Framework\HTTP\PhpEnvironment\RemoteAddress` (ranges are not supported). With only `alternativeHeaders` set, Magento uses the first address in `X-Forwarded-For`, which any visitor can fake, so the per-IP limit can be bypassed. Block direct access to the web server too, or a visitor can skip the proxy and send the header themselves.
- **Headless front ends that call GraphQL from their own server.** If your PWA or Next.js app sends `createCustomerV2` from its server instead of the shopper's browser, Magento sees the server's IP for every sign-up and the per-IP limit will block real customers. Turn off the rate limit (`rate/enabled` = 0) and limit sign-ups per visitor IP in the front end instead. The disposable-domain and name checks still work for those requests.
- **The disposable domain list is not complete.** New throwaway services appear every week. Add the ones you see in your log or the report to the extra list.
- It does not delete existing fake accounts. The report only lists them.

## Settings

**Stores > Configuration > M-Connect Media > Spam Registration Blocker.** All settings can be changed per website and store view.

| Path | Default | What it does |
|---|---|---|
| `mconnect_spam_registration_blocker/general/enabled` | 1 | Master switch. 0 turns off every check and the form fields. |
| `mconnect_spam_registration_blocker/honeypot/enabled` | 1 | Hidden honeypot field (storefront form). |
| `mconnect_spam_registration_blocker/timer/enabled` | 1 | Signed timestamp check (storefront form). |
| `mconnect_spam_registration_blocker/timer/min_seconds` | 3 | Minimum seconds between page load and form post. |
| `mconnect_spam_registration_blocker/disposable/enabled` | 1 | Disposable email domain block. |
| `mconnect_spam_registration_blocker/disposable/extra_domains` | empty | Extra domains to block, one per line. |
| `mconnect_spam_registration_blocker/disposable/allow_domains` | empty | Domains to always allow, one per line. |
| `mconnect_spam_registration_blocker/rate/enabled` | 1 | Per-IP limit on new accounts. |
| `mconnect_spam_registration_blocker/rate/limit` | 5 | Maximum new accounts per IP in the window. |
| `mconnect_spam_registration_blocker/rate/window_minutes` | 60 | Window length in minutes. |
| `mconnect_spam_registration_blocker/names/block_urls` | 1 | Refuse links and `{{` in first and last names. |

The CLI report uses the settings of the default store view for the extra and allowed domains.

## Requirements

| | |
|---|---|
| Magento | Open Source or Adobe Commerce 2.4.4 or later |
| Tested on | 2.4.8 and 2.4.9 |
| PHP | 7.4 or later (any version your Magento release supports) |
| Modules | `Magento_Customer`, `Magento_CustomerGraphQl` |

<!-- mcm-screenshots:start -->
## Video guide

[![Spam Registration Blocker for Magento 2 video guide](docs/guide-poster.jpg)](docs/guide.mp4)

Click the image to watch the video guide (MP4).

## Screenshots

![Spam Registration Blocker for Magento 2: A sign-up with a throwaway email is refused](docs/signup-refused.png)
*A sign-up with a throwaway email is refused* Someone tried to register with a mailinator.com address. The account was not created and the form shows a plain error that does not tell a bot which check it failed.

![Spam Registration Blocker for Magento 2: Hidden checks on the registration form](docs/form-fields.png)
*Hidden checks on the registration form* The form gets a hidden field that people never see and a signed timestamp. Bots that fill every field, or post the form within 3 seconds, are refused.

![Spam Registration Blocker for Magento 2: Every refused sign-up is logged](docs/blocked-log.png)
*Every refused sign-up is logged* Each refusal is written to var/log/spam_registration_blocker.log with the reason, the channel, the IP address and the email domain, but not the full email address.

![Spam Registration Blocker for Magento 2: Find spam accounts that signed up before](docs/suspect-list.png)
*Find spam accounts that signed up before* bin/magento mconnect:spam:list lists recent customers with a disposable email domain or a link in the name and no orders. It only reports, so you decide what to delete.

![Spam Registration Blocker for Magento 2: Settings](docs/settings.png)
*Settings* Each check has its own switch: hidden field, form timer, disposable domains with your own block and allow lists, accounts per IP address, and links in names.

![Spam Registration Blocker for Magento 2, step by step](docs/flow.gif)

<!-- mcm-screenshots:end -->

## Install with Composer

```bash
composer config repositories.magento2-spam-registration-blocker vcs https://github.com/mcsventures/magento2-spam-registration-blocker
composer require mconnect/module-spam-registration-blocker:^1.0
bin/magento module:enable Mconnect_SpamRegistrationBlocker
bin/magento setup:upgrade
bin/magento setup:di:compile        # production mode only
bin/magento cache:flush
```

## Install manually

Copy the repository contents to `app/code/Mconnect/SpamRegistrationBlocker`, then run the same `bin/magento` commands as above.

## Check that it works

1. Open `/customer/account/create/` and view the page source. The form should contain `name="mcsrb_website"` and `name="mcsrb_token"`.

2. Post to the form the way a simple bot does: load the page for the session and form key, then post without the hidden fields. Replace the domain with yours:

   ```bash
   STORE=https://your-store.com
   KEY=$(curl -s -c srb.jar "$STORE/customer/account/create/" | grep -o 'name="form_key" type="hidden" value="[^"]*"' | head -1 | sed 's/.*value="//;s/"$//')
   curl -s -o /dev/null -w "%{http_code}\n" -b srb.jar -X POST "$STORE/customer/account/createpost/" \
     --data-urlencode "form_key=$KEY" -d "firstname=Test&lastname=Bot&email=test@example.com" \
     --data-urlencode 'password=Test1234!x' --data-urlencode 'password_confirmation=Test1234!x'
   ```

   Magento answers with a redirect (302), no customer is created, and the log gets a line with the reason `token_missing`.

3. Try a disposable address through GraphQL:

   ```bash
   curl -s https://your-store.com/graphql -H "Content-Type: application/json" -d '{"query":"mutation { createCustomerV2(input: {firstname: \"Test\", lastname: \"User\", email: \"test@mailinator.com\", password: \"Test1234!x\"}) { customer { email } } }"}'
   ```

   The response contains "We could not create your account. Please try again."

4. Look at the log:

   ```bash
   tail var/log/spam_registration_blocker.log
   ```

5. List suspect accounts already in the store:

   ```bash
   bin/magento mconnect:spam:list --days=90
   ```

## Uninstall

```bash
bin/magento module:disable Mconnect_SpamRegistrationBlocker
composer remove mconnect/module-spam-registration-blocker
bin/magento setup:upgrade
bin/magento cache:flush
```

The module creates no database tables. Its settings stay in `core_config_data` under `mconnect_spam_registration_blocker/` until you delete them.

## Need help with your store?

This module is free under the MIT license and comes without warranty. Report problems in [GitHub issues](https://github.com/mcsventures/magento2-spam-registration-blocker/issues).

M-Connect Media builds and maintains Magento 2 stores and extensions. If fake accounts are only one of the problems you see, our team can check the whole store:

- [Magento security audit](https://www.mconnectmedia.com/magento-security-audit)
- [Magento support services](https://www.mconnectmedia.com/magento-support-services)
- [Contact us](https://www.mconnectmedia.com/contact)

Need sign-up rules this module doesn't have, such as manual approval for trade accounts? Our [Magento module development](https://www.mconnectmedia.com/magento-module-development) team builds them.

## More free extensions from M-Connect Media

- Payflow Guard: [GitHub](https://github.com/mcsventures/magento2-payflow-guard), [product page](https://www.mconnectmedia.com/magento-2-payflow-guard.html)
- Store Health Check: [GitHub](https://github.com/mcsventures/magento2-store-health-check), [product page](https://www.mconnectmedia.com/magento-2-store-health-check.html)

- Admin Login Alert: [GitHub](https://github.com/mcsventures/magento2-admin-login-alert) | [Product page](https://www.mconnectmedia.com/magento-2-admin-login-alert.html)

- Cron Watchdog: [GitHub](https://github.com/mcsventures/magento2-cron-watchdog) | [Product page](https://www.mconnectmedia.com/magento-2-cron-watchdog.html)

- Security Headers: [GitHub](https://github.com/mcsventures/magento2-security-headers) | [Product page](https://www.mconnectmedia.com/magento-2-security-headers.html)

- Log and DB Cleaner: [GitHub](https://github.com/mcsventures/magento2-log-db-cleaner) | [Product page](https://www.mconnectmedia.com/magento-2-log-db-cleaner.html)

- Layered Navigation Noindex: [GitHub](https://github.com/mcsventures/magento2-layered-nav-noindex) | [Product page](https://www.mconnectmedia.com/magento-2-layered-nav-noindex.html)

- CMS Script Watch: [GitHub](https://github.com/mcsventures/magento2-cms-script-watch) | [Product page](https://www.mconnectmedia.com/magento-2-cms-script-watch.html)

- Admin Account Alert: [GitHub](https://github.com/mcsventures/magento2-admin-account-alert) | [Product page](https://www.mconnectmedia.com/magento-2-admin-account-alert.html)

- CSP Report Collector: [GitHub](https://github.com/mcsventures/magento2-csp-report-collector) | [Product page](https://www.mconnectmedia.com/magento-2-csp-report-collector.html)

- Failed Payment Log: [GitHub](https://github.com/mcsventures/magento2-failed-payment-log) | [Product page](https://www.mconnectmedia.com/magento-2-failed-payment-log.html)

- Pending Order Cancel: [GitHub](https://github.com/mcsventures/magento2-pending-order-cancel) | [Product page](https://www.mconnectmedia.com/magento-2-pending-order-cancel.html)

- Email Log: [GitHub](https://github.com/mcsventures/magento2-email-log) | [Product page](https://www.mconnectmedia.com/magento-2-email-log.html)

- CMS Revision History: [GitHub](https://github.com/mcsventures/magento2-cms-revision-history) | [Product page](https://www.mconnectmedia.com/magento-2-cms-revision-history.html)

- Low Stock Digest: [GitHub](https://github.com/mcsventures/magento2-low-stock-digest) | [Product page](https://www.mconnectmedia.com/magento-2-low-stock-digest.html)

- Guest Cart Guard: [GitHub](https://github.com/mcsventures/magento2-guest-cart-guard) | [Product page](https://www.mconnectmedia.com/magento-2-guest-cart-guard.html)

- Admin Action Log: [GitHub](https://github.com/mcsventures/magento2-admin-action-log) | [Product page](https://www.mconnectmedia.com/magento-2-admin-action-log.html)

- Admin Session Manager: [GitHub](https://github.com/mcsventures/magento2-admin-session-manager) | [Product page](https://www.mconnectmedia.com/magento-2-admin-session-manager.html)

- Category Mass Assign: [GitHub](https://github.com/mcsventures/magento2-category-mass-assign) | [Product page](https://www.mconnectmedia.com/magento-2-category-mass-assign.html)

- Order Fraud Hold: [GitHub](https://github.com/mcsventures/magento2-order-fraud-hold) | [Product page](https://www.mconnectmedia.com/magento-2-order-fraud-hold.html)

- Guest Coupon Limit: [GitHub](https://github.com/mcsventures/magento2-guest-coupon-limit) | [Product page](https://www.mconnectmedia.com/magento-2-guest-coupon-limit.html)

- Order Comment Author: [GitHub](https://github.com/mcsventures/magento2-order-comment-author) | [Product page](https://www.mconnectmedia.com/magento-2-order-comment-author.html)

- Group Minimum Order: [GitHub](https://github.com/mcsventures/magento2-group-minimum-order) | [Product page](https://www.mconnectmedia.com/magento-2-group-minimum-order.html)

- Salable Qty Fixer: [GitHub](https://github.com/mcsventures/magento2-salable-qty-fixer) | [Product page](https://www.mconnectmedia.com/magento-2-salable-qty-fixer.html)

- Promo Mass Actions: [GitHub](https://github.com/mcsventures/magento2-promo-mass-actions) | [Product page](https://www.mconnectmedia.com/magento-2-promo-mass-actions.html)

All our Magento 2 extensions: https://www.mconnectmedia.com/magento-2-extensions.html

## License

MIT. See [LICENSE](LICENSE).
