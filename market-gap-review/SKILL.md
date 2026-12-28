---
name: market-gap-review
description: Checks whether a product idea has a real gap in the market. Compares it with existing competitors, finds the problems their users complain about, and says whether to go ahead, change the angle or drop it. Use when the user describes an app, website or product they want to build and asks who the competitors are, what those products lack, what users complain about, how to stand out, or whether the idea is worth building.
---

# Market gap review

Help someone decide whether to build a product, before they spend time on it. Be honest: a clear "drop it" is more useful than false hope.

## Steps

1. **Understand the idea.** You need what it does, who it is for, and the country or niche. If something essential is missing, ask for it in one message, then continue.
2. **Find the competitors.** Pick three to five: direct ones, and what people use today instead, even if it is a spreadsheet or nothing. Look for products that tried it and closed, and why.
3. **Confirm each one.** Check the exact name, the maker, who it is for and whether it is still available. Similar names are easy to mix up.
4. **Collect what users say, where they say it.** For apps, read app store reviews, mainly those of one to three stars. For websites, look in forums, Reddit, review sites such as Trustpilot, and comments on social media. If the user pastes or uploads reviews, use those too. Note how many you read, from where and from what years. If you found none for a competitor, say so: silence doesn't mean its users are happy.
5. **Read [references/criteria.md](references/criteria.md)**, then sort the problems and reach a verdict.
6. **Look for the difference.** Say in one sentence why someone would switch to this product. If you can't write it, say so.
7. **Create the visual report** as explained below.
8. **Check the links before answering.** Every fact about a competitor and every quote needs a link next to it. Add the missing ones, or remove the fact.

## Rules

- **Answer first.** Start with the verdict and the main reason, in three sentences at most. Keep the whole review under 900 words.
- **A high rating is a strong rival, not an opportunity.** The opportunity is a repeated problem that nobody solves and this product could.
- **One complaint is an anecdote.** Say how many reviews mention each problem. Never invent a count or a quote.
- **Compare how, not whether.** "Yes" in every cell doesn't help anyone decide. Explain how each product does it.
- **Always give the reason** when you say that a product stands out.
- **Separate what is proven from what is assumed.** Not finding data is not the same as finding that nobody wants it.
- Don't flatter the idea or soften the verdict.

## Output

Write in the user's language. Use short sentences and explain any technical term.

1. **In the chat:** the verdict and the main reason, in three sentences at most. Don't repeat the report there.
2. **As an artifact:** the full review, as one HTML page. Start from [assets/report-template.html](assets/report-template.html), replace every `{{PLACEHOLDER}}` and repeat the marked blocks as needed. Keep its colours, its design and its order.

**Verdict:** Go ahead, Change the angle or Drop it, always with the confidence: high, medium or low, and why. Before settling on "Change the angle", check that the new angle has evidence of its own, as the criteria explain.

**The chart shows real counts only.** Each bar is the number of reviews you read that mention the problem. If you read fewer than 20 reviews, if no problem reaches five mentions, or if you couldn't count them, delete the chart and keep the table. Never estimate a number to fill it.

**Don't let the chart mislead.** In the note above it, say how many reviews you read, from how many places and from what years. Next to a problem's name, add "(old)" if most of its complaints are more than two years old, or "(one source)" if they all come from the same place, in the user's language. For an old complaint, check whether someone has already solved it before calling it an opportunity.

**If you can't create artifacts,** write the same sections as text in the chat.
