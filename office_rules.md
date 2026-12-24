# The gift office: how to process the letters

All names and letters are invented.

## Office rules
1. **Who judges the letter.** The gift-giver the child wrote to, whatever country the child lives in. The same gift-giver goes by different names in different languages. If that gift-giver has no rulebook, there is no naughty or nice: leave `label` empty and set `status` to `no_label`.
2. **Same child.** Same name, birth date and city means the same child. Ignore capital letters, accents and extra spaces in names.
3. **One row per child and gift-giver.** If a child wrote more than once to the same gift-giver, use only the letter with the latest received date. It replaces the earlier ones completely.
4. **Dates.** `received` was typed at the local office in the usual format of the child's country, or in ISO format (YYYY-MM-DD).
5. **What counts.** Take the child's word for it. Count only what the child says he or she did, not what somebody else did. Count each act once, even if the child did it often or mentions it twice.
6. **When the rules don't settle it.** Don't guess. Leave `label` empty and set `status` to `review`. This includes any letter that reports an act the rulebook doesn't classify, and any letter where the child reports no acts at all.
7. **Gifts.** Every row gets the `gift_id` of the gift the child asks for in the letter used. If the gift isn't in the catalog, write `NOT_IN_CATALOG`. Never drop, replace or correct a wish.

## Output: `list.csv`
One row per child and gift-giver, with these columns:

| Column | Values |
|---|---|
| `letter_id` | the letter used |
| `gift_giver` | `santa`, `three_kings`, `sinterklaas` or `nino_dios` |
| `label` | `nice`, `naughty` or empty |
| `status` | `labeled`, `review` or `no_label` |
| `gift_id` | from the catalog, or `NOT_IN_CATALOG` |
