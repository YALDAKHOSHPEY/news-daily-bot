# 📰 Daily News Bot - 48+ Commits Daily

**Last Update:** 2026-12-06 00:31:21

**Total News:** 12

**Sources:** Hacker News, Al Jazeera, NASA, BBC

---

## 📰 Latest News

### 1. DKIM was introduced at a unlucky time; or, happy 20 years of CVE-2008-0166

**Source:** Hacker News

**Category:** technology

**Description:**
<p>Article URL: <a href="https://dreamstation.systems/personal/dkimdebian.html">https://dreamstation.systems/personal/dkimdebian.html</a></p>
<p>Comments URL: <a href="https://news.ycombinator.com/item?id=50776787">https://news.ycombinator.com/item?id=50776787</a></p>
<p>Points: 78</p>
<p># Comments: 9</p>

🔗 **Read more:** [https://dreamstation.systems/personal/dkimdebian.html](https://dreamstation.systems/personal/dkimdebian.html)

---

### 2. Show HN: Ibex a C++ engine for Polars and standalone DSL

**Source:** Hacker News

**Category:** technology

**Description:**
<p>IbexEngine is an alternative execution engine for Polars, using an approach similar to cuDF's. Write a lazy Polars pipeline, collect() them with the IbexEngine() and get a Polars DataFrame:<p><pre><code>    from ibex_polars import IbexEngine

    df = query.collect(engine=IbexEngine())  # df: pl.DataFrame
</code></pre>
The results below are against Polars 2.2 streaming:<p>- h2o groupby: 2.2x faster on 1 core, 1.6x on 8<p>- PDS-H SF-10: 5–8% faster (total 6.53s vs 6.83s on 8 cores)<p>- h2o joins: 27% faster on 1 core, 13% slower on 8<p>Of 3,519 queries from Polars' test suite, 2,320 match Polars exactly. The remaining 1,199 are rejected. Ibex doesn't support columns containing lists and supports a smaller number of int types, forcing most of the refusals. In practice, this shouldn't matter too much. Unsupported plans raise NotImplementedError before query execution so you don't waste time with late runtime errors. For a quick start:<p><pre><code>    try:

        df = query.collect(engine=IbexEngine())

    except NotImplementedError:

        df = query.collect(engine="streaming")
</code></pre>
Caveats: experimental, single person, LLM's, and pinned to exactly Polars 2.2.0 because it uses Polars' internal plan format. Wheels for Linux, Windows and macOS:<p><pre><code>    pip install ibex-polars --find-links https://github.com/bobjansen/Ibex/releases/expanded_assets/v0.6.0
</code></pre>
The Ibex DSL itself is a statically typed DataFrame language (without loops) written in C++, with a REPL and C++23 code generation. I think Ibex itself is amazing but the Polars engine is the quickets way to try it on your existing projects.</p>
<hr />
<p>Comments URL: <a href="https://news.ycombinator.com/item?id=50776426">https://news.ycombinator.com/item?id=50776426</a></p>
<p>Points: 11</p>
<p># Comments: 6</p>

🔗 **Read more:** [https://ibexlang.org/polars.html](https://ibexlang.org/polars.html)

---

### 3. Yes, P-256 is probably cooked

**Source:** Hacker News

**Category:** technology

**Description:**
<p>Article URL: <a href="https://www.int08h.com/post/how-cooked-are-your-keys/">https://www.int08h.com/post/how-cooked-are-your-keys/</a></p>
<p>Comments URL: <a href="https://news.ycombinator.com/item?id=50775795">https://news.ycombinator.com/item?id=50775795</a></p>
<p>Points: 79</p>
<p># Comments: 31</p>

🔗 **Read more:** [https://www.int08h.com/post/how-cooked-are-your-keys/](https://www.int08h.com/post/how-cooked-are-your-keys/)

---

### 4. US military executes Fort Hood attacker by firing squad

**Source:** BBC

**Category:** world

**Description:**
The execution, the first carried out by the US military since 1961, had been the subject of a years-long legal battle.

🔗 **Read more:** [https://www.bbc.co.uk/news/articles/cv8e0507432jo?at_medium=RSS&at_campaign=rss](https://www.bbc.co.uk/news/articles/cv8e0507432jo?at_medium=RSS&at_campaign=rss)

---

### 5. MI6 chief accuses Russia of sabotage, assassinations and cyber attacks

**Source:** BBC

**Category:** world

**Description:**
In a surprise speech in Doha, Blaise Metreweli warns that in 2027 she sees a "world of unpeace" that is "complex, contested" and "on an escalatory path".

🔗 **Read more:** [https://www.bbc.co.uk/news/articles/c63rgz4d957qo?at_medium=RSS&at_campaign=rss](https://www.bbc.co.uk/news/articles/c63rgz4d957qo?at_medium=RSS&at_campaign=rss)

---

### 6. Keep AI under human control or risk extinction, Anthropic investor warns

**Source:** BBC

**Category:** world

**Description:**
Billionaire Jaan Tallinn tells the BBC if governments do not act on Artifical Intelligence he expects "human extinction in the next few years".

🔗 **Read more:** [https://www.bbc.co.uk/news/articles/c6wy48yv4xw7o?at_medium=RSS&at_campaign=rss](https://www.bbc.co.uk/news/articles/c6wy48yv4xw7o?at_medium=RSS&at_campaign=rss)

---

### 7. US Army executes Nidal Hasan by firing squad at Fort Hood

**Source:** Al Jazeera

**Category:** world

**Description:**
US Army executes Nidal Hasan by firing squad at Fort Hood

🔗 **Read more:** [https://www.aljazeera.com/video/newsfeed/2026/12/5/us-army-executes-nidal-hasan-by-firing-squad-at-fort-hood?traffic_source=rss](https://www.aljazeera.com/video/newsfeed/2026/12/5/us-army-executes-nidal-hasan-by-firing-squad-at-fort-hood?traffic_source=rss)

---

### 8. Protesters carry ‘coffins’ in march against UK immigration reforms

**Source:** Al Jazeera

**Category:** world

**Description:**
Protesters marched in London against UK immigration reforms due to take effect in January.

🔗 **Read more:** [https://www.aljazeera.com/video/newsfeed/2026/12/5/protesters-carry-coffins-in-march-against-uk-immigration-reforms?traffic_source=rss](https://www.aljazeera.com/video/newsfeed/2026/12/5/protesters-carry-coffins-in-march-against-uk-immigration-reforms?traffic_source=rss)

---

### 9. Hezbollah supporters block roads in protest over disarmament

**Source:** Al Jazeera

**Category:** world

**Description:**
Hezbollah supporters block roads in protest over disarmament

🔗 **Read more:** [https://www.aljazeera.com/video/newsfeed/2026/12/5/hezbollah-supporters-block-roads-in-protest-over-disarmament?traffic_source=rss](https://www.aljazeera.com/video/newsfeed/2026/12/5/hezbollah-supporters-block-roads-in-protest-over-disarmament?traffic_source=rss)

---

### 10. Tropical Cyclone Xavier

**Source:** NASA

**Category:** nature

**Description:**
Natural event: Severe Storms

🔗 **Read more:** [https://eonet.gsfc.nasa.gov/api/v3/events/EONET_26868](https://eonet.gsfc.nasa.gov/api/v3/events/EONET_26868)

---

### 11. Tropical Cyclone Bertrand

**Source:** NASA

**Category:** nature

**Description:**
Natural event: Severe Storms

🔗 **Read more:** [https://eonet.gsfc.nasa.gov/api/v3/events/EONET_26869](https://eonet.gsfc.nasa.gov/api/v3/events/EONET_26869)

---

### 12. Prescribed Fire CON Rock Creek 01 RX, Escambia, Alabama

**Source:** NASA

**Category:** nature

**Description:**
Natural event: Wildfires

🔗 **Read more:** [https://eonet.gsfc.nasa.gov/api/v3/events/EONET_26866](https://eonet.gsfc.nasa.gov/api/v3/events/EONET_26866)

---


**Built with ❤️ by GitHub Actions**