# TAJBank Open Banking Portal: design case study

UI/UX design for an open banking portal at TAJBank, where I was Application Design Lead and Frontend Developer (2024 to 2025). I designed the portal in Figma and built it in React and Next.js. The code belongs to the bank and is not public.

[Open the Figma file](https://www.figma.com/design/NbK75BvCFQkRm7xJNHEjxb/Open-banking-app-design?node-id=61-216)

## The problem

Every new application at the bank started from scratch: a new project, the same CSS copied across, the same forms and tables rebuilt by hand. It was slow and the results looked inconsistent.

## What I did

I used the Open Banking Portal as the first application of a reusable frontend template, so the design is built from a small set of repeatable parts:

- **One page shell.** A sidebar that drills from a section into its services, a header with the business partner switcher, and a content area.
- **Step-by-step flows.** Vendor KYC (business verification) is four steps with a progress bar. Transfer Funds follows the same pattern.
- **Forms from configuration.** Every form uses the same field cards (text, dropdown, search). In the code these are rendered by a form builder from a JSON file, so a new form needs no new components.
- **One data table.** Accounts, transaction history and transaction queries share a table with search, sortable columns, a column picker and pagination.
- **Mobile layouts.** The transfer flow is also designed for phones, including bank selection.

## Screens

The visual design is my own: I created this look to replace the bank's legacy style.

**Services home.** Every service as a card, grouped by area, with notifications in the header.

![Services home](screens/services.png)

**Transfer funds.** Search saved beneficiaries, select several, and pay them in one transfer.

![Transfer funds](screens/transfer-funds.png)

**Transaction history.** The shared data table with search, sortable columns and pagination.

![Transaction history](screens/transaction-history.png)

**View accounts.** The same table with its column picker open.

![View accounts](screens/view-accounts.png)

**Vendor KYC.** Step two of the four-step business verification, with the progress bar under the header.

![Vendor KYC](screens/vendor-kyc.png)

**Mobile.** Choosing a bank in the transfer flow.

<img src="screens/mobile-transfer.png" alt="Mobile transfer flow" width="300">

All names, account numbers and amounts shown are sample data.

## Outcome

The template was adopted for the Open Banking Portal and has since been reused by the bank on a later project.
