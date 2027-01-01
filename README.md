# Happy new yearh!!!

I study Bachelor of Computing Science (Honours) at UTS in Sydney, majoring in AI and Data Analytics. I build AI based models, tools for working with LLMs and web apps. The gold forecast and CubeLab are live, so you can try them now.

I'm currently an intern at Bạch Mai Hospital in Hanoi, helping move its hospital information system (HIS) from desktop to web.

## Gold price forecast

<p>
<a href="https://congnguyen46.github.io/gold-price-predictor/">
  <img src="https://raw.githubusercontent.com/CongNguyen46/gold-price-predictor/main/docs/forecast-chart.svg" alt="Gold closing price over the last six months, with the latest forecast marked" width="100%">
</a>
</p>

Five models predict the next gold close every weekday, and this chart updates itself. Each forecast is saved to a hash-chained log, so a later edit to an old prediction can be detected. Not financial advice.

**[See the latest forecast](https://congnguyen46.github.io/gold-price-predictor/)** · [Code](https://github.com/CongNguyen46/gold-price-predictor) · Python, scikit-learn, LightGBM

## SmartBank

A personal finance app with LLM features, made by a team of five at UTS. I built the budgeting feature and the three AI servers that the whole app shares:

- **MCP server:** gives the LLM read-only tools that call each feature's API.
- **RAG server:** answers questions from approved documents, with citations.
- **Multi-agent server:** planner, worker and reviewer agents do the work, then a person makes the final decision.

**[Code](https://github.com/dtran-ship-it/SmartBanking)** · Python, Flask, Docker, Gemini API

## repo-overview

A Claude Code plugin. Type `/overview` in any repository to see what it does, how it is organised, and how to run it.

```
/plugin install repo-overview --marketplace CongNguyen46/repo-overview
```

**[Code and examples](https://github.com/CongNguyen46/repo-overview)** · Shell, Claude Code

## More projects

**[CubeLab](https://cubelab-nine.vercel.app)** is a 3D Rubik's cube in your browser. Turn it by hand, race the timer, or let the app solve it. The solver is tested on 1,000 random cubes. React, TypeScript, Three.js. [Code](https://github.com/CongNguyen46/cubelab)

**[Medical symptom chatbot](https://github.com/bao040605/medical-chatbot-llm)** suggests possible conditions from a list of symptoms, using Naive Bayes, SVM and a local Llama 3.2. It is a course project, not medical advice.

## Contact

[congbao04062005@gmail.com](mailto:congbao04062005@gmail.com)
