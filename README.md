# Computer Vision Layout Stamping System

I built this tool during my engineering co-op. It finds the clearest spot on every
sheet of a drawing set to place the engineer's seal, so the seal never covers the
drawing. I review each placement, adjust any I want, and export stamped PDFs.

https://github.com/user-attachments/assets/b15a6e9c-6d9e-455d-9c16-bb4cde0c89b9

*This public version uses generated sheets and a demonstration seal, with no client
drawings or real professional seal.*

## What it does

Placing the same seal on every sheet by hand took time, and a fixed position could
cover notes or linework. I give the tool a seal image and a set of drawings. It
looks for a box marked for the seal, and if there isn't one, it searches for the
emptiest open area. It shows me the placements covering the most drawing content
first, so I can check those before exporting. I can move or remove any seal, change
its size, date and caption, and download the finished PDFs.

Applying an image does not approve a drawing. Review the exported PDF before using
it.

## Try it

Use Python 3.12. From the repository root:

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python examples/make_sample_sheet.py
python -m streamlit run app.py --server.address=127.0.0.1 --server.port=8501 --server.headless=true --browser.gatherUsageStats=false
```

Open <http://127.0.0.1:8501>. Choose `examples/sample_seal.png` and upload
`examples/sample_cover.pdf` and `examples/sample_notes.pdf`. Check each placement,
move or remove it if needed, then download the PDFs. Output names end in
`_stamped.pdf`. Stop the app with Ctrl-C. No account or API key is needed.

The sample generator also writes stamped examples without opening the app. For the
optional Windows package, see the [packaging guide](packaging/README.md).

## How it works

1. **Prepare the seal.** The seal image's white background becomes transparent.
2. **Map the ink.** Each sheet is rendered in greyscale and every dark pixel is
   marked as ink. A summed-area table lets the tool count the ink under any square
   in constant time.
3. **Look for a seal box.** If the title block has a cell labelled for the
   engineer's stamp, the seal goes there.
4. **Otherwise, search for space.** It scores every allowed position on a grid,
   skipping margins and a reserved corner, and picks the one with the least ink.
   Ties go to the position with the most clear room around it.
5. **Review and export.** The browser page shows each placement for me to accept or
   move. The PDF writer adds the seal, date and caption on top of the original
   drawing without flattening it.

[The placement reference](docs/placement.md) covers the details, trade-offs and
known limits. [ASSUMPTIONS.md](ASSUMPTIONS.md) records the seal layout and reserved
areas.

## Results

At work, stamping a drawing set went from 20 minutes to under one minute. That came
from real use, not the public sample sheets.

## Tests

```sh
python -m pip install -r requirements-dev.txt
python -m pytest -q
```

The tests use generated sheets. They cover the ink map against brute-force
results, both placement paths, rotated pages, PDF output, seal image cleanup, input
checks and the browser interface. GitHub Actions runs them on each pull request.

## License

Developed at D.L. Engineering Inc. and published with the firm's written
permission. Client drawings, firm documents, internal identifiers and proprietary
data are excluded.

Original source is MIT; see [LICENSE](LICENSE). PyMuPDF is AGPL-3.0, with source
and licence obligations for combined distributions and some network deployments.
Other dependency and build-tool terms are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
