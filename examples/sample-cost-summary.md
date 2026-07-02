# Example: Executive Summary Output (Synthetic Data)

> This is a fabricated example showing the shape and quality of output the
> Azure Cost Audit skill produces. All figures and names below are made up
> for demonstration purposes only — no real client or employer data.

---

**Azure Cost Audit — Executive Summary**
**Client:** Acme Retail Pty Ltd (example)
**Period:** March 1 – May 31, 2026

**Total Azure spend:** $18,420 AUD

**Top finding:** 34% of spend ($6,263) is driven by underutilized VM
compute — several VM SKUs are provisioned at 4x the capacity actually
used based on average CPU/memory metrics over the period.

**Top recommendation:** Right-size the 6 identified VMs to matching
workload tiers and move eligible workloads to reserved capacity pricing.

**Estimated savings:** $3,800–$4,500 AUD over the next quarter, with no
expected impact on application performance based on observed utilization.

**Next steps:** Full technical breakdown and workbook attached. Recommend
a 30-minute review call to confirm which VMs are safe to resize given any
planned traffic spikes not visible in historical data.

---

*Generated as part of the Azure Cost Audit workflow — see [`skills/azure-cost-audit/SKILL.md`](../skills/azure-cost-audit/SKILL.md).*
