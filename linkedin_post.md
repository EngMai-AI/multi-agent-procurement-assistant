## English

I built a Multi-Agent Procurement Assistant with CrewAI. 🛒

You describe what the company needs ("20 laptops, 24,000 USD, 16 GB RAM, 2-year warranty…") and five agents do the rest:

1️⃣ Requirements Analyst – turns the request into measurable specs
2️⃣ Search Agent – finds product pages with Tavily
3️⃣ Data Collector – reads price, specs and warranty (ScrapeGraph + Tavily Extract fallback)
4️⃣ Analyst – ranks by price, specs, warranty and reputation using the company policy
5️⃣ Report Writer – generates a clean HTML procurement report

What I learned:
• Let the LLM do judgement, let Python do math. Budget checks, warranty checks and ranking are plain code.
• Every price is verified against the page text. If it isn't on the page, the product is excluded.
• The most honest result is sometimes "nothing meets the policy" – and the report says exactly why.
• Free-tier LLMs fail (503/429), so the pipeline falls back across models and page readers.

Code + sample report: <GITHUB LINK>

#AI #CrewAI #MultiAgent #Python #Procurement #LLM #AgenticAI

## العربية

عملت Multi-Agent Procurement Assistant بـ CrewAI 🛒

بتكتب احتياج الشركة (مثلًا: 20 لابتوب، ميزانية 24,000 دولار، ضمان سنتين) و5 agents يكملوا الباقي:
1️⃣ يحلل المتطلبات 2️⃣ يبحث بـ Tavily 3️⃣ يقرأ السعر والمواصفات والضمان 4️⃣ يقارن ويرتب حسب سياسة الشركة 5️⃣ يكتب تقرير HTML احترافي

أهم ما اتعلمته:
• الـ LLM للحكم والتقدير، وPython للحسابات.
• كل سعر بيتأكد منه في نص الصفحة، ولو مش موجود المنتج بيتستبعد.
• أحيانًا أصدق نتيجة هي "مفيش منتج مطابق للسياسة"، والتقرير بيوضح السبب.

الكود والتقرير: <GITHUB LINK>
