# Cyber Academy

A static, Vercel-ready cybersecurity and IT learning platform. It runs without a backend, paid API, or build step.

## Curriculum inventory

- **50 departments**
- **250 ordered modules**
- **1108 distinct lesson records**
- **57 command reference entries**
- **14 role-based career preparation tracks**

The curriculum starts with computing and IT foundations and progresses through systems, networking, development, security, cloud, AI security, automation, and advanced topics. Lesson records have distinct titles, objectives, terminology, examples, exercises, quizzes, and recommended sequence metadata. For accuracy, platform-specific command output is labeled illustrative and should be checked against the installed OS version.

## Run locally

Use Python's built-in static server (Python 3 installed):

```bash
cd cyber-academy
python -m http.server 8000
```

Open http://localhost:8000

Do not open `index.html` directly as a `file://` URL; the browser must fetch `data/curriculum.json`.

## Deploy to Vercel

1. Extract the ZIP.
2. Create a Git repository and push the project.
3. Import the repository in Vercel.
4. Framework preset: **Other**.
5. Build command: leave empty.
6. Output directory: `.` (project root).
7. Deploy.

The included `vercel.json` applies SPA-friendly rewrites and security headers. No environment variables are required.

## Features

- Responsive dark dashboard and collapsible mobile sidebar
- Department → module → lesson navigation
- Search across lesson titles, domains and command descriptions
- Local completion tracking, bookmarks, last lesson and progress indicators (`localStorage`)
- Quizzes with feedback and explanations
- Previous/next lesson navigation
- Command library with platform filters, copy controls, sample output, troubleshooting, safety notes and labs
- Glossary and career learning paths
- Safe-lab boundaries throughout the curriculum

## Data and privacy

All learner progress is stored in the browser on the current device. Clearing browser site data removes that progress. There is no account sync or server-side learner profile.

## Important content-quality note

This is a substantial curriculum foundation with 1,000+ distinct structured lesson entries. The lesson engine consistently supplies learning objectives, prerequisites, explanations, exercises, interview prompts, assessments and revision notes. Some cross-domain lessons use a common instructional scaffold; specialist training should be deepened with platform-specific labs, verified command outputs, standards references and expert review before use as formal professional training. Do not interpret illustrative terminal output as a guaranteed output on every system.

## Safety

Only perform security testing on systems you own or have explicit written authorization to assess. Use disposable VMs, localhost targets and intentionally vulnerable training environments. Keep backups and restore lab state after exercises.
