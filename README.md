# Listening tests

The listening bench of the attribution engine (GAS-542), as a site to send to a listener (Reinier): one A-or-B item
per screen, made for a phone, works offline once saved. Same style and setup as [ratings](https://github.com/WGasLab/ratings).

Site: https://wgaslab.github.io/listening/

## A new test

The items and the page come from the bench repo (`gaslab-attribution-bench`):

    python -m benches.listening build POOL.json --out DIR             # items.json with the right answers + the clips
    python -m benches.listening page DIR --site ../gaslab-listening/round1

Then add a link to `round1/` in `index.html` (replace the "first test" note) and push. The right answers stay in the
bench repo; the page only carries the example's.

## The answers

At the end the listener sends a short text on WhatsApp: `KEY 1-2 2-1 …` (item – track). The bench grades it against
`items.json`.

## Public site

GitHub Pages on this account is public (anyone with the link, not indexed). It was meant for our own generations
and their stems only. Rounds 2 to 4 also hold short clips of training-library songs (kept open, Willem, 16 November),
and round 5 holds about 290 whole training-library songs next to our own generations (put here at Willem's request,
24 December): anyone with the link can listen to them or download them.

Pages limits: the published site at most 1 GB, so round 5's songs are 56 kb/s mono AAC (777 MB), stored once in
`round5/audio/` for its ten sets.

## Round 5 (bench 6)

    python -m benches.importance sets DIR                             # DIR/setNN, code imp1224-NN, clips ../audio/
    python -m benches.listening page DIR/set01 --site ../gaslab-listening/round5/set01

The answers come back as `imp1224-NN [name] 1-1 2-e 3-x …` (1 or 2, e = about the same, x = no idea) and are graded
with `python -m benches.importance heard --key DIR/key.jsonl --message "…"`.
