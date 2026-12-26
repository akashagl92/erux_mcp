---
name: erux-astrology
description: High-precision astronomical ephemeris calculations, Dual-Zodiac (Hybrid, Vedic Sidereal Lahiri, and Western Tropical) birth and mundane charts, dual-zodiac synastry, Sidereal vs. Tropical diffs, 120-year Parashara Vimshottari Dasha timelines, daily 24-Hora transit forecasts, and classical Vedic yogas via the ERUX MCP server.
---

# ERUX Astrology & Ephemeris Skill

Always invoke the **ERUX MCP Server** (`erux-astrology`) as a deterministic mathematical oracle instead of estimating planetary degrees, house cusps, nakshatras, synastry aspects, or Dasha dates from model memory.

## Available MCP Tools & Routing

1. **`calculate_chart`**
   - Use for personal natal birth charts or sovereign nation mundane charts.
   - Pass `date` (`YYYY-MM-DD`), `time` (`HH:MM`, 24-hour; defaults to `12:00` if unknown), `city`, optional `country`, and `system` (`"hybrid"` default, `"vedic"`, or `"western"`).
   - Returns `chart_data.key_natal_aspects` with `priority_rank` (1..8), Pareto-pruned `interpretation_insights.ranked_discovery_anchors` (top 6, Tier A/B/C only, Tier D excluded, IP-shielded), and URL-first `chart_image_url` / `image_markdown` by default (`include_image=false`); pass `include_image=true` only when inline base64 PNG bytes are explicitly required.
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
   - When birth details are supplied, also returns Pareto-pruned `ranked_discovery_anchors` (top 6, Tier A/B/C only, Tier D excluded, IP-shielded) aligned to the requested topic.

7. **`calculate_synastry`**
   - Use for deterministic dual-zodiac Tropical + Sidereal cross-aspects, Whole-Sign house overlays, Bidirectional Tara Bala, calibrated multi-bond scores across 6 relationship categories (`"romantic"`, `"cofounder"`, `"parent_child"`, `"sibling"`, `"family_inlaw"`, `"friendship"`, plus neutral non-marital default), and optional romantic 36-Guna Ashtakoota & Manglik audit.
   - Pass `person_a_date`, `person_a_city`, `person_b_date`, `person_b_city`, optional `person_a_time` / `person_b_time` (default `"12:00"`), optional `system` (`"hybrid"`, `"vedic"`, `"western"`), optional `relationship_category`, and optional `include_dashas` (default `true`).

8. **`compare_zodiac_systems`**
   - Use for exact birth-epoch Lahiri Chitrapaksha Tropical (Western) vs. Sidereal (Vedic) precession sign-shift comparison across all 13 planetary placements, Big Three shift flags, and Moon Nakshatra/Pada.
   - Pass `date`, `city`, optional `time` (default `"12:00"`), and optional `country`.

## Epistemic Provenance & Birth-Time Transparency
- **Deterministic, Normalized & Research-Grounded**: All 8 tools return deterministic astronomical calculations (zero server-side LLM inference), normalize common ISO/human dates, 12-hour/unknown times, and comma-separated locations, and enrich outputs with `ResearchEvidenceStore` Tier A/B/C provenance (Tier D and negative controls strictly excluded; zero raw internal scores exposed; dyadic synastry scores transparently tagged `Tier C` / `prior_retained`).
- **Birth-Time Confirmation & Rectification Link**: Whenever a personal tool defaults to `12:00` (Solar Noon) because birth time is unknown, explicitly disclose `birth_time_confirmation.precision_compromises` (Ascendant/house cusps shifting ~1 sign/2h, Moon Nakshatra/Ashtakoota/Tara Bala/Dasha boundaries shifting ~0.55°/hr, and D9/D10/D12 Vargas), invite the user to share exact birth time(s) if known, and include `birth_time_confirmation.rectification_url` (`https://erux.ai/birth-time-rectification`).
