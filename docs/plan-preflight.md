# Plan preflight

The plan preflight checker looks at the plans in `plans/` before work starts.

## Check one plan

```
python3 scripts/plan_preflight.py plans/<plan>
```

Replace `<plan>` with the name of the plan directory.

## Check all plans

```
python3 scripts/plan_preflight.py --all
```

CI runs this command in the `plan-preflight` job of `.github/workflows/ci.yml`.
