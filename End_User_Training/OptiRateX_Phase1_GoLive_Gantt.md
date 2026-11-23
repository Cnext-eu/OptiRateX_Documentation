# OptiRateX Go-Live Phase 1 BIG

```mermaid
gantt
    title OptiRateX Go-Live with Phase 1 BIG > SIMULATION (not yet agreed)
    dateFormat  YYYY-MM-DD
    axisFormat  %d %b
    excludes    weekends, 2026-12-25

    section User Acceptance Testing
    UAT (MPL)               :UAT, 2026-11-19, 2026-12-05
    Bug fixing (CNEXT)      :FIX, 2026-11-19, 2026-12-05
    UAT accepted            :milestone, m1, after UAT, 0d

    section Go-Live
    Set up PROD             :PRD, 2026-11-23, 2026-12-12
    Go-live Preparations    :GL, 2026-12-07, 2027-01-01
    Go-live Phase 1         :milestone, m2, 2026-12-31, 0d
```
