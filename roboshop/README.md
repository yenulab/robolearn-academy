# RoboShop · Robotics Club Shop

A simple parent-facing shop with separate Sir and EXCO dashboards.

## Pages
- `index.html`: parents browse packages and submit orders.
- `sir.html`: Sir manages packages, bank details, payment approvals and expenses.
- `exco.html`: EXCO views orders and recorded financial summaries, then updates fulfilment status.

## Backend
The dedicated Supabase project is already created and configured in `config.js`. The database schema has been installed separately. The project is not connected to ChatSpace.

## Staff setup
1. In Supabase Authentication, create one Sir account and the EXCO accounts. Use email/password. Do not share passwords in chat.
2. Disable public sign-ups after creating the staff accounts.
3. Assign each user's trusted `app_metadata.role` to either `sir` or `exco` from a trusted administrator process. Do not use `user_metadata`; users can edit that themselves.
4. Add the final website URL and redirect URL in Supabase Auth URL Configuration.
5. Sir should verify the account details and school collection process with the teacher/school office before entering bank information.

## Payment workflow
Parents can choose Pay at School or Bank Transfer. A bank-transfer order requires a transfer reference and stays pending until Sir confirms receipt. A submitted reference is not proof that money arrived. The dashboard's balance is recorded confirmed income minus recorded expenses; it is not a live bank balance.

## Security
- Public visitors can view active packages and the published shop/bank instructions only.
- Parents cannot read the orders table.
- Order totals are calculated from current product prices in the database.
- Sir alone can change bank settings, approve payments, create expenses or manage packages.
- EXCO can read orders and expenses and update fulfilment status only.
- Never expose a Supabase secret/service_role key in browser code.
