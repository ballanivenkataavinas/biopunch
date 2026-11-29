# BioPunch - Campus EdTech Trainer Biometric & Operations Dashboard

🔗 **[Explore the Live BioPunch Operations Dashboard](https://biopunch.vercel.app/)**

**BioPunch** is a real-time operations command center built to track biometric punch-in/punch-out compliance, manage morning transit bottlenecks, and prevent student idle time across 20 university classrooms.

---

## 1. The Operational Problem

Managing 20 EdTech trainers across multiple academic blocks in a large university campus creates recurring daily friction during peak morning lecture hours (**09:00 AM IST**):

* **Hardware Bottleneck:** A single centralized biometric machine near the HOD office creates long queues at 08:55 AM – 09:05 AM when faculty and trainers rush to clock in simultaneously.
* **Walking Transit Delay:** Classrooms across distant blocks (CS, Mech, MBA, Tech Annex) require a 4–5 minute walk from the biometric terminal, causing false "late" flags even when trainers arrived on campus on time.
* **Blind Spots & Sync Failures:** Biometric hardware delays or fingerprint read failures leave operations coordinators unaware of whether a trainer is walking to class, stuck at the machine, or absent.
* **Reactive Manual Follow-ups:** Operations interns waste 1.5+ hours every morning making repetitive phone calls and walking across blocks while students sit idle waiting for lectures to start.

---

## 2. Approach & Solution Architecture

Instead of treating every 09:01 AM missing log as an absence, BioPunch introduces a **transit-aware, tiered escalation workflow** backed by an anti-proxy digital fallback:

1. **Transit-Aware Live Grid (20 Classrooms):**
   * **Green (On-Time & In-Class):** Verified punch-in and active in classroom.
   * **Orange (In-Transit / Buffer):** Biometric logged or within the 4-8 minute walking window between the HOD terminal and distant blocks-eliminating unnecessary panic calls.
   * **Red (Action Required / Exception):** No log detected past `+8` to `+10` minutes; triggers immediate coordinator intervention and one-click standby trainer dispatch.
2. **Tiered Escalation SOP:**
   * `T+0 to T+5 min` - Grace transit buffer based on block walking distance.
   * `T+5 to T+8 min` - Automated reminder alert queued.
   * `T+8 to T+10+ min` - Red alert escalation + standby pool assignment to rescue the session.
3. **Zero-Hardware-Dependency Fallback:**
   * If the physical biometric terminal lags or fails to sync, trainers scan a **10-second rolling QR code** via the company scanner app, validated against **Campus IP subnet (`172.16.42.x`)** and **GPS geofencing (<50m radius)** to prevent off-campus proxy punches.

---

## 3. Key Features

* **Live 20-Classroom Status Matrix:** Color-coded real-time visibility across 20 classrooms and 20 trainers with block, subject, and elapsed delay timers (`+5m`, `+8m`, `+10m`).
* **Native Indian Standard Time (IST) Engine:** Live IST clock and full punch-in / punch-out timestamp telemetry.
* **10-Second Rolling QR Fallback & Verification Logs:**
  * Dynamic TOTP-style QR code regenerating every 10 seconds with visual countdown bar.
  * Simulated company app scanner with automated IP address and geo-location perimeter verification.
  * Audit log distinguishing `Biometric` vs. `Rolling QR` verification methods.
* **Exception Management & Standby Dispatch:** One-click escalation drawer to dispatch available standby trainers to Red-alert classrooms before student idle time escalates.
* **30-Day Monthly Compliance & Audit Report:**
  * Multi-dimensional filtering by **Campus Block**, **Subject/Module**, **Exception Type** (Repeated Delays 3+, Missed Punches, Heavy QR Users), and **Trainer/Room Search**.
  * One-click **CSV Export** and printable audit summary for academic leadership.
* **Executive Before vs. After Impact Tracker:** Built-in ROI comparison tracking compliance improvements, reduced student wait times, and daily operations hours saved.

---

## 4. Measurable Operational Impact 

*Note: Figures below reflect estimated operational improvements modeled for a 20-classroom campus deployment.*

| Metric | Before BioPunch (Manual Calls) | After BioPunch (Automated Dashboard) | Net Impact |
| :--- | :--- | :--- | :--- |
| **Daily Punch Compliance** | ~62% | ~96% - 98% | **+34% to +36% improvement** |
| **Average Student Idle Wait Time** | 12 - 18 mins / delayed class | < 3 mins (via standby dispatch) | **~80%+ reduction in lost class time** |
| **Daily Ops Coordinator Time Spent** | ~110 mins on follow-up calls | ~20 mins monitoring exceptions | **~1.5 hours saved daily** |
| **Biometric Sync / Queue Friction** | Unlogged delays & manual registers | 10s Rolling QR + Geo/IP fallback | **Full audit trail with zero proxy punches** |

---

## 5. Tech Stack

* **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript (ES6+)
* **QR & Telemetry Simulation:** QRCode.js, Client-side TOTP timer, Mock IP/Geofence validator
* **Data Export:** Native Blob CSV generator & Print media stylesheet

---

## 6. How to Run Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<username>/biopunch-ops-dashboard.git
