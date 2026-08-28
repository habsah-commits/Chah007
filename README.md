# Chah007
Agent for my workspace

## UPIK Dashboard
`rdice-dashboard/index.html` is a self-contained KPI dashboard for
Politeknik Mukah's UPIK unit (Penyelidikan, Inovasi & Pengkomersialan),
built from the data in the `DASHBOARD DATA (TERKINI)` Google Sheet and the
Research / Innovation / Harta Intelek / KIK records in the same Drive
folder. It covers publications, innovation, IP registrations, medals,
department breakdown, top researchers, grants, KIK projects, and an
innovation-to-commercialization funnel, filterable by year.

The underlying data lives in a `<script type="application/json"
id="upikData">` block near the top of the file, not in a JS object — edit
it directly there for a one-off code change. When opened as a Claude
Artifact, the page also has an in-app **Edit Data** panel: numbers can be
updated directly in the browser and published live via the `artifact`
runtime capability, so anyone with edit access to the artifact can update
figures without touching code. Opened as a plain static file (outside
Claude), the Edit panel still works but only saves to that browser tab.
