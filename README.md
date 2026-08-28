# Chah007
Agent for my workspace

## UPIK Dashboard
`rdice-dashboard/index.html` is a self-contained, static KPI dashboard for
Politeknik Mukah's UPIK unit (Penyelidikan, Inovasi & Pengkomersialan),
built from the data in the `DASHBOARD DATA (TERKINI)` Google Sheet and the
Research / Innovation / Harta Intelek / KIK records in the same Drive
folder. It covers publications, innovation, IP registrations, medals,
department breakdown, top researchers, grants, KIK projects, and an
innovation-to-commercialization funnel, filterable by year.

The dashboard has no in-page editing and no live connector sync by design,
so it can stay a publicly shareable link (Claude's Artifact platform
doesn't allow connector-backed pages — the kind needed for live Google
Sheets sync — to be shared publicly). The data lives in a plain `DATA`
object near the top of the inline `<script>`. To refresh the numbers,
either edit that object directly, or ask Claude to pull the latest figures
from the Sheet and republish — only people with edit access to the
underlying Google Sheet (its admin) control what the numbers should be.
