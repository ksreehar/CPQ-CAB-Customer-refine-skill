# CPQ CAB Customer Refine Skill

Codex skill for cleaning CPQ/BMI CAB CSV exports where duplicate `CR ID` rows come from multiple pods/customers.

## Skill

```text
cpq-bmi-customer-fix
```

## Install Locally

Copy the skill folder into your Codex skills directory:

```bash
cp -R skills/cpq-bmi-customer-fix /Users/komarrajusreeharsha/.codex/skills/
```

## Use With Codex

Attach or mention the CPQ/BMI CAB CSV file and ask:

```text
run skill cpq-bmi-customer-fix
```

## What It Does

- removes the `Pod Name` column
- groups duplicate rows by exact `CR ID`
- combines distinct customer names with ` | `
- preserves the first row's remaining columns
- preserves `Bug/SR/CX No` as text
- corrects confirmed scientific-notation bug values from `data/bug_sr_cx_fixes.csv`
- reports unresolved scientific-notation bug values instead of guessing

## Output

Cleaned CSV files are usually written to:

```text
outputs/cleaned-cab/
```

## Known Bug/SR/CX Fixes

Repeatable fixes live in:

```text
skills/cpq-bmi-customer-fix/data/bug_sr_cx_fixes.csv
```

Add a row there only after the true bug number is confirmed from another reliable CAB/Fleet Manager export.
