# Python-cesar-shifter

Caesar cipher in Python, made in 2021 as a beginner project at [Mundo Maker](https://www.mundomaker.cc/). Kept as it was.

| File | What it does |
|---|---|
| `cesar shifter.py` | Encodes or decodes a text with a number as the key |
| `hack` | Brute force: prints the text with each of the 52 keys and saves them to `result_file.txt` |

The alphabet is `a–z` followed by `A–Z`, so the key wraps at 52, not 26. Spaces, digits and accented letters stay as they are.

```bash
python3 "cesar shifter.py"
python3 hack
```

When it asks, answer exactly `encode` or `decode`, in lower case: anything else ends the program without a result. The key must be a whole number (`3`, `-3`); other text stops it with a `ValueError`. "Press any key" means Enter.

`hack` overwrites `result_file.txt` in the folder you run it from, and the first line of that file has a stray `Key:51 Text:` before key 0.

Written for Python 3.9; it uses nothing outside the standard library. This cipher is a toy: don't protect anything with it.

If you use this in a video, please link the repository: <https://github.com/lucafchala/Python-cesar-shifter>.
