---
artifact: product
pbi: 2
status: approved
harness_version: 1.10.0
template_version: 1.1.0
upstream: {}
decisions:
  Q1: A (default)
  Q2: A (default)
  Q3: A (default)
  Q4: A (default)
  Q5: A (default)
  Q6: A (default)
template: product
section_lines:
  User stories: 30
  Definition of Ready: 12
  Open questions: 60
no_na:
  - Summary
  - Problem
  - Scope
  - User stories
---

# Product: Shopping cart

## Summary
We build a cart for shoppers to collect products before they buy.
The cart shows the total and does not let a shopper exceed the stock.

## Problem
Shoppers want to collect products before they buy. The PBI asks for a cart.

## Value
- The shopper can change the selection and see the total before buying.
- The business avoids carts that ask for more than the stock at the time of the change.
- The PBI gives no business number.

## Scope
- Add a product, change its quantity and remove it.
- Show the cart total.
- Stop a shopper from adding more than the stock.
- Make the cart feel fast (see Q2).

## Out of scope
- Checkout, payment and order creation.
- Management of products, prices or stock.
- Wish lists and shared carts.

## User stories
| ID | As a | I want | So that |
|---|---|---|---|
| US-01 | shopper | to add a product to the cart | I can collect it before I buy |
| US-02 | shopper | to change the quantity of a product in the cart | I can get the number that I need |
| US-03 | shopper | to remove a product from the cart | I keep only the products that I want |
| US-04 | shopper | to see the cart total | I know the amount before I buy |
| US-05 | shopper | the cart to stop quantities above the stock | I do not plan to buy units that are not there |

## Definition of Ready
- [ ] Each story passes INVEST. US-02 to US-05 are not fully independent: they need US-01. Build US-01 first.
- [x] Scope and out of scope are clear.
- [x] Every open question has a default.

## Open questions
### Q1. How long does the cart stay, and does a shopper need to sign in?
Why it matters: This decides where the system keeps the cart.
| Option | Result | Cost |
|---|---|---|
| A. No sign-in. Keep the cart in the same browser | The cart stays after a page reload | No cart on a second device |
| B. Keep the cart in a shopper account | The cart follows the shopper to other devices | Needs sign-in and more work |
Default used: A
Reviewer action: choose A or B

### Q2. What does "fast" mean for the cart?
Why it matters: QE cannot test "fast" without a number.
| Option | Result | Cost |
|---|---|---|
| A. Show each cart change within 1 second for 95% of actions | The target is testable | The number is a proposal, not a PBI fact |
| B. Show each cart change within 300 milliseconds for 95% of actions | The cart responds sooner | More design and test work |
Default used: A
Reviewer action: choose A or B

### Q3. What happens when a shopper asks for more than the stock?
Why it matters: This sets what the shopper sees at the limit.
| Option | Result | Cost |
|---|---|---|
| A. Reject the change, keep the old quantity and show the available stock | The shopper controls the quantity | The shopper must enter a new quantity |
| B. Set the quantity to the available stock and show a message | Fewer steps for the shopper | The quantity differs from the request |
Default used: A
Reviewer action: choose A or B

### Q4. Does a product in the cart reserve stock?
Why it matters: Stock can fall after the shopper adds a product.
| Option | Result | Cost |
|---|---|---|
| A. No reservation. Check stock again when the cart opens or changes, and flag excess quantity | Simple stock rules | A shopper can lose stock to another shopper |
| B. Reserve stock for a limited time | The shopper keeps the quantity during that time | Needs expiry rules and stock updates |
Default used: A
Reviewer action: choose A or B

### Q5. What does the cart total include?
Why it matters: The PBI does not say which amounts or which price the total uses.
| Option | Result | Cost |
|---|---|---|
| A. Current product price times quantity only | Simple total that follows price changes | The total can change and can differ from the final amount |
| B. Add tax, shipping and discounts | The total is closer to the final amount | Needs rules that the PBI does not give |
Default used: A
Reviewer action: choose A or B

### Q6. Where do product, price and stock data come from?
Why it matters: The cart needs this data for the total and the stock limit.
| Option | Result | Cost |
|---|---|---|
| A. Use an existing source of product, price and stock data | The PBI stays small | The SA must confirm that the source exists |
| B. Build the source in this PBI | The PBI does not depend on another system | Much larger scope |
Default used: A
Reviewer action: choose A or B
