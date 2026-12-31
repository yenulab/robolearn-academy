# RoboShop · Robotics Club Shop

A simple parent-facing shop with separate Sir and EXCO dashboards.

## Pages
- `index.html`: parents browse packages and submit orders.
- `sir.html`: Sir manages packages, bank details, payment approvals and expenses.
- `exco.html`: EXCO views orders and recorded financial summaries, then updates fulfilment status.

## Backend
The dedicated Supabase project is already created and configured in `config.js`. The database schema has been installed separately. The project is not connected to ChatSpace.

## Staff setup
1. A trusted adult/project owner creates the Sir account in Supabase Auth and assigns trusted `app_metadata.role = "sir"`. Never use editable `user_metadata` for roles.
2. The Sir account signs in at `sir.html`. In the **Shared EXCO login** panel, Sir enters one email address and generates a one-time setup code.
3. Share the email and one-time code privately with the EXCO team. The first EXCO member opens `exco.html`, chooses **First time? Set the team password**, enters the code and chooses a password of at least 12 characters.
4. Every EXCO member uses the same email and same shared password. This is one shared account, so audit records cannot distinguish individual EXCO members. For a financial workflow, individual accounts are more accountable; use this shared login only if Sir/school approves it.
5. Sir can generate a new one-time code later to rotate the shared password. Codes expire after 24 hours. The code is displayed once in Sir's dashboard; share it privately.
6. Disable public sign-ups after the Sir account has been created. Configure the final website URL in Supabase Auth URL Configuration.
7. Sir should verify the account details and school collection process with the teacher/school office before entering bank information.

The EXCO email should be an address approved and controlled by the school/club. If it is not a mailbox that receives mail, password recovery must be handled by Sir generating a new setup code.

## Payment workflow
Parents can choose Pay at School or Bank Transfer. A bank-transfer order requires a transfer reference and stays pending until Sir confirms receipt. A submitted reference is not proof that money arrived. The dashboard's balance is recorded confirmed income minus recorded expenses; it is not a live bank balance.

## Security
- Public visitors can view active packages and the published shop/bank instructions only.
- Parents cannot read the orders table.
- Order totals are calculated from current product prices in the database.
- Sir alone can change bank settings, approve payments, create expenses or manage packages.
- EXCO can read orders and expenses and update fulfilment status only.
- Never expose a Supabase secret/service_role key in browser code.
