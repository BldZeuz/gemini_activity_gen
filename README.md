# MATATAG Adaptive Reading Bundle Generator API

A FastAPI service that writes Grade 1-3 oral reading activities with the Gemini
API. App version in `main.py`: `3.1.0`.

One request returns a **bundle**: Easy, Medium and Hard activities for one grade,
one category and one activity type. The teacher reviews every draft before a
child sees it.

## Files

```text
main.py             API, prompt, length limits and word rules
curriculum.py       MATATAG records and the three categories
requirements.txt    Python packages
render.yaml         Render setup
.env.example        Environment variable template
MATATAG_SOURCES.md  Curriculum sources
```

## Request

```http
POST /generate-bundle
Content-Type: application/json
X-App-Key: YOUR_APP_API_KEY
```

```json
{
  "grade": 1,
  "competency": "foundational_reading",
  "activity_type": "word_reading",
  "variants_per_level": 3,
  "topic": "Animals",
  "teacher_notes": "Use words with short a."
}
```

| Field | Required | Allowed values |
|---|---|---|
| `grade` | Yes | `1`, `2`, `3` (number, not text) |
| `competency` | Yes | `foundational_reading`, `reading_fluency`, `reading_comprehension` |
| `activity_type` | Yes | Must belong to the category (next table) |
| `variants_per_level` | No | `1` to `5`, default `3`. Same count for all three levels |
| `topic` | No | Up to 200 characters |
| `teacher_notes` | No | Up to 1000 characters |

**Extra fields are rejected.** A new field (for example `word_list`) must be added
to this service before the backend sends it.

`POST /generate-activity` is a deprecated alias with the same request and response.

## Categories and activity types

All three categories are open to Grades 1, 2 and 3.

| `competency` | `activity_type` |
|---|---|
| `foundational_reading` | `word_reading`, `sight_word_reading`, `phonics_reading` |
| `reading_fluency` | `sentence_reading`, `passage_reading`, `timed_reading`, `repeated_reading` |
| `reading_comprehension` | `passage_reading`, `reading_comprehension` |

## Length limits

Counts are the words the child reads aloud in one variant. A single letter counts
as one word. These are the application's own numbers, **not** official DepEd or
MATATAG limits.

| Activity type | Grade | Easy | Medium | Hard |
|---|---|---|---|---|
| `word_reading`, `sight_word_reading`, `phonics_reading` | 1 | 4-5 | 6-7 | 8-10 |
| | 2 | 6-8 | 9-12 | 13-16 |
| | 3 | 8-10 | 11-14 | 15-20 |
| `sentence_reading` | 1 | 10-12 | 13-16 | 17-20 |
| | 2 | 8-14 | 15-24 | 25-36 |
| | 3 | 12-20 | 21-34 | 35-50 |
| `passage_reading` | 1 | 20-30 | 31-45 | 46-65 |
| | 2 | 30-45 | 46-70 | 71-100 |
| | 3 | 40-60 | 61-90 | 91-130 |
| `timed_reading`, `repeated_reading` | 1 | 30-45 | 46-65 | 66-90 |
| | 2 | 45-65 | 66-95 | 96-130 |
| | 3 | 60-85 | 86-120 | 121-160 |
| `reading_comprehension` | 1 | 25-35 | 36-50 | 51-70 |
| | 2 | 35-50 | 51-75 | 76-105 |
| | 3 | 45-65 | 66-95 | 96-135 |

### How strict the limits are

- **Strict:** the three word list types (all grades) and Grade 1 `sentence_reading`.
- **Flexible:** everything else is accepted from 65% of the minimum to 140% of
  the maximum.

## Word rules

### Grade 1 word lists (checked by code)

Applies to `word_reading`, `sight_word_reading` and `phonics_reading`.

| Level | Rule |
|---|---|
| Easy | Each variant is **either** all single letters **or** all 3-letter CVC words |
| Medium | 3-letter CVC words only |
| Hard | 3-letter CVC words only |

- An item cannot repeat inside one variant.
- CVC means consonant, vowel, consonant. Words ending in `h`, `r`, `w` or `y` are rejected.
- `was`, `son`, `won`, `ton` and `put` are rejected because they do not sound as spelled.
- Common words such as `the` and `my` are rejected, **including in `sight_word_reading`**.
- The code checks spelling shape only. It cannot tell if a word is real, so the teacher must review.

### Grade 1 sentences

- Each sentence has **at most 5 words** (checked by code).
- Words: 3-letter CVC words plus `a, the, is, on, in, I, my, can, has, and, to, see`
  (asked in the prompt, **not** checked by code).

### Grades 2 and 3 (prompt only, not checked by code)

Applies to every activity type except `sight_word_reading`.

| Grade | Easy | Medium | Hard |
|---|---|---|---|
| 2 | CVC and common sight words | Adds CVCe, CVVC | Adds CVCC, CCVC |
| 3 | Mostly one syllable, including CVCC, CCVC | Adds two-syllable VCV | Adds two-syllable VCCV |

## Response

```json
{
  "generation_id": "uuid",
  "bundle_title": "Grade 1 Foundational Reading — Word Reading",
  "grade": 1,
  "competency": "foundational_reading",
  "competency_label": "Foundational Reading",
  "activity_type": "word_reading",
  "variants_per_level": 1,
  "total_activities": 3,
  "levels": {
    "easy": [
      {
        "difficulty": "easy",
        "variant_number": 1,
        "variant_label": "A",
        "title": "Animal Words",
        "instructions": "Read each word out loud.",
        "display_text": "cat dog pig hen",
        "reference_text": "cat dog pig hen",
        "word_count": 4,
        "target_skills": ["decoding CVC words"],
        "reading_features": ["short vowels"],
        "follow_up_questions": [],
        "speech_ready": true
      }
    ],
    "medium": ["same shape as easy"],
    "hard": ["same shape as easy"]
  },
  "matatag_alignment": {
    "curriculum": "MATATAG K to 10 Curriculum",
    "grade": 1,
    "grouped_competency": "foundational_reading",
    "grouped_competency_label": "Foundational Reading",
    "official_record_codes": ["..."],
    "official_quarters": [1, 2, 3, 4],
    "source_titles": ["..."],
    "note": "Grade 1 language note"
  },
  "difficulty_policy_note": "...",
  "speech_integration_note": "..."
}
```

- `display_text` is what the child sees. `reference_text` is the same text with
  spaces collapsed, and is what the speech service compares against.
- `follow_up_questions` has 2-3 items for `reading_comprehension` and is empty
  for every other type. Each item has `question`, `choices` (2-4), `answer`
  (exactly one of the choices) and `explanation`.
- The example values are for illustration.

## How a bundle is generated

1. Levels are written in order: Easy, Medium, Hard.
2. Each level is checked. A failed level is rewritten with the errors, up to **3 attempts**.
3. A harder level cannot be shorter on average than the level before it.
4. Texts cannot repeat within one request. Past requests are not checked.
5. If any level fails, **no bundle is returned**.

## Errors

| Status | Meaning |
|---|---|
| `401` | Missing or wrong `X-App-Key` |
| `422` | Invalid field, extra field, or activity type not in the category |
| `502` | Gemini request failed, or a level failed all attempts |
| `503` | `APP_API_KEY` or `GEMINI_API_KEY` is not set |

For `502`, `detail` includes `message` and `failed_level`. A failed check also
includes `validation_errors`. A Gemini API error includes `gemini_code`,
`gemini_status` and `gemini_message`.

## Other routes

| Route | Key needed | Purpose |
|---|---|---|
| `GET /health` | No | Status, version, model |
| `GET /metadata` | No | Allowed grades, categories, types, limits |
| `GET /competencies?grade=2` | No | Categories and their activity types |
| `GET /competencies/{grade}/{key}` | No | One category |
| `GET /matatag/alignment?grade=2&competency=reading_fluency` | No | MATATAG records behind a category |
| `GET /matatag/competencies` | No | All MATATAG records, with filters |
| `GET /gemini/diagnostic` | Yes | Test the Gemini connection |
| `GET /docs` | No | Interactive API page |

## Aligning the backend (Laravel)

| Backend file | Must match |
|---|---|
| `config/activity_levels.php` → `bands` | The **Length limits** table |
| `config/activity_competencies.php` | The **Categories and activity types** table |
| `app/Jobs/GenerateActivitiesJob.php` → payload | The **Request** table |
| `app/Services/ActivityAiClient.php` | The route, `X-App-Key` header and **Errors** |

### Change needed for the new Grade 1 limits

In `config/activity_levels.php`, replace the Grade 1 line inside `$word`:

```php
    1 => ['easy' => [4, 5], 'medium' => [6, 7], 'hard' => [8, 10]],
```

Then replace the Grade 1 line under `'sentence_reading'`:

```php
            1 => ['easy' => [10, 12], 'medium' => [13, 16], 'hard' => [17, 20]],
```

### Things to know

- The backend sends one `variants_per_level`: the **highest** count the teacher
  asked for. It then keeps only what was asked per level.
- Generated single letters use a word list type, not `phonics`. The backend's
  letter correction (`app/Support/LetterNames.php`) currently covers `phonics`
  only, so these letters may be scored unfairly until it is updated.

Backend `.env`:

```env
ACTIVITY_AI_URL=https://YOUR-SERVICE.onrender.com
ACTIVITY_AI_KEY=the_same_value_as_APP_API_KEY
```

## Setup

### Environment variables

| Name | Required | Default |
|---|---|---|
| `GEMINI_API_KEY` | Yes | none |
| `APP_API_KEY` | Yes | none |
| `GEMINI_MODEL` | No | `gemini-3.5-flash-lite` in `main.py`. `render.yaml` and `.env.example` set `gemini-2.5-flash-lite` |
| `ALLOWED_ORIGINS` | No | Local addresses |
| `GEMINI_GENERATION_ATTEMPTS` | No | `3` |
| `GEMINI_LEVEL_MAX_OUTPUT_TOKENS` | No | `16384` |
| `LOG_LEVEL` | No | `INFO` |

### Run locally

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

`main.py` reads the variables from the environment, so set them in your terminal first.

### Deploy to Render

- Build command: `pip install -r requirements.txt`
- Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
- Health check: `/health`

## Curriculum note

Grade 1 MATATAG Reading and Literacy is written for the learner's first language.
English output for Grade 1 is an **adaptation**, not an official MATATAG English
Grade 1 competency. Grades 2 and 3 use MATATAG English records. The DepEd
curriculum guides remain the authoritative source.

## Security and privacy

- Keep `GEMINI_API_KEY` and `APP_API_KEY` on servers only, never in the web or phone app.
- Never commit real keys. Replace any key that was shared in a chat or repository.
- Do not put student names or other personal data in `topic` or `teacher_notes`.