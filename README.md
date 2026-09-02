# 🔥 Arrosticini Utility Optimizer
### *Economic Gastronomy — Abruzzo Edition*

[![Live Demo](https://img.shields.io/badge/🌍%20Live%20Demo-arrosticini--optimizer.onrender.com-ff6b35?style=for-the-badge)](https://arrosticini-optimizer.onrender.com)
[![Python](https://img.shields.io/badge/Python-Flask-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://flask.palletsprojects.com/)
[![JavaScript](https://img.shields.io/badge/Frontend-Chart.js-F0DB4F?style=for-the-badge&logo=javascript&logoColor=black)](https://www.chartjs.org/)
[![Deploy](https://img.shields.io/badge/Deploy-Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://render.com)

---



> **"La gatte prescialóre fa li gattine cicàte."**
> *"The hasty cat makes blind kittens."* — Ancient Abruzzese wisdom on the importance of patience at the furnacèlle.


---

## 🐑 What is this?

A fully interactive **microeconomic utility optimizer** that treats the preparation of [Arrosticini](https://en.wikipedia.org/wiki/Arrosticini) — the legendary sheep skewers from **Abruzzo, Italy** — as a rigorous mathematical optimization problem.

Slide the controls, watch the utility score update in real-time, and discover whether your cooking choices are **Pareto-optimal** or a **Catastrophic Culinary Failure**.

Built with love, econometric rigor, and a deep respect for the *furnacèlle* (the traditional skewer grill).

---

## ✨ Features

- 🎛️ **Interactive sliders** for Temperature, Time, and Number of Turns
- 📋 **Dropdown menus** for Arrosticini type and salting timing
- 📐 **Real-time utility calculation** powered by a Python Flask backend
- 📊 **3 live Chart.js curves** showing utility over each variable
- 🏆 **4 visual result tiers** with animations and Abruzzese commentary
- 📤 **Share button** — encode your perfect recipe in a URL
- 📱 **Fully responsive** — works on mobile, tablet, and desktop
- 🌍 **Italian UI** with authentic Abruzzese dialect expressions

---

## 📐 The Math

The core economic utility function:

$$U(T, t, N, S, M) = S \cdot \max\left(0,\ M - 0.1(T-200)^2 - 2(t-8)^2 - 15(N-1)^2\right)$$

| Parameter | Meaning | Optimal Value |
|-----------|---------|---------------|
| `T` | Cooking Temperature (°C) | **200°C** |
| `t` | Time on the grill (min) | **8 min** |
| `N` | Number of turns | **1** |
| `M` | Quality multiplier (by type) | 100 / 120 / **150** |
| `S` | Salting scaling factor | **1.0** / 0.8 / 0.4 |

### Arrosticini Types

| Type | M value |
|------|---------|
| Classic (pecora pura) | 100 |
| Medium (miste) | 120 |
| Artisanal (scelte a mano) | **150** |

### Salting Timing

| When | S value | Notes |
|------|---------|-------|
| Before cooking | **1.0** | Comme Dio cummanne ✅ |
| During cooking | 0.8 | Già stai sbaglianno ⚠️ |
| After cooking | 0.4 | Mannaggia a te ❌ |

---

## 🏆 Utility Tiers

| Score | Verdict | Comment |
|-------|---------|---------|
| **> 120** | 🥩✨ Leggendarie | Mannaggia la Madonna, so' perfette! |
| **50 – 119** | 🍢😋 Zona Bbona | Bbòne, ma nun è che sei Escoffier |
| **1 – 49** | 🍡😢 Zona de Miseria | Gesù bbello, che roba |
| **= 0** | 🔥💀🔥 DISASTRO CULINARIO TOTALE | MANNAGGIA A MAMMETA E A CHI T'HA FATTO! |

---

## 🚀 Run Locally

### Requirements
- Python 3.10+
- `uv` (recommended) or `pip`

### With `uv` (fastest)
```bash
git clone https://github.com/valerio6802difederico-jpg/arrosticini-optimizer.git
cd arrosticini-optimizer
uv run --with flask python app.py
```

### With `pip`
```bash
git clone https://github.com/valerio6802difederico-jpg/arrosticini-optimizer.git
cd arrosticini-optimizer
pip install -r requirements.txt
python app.py
```

Then open **http://127.0.0.1:5000** in your browser.

---

## 🗂️ Project Structure

```
arrosticini-optimizer/
│
├── app.py                  # Flask backend — utility engine
├── requirements.txt        # Python dependencies
├── Procfile                # Render deployment config
│
├── templates/
│   └── index.html          # Main UI (Italian + Abruzzese dialect)
│
└── static/
    ├── style.css           # Dark glassmorphism design, fully responsive
    └── app.js              # Chart.js engine, real-time updates, share link
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | Python · Flask · Gunicorn |
| **Frontend** | Vanilla JS · Chart.js v4 |
| **Styling** | CSS3 · Glassmorphism · CSS Grid |
| **Fonts** | Inter · Space Grotesk (Google Fonts) |
| **Deploy** | Render (free tier) |
| **Version Control** | Git · GitHub |

---

## 📡 API

```
POST /api/calculate
Content-Type: application/json
```

**Request:**
```json
{
  "temperature": 200,
  "time": 8,
  "turns": 1,
  "type": "Artisanal",
  "salting": "Before Cooking"
}
```

**Response:**
```json
{
  "utility": 150.0,
  "M": 150,
  "S": 1.0,
  "curves": {
    "temperature": { "labels": [...], "values": [...] },
    "time":        { "labels": [...], "values": [...] },
    "turns":       { "labels": [...], "values": [...] }
  }
}
```

---

## 🌍 Live Demo

👉 **[https://arrosticini-optimizer.onrender.com](https://arrosticini-optimizer.onrender.com)**

> *Note: hosted on Render free tier — may take ~30 seconds to wake up on first visit.*

---

## 👨‍💻 Author

**Valerio Di Federico**
From Abruzzo 🐑 — where arrosticini are not just food, they are a way of life.

---

## 📜 License

MIT — do whatever you want, just don't salt them after cooking.
