# Legal Ops Spreadsheets: Permit Compliance Diagnostic and Client Prospecting Log

**Two working tools from my practice, built in plain Excel: a 48-requirement compliance diagnostic that turns evidence into a traffic light and a step-by-step regularization plan, and a prospecting log with data-protection safeguards built in.**

*Herramientas de operación legal en Excel. Resumen en español al final.*

## 1. Permit compliance diagnostic for restaurants and bars

[`Diagnostico_Permisos_Restaurantes_Bares.xlsx`](Diagnostico_Permisos_Restaurantes_Bares.xlsx) (blank) · [`Diagnostico_Permisos_EJEMPLO_Bar_Ficticio.xlsx`](Diagnostico_Permisos_EJEMPLO_Bar_Ficticio.xlsx) (filled, fictitious bar)

**Problem.** A bar or restaurant in El Salvador answers to around ten authorities (tax, commercial registry, health, municipality, labor, social security, fire safety, consumer protection, tobacco). Owners rarely know which permits apply, which have expired, and in what order to fix them.

**How it works**

| Sheet | What it does |
| --- | --- |
| Ficha | One page of facts about the business (legal form, alcohol, live music, number of workers, diagnosis date). These facts switch requirements on or off. |
| Checklist | 48 requirements across 10 fronts. Each row has the authority, the evidence the lawyer must see, an applicability rule, a manual override, status, expiry date, risk, legal basis and whether that basis was verified against the text in force. |
| Resumen | Traffic light per front and overall result, counted only from the checklist. |
| Hoja de ruta | Regularization plan ordered by phase and dependency (for example, the alcohol license depends on land use, distance to schools and the operating license). |

**Rules encoded in formulas**

- *Applicability:* conditions such as `JURIDICA`, `ALCOHOL`, `MUSICA`, `T10` (10+ workers) read the Ficha; the lawyer can override any rule, and the override wins.
- *Traffic light:* green = complies and expires in more than 30 days; yellow = in process or expires within 30 days; red = missing or expired; pending = applies but not yet reviewed.
- *Priority:* 1 = red with high risk; 2 = red with medium or low risk; 3 = yellow.
- *Days to expiry* are counted from the diagnosis date, not today, so the result is fixed and verifiable.

**Example result** (fictitious bar, 12 workers, alcohol and live music): 41 requirements apply, 21 green, 5 yellow, 9 red, 6 pending; overall result *IMMEDIATE RISK* with 3 priority-1 items. Recalculated with no formula errors.

## 2. Prospecting log for health professionals

[`Registro_Prospeccion.xlsx`](Registro_Prospeccion.xlsx)

A 300-row log to track outreach to clinics and practitioners for a data-protection advisory service, with a dashboard by stage and a sheet of professional associations as outreach channels.

**Data protection by design**

- *Data source* and *basis for contacting* are required columns: each contact must come from data the professional published for business purposes.
- An *asked not to be contacted* column works as the objection register; the dashboard counts it so nobody on it is contacted again.
- The only sample row is fictitious (`contacto@ejemplo.com`).

## Why it matters for legal engineering

Both tools turn legal judgment into rules that run: applicability conditions, risk-weighted priorities, dependencies between procedures, and privacy obligations enforced by structure instead of memory. They are the spreadsheet version of what a legal engineer later builds into software.

## Disclaimer

Requirements and legal bases reflect the law as reviewed in September 2026 and must be checked against the law in force for each case. Example data is fictitious. Not legal advice.

## Resumen en español

Dos herramientas de mi práctica: un diagnóstico de 48 requisitos para restaurantes y bares que, con la evidencia revisada, calcula un semáforo por frente y una hoja de ruta ordenada por dependencias; y un registro de prospección con las salvaguardas de protección de datos incorporadas (fuente del dato, base para contactar y registro de oposición). Incluye un ejemplo lleno con un bar ficticio.

---
Roberto Calderón · Abogado de la República de El Salvador
