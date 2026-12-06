# bans.json

Tournament ban list read by the myDreamDeck app on every launch.

- `bans` is keyed by the card's English name, `Character - Subtitle` (plain hyphen), or just the name for items, actions and locations.
- Each value lists where the card is banned: `Japan` (Takara Tomy, Japanese edition), `Core` and `Infinity` (Ravensburger Constructed formats).
- A card banned nowhere is simply absent. Unknown format names are ignored by older app versions.
- Bump `updated` when editing. The app also ships a bundled copy in `src/db/banList.ts`; keep both in step.

Sources: https://disneylorcana.com/en/news/ and https://www.takaratomy.co.jp/products/disneylorcana/rule-faq/regulation/
