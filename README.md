# Yu-Gi-Oh! Edison Rulings

> 📢 **Notice**: This site was updated on 2026-05-03 to include formatting fixes and new EF.net rulings. Check out [this PR](https://github.com/vivaria/edisonrul.ing/pull/3) for more details.

This website contains the rulings for both [https://www.edisonformat.com/rulings](https://www.edisonformat.com/rulings) and [https://edisonformat.net/card](https://edisonformat.net/card):

- **Edisonformat.com**: Pre-UTW, historical rulings written by Upper Deck Entertainment circa 2010 and compiled in 2021.
- **Edisonformat.net**: Post-UTW, up-to-date rulings written by Mika and ela to reflect present-day Konami rulings at high-profile Edison events, including Edison-accurate problem solving card text.

When there is a rulings conflict, please refer to the **Edisonformat.net** rulings. If the **Edisonformat.net** section is missing rulings, please fall back to the historical UDE rulings listed under the **Edisonformat.com** section.

The goals of **Edisonrul.ing** are as follows:

- Fast search for individual card pages, as well as mentions of cards in other cards' rulings.
- Easy to share links.
- Proper attribution of rulings (whether UDE or Edisonformat.net)
- Transparent comparison between historical rulings and updated rulings.

> Note: The individual card rulings for **Edisonformat.com** were compiled from the archived UDE Gameplay FAQ database \[[REF](https://web.archive.org/web/20090217182013/http://entertainment.upperdeck.com/yugioh/en/gameplay/faqs/cardfaqs/default.aspx?first=A&last=C)\] and the Konami Card Rulings documents \[[CRMS](https://ms.yugipedia.com//1/11/Card_Rulings_-_Crimson_Crisis_v2.0.pdf), [RGBT](https://img.yugioh-card.com/uk/gameplay/rulings/RGBT_rules.pdf), [ANPR](https://img.yugioh-card.com/uk/gameplay/rulings/ANPR_rules.pdf), [SOVR](https://img.yugioh-card.com/lat-am/pt/gameplay/rulings/SOVR_sneak_ruling.pdf), [ABPF](https://img.yugioh-card.com/uk/gameplay/rulings/ABPF_rules.pdf), [HA01](https://img.yugioh-card.com/uk/gameplay/rulings/100304%20HA_SDWS_ST09_Rules.pdf), [SDMM](https://img.yugioh-card.com/lat-am/gameplay/rulings/10406SDMachinaMayhem_Rules.pdf)\]. Notable cards have streamlined rulings and additional information cross-referenced against Pojo / Duelistgroundz.

## Refreshing rulings

The [refresh workflow](.github/workflows/refresh-rulings.yml) runs daily at 06:17 UTC. It fetches rulings from [mikaRulings](https://github.com/MikaMikaDE/mikaRulings), validates and builds the docs, and commits changes to `main` when needed.

Edisonformat.com rarely changes, so it is only fetched on the 1st of each month. Other runs keep the historical sections already in `docs/source/cards`. If the site is rate limiting or down, the monthly run does the same and shows a warning. To fetch it sooner, such as after changing how it is parsed or adding cards to the CSV, run the workflow manually with `fetch_efcom` ticked.

Pull requests run a dry run and upload a `rulings-patch` artifact if changes are found. Manual runs default to dry run; disabling it permits a push only from `main`. Actions needs write permission and branch rules must allow the push. Read the Docs must be configured to rebuild on pushes.

For local runs, install `requirements-fetch.txt` with Python 3.12 and run `python fetch.py --json-dir PATH_TO_MIKARULINGS_CARDS`. Run tests with `python -m pytest tests`. The `--skip-efcom` option keeps the existing historical sections instead of fetching edisonformat.com.
