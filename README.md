# Code Clone Detection

Compares two pieces of code in four ways, from exact text to meaning, and returns a similarity score for each plus an overall average.

## The four checks

| Clone type | What it catches | Method |
| --- | --- | --- |
| Type 1 | Copies that differ only in comments or spacing | Text comparison after cleanup |
| Type 2 | Copies with renamed variables | Token comparison with identifiers normalized |
| Type 3 | Copies with a similar structure | Sequence of control-flow keywords and brackets |
| Type 4 | Different code with a similar meaning | CodeBERT embeddings and cosine similarity |

If PyTorch and Transformers are not installed, the Type 4 score falls back to 90% of the Type 2 score.

## Run it

```bash
pip install -r requirements.txt
pip install -r requirements-semantic.txt   # enables CodeBERT; downloads the model on first use
python server.py
```

Then open `index.html` in a browser, paste two snippets, and compare them.

## API

`POST /analyze` takes `{"code1": "...", "code2": "..."}` and returns `type1` to `type4`, `overall`, and the time each check took.

## Limitations

- Comment removal handles C-style comments only.
- Type 3 uses keyword and bracket patterns rather than a full syntax tree.

## Related paper

*Hybrid Code Clone Detection Using Multi-Technique Analysis*, by Asmita Yadav, Ayush Gupta, Ayush Agrawal, and Suyash Vishnoi. Presented at the 18th International Conference on Contemporary Computing (IC3 2026). Publication pending.
