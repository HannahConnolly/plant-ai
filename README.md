# plantai

Small personal project for sending images to Gemini

## Files

- `gemini.py` — Python script that sends the latest photo from `photos/` to Google Gemini.
- `photos/` — Default photo directory here; `gemini.py` selects the most recent.
- `.env` — Store `OPENAI_API_KEY` and `GEMINI_API_KEY` here (not checked in).

## Python setup

1. Activate your virtual environment:

```bash
source .venv/bin/activate  # or source venv/bin/activate
```

2. Install Python deps:

```bash
pip install -r requirements.txt
```

3. Run the Gemini script:

```bash
python3 gemini.py
python3 gemini.py -p "./photo-path"
```

## Environment

Create a `.env` file with at least:

```

GEMINI_API_KEY="AIza..."
PHOTO_PATH="./optional-photo-path"

```

## Notes

- Keep your API keys private. `.env` is ignored by the included `.gitignore`.
- The Python script uses `python-dotenv` to load `.env` values and `google-generativeai` for Gemini.
- The project includes a `requirements.txt` for Python dependencies and `package.json` for Node dependencies.

## Example Response

```

### Photo Description

The photo displays several **tomato plants** being cultivated indoors, likely within a grow tent or a dedicated grow space, indicated by the reflective Mylar-like material lining the walls.

**Key observations:**

- **Plants:** There are at least two, possibly three, large and bushy tomato plants. They appear to be in a **vegetative stage** or potentially early flowering, showing dense foliage. The leaves have the characteristic palmate structure of tomato.
- **Foliage Health:**
  - The upper and newer growth generally looks vibrant and healthy green.
  - However, there's noticeable **yellowing and some browning/crisping of the lower leaves**, especially on the plant to the right and near the base of the stems. This indicates potential nutrient deficiencies or issues.
  - Some stems and leaf petioles (leaf stalks) show a **purplish tint**, which can sometimes be a genetic trait, but can also indicate phosphorus deficiency or cold stress.
  - The canopy is quite **dense**, suggesting a lot of interior leaves are not receiving optimal light.
- **Containers:** The plants are growing in black **fabric grow pots** (also known as "smart pots" or "root pouches"). These are excellent for aeration and preventing root circling.
- **Growing Medium:** The visible medium in the pots appears to be a **soil mix** with white perlite mixed in, indicating good drainage and aeration.
- **Training & Support:** Pink ties are visible, strategically placed to **pull branches outwards and downwards**. This is a technique known as Low-Stress Training (LST), used to open up the canopy, promote lateral growth, and create a more even light distribution to potential bud sites.
- **Environmental Monitoring:** A silver probe or sensor (possibly for temperature, humidity, or pH/EC) is visible hanging near the plants, suggesting the grower is actively monitoring environmental conditions.
- **Lighting:** The bright, somewhat washed-out look of the photo suggests strong artificial lighting, though the light source itself isn't directly visible.

```
