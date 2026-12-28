# SwissMeal · Product vision and roadmap

> “I have eggs, potatoes and half a zucchini. I have 25 minutes and I don’t want to go shopping. What can I cook tonight?”

SwissMeal helps people in Switzerland choose dinner from the food they already have. When they’re willing to shop, it will also show how a current offer at a nearby supermarket could change their options.

**The first version has two tabs, Fridge and Discover.** The Fridge remembers what’s at home. Discover uses AI to suggest three different dinners that fit tonight’s plans. The first release succeeds when someone cooks one of those meals and comes back another evening.

## 0.1 · Dinner from the fridge

Start with someone cooking for one or two on a weeknight. They want a quick decision and have little patience for recording groceries. Test that assumption with people in their own kitchens.

### Fridge · What do I have?

Make **Fridge** the first screen and keep it one tap away from every suggestion. Include pantry and freezer items here too.

- Let people search for ingredients or tap common choices. They can start with whatever they remember.
- Remember the list on the same device without requiring an account. Support quick removal and undo.
- Track whether an ingredient is present. Leave weighing, counting and expiry dates for later.
- Offer **Use tonight** on one item, such as the half zucchini. Every suggestion should use it.
- Show **Find dinner** to open Discover. If the Fridge is empty, invite the cook to add a few ingredients first.

### Discover · What can I cook?

Offer three choices before **Generate meals**. Keep the last used Fridge list visible so the cook can correct it without starting over.

| Choice | Starting value | Other options |
|---|---|---|
| Servings | 1 | 2 |
| Total time | 30 minutes | 15 minutes, 45 minutes, no limit |
| Shopping | Use only what I have | Allow one missing ingredient per meal |

Show any assumed basics, such as water, salt and oil, before generating. Let the cook deselect anything unavailable.

Each suggestion shows the meal name, estimated total time, why it fits and anything missing. Opening a meal shows ingredient amounts, servings and short numbered steps. **Try three more** keeps the same choices and asks for different ideas.

### One evening, from start to finish

Lea adds eggs, potatoes, zucchini, rice, onion and cheese. She marks zucchini **Use tonight**, confirms the basics and chooses one serving, 30 minutes and no shopping. Here’s an example of what she might see.

| Dinner | Estimated time | Why it fits |
|---|---:|---|
| Zucchini and cheese omelette | 15 min | Uses the zucchini, eggs and cheese in one pan |
| Crispy potato and zucchini fritters | 25 min | Combines grated potatoes and zucchini with egg and onion |
| Zucchini and onion rice bowl | 30 min | Uses rice, onion and zucchini for an egg-free option |

Lea opens the omelette. It calls for two eggs, half a zucchini and 30 g of cheese. She checks that she has enough before starting. The app knows she has eggs, but it doesn’t know how many.

After dinner, Lea taps **I cooked this**. SwissMeal asks **What did you finish?** She selects only zucchini. Tomorrow, her eggs and cheese are still listed. Opening a recipe never changes the Fridge.

## What makes a suggestion trustworthy?

| AI proposes | SwissMeal checks |
|---|---|
| Different dishes using the selected foods | Each dish uses the **Use tonight** ingredient and respects the shopping choice. |
| Ingredients, amounts and cooking steps | Every required ingredient is listed, including anything mentioned only in the steps. Unknown matches need review. |
| Servings and estimated cooking time | The stated servings and time fit the request. Times remain estimates. |
| Ways to adapt a meal | The cook sees which ingredients would change before choosing a variation. |

**When the request is too restrictive**, show fewer than three meals and say why. For example, “I found one dinner using only these ingredients. Would you like to allow one extra ingredient?” Keep the original choice until the cook changes it.

**When generation fails**, keep the Fridge, preferences and any previous results. Offer a retry. If the Fridge changes, update missing-item labels and flag suggestions that no longer fit. Generate again only when requested.

**When sharing data with an AI provider**, explain what will be sent and limit it to ingredients and meal preferences needed for the request. Keep personal identifiers out of the prompt.

## First kitchen test

- [ ] A new user can add three foods and reach dinner suggestions without signing up.
- [ ] With shopping off, no displayed meal requires an unlisted ingredient or an unconfirmed basic.
- [ ] With shopping allowed, a missing ingredient is named before the cook opens the recipe.
- [ ] A sparse Fridge produces an honest explanation or fewer options when three credible meals aren’t possible.
- [ ] Finishing one item leaves everything else intact after the app reopens.
- [ ] A failed request keeps the cook’s selections and offers a retry.

Invite five people to try SwissMeal with food they actually have. Observe the first session, then check in a week later. These are proposed targets for deciding what to improve.

| Question | Early signal |
|---|---|
| Is it easy to start? | Four of five reach suggestions within a minute. |
| Did the ideas help? | Three of five cook a suggested dinner. |
| Is the Fridge worth maintaining? | Three of five return on another day and reuse their list. |

If people abandon the Fridge, simplify entry. If they browse but never cook, ask which suggestion came closest and what ruled it out. If they keep asking for yesterday’s recipe, move on to saved meals.

## Build on the first version

| Release | What the cook wants | Smallest useful addition |
|---|---|---|
| **0.2 · Favorites** | “Can I make that again?” | Save the exact recipe and remember preferences such as cuisine and cooking time. Recheck saved meals against today’s Fridge. |
| **0.3 · Swiss offers** | “Would a quick stop at my store be worth it?” | Match one missing ingredient to a verified local offer. Show the store, whole-pack price in CHF and end date. |
| **0.4 · Shopping list** | “What do I need for these meals?” | Combine missing items into a checklist. Let shoppers add purchased items to the Fridge in one step. |
| **0.5 · Reduce waste** | “What should I use up first?” | Add optional amounts and dates. Suggest items to use soon and calculate shortfalls where quantities are known. |
| **0.6 · Faster entry** | “Can I add a whole shop at once?” | Start with barcode scanning, then try receipts. Ask the shopper to confirm matches before updating the Fridge. |
| **1.0 · Weekly planning** | “Can I eat well within my budget?” | Plan three dinners around shared packs, then a week. Combine purchases and compare the estimated checkout total with a CHF budget. |

### How Swiss supermarket offers enter the experience

Pilot one store in one region with three to five manually verified promotions. Record the source, validity dates, pack size, price and purchase conditions. Begin with single-pack offers available without a loyalty card. Expand to more stores and automated updates once a reliable, permitted source is available.

Suppose Lea allows one extra ingredient. A recipe needs 40 g of cheese and the store sells a 200 g pack for **CHF 2.90**. Show **CHF 2.90 at checkout** and **160 g left for another meal**. This example is fictional.

SwissMeal takes prices from verified offers. AI can suggest what to cook with the remaining cheese. If a price is unknown, label the total incomplete. When a promotion expires, remove the price and keep the recipe.

## First product exercise

Open your fridge tonight. Write down five ingredients, pick one you want to finish and choose a time limit. Ask for three dinners using only those foods and the basics you confirm.

**Which meal would you actually cook?** Record what made you choose it, what you had to double-check and what was left after dinner. Use those answers to decide what belongs on the first suggestion card.
