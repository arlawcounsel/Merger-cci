# MergeAlert - CCI Digital Merger Intelligence System

An AI-powered merger surveillance dashboard for the Competition Commission of India (CCI) to detect anti-competitive mergers in digital healthcare markets.

## Tech Stack
- Next.js 14+ (App Router)
- TypeScript
- Tailwind CSS
- shadcn/ui components
- Framer Motion
- Recharts
- react-force-graph-2d
- Lucide React

## Installation

```bash
cd merge-alert
npm install
npm run dev
```

## Project Structure
```
/app                    # Next.js pages
  /dashboard           # Merger Filing Dashboard
  /overlap-analysis    # Dataset Overlap Analysis
  /tipping-risk        # Tipping Risk Engine
  /killer-acquisition  # Killer Acquisition Test
  /remedies            # Data Firewall Remedies
  /final-report        # Final Recommendation
/components
  /charts              # Recharts visualizations
  /dashboard           # Dashboard components
  /network             # Network graph components
  /ui                  # shadcn/ui components
/data                   # Mock data
/lib                    # Utilities
/types                  # TypeScript types
```

## Features
- AI-powered merger risk scoring
- Dataset overlap analysis with network visualization
- Tipping risk probability engine
- Killer acquisition detection
- Data firewall remedy recommendations
- Legal annotation system
- Responsive enterprise design

## Routes
- `/dashboard` - Main merger filing dashboard
- `/overlap-analysis` - Dataset overlap analyzer
- `/tipping-risk` - Market tipping risk engine
- `/killer-acquisition` - Startup evolution analysis
- `/remedies` - Data separation controls
- `/final-report` - Final recommendation