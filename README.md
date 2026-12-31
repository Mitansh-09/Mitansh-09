![Mitansh Dev](profile-banner.jpg)

I’m a **Software Developer at Madras High Court, Chennai**. I currently test document search and dashboard workflows in the court’s **Document Management System (DMS)**. The **e-Visitor Pass** site was my first end-to-end software project, from building features before launch to fixing critical issues after it went live.

[Live portfolio](https://mitansh.dev/)  · [LinkedIn](https://www.linkedin.com/in/mitansh-dev-b07382372/)

## Professional experience

### Software Developer · Madras High Court, Chennai
*December 2026 – Present*

- **Document Management System (DMS) · Current work.** I test the dashboard and end-to-end document search, including global search, search scope, search types, and case-type handling. I also check how filters, sorting, and pagination behave on the results page. I document bugs with reproduction steps and expected behavior to support investigation and fix verification.
- **e-Visitor Pass · End-to-end development and production support.** I worked with the Phase 3 eCourts team to build new features, fix bugs, and prepare the site for public launch. After deployment, I fixed critical issues that surfaced in live use, including email delivery failures.
- **Feature shipped · Online one-day visitor pass application.** I helped ship a form that lets visitors submit their visit details before arriving at court. It shows the case or appointment fields relevant to the purpose of the visit, so visitors can focus on the information they need to provide. [Official launch notice](https://mhc.tn.gov.in/judis/clists/clists-madras/causelists/pdf/cause_03122026.pdf#page=7)

### Frontend Developer Intern · Zorvyn FinTech
*April 2026 – October 2026*

- Built production frontend interfaces using Next.js and Redux.
- Reviewed code with the engineering team.

## Achievements

- **Meta PyTorch OpenEnv Hackathon · Finalist.** Our [SanskritEnv](https://github.com/Mitansh-09/Sanskrit-Env) project reached the finals. I implemented scoring rules for six Sanskrit manuscript interpretation tasks across 900 hand-annotated episodes.
- **AI for Bharat Hackathon** · I built and submitted a qualified prototype using generative AI on AWS in 2026.

I completed Anthropic’s **Claude Code in Action** and the **JPMorgan Chase software engineering simulation** on Forage, where I integrated Kafka, H2 and a REST API.

[View hackathon records, courses and job simulations](https://mitansh.dev/certifications/)

## Featured projects

| Project | What it does | Live |
| --- | --- | --- |
| [UndoWeb](https://github.com/Mitansh-09/UndoWeb) | Includes a browser SDK and console for recovering from partial booking failures across three simulated services. Uses request IDs to avoid duplicate bookings on retry. | [Live demo](https://undoweb.mitansh-09.workers.dev/) |
| [ResumeIQ](https://github.com/Mitansh-09/ResumeIQ) | Compares a résumé with a job description and helps identify gaps and prepare for interviews. | [Live app](https://getresumeiq.vercel.app/) |
| [QueueWise](https://github.com/Mitansh-09/queuewise) | Gives customers and staff separate real-time views of appointments and walk-ins. Uses PostgreSQL row locking to prevent duplicate token numbers. | [Live app](https://queuewise-xi.vercel.app/) |
| [PixelForge](https://github.com/Mitansh-09/PixelForge) | Resizes, converts, and compresses images directly in the browser. | [Live app](https://pixel-forge-tan.vercel.app/) |
| [Notes Q&A API](https://github.com/Mitansh-09/Ai-Engineering-Project-1) | A FastAPI and LangGraph project that expands queries, ranks document passages by cosine similarity, and answers with source citations. | [API docs](https://ai-engineering-project-1-om4n.onrender.com/docs) |
| [DriveLegal](https://github.com/Mitansh-09/DriveLegal) | A research prototype for exploring and comparing traffic rules across six countries. | [Live app](https://drivelegal-alpha.vercel.app/) |

### QueueWise case study · Online bookings and walk-ins in one queue

- **Bug.** A concurrent booking test found that staff could not add a walk-in without a customer account. The walk-in function sent a null patient ID, which the database rejected. [Concurrency test](https://github.com/Mitansh-09/queuewise/blob/main/tests/token-allocation.test.mjs)
- **Fix.** The migration allows a null patient ID for walk-ins while still requiring an account for online bookings. [Database migration](https://github.com/Mitansh-09/queuewise/blob/main/supabase/migrations/202612280001_allow_accountless_walk_ins.sql)
- **Production verification.** An online booking received token **1** and an accountless walk-in received token **2** in the same session. Using a receptionist role, the test advanced the queue from token 1 to token 2. All test records were rolled back.

## Other work

[SanskritEnv](https://github.com/Mitansh-09/Sanskrit-Env) is an OpenEnv-compatible reinforcement learning environment for Sanskrit manuscript interpretation. [Live playground](https://huggingface.co/spaces/Adityahars/Sanskrit-env)

[Sky Hop](https://github.com/Mitansh-09/sky-hop-game) is a browser arcade game with touch controls, timed and endless modes, and offline play.

## More live projects

| Project | Live |
| --- | --- |
| [MedVault](https://github.com/Mitansh-09/queuewise-clinic-queue) | [Live site](https://medvault-health.vercel.app/) |
| [Citizen Fraud Shield](https://github.com/Mitansh-09/Citizen-Fraud-Shield) | [Live site](https://citizen-fraud-shield-three.vercel.app/) |
| [BuilderScore AI](https://github.com/Mitansh-09/BuilderscoreAI) | [Live site](https://builderscore-ai.vercel.app/) |
| [Wall Calendar](https://github.com/Mitansh-09/Wall-Calander) | [Live site](https://wall-calander.vercel.app/) |
| [Finance Dashboard](https://github.com/Mitansh-09/Finance-Dashboard) | [Live site](https://mitansh-09.github.io/Finance-Dashboard/) |
| [GALAX-8](https://github.com/Mitansh-09/galax-8) | [Live site](https://mitansh-09.github.io/galax-8/) |
| [Job Listing Portal](https://github.com/Mitansh-09/Job-Listing-Portal) | [Live site](https://mitansh-09.github.io/Job-Listing-Portal/) |
| [Dicee](https://github.com/Mitansh-09/JS-Project1-Dice-Game) | [Live site](https://mitansh-09.github.io/JS-Project1-Dice-Game/) |
| [Mini Quote Saver](https://github.com/Mitansh-09/Mini-Quotes-Saver) | [Live site](https://mitansh-09.github.io/Mini-Quotes-Saver/) |
| [Task Planner](https://github.com/Mitansh-09/Task-Planner) | [Live site](https://mitansh-09.github.io/Task-Planner/) |
| [Tic-Tac-Toe](https://github.com/Mitansh-09/Tic-Tac-Toe-Game) | [Live site](https://mitansh-09.github.io/Tic-Tac-Toe-Game/) |

## Tools I use

**Web** · JavaScript, TypeScript, React, Next.js, Redux, Node.js  
**Backend and data** · Python, FastAPI, SQL, PostgreSQL, Supabase, Firebase  
**Applied AI** · LangGraph, PyTorch, OpenEnv, embeddings, and retrieval-augmented generation

## Education and community

- **IIT Madras** · BS in Data Science and Applications, expected July 2029
- **Scaler School of Technology** · BS in Computer Science and AI, expected December 2029
- **LetsUpgrade** · Led a 10-person campus events team and helped run 15+ technical workshops as a student ambassador.
- **OSEN Initiative** · Managed LinkedIn and Instagram outreach for events across multiple cities.
