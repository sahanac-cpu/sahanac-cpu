# Hi, I'm Sahana

**Engineering & Physics @ Carnegie Mellon University** · quant research, ML, and startups

## What I'm up to

I split my time between quant research and building companies. On the research side, I'm working on **Bayesian optimization** at CMU (benchmarking KSOS-BO against Sobol, Differential Evolution and CMA-ES on objectives up to 30 dimensions) and on **deep-learning inverse design for quantum hardware** at Fermilab. Earlier this year I did quant research at **Delphi Terminal**, building cross-exchange prediction-market datasets, and ML research at **CERN** on real-time anomaly detection for noisy quantum-hardware signals.

On the startup side, I co-founded **OUTFT.**, a social fashion app that uses vision models to read someone's style from a photo ([outft.app](https://outft.app)). I built the backend, the API and the React Native app, and grew the pre-launch waitlist past 3,000 users. I also run **Ignite Scale**, a digital marketing agency, and built **IgniteOS**, the CRM and automation platform behind it.

Outside of that: chess, poker, sudoku, piano, and building apps for fun.

**Current project:** a paper-trading bot that encodes day-trading rules as a 1-minute-bar strategy, with a small self-learning filter on top (see `tradingbot`).

## Tech stack

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![NumPy](https://img.shields.io/badge/-NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/-Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/-SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![MATLAB](https://img.shields.io/badge/-MATLAB-0076A8?style=flat-square&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Prisma](https://img.shields.io/badge/-Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Postgres](https://img.shields.io/badge/-Postgres-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)

## Featured projects

| | |
|---|---|
| **[optimal-market-maker](https://github.com/sahanac-cpu/optimal-market-maker)** `Python` `NumPy` `GARCH` <br><br> Avellaneda-Stoikov optimal market making, calibrated to real Kraken BTC/USD data. Inventory skewing cut PnL volatility 84% and inventory volatility 80% versus a naive quoter, and the edge held on a chronological out-of-sample test (PnL risk -82%). A rolling GARCH(1,1) volatility forecast lifted Sharpe from 0.390 to 0.423. | **[tradingbot](https://github.com/sahanac-cpu/tradingbot)** `Python` `Alpaca` <br><br> Real-time paper-trading bot built from game-theory trading rules. Risk-first defaults (0.25% risk per trade, daily loss stop, bracket orders at the broker), a live dashboard, and a logistic-regression filter that learns which setups to skip. Paper trading only. |
| **[igniteOS](https://github.com/sahanac-cpu/igniteOS)** `TypeScript` `Next.js` `Prisma` <br><br> Webhook-first CRM and automation platform: lead capture, dedupe, qualification, nurture and follow-up. Local-first on SQLite with a path to Postgres on Vercel, plus optional local AI through Ollama. | **[outft](https://github.com/sahanac-cpu/outft)** `Next.js` `React 19` `Tailwind` <br><br> The editorial marketing site and waitlist API for OUTFT., a daily ritual for getting dressed. Scroll-linked motion, a cycling app demo, and a full design system. |

## Research

- **Bayesian optimization @ CMU:** KSOS-BO beat Sobol, Differential Evolution and CMA-ES on 10 of 15 benchmarks, with 81% average simple-regret improvement.
- - **ML @ Fermilab:** inverse design for quantum-transduction devices; raised simulated state fidelity from about 2% to about 70%.
  - - **ML @ CERN:** real-time CNN anomaly detection at microsecond-scale inference latency.
    - - **Quant research @ Delphi Terminal:** cross-exchange prediction-market datasets across 10+ exchanges.
     
      - ## Find me
     
      - [LinkedIn](https://www.linkedin.com/in/sahana-lydia-chandrakant-396aa1219/) · [OUTFT.](https://outft.app) · sahanac@andrew.cmu.edu
      - 
