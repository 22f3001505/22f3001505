# Jaya Ram Reddy

**Creator of UNEL** · Python backend and applied AI engineer

Based in Visakhapatnam, India. I’m open to remote or hybrid internships in backend engineering, developer tools and applied AI.

[Portfolio](https://www.jayaramreddy.space/) · [Résumé](https://www.jayaramreddy.space/assets/jaya-ram-reddy-resume.pdf) · [Experience](https://www.jayaramreddy.space/#experience) · [LinkedIn](https://www.linkedin.com/in/jaya-ram-reddy-4a509325a/) · [Contact](https://www.jayaramreddy.space/#contact)

## UNEL · Programming in plain English

I created **UNEL (Universal Natural English Language)** so you can write a program in English sentences. I built three parsers in Python that share a common syntax tree format. The interpreter walks the tree directly, while the compiler turns it into bytecode for a virtual machine.

<a href="https://unel-playground.vercel.app/playground?example=greeting">
  <picture>
    <source media="(max-width: 640px)" srcset="unel-narrow.png">
    <img src="unel-playground.png" alt="UNEL's Bytecode VM prints Hello from UNEL when the greeting is not empty. Open the example in the playground.">
  </picture>
</a>

**[Run the greeting](https://unel-playground.vercel.app/playground?example=greeting)** · [Engineering notes](https://www.jayaramreddy.space/#unel-notes)

Try the **Tree-Walker** and **Bytecode VM**. Both print `Hello from UNEL`. Replace the first line with `Set greeting to "".` and both skip the display step.

## [Domesly](https://github.com/22f3001505/Dual-Interface-Agentic-Service-API-MCP-Domesly) · One booking, two interfaces

An AI agent books a meeting over MCP but loses the response. What happens when a client retries over REST?

I built both interfaces around the same 14 scheduling operations and PostgreSQL records. Repeating the request with the same key returns the original booking. Changing the title but keeping the key returns HTTP 409 and leaves the meeting untouched.

[Try the calendar](https://domesly.vercel.app/app/) · [Read the retry test](https://github.com/22f3001505/Dual-Interface-Agentic-Service-API-MCP-Domesly/blob/main/scripts/evaluate.py#L124-L165) · [741 Python tests in v1.8.1](https://github.com/22f3001505/Dual-Interface-Agentic-Service-API-MCP-Domesly/blob/main/docs/TEST_REPORT.md) · [CI runs](https://github.com/22f3001505/Dual-Interface-Agentic-Service-API-MCP-Domesly/actions/workflows/ci.yml)

## Selected projects

| Project | What to explore |
| --- | --- |
| [Never Mind](https://github.com/22f3001505/nevermind) | A React quiz maps 20 answers to ten skills and ranks 15 IT roles. [See a result](https://github.com/22f3001505/nevermind#quiz-result) or [trace a submission through Django](https://github.com/22f3001505/nevermind-api#follow-a-quiz-submission). |
| [TARG](https://github.com/22f3001505/Targ) | A FastAPI recipe search compares nine nutrition fields across 50,000 recipes. [See five matches](https://github.com/22f3001505/Targ#recipe-search) or [run the local app](https://github.com/22f3001505/Targ#run-locally). |
| [STYRS](https://github.com/22f3001505/STYRS) | I evaluated a solar cell classifier on 535 images. [Compare a good cell with a missed defect](https://github.com/22f3001505/STYRS#two-images-the-same-prediction) and [reproduce the evaluation](https://github.com/22f3001505/STYRS#reproduce-the-evaluation). |
| [ASLI](https://www.jayaramreddy.space/#asli-project) | A Flutter campus app matches questions against 52 curated Andhra University answers. [Open the app](https://web-ruby-nine-62.vercel.app/) or [see how matching works](https://www.jayaramreddy.space/#asli-notes). |

## Experience and research

At **I&T Labs**, I worked on Django and FastAPI services, SQL queries and debugging. At **APSSDC**, I built Django features with authentication and PostgreSQL. [All four internships](https://www.jayaramreddy.space/#experience)

At the 2025 International Astronautical Congress in Sydney, I was first author on a [review of microgravity bioprinting](https://doi.org/10.52202/083075-0051) and second author on [Olfactory Odyssey](https://www.jayaramreddy.space/assets/research/olfactory-odyssey-zero-g.pdf). Both papers list my full name, Karri Nagendra Sai Jaya Rami Reddy.

I completed my B.Tech in Computer Science and Engineering at Andhra University and am pursuing a BS in Data Science and Applications at IIT Madras. My studies also include a minor in Artificial Intelligence at IIT Ropar.
