# Freelance Rate & SECA Tax Math

A lightweight, dependency-free JavaScript reference module for converting target annual take-home income into accurate freelance hourly, daily, and monthly retainer rates.

## Why Naive Salary Division Fails

Dividing a $80,000 target income by 2,080 standard work hours ($38.46/hr) ignores four real costs that break solo business margins:
1. Unpaid vacation and sick weeks (48 working weeks vs. 52).
2. Non-billable administration, pitching, and invoicing time (typically 25% of weekly hours).
3. Deductible business overhead and health insurance premiums.
4. Combined income tax plus US 15.3% SECA self-employment tax (applied to 92.35% of net earnings).

## Reference Formula (Vanilla JS)

```javascript
/**
 * Converts target net annual income into minimum billable hourly rate.
 * Applies the IRS 92.35% net-earnings base to the 15.3% SECA tax rate.
 */
export function calculateFreelanceRate({
  targetNetAnnual = 80000,
  monthlyOverhead = 400,
  monthlyHealthInsurance = 350,
  incomeTaxRate = 0.22,
  includeSecaTax = true,
  workingWeeks = 48,
  weeklyHours = 40,
  nonBillableRatio = 0.25,
} = {}) {
  const annualOverhead = (monthlyOverhead + monthlyHealthInsurance) * 12;
  const effectiveSecaRate = includeSecaTax ? 0.153 * 0.9235 : 0;
  const totalTaxRate = incomeTaxRate + effectiveSecaRate;

  const grossBeforeExpenses = targetNetAnnual / (1 - totalTaxRate);
  const requiredAnnualRevenue = grossBeforeExpenses + annualOverhead;

  const billableHoursPerWeek = weeklyHours * (1 - nonBillableRatio);
  const totalBillableHours = workingWeeks * billableHoursPerWeek;
  const minimumHourlyRate = requiredAnnualRevenue / totalBillableHours;

  return {
    minimumHourlyRate: Number(minimumHourlyRate.toFixed(2)),
    dailyRate: Number((minimumHourlyRate * 8).toFixed(2)),
    monthlyRetainerTarget: Number((requiredAnnualRevenue / 12).toFixed(2)),
    requiredAnnualRevenue: Math.round(requiredAnnualRevenue),
    annualOverhead,
    totalBillableHours: Math.round(totalBillableHours),
    effectiveTaxRatePct: Number((totalTaxRate * 100).toFixed(2)),
  };
}
```

## Example Output (Default Parameters)

* Target Net Income: `$80,000`
* Overhead + Insurance: `$9,000/yr`
* Effective Combined Tax Rate: `36.13%` (`22%` income + `14.13%` effective SECA)
* Total Annual Revenue Needed: **`$134,254`**
* Real Billable Capacity: `1,440` hours (`48` weeks × `30` billable hrs/week)
* **Minimum Sustainable Hourly Rate:** **`$93.23/hr`**

---

### Interactive Browser Calculator
Run your own presets (Solopreneur, US Consultant, Agency Owner, Part-Time) locally in the browser with zero signup:  
👉 [SRG Freelance Hourly Rate Calculator](https://smartremotegigs.com/tools/freelance-hourly-rate-calculator/)
