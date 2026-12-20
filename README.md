# 🔐 100 Days of Cybersecurity

A public log of my journey into cybersecurity, with a focus on **bug bounty** and **AI security**.

I'm learning something new every day for 100 days, and I'll keep the series going until I land a good internship or reach real milestones. Everything here is documented in the open: notes, write-ups, mistakes, and progress.

## Status: 🟢 Day 7 / 100

## 🎯 Goals

- Build a strong foundation in web application security
- Learn practical bug bounty methodology (recon, testing, reporting)
- Explore AI/LLM security: prompt injection, insecure tool use, model abuse
- Build a public portfolio of notes and write-ups that shows consistent work
- Land a security-focused internship

## 🧭 Roadmap

| Phase | Focus | Resources |
|-------|-------|-----------|
| 1 | Web security fundamentals | [PortSwigger Web Security Academy](https://portswigger.net/web-security) |
| 2 | Bug bounty methodology and recon | Public disclosed reports, program write-ups |
| 3 | AI / LLM security | OWASP Top 10 for LLM Applications, research papers |
| 4 | Real programs and practice targets | VDPs and bug bounty programs (in scope only) |

The roadmap will change as I learn. I'll note when and why.

## 📅 Progress Tracker

| Day | Date | Topic | Notes |
|-----|------|-------|-------|
| 01 | 2026-12-14 | Authentication: Username enumeration via different responses | [Notes](./Authentication/Lab_1/) |
| 02 | 2026-12-15 | Authentication: 2FA simple bypass | [Notes](./Authentication/Lab_2/) |
| 03 | 2026-12-16 | Authentication: Password reset broken logic | [Notes](./Authentication/Lab_3/) |
| 04 | 2026-12-17 | Authentication: Username enumeration via subtly different responses | [Notes](./Authentication/Lab_4/) |
| 05 | 2026-12-18 | Authentication: Username enumeration via response timing | [Notes](./Authentication/Lab_5/) |
| 06 | 2026-12-19 | Authentication: Broken brute-force protection, IP block | [Notes](./Authentication/Lab_6/) |
| 07 | 2026-12-20 | Authentication: Username enumeration via account lock | [Notes](./Authentication/Lab_7/) |

**PortSwigger labs completed:** 7

## 📂 Repository Structure

```
.
├── README.md
└── Authentication/
    ├── Lab_1/
    │   └── Username enumeration via different response.md
    ├── Lab_2/
    │   └── 2FA simple bypass.md
    ├── Lab_3/
    │   └── Password reset broken logic.md
    ├── Lab_4/
    │   └── Username enumeration via subtly different responses.md
    ├── Lab_5/
    │   └── Username enumeration via response timing.md
    ├── Lab_6/
    │   └── Broken brute-force protection, IP block.md
    └── Lab_7/
        └── Username enumeration via account lock.md
```

Each topic gets its own folder, and each lab gets a numbered subfolder with my notes and screenshots.

## 🛠️ Tools I'm Using

- Burp Suite (Professional)
- Browser DevTools
- Markdown + Git for documentation

*(I'll add to this list as I go.)*

## ⚖️ Ethics and Scope

All testing in this repo is done **only** on:

- Intentionally vulnerable labs (e.g. PortSwigger Web Security Academy)
- Programs and targets where I have **explicit permission** and stay within the stated scope

I don't publish exploits against real systems, and I don't copy lab solutions word for word. The notes here are my own understanding of the concepts.

## 🤝 Feedback

I'm a student and I'll get things wrong. If you spot a mistake or have advice on what to learn next, please open an issue or reach out. I'd really appreciate it.

## 📬 Connect

- LinkedIn: [pratyush2807](https://www.linkedin.com/in/pratyush2807)
- GitHub: [@pratyush9917](https://www.github.com/pratyush9917)

Follow along with **#100DaysOfCybersecurity**.

---

*Learning in public, one day at a time.*