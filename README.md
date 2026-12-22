<div align="center">

<img src="docs/images/banner.svg" alt="My Food" width="100%">

# My Food

## ***"Type a meal. Get a health score and advice."***

**A small food and health assistant that adapts its advice to your health focus.**<br>
Five agents in plain Python, 56 foods built in, and no external APIs.

![Python: 3.11](https://img.shields.io/badge/Python-3.11-3776ab?logo=python&logoColor=white)
![Flask: 3.0](https://img.shields.io/badge/Flask-3.0-000000?logo=flask&logoColor=white)
![foods: 56 built in](https://img.shields.io/badge/foods-56%20built%20in-2ea44f)
![external APIs: none](https://img.shields.io/badge/external%20APIs-none-1f6feb)
![ready for: Google Cloud Run](https://img.shields.io/badge/ready%20for-Google%20Cloud%20Run-4285f4?logo=googlecloud&logoColor=white)

**[See it](#see-it)** · **[How it works](#how-it-works)** · **[Run it yourself](#run-it-yourself)**

<table>
  <tr>
    <td align="center" width="25%"><h3>🍌 Type it</h3><sub>Everyday names, including Indian dishes</sub></td>
    <td align="center" width="25%"><h3>🎯 Personal</h3><sub>General, weight loss, diabetes or high BP</sub></td>
    <td align="center" width="25%"><h3>🚦 Clear</h3><sub>A score out of 10 with green, yellow or red</sub></td>
    <td align="center" width="25%"><h3>📈 Track</h3><sub>Daily totals and a 7-day view</sub></td>
  </tr>
</table>

> **Deliberately simple:** no accounts, no API keys and no model downloads. Every score comes from rules you can read.

</div>

---

## Contents

[The problem](#the-problem) · [See it](#see-it) · [How it works](#how-it-works) · [Run it yourself](#run-it-yourself) · [Tests](#tests) · [Repository map](#repository-map) · [Good to know](#good-to-know) · [Background](#background) · [Tech stack](#tech-stack) · [Licence](#licence)

## The problem

> [!NOTE]
> Nutrition apps are often complicated, need the internet, or give everyone the same advice. Someone managing diabetes needs a different answer from
> someone who is not.

## See it

<table>
  <tr>
    <td width="50%"><a href="docs/images/dashboard.jpg"><img src="docs/images/dashboard.jpg" alt="Dashboard with a banana scoring 8.5 and daily totals"></a><br><sub><b>Dashboard.</b> Score, warnings, advice and today's totals.</sub></td>
    <td width="50%"><a href="docs/images/landing.jpg"><img src="docs/images/landing.jpg" alt="Landing page"></a><br><sub><b>Landing page.</b> One button to start.</sub></td>
  </tr>
</table>

## How it works

```mermaid
flowchart LR
    U([Food + portion]) --> A1[1 · Input<br/>cleans the name]
    A1 --> A2[2 · Nutrition<br/>looks it up]
    A2 --> A3[3 · Analysis<br/>compares with targets]
    A3 --> A4[4 · Recommendation<br/>writes the advice]
    A4 --> R([Score, warnings, tips])
    A2 -->|when logged| A5[5 · Tracking<br/>updates the day]
```

| Agent | Job |
|---|---|
| **1 · Input** | Cleans text and maps 133 names to known foods, so *dahi*, *curd* and *yogurt* are the same |
| **2 · Nutrition** | Calories, protein, carbs, fats, fibre and sugar, scaled by portion |
| **3 · Analysis** | Checks the food and your day so far against your targets |
| **4 · Recommendation** | Warnings, positives, suggestions, tips and swaps |
| **5 · Tracking** | Keeps the daily summary |

The agents are rule-based Python classes. No machine-learning model is involved.

### Two buttons

| Button | Use it when | Saves? |
|---|---|:---:|
| **Pre-check** | You are thinking about eating it | No |
| **Log item** | You have eaten it | Yes |

<details>
<summary><b>Daily targets for each health focus</b></summary>

| | General | Weight loss | Diabetes | High BP |
|---|---|---|---|---|
| Calories | 1800 to 2200 | 1200 to 1600 | 1600 to 2000 | 1800 to 2000 |
| Protein (g) | 50 to 150 | 60 to 120 | 50 to 120 | 50 to 120 |
| Carbs (g) | 225 to 325 | 100 to 180 | 130 to 195 | 225 to 300 |
| Fats (g) | 44 to 78 | 30 to 55 | 44 to 70 | 30 to 55 |
| Sugar (g, at most) | 50 | 25 | 25 | 36 |
| Fibre (g) | 25 to 38 | 25 to 38 | 30 to 45 | 30 to 40 |

These are the values in `agents/analysis_agent.py`. They have not been reviewed by a dietitian.

</details>

> [!CAUTION]
> General information only, not medical advice. If you manage a health condition, follow your doctor or dietitian.

## Run it yourself

```bash
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Open **http://localhost:5001**. Set `PORT` to use another port.

**Docker**

```bash
docker build -t my-food .
docker run -p 8080:8080 my-food
```

**Google Cloud Run**

```bash
gcloud run deploy my-food --source . --region asia-south1 --allow-unauthenticated --port 8080 --memory 256Mi
```

Set `SECRET_KEY` as an environment variable for any public deployment.

> [!TIP]
> Type the food name and use the **portion box** for the amount. Text such as *“2 bowls of rice”* is not recognised, because digits are kept in the name.

<details>
<summary><b>API</b></summary>

| Method | Endpoint | What it does |
|---|---|---|
| GET | `/` | Landing page |
| GET | `/dashboard` | The app |
| POST | `/api/analyze` | Check a food without saving |
| POST | `/api/log` | Save a food and get advice |
| POST | `/api/set_condition` | `general`, `weight_loss`, `diabetes` or `high_bp` |
| GET | `/api/daily_summary` | Today's totals and score |
| GET | `/api/weekly_summary` | Last 7 days |
| POST | `/api/clear_today` | Clear today |
| GET | `/health` | Health check |

</details>

## Tests

`test_api.py` calls every API step on a running server and prints the results for you to read. It expects port 5000:

```bash
PORT=5000 python app.py           # first terminal
python test_api.py                # second terminal
```

Results on 22 Dec 2026:

| Check | Score |
|---|---|
| Banana, weight loss | 8.5, Excellent |
| Pizza ×2, diabetes | 1.0, Poor, red |
| Salad, general | 9.0, Excellent, green |
| Unknown food | 404 with suggestions |

## Repository map

| Path | What is in it |
|---|---|
| `app.py` | Flask app and API |
| `agents/` | The five agents |
| `templates/`, `static/` | Pages, styles and script |
| `test_api.py` | API walk-through |
| `Dockerfile` | Container for Cloud Run |

## Good to know

| Piece | Status |
|---|---|
| Storage | **In memory.** Logs are lost on restart |
| Users | One shared log for everybody; only the health focus is per browser |
| Docker | Runs two workers, each with its own memory, so totals can differ between requests. Use `--workers 1` for a demo |
| Food values | Approximate, per typical serving |

## Background

Built in the Google Antigravity IDE for a **Food & Health** challenge.

## Tech stack

Python · Flask · Gunicorn · HTML, CSS and JavaScript · Docker · Google Cloud Run

## Licence

No licence file is included yet, so default copyright applies.
