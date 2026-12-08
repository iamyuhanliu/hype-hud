# Hype HUD

See if a sponsored video made people want to play.

Paste a sponsored YouTube video and Hype HUD reads up to 300 comments for you. You see how many people talk about the game, how many want to play, what holds the rest back, who already plays a rival game and who pushes back on the ad. Every number opens the comments behind it.

**Live site:** https://iamyuhanliu.github.io/hype-hud/

![Hype HUD](og.png)

## What it does

- Paste one video link, or import a spreadsheet of creator links (.xlsx or .csv). Links are found anywhere in the sheet. Duplicates and unsupported links are flagged before anything is analysed.
- Compare videos side by side: views, views against the creator's usual video, share of comments about the game, want to play, hesitant, top barrier, competitor players, ad pushback and CPM.
- Paste a channel link to run a fake engagement check on the channel's public numbers. This part uses no AI.
- Click any number to see the comments behind it, with the phrase the model relied on highlighted.
- Export the comparison, the labelled comments, or the original sheet with result columns added.
- English and Chinese interface.

## How it works

- `index.html` is the whole front end. Spreadsheets are read in the browser and only video links are sent to the back end.
- The back end is a private Cloudflare Worker and is not in this repository. It fetches public data from the official YouTube Data API, has Claude label each comment and caches results. API keys never reach the browser.
- Only YouTube is supported for now.

## Limits

- Up to 300 top level comments per video, in YouTube relevance order. This is not a random sample.
- Labels come from a language model and a single label can be wrong. On a test set of 100 comments, the stance label matched the reference answer for 92.
- Commenters are a small and unusual part of the audience. The numbers suit comparing videos and finding reasons. They cannot forecast sales.

## Privacy

No accounts, cookies or analytics. Details: https://iamyuhanliu.github.io/hype-hud/privacy.html

Built by Yuhan Liu. Feedback: iamyuhanliu@gmail.com
