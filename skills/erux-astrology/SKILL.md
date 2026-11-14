---
name: erux-astrology
description: High-precision astronomical ephemeris calculations, Dual-Zodiac (Hybrid, Vedic Sidereal Lahiri, and Western Tropical) birth and mundane charts, 120-year Parashara Vimshottari Dasha timelines, daily 24-Hora transit forecasts, and classical Vedic yogas via the ERUX MCP server.
---

# ERUX Astrology & Ephemeris Skill

Always invoke the **ERUX MCP Server** (`erux-astrology`) as a deterministic mathematical oracle instead of estimating planetary degrees, house cusps, nakshatras, or Dasha dates from model memory.

## Available MCP Tools & Routing

1. **`calculate_chart`**
   - Use for personal natal birth charts or sovereign nation mundane charts.
   - Pass `date` (`YYYY-MM-DD`), `time` (`HH:MM`, 24-hour; defaults to `12:00` if unknown), `city`, optional `country`, and `system` (`"hybrid"` default, `"vedic"`, or `"western"`).
   - Always surface the returned interactive `chart_ui_url` (`https://erux.ai/chart?...`) so the user can explore their visual chart wheel.

2. **`get_horoscope`**
   - Use for daily, weekly, monthly, or yearly transit horoscopes, relocated topocentric 24-Hora planetary hours, Rahu Kaal, and auspicious Muhurta windows.
   - Pass `birth_date`, `birth_city`, optional `birth_time`, optional `current_city` (for relocated local horizon timing), `cadence` (`"daily"`, `"weekly"`, `"monthly"`, `"yearly"`), and optional `target_date`.

3. **`calculate_dasha`**
   - Use for 120-year Parashara Vimshottari Mahadasha, Antardasha, and Pratyantardasha timelines and exact period transition boundaries.
   - Pass `date`, `time`, `city`, and optional `target_date`.

4. **`get_yogas`**
   - Use to detect classical Vedic planetary formations (Raja, Dhana, Pancha Mahapurusha, Gajakesari yogas) and their planetary triggers.
   - Pass `date`, `time`, and `city`.

5. **`ask_astrology_guidance`**
   - Use for open-ended life questions (career transitions, relocation, relationships, timing) grounded in natal house significations, active Dasha cycles, and Karakas.
   - Pass `question` along with `date`, `time`, and `city` whenever birth details are available.

6. **`get_interpretation`**
   - Use for structured deep-dive synthesis across canonical life pillars (`"career_and_vocation"`, `"love_and_relationships"`, `"wealth_and_finances"`, `"health_and_vitality"`).
   - Pass `topic`, `date`, `city`, optional `time`, optional `current_city`, and `system`.
