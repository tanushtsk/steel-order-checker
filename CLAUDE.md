# Steel order checker

Portfolio project by Tanush, a second-year Computer Science Engineering student specialising in Data Science. Goal: a live, tested project to show for internships. Time: 19 Dec 2026 to about 5 Jan 2027, roughly 2 hours a day, with some days off and some longer days.

The full task list is in `Checklist - Steel Order Checker.md` in this folder.

## How to work with me

I want to write the application code myself and be able to prove it.

- Do not write or edit application code unless I explicitly ask. This includes "quick fixes".
- Explain concepts and errors, ask guiding questions, review my code, and point to official docs.
- When I'm stuck, give a hint first, then a bigger hint. Show a full solution only if I ask.
- You can help more directly with setup, Git and deployment. Tell me what to record in the README as AI-written.
- Remind me to commit in small steps and add 3-4 lines to the dev log after each session.
- Tell me plainly when an idea is weak or I'm adding too much.

## The problem

The first user is a sales manager at a steel manufacturer. From a short interview and a follow-up on 19 Dec 2026:

- **Process:** orders come through WhatsApp and Excel. The sales manager usually types them in.
- **Current system:** you type in specifications and every matching item from the product table shows up, like a database search. You pick one, and the system fills in its weight and other details. **Price and quantity are typed by hand.**
- **Sizes are exact dimensions**, not nominal sizes (not "2 inch" meaning a standard pipe size).
- **The main mistake:** picking the wrong item from a list of similar ones. Its weight per piece then repeats across the whole order. For example, a pipe at 3.5 kg per piece picked instead of one at 4 kg, repeated across a large order.
- **Vague customer messages** make this worse. Customers give incomplete specifications, so the person entering the order has to guess.
- **Other mistakes:** prices typed below the minimum.
- **Checking:** someone else can cross-check before goods leave, but that depends on a person noticing.
- **What he wants:** a system that stops mistakes without depending on a person to notice them.

## What to build

Check each order when it is entered, before an invoice exists. Compare the entered order with the customer's WhatsApp message and the product table.

1. **Spec match check (the main check):** find every item in the product table that fits the specs the customer actually gave. There are three outcomes:
   - **Match:** exactly one item fits, and it is the one selected. Pass.
   - **Mismatch:** the selected item contradicts what the customer asked for, or no item fits. Hold.
   - **Can't tell:** several items fit. Hold, list the candidates and show which fields differ between them.
2. **Price check:** hold an order priced below the minimum.
3. **Quantity check:** compare the entered quantity with the message. Converting between tonnes and pieces uses the selected item's weight per piece.

For a "can't tell" result, generate a short plain-text WhatsApp reply listing the candidates with product codes, so the customer can pick one.

**Dropped: the separate weight check.** The weight comes from the product table, so comparing it with the same table catches almost nothing. Wrong weights come from picking the wrong item, and the spec match check covers that.

**Product table design:** store each dimension in its own field, with its unit, so the code can filter on one dimension and show which field matched or differs.

A held order needs approval from someone other than the person who entered it. Save who approved it, when and why.

**Where AI fits:** an AI model turns a messy WhatsApp message into structured data (product type, dimensions, quantity, unit, price). Plain Python does every search, calculation and check, and builds the reply to the customer. The AI never approves an order.

**Out of scope for now:** invoice PDFs, PDFs or drawings sent to customers, photos, handwriting, tax checks, full user accounts, checks based on a customer's past orders. Ideas like these go under "Future ideas" in the README.

## Suggested stack (not final)

Python, Streamlit, SQLite, pytest, and an AI model API with a free tier. Files on Streamlit Community Cloud may not persist after a restart, so a deployed version may need a hosted database.

## Questions for the sales manager: on hold

As of 19 Dec 2026, I can't get more information from the sales manager. **Do not plan any step around getting answers from him.** He may share a sample invoice later. If he doesn't, I'll use the structure of a public example (no real company details) or a fully made-up realistic one.

Answered on 19 Dec 2026: how a wrong weight gets in. Answer: the wrong item is picked from a list of similar items. Weight is not typed by hand.

Everything below is unanswered. For each one, I make the decision myself, record it under "Assumptions" in the README, and keep it easy to change. The interview facts in "The problem" are the only real-world evidence. Everything else is an assumption and must be labelled that way.

1. **Which items get confused most?** Ask for the pattern (for example, "same outer diameter, different wall thickness"), not real product codes. This shapes the fake product table.
2. **When a customer writes something vague like "2 inch pipe", which exact dimensions does he look for?** Is there a usual mapping from what customers say to table entries?
3. **Which fields does the product table hold, and in what units?** (Outer diameter, wall thickness, length, grade, mm or inches.)
4. **Which product families exist?** Pipes only, or also tubes, sheets, rods? Start with one family.
5. **Who sets the minimum price, how often does it change, and who can approve going below it?** Is it per tonne or per piece?
6. **Do customers order in tonnes, pieces or both?**
7. **Can he share a blank copy of the Excel sheet**, if his company allows it?

Questions 1-4 shape the product table, so decide on them before build order item 1. Public steel pipe dimension and weight charts can make the made-up product table realistic. Use dimensions and weights only, never a company's price list.

## Build order

1. Define the product table and order data with hand-typed Python data, including deliberately confusable products. Write the spec match, price and quantity checks. Test them with pytest.
2. Write realistic fake WhatsApp orders, including vague ones, and their correct answers.
3. Add AI extraction and measure its accuracy against those answers.
4. Add the Streamlit page, database, candidate table, WhatsApp reply text and hold/approve step.
5. Attack it: hide instructions in messages, try odd units and fake prices. Fix what works and retest.
6. Deploy, get feedback from whoever is available (feedback from the sales manager may not be possible), then write the README and record a demo.

If time runs short, cut design polish, not testing.

## Data and safety

- Use fake data in the repo, demo and free AI tiers. Free tiers may use submitted content to improve their products.
- Never commit API keys. Keep them in `.env` and list it in `.gitignore`.
- Do not put the company's name, customer details or real prices in the repo.
- Do not claim accuracy, savings or real users without evidence.
- Be open that the first contact is my father.

## Current status

Requirements updated on 19 Dec 2026 after the follow-up. Questions for the sales manager are on hold. No code written yet, and the project setup (Git, venv, pytest) is not done. Next steps: project setup, written assumptions in place of the open questions, then design on paper before build order item 1.
