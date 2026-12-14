# Five-minute revision · Market Research Crew

[README](../README.md) · [Architecture](architecture.md) · [Sample report](../market_research_creww/reports/report.md) · [Interview practice](#interview-practice)

**Ek line mein** — Main ek product idea deta hoon. Paanch agents uska market, competition, customers, product strategy aur business case step by step analyse karte hain. Last agent saari findings dekhkar recommendation likhta hai.

## 1. Ek example se samjho

Socho tum YouTube video banate ho. Har upload ke baad LinkedIn aur Instagram ke liye alag posts likhne mein time lagta hai. Tum ek AI tool banana chahte ho jo video se draft bana de. Ab sawaal hai, **kya log is tool ke liye pay karenge?**

Yeh repo us sawaal par research karta hai. Video se post banana proposed product ka kaam hai.

| Agent | Kaunsa sawaal poochta hai? | Example |
| --- | --- | --- |
| Market Research Specialist | Problem kitni common hai? | Kitne creators regularly videos ko posts mein convert karte hain? |
| Competitive Intelligence Analyst | Abhi log kya use kar rahe hain? | Existing tools ka price aur features compare karo. |
| Customer Insights Researcher | Buyer kaun hai aur problem kya hai? | Solo creator ko editing mein time lagta hai. Agency ko approval manage karna padta hai. Dono ideas verify karne hain. |
| Product Strategy Advisor | Pehle kya banana chahiye? | Video import, editable summary aur post preview se shuru kar sakte hain. |
| Business Analyst | Aage badhne se pehle kya prove karna hai? | Check karo ki creator ka time bachta hai aur woh tool dobara use karta hai. |

## 2. Code kaise padho?

**Python version** mein [main.py](../market_research_crew/src/market_research_crew/main.py) se start karo. `inputs` ke andar `product_idea` milta hai. `kickoff` se run start hota hai. Phir [agents.yaml](../market_research_crew/src/market_research_crew/config/agents.yaml) mein roles aur [tasks.yaml](../market_research_crew/src/market_research_crew/config/tasks.yaml) mein deliverables dekho. Last mein [crew.py](../market_research_crew/src/market_research_crew/crew.py) kholo aur `tools`, `context` aur `output_file` search karo.

**V2** mein [crew.jsonc](../market_research_crew_v2/crew.jsonc) kholo. Kisi ek task ka `agent` naam [agents folder](../market_research_crew_v2/agents/) mein match karo. Phir us task ki `context` list dekho. Isse pata chalega ki agent ko pehle kaunsa material milega.

## 3. Terms jo confuse ho sakte hain

| Term | Yaad rakhne ka tareeka |
| --- | --- |
| Agent | Kaun karega? Role, goal aur approach. |
| Task | Kya banana hai? Instructions aur expected output. |
| Tool | Agent external information kaise la sakta hai? Yahan Serper search ek example hai. |
| Crew | Agents aur tasks ko ek workflow mein organize karta hai. |
| Process | Execution ka order. Yahan sequential hai. |
| Context | Pehle ke kaunse results current task ko milenge? |
| Memory | Kya information future runs ke liye retain hogi? V2 mein crew memory off hai. |
| MVP | Minimum viable product. Sabse chhota useful version jisse main assumption test kar sakein. |

**TAM, SAM aur SOM** ek hi example se yaad rakho. TAM poori possible demand hai. SAM us demand ka woh hissa hai jise tum apni languages, platforms aur region ke saath serve kar sakte ho. SOM usmein se woh realistic share hai jo tum available team aur distribution ke saath capture kar sakte ho.

## Interview practice

### Explain your project in 30 seconds

> I built a CrewAI workflow that evaluates a product idea with five agents. The first three study the market, competitors and customers. A product strategist uses their findings to propose an MVP. A business analyst then combines all four outputs into a recommendation. In the JSONC version, I can inspect each report separately. That helps me trace a weak recommendation back to the research or assumptions behind it.

<details>
<summary>1. Multi-agent aur parallel execution mein kya difference hai?</summary>

Multi-agent ka matlab multiple roles hain. Parallel ka matlab tasks ek hi waqt par chal sakte hain. Yahan competitor ko market ka result aur strategist ko pehle teen results chahiye. Isliye five agents hone ke baad bhi execution sequential hai.

</details>

<details>
<summary>2. V2 mein memory false hai. Phir last agent ko pehle ki research kaise milti hai?</summary>

`context` current run ke task outputs pass karta hai. Final task mein pehle chaar tasks explicitly listed hain. Is handoff ke liye cross-run memory ki zaroorat nahi hai.

</details>

<details>
<summary>3. V2 ke last two agents ke paas search tool kyun nahi hai?</summary>

Unka kaam earlier findings se strategy aur decision banana hai. Isse evidence trace karna aasaan hota hai. Agar source missing hai toh woh agents khud web se gap fill nahi kar sakte. Missing evidence ko flag karna chahiye.

</details>

<details>
<summary>4. Kya max_rpm=1 ka matlab sirf ek search hai?</summary>

Nahi. RPM request frequency se related hai. V2 ke pehle teen task prompts har task ko maximum ek search bolte hain. Compact Python mein `n_results=3` ek query ke results ki setting hai. Ye teen alag cheezein hain.

</details>

<details>
<summary>5. Kya yeh RAG hai?</summary>

Is implementation mein web search aur task context dikhte hain. Koi explicit document chunking, embedding aur vector database pipeline configured nahi dikhti. Interview mein ise tool-assisted multi-agent research workflow kehna precise hai.

</details>

<details>
<summary>6. Agar agent ne competitor ki galat price likhi toh kya karoge?</summary>

V2 mein `competitors.md` se source link kholo. Plan, date aur billing period verify karo. Agar price missing hai toh unknown mark karo. Phir check karo ki us galat price se strategy ya final decision change hua tha ya nahi.

</details>

<details>
<summary>7. Crew improve kaise karoge?</summary>

Har important claim ke saath source URL aur retrieval date rakhunga. Output validation add karunga jisse missing evidence, unsupported numbers aur broken links flag ho sakein. Phir same product brief par versions compare karunga.

</details>

## Quick self-test

Bina code dekhe teen answers bolo. V2 mein kitne agents ko search access hai? Final task ko kitne previous results milte hain? Python crew kitni report files save karta hai?

<details>
<summary>Answers dekho</summary>

Three agents, four previous results, one saved report. V2 ke successful run mein five Markdown files expected hain.

</details>
