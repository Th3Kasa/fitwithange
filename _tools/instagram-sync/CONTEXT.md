# instagram-sync: refresh the site's Instagram images and feed

One job: pull the owner's own public Instagram content and write the site's profile photo, gallery images and feed JSON.

## Inputs
- Working (this run): the public account, via `scrape.py`; then `output/` from each stage. Output goes to `output/` next to the scripts.
- Reference (every run): none beyond the scripts and `requirements.txt`.

## Process
1. Install once: `pip install -r requirements.txt`.
2. Run `python scrape.py --username fitwith_ange --output-dir ./output`.
3. Run `python analyze.py`.
4. Run `python inject.py`. It writes into `../../site/` (`assets/img/`, `assets/data/`) and writes `../../site/REPLACEMENTS.md`. It does not change any HTML unless given `--apply`.
5. Or run `run.sh` (Mac/Linux) or `run.bat` (Windows), which does steps 2 to 4 and changes into this folder first.

## Outputs
- `../../site/assets/img/angelina.jpg` and `../../site/assets/img/gallery/g1.jpg` to `g12.jpg`
- `../../site/assets/data/instagram.json` (latest posts feed) and `profile.json`
- `../../site/REPLACEMENTS.md` (review guide for `[REPLACE: ...]` tokens)

## Check
A person reads `../../site/REPLACEMENTS.md` before any run with `--apply`. Only then run `python inject.py --apply`, which changes `site/*.html`.
