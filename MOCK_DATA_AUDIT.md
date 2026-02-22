# Mock Data Audit – Impact Analyzer UI

## 1. Mock Data Locations

| File | Location | Data Type |
|------|----------|-----------|
| `App.tsx` | PR list table | Fetched from API (analyses list) |
| `Dashboard.tsx` | `riskData`, `weeklyActivityData`, `recentPRs` | Static arrays – **replaced by GET /api/dashboard** |
| `Dashboard.tsx` | Stat cards (4) | Hardcoded "1,284", "42", "3", "87.5%" – **from dashboard API** |
| `Dashboard.tsx` | Risk center "1,284" | **from dashboard API totalPRsLabel** |
| `Analytics.tsx` | Charts + stat cards | Static – left as-is (no backend requirement) |
| `PRDetail.tsx` | Full page content | **replaced by GET /api/analyses/:id** |
| `PRDetail.tsx` | Recommended tests array | **from analysis detail API** |
| `Settings.tsx` | Team members table | Static – left as-is |
| `Shell.tsx` | User name, repo | From auth user / static |

## 2. UI Expected Data Structures

- **PR list item:** `id`, `title`, `author`, `risk`, `score`, `status`, `time`, `modules?`, `tests?`, `_id?`
- **Dashboard:** `stats`, `riskData`, `weeklyActivityData`, `recentPRs`, `totalPRsLabel`
- **Analysis detail:** `title`, `prId`, `impactScore`, `confidence`, `timeSaved`, `keyInsight`, `recommendedTests[]`

## 3. MySQL Database Schema (Designed for UI)

See `backend/database/schema.sql` and Sequelize models. Tables: `users`, `analyses` with foreign key `analyses.user_id` → `users.id`.
