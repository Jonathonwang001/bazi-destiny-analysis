---
name: bazi-destiny-analysis
description: Comprehensive Chinese BaZi (Eight Characters / Four Pillars of Destiny) fortune analysis based on Qiongtong Baojian (穷通宝鉴/造化元钥) theory. Use when users request BaZi reading, destiny analysis, fortune telling, marriage compatibility (合婚), career/wealth/children predictions, or any Chinese metaphysics consultation involving birth date and time.
---

# BaZi Destiny Analysis (八字命理分析)

Professional BaZi analysis workflow based on Qiongtong Baojian (穷通宝鉴) and traditional Chinese metaphysics.

## Core Workflow

BaZi analysis involves these steps:

1. **Collect birth info** → Extract or confirm: gender, lunar/solar date, birth hour (时辰)
2. **Chart the Four Pillars** → Map year/month/day/hour pillars with stems, branches, hidden stems, ten gods
3. **Determine strength** → Assess day master strength (身强/身弱) using quantitative scoring
4. **Identify pattern & useful gods** → Apply Qiongtong Baojian month-by-month rules for the day master
5. **Analyze ten gods** → Map all ten god relationships and their implications
6. **Chart major luck cycles & annual luck** → List 大运 and 流年 with ten gods for each period
7. **Conduct special topic analysis** → Address specific questions (career, wealth, marriage, children, travel, etc.)
8. **Combine with macro environment** → Factor in economic/geopolitical trends when relevant
9. **Deliver report** → Write comprehensive report using the template

## Step 1: Collect Birth Info

Required information:
- Gender (乾造=male, 坤造=female)
- Birth date: lunar calendar (农历) AND solar calendar (阳历)
- Birth hour (时辰): the two-hour period

If user provides a chart image, extract: four pillars (天干地支), hidden stems (藏干), ten gods (十神), star movements (星运), and special stars (神煞).

**Time uncertainty**: If birth hour is uncertain, analyze the most likely time AND adjacent time periods. Different hours can significantly change the pattern — especially the hour pillar's ten god and hidden stems.

## Step 2: Chart the Four Pillars

For each pillar (year, month, day, hour), determine:

| Item | Content |
|------|---------|
| Heavenly Stem (天干) | One of 甲乙丙丁戊己庚辛壬癸 |
| Earthly Branch (地支) | One of 子丑寅卯辰巳午未申酉戌亥 |
| Hidden Stems (藏干) | 1-3 stems hidden within the branch |
| Ten God (十神) | Relationship to day master |

## Step 3: Determine Day Master Strength

Use quantitative scoring. Read `references/qiongtong_baojian.md` → "身强身弱判断法" section for the scoring table.

Key rules:
- **Supporting factors (+)**: Monthly decree (得令), Seal stars (印星), Companion stars (比劫)
- **Draining factors (-)**: Officer/Kill stars (官杀), Food/Injury stars (食伤), Wealth stars (财星)
- **Special**: Dry earth (燥土) in summer months has reduced metal-generating power

## Step 4: Identify Pattern & Useful Gods

Read `references/qiongtong_baojian.md` → find the day master's element + birth month section.

Apply the Qiongtong Baojian rules:
1. Identify primary useful god (用神) based on month
2. Identify secondary useful god
3. Check if useful gods are transparent (透出) in stems or hidden (藏支) in branches
4. Assess damage: Are useful gods harmed by clashing, combining, or conflicting elements?
5. Determine pattern grade (上等/中上/中等/中下/下等)

**Critical**: Transparent (透干) vs hidden (藏支) makes a huge difference in pattern quality.

## Step 5: Analyze Ten Gods

Map all ten god relationships:

| Ten God | Meaning |
|---------|---------|
| 比肩/劫财 | Companions, competition, help |
| 食神/伤官 | Talent, expression, children (female) |
| 偏财/正财 | Wealth, father, spouse (male) |
| 七杀/正官 | Authority, pressure, spouse (female) |
| 偏印/正印 | Learning, mother, noble helpers |

Analyze: Which ten gods are strongest/weakest? What does the distribution imply for personality, career, relationships?

## Step 6: Chart Major Luck Cycles & Annual Luck

Read `references/dayun_liunian.md` for the framework.

For each decade of major luck (大运) and key years (流年):
1. Determine the ten god of the luck cycle
2. Assess interaction with the natal chart
3. Rate each period (★ to ★★★★★)
4. Create a detailed table with years, stems/branches, ten gods, and key events

## Step 7: Special Topic Analysis

Read `references/special_topics.md` for the relevant section based on user questions.

Common topics:
- **Career & exams**: Check officer/seal stars, Wenchangxing (文昌星)
- **Wealth**: Check wealth stars, food/injury generating wealth
- **Marriage/compatibility**: Check spouse palace, spouse star, combine charts
- **Children**: Check children star, children palace, fertile years
- **Travel/relocation**: Check Yima (驿马), direction five-element compatibility
- **Investment five-elements**: Match investment sectors to beneficial five-elements based on strength

### Marriage Compatibility (合婚)

When analyzing two charts together:
1. Analyze each chart independently first
2. Check stem combinations (天干合) and branch combinations (地支合)
3. Assess if one partner's useful gods appear in the other's chart
4. Evaluate mutual benefit or conflict
5. Provide combined luck cycle analysis

### Investment Five-Element Strategy

**Key principle**: 身弱不担财 (weak day master cannot bear wealth)

| Day Master Strength | Strategy |
|---------------------|----------|
| Weak (身弱) | Invest in Seal (印星) and Companion (比劫) elements first |
| Strong (身强) | Can invest in Wealth (财星) elements directly |
| Transitioning | Adjust allocation as luck cycles change strength |

## Step 8: Combine with Macro Environment

When users ask about timing-sensitive decisions (job search, property sale, relocation, exams):
1. Research current economic and geopolitical conditions
2. Assess alignment between personal luck and macro trends
3. If aligned → amplified effect; if opposed → diminished effect
4. Provide practical, actionable timing recommendations

## Step 9: Deliver Report

Use `templates/report_template.md` as the structural guide. The report should include:
- Four Pillars chart with all details
- Strength analysis with scoring
- Pattern and useful god assessment
- Ten god analysis
- Major luck and annual luck tables
- Answers to all specific questions
- Actionable recommendations

## Key Principles

1. **Honesty over flattery**: Give truthful assessments even if unfavorable. Provide constructive advice.
2. **Quantify when possible**: Use scoring, percentages, and star ratings for clarity.
3. **Theory + practice**: Always cite Qiongtong Baojian rules, then apply to the specific chart.
4. **Multiple perspectives**: Consider different time periods if birth hour is uncertain.
5. **Macro awareness**: Individual destiny operates within larger trends — acknowledge this.
6. **Actionable advice**: Every analysis should end with concrete, practical recommendations.

## Reference Files

- **Qiongtong Baojian theory**: Read `references/qiongtong_baojian.md` for month-by-month useful god tables, ten god definitions, strength scoring, and pattern grading
- **Special topics**: Read `references/special_topics.md` for marriage compatibility, children, career, travel, investment five-elements analysis methods
- **Luck cycles**: Read `references/dayun_liunian.md` for major luck calculation rules, annual stem/branch tables (2024-2050), and macro environment integration methods
- **Report template**: Use `templates/report_template.md` as structural guide for final deliverable
