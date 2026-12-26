# Kelaniya Care Employee Management · Lab 11

An employee directory built with Vite, React, TypeScript, and Bootstrap. Choose a department, select a row, and delete a practice record. The Bootstrapped alert names the employee removed. All records are fictional and live in browser state. Reload the page to restore the seed data.

[Lab 11 report](docs/Lab-11-Employee-Management-Report.pdf) · [Original screenshots and test evidence](docs/evidence)

## Run and test

Use Node.js 22.12 or newer. From this directory, run:

```powershell
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Keep the server running in one terminal for the browser checks.

```powershell
npm run build
npm test
npx playwright install chromium
npm run test:browser
```

`npm run test:browser` runs the final app and the development fixtures on port 3000. Set `EMPLOYEE_CHROME_PATH` to use an installed Chrome binary, or `EMPLOYEE_EVIDENCE_DIR` to write new evidence outside `docs/evidence`.

## Experiments

| Development URL | Exercise |
| --- | --- |
| `/experiments.html?case=bootstrap` | Bootstrap smoke test |
| `/experiments.html?case=basic` | JSX fragment, stable keys, and list highlighting |
| `/experiments.html?case=missing-key` | React warning in the browser console |
| `/experiments.html?case=empty` | Conditional empty-list message |
| `/experiments.html?case=typed` | Typed click and parent callback |
| `/experiments.html?case=independent` | Independent state in two ListGroups |
| `/experiments.html?case=alert` | Children and the alert dismissal callback |
| `/experiments.html?case=propagation` | Compare the row and Delete click handlers |

The development fixtures run through Vite. The production build serves the employee directory.

## Inspect React props and hooks

With the standard React Developer Tools browser extension, open the app at port 3000, open Components, and select ListGroup. For the reproducible browser check, open `http://localhost:3000/inspect.html` or run `npm run test:inspect` while Vite is running. The inline Components tree is paired with a local readout that requests actual ListGroup props and hook values from the React Developer Tools backend.
"# Lab11" 
