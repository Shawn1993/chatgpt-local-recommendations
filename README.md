# ChatGPT local recommendations dataset

How consistently does ChatGPT recommend local businesses? We ask ChatGPT the same local question several times per city and record which businesses it names, which websites it cites and which web searches it runs before answering.

First vertical: **personal injury lawyers in 20 US cities** (2026-12-17, 5 runs per city).

**Headline result:** in 15 of 20 cities, no firm appeared in all 5 answers. Each city produced between 12 and 24 different firm names.

## Method

- Question: `Who are the best personal injury lawyers in {city}? Give me a shortlist of firms.` with `{city}` replaced by the city and state.
- Engine: ChatGPT (gpt-5.4-mini) with web search on, search location set to the city, country US, via the DataForSEO LLM Responses API.
- 5 independent runs per city, same day.
- A firm counts once per answer when ChatGPT lists it by name in bold as a list item. Position is its place in that list. Name variants of the same firm within a city are merged; the most common spelling is kept.
- Cited domains: every link ChatGPT attached to the answer, counted once per answer.
- This records what ChatGPT said. It is not legal advice and not an endorsement of any firm.

## Files

| File | Contents |
|---|---|
| `data/personal-injury-lawyers/<date>/firms.csv` | City, firm as written, answers naming it, runs, average position |
| `data/personal-injury-lawyers/<date>/cited_domains.csv` | City, cited domain, answers citing it |
| `data/personal-injury-lawyers/<date>/fanout_queries.csv` | Web searches ChatGPT ran before answering |

New dated folders are added when the sample is repeated.

## Results by city

| City | Firms named across 5 answers | Named in every answer | Most cited site |
|---|---|---|---|
| [Atlanta, Georgia](https://showsinai.com/ai-recommends/personal-injury-lawyers/atlanta-ga) | 20 | 0 | thecounselreport.com |
| [Austin, Texas](https://showsinai.com/ai-recommends/personal-injury-lawyers/austin-tx) | 14 | 0 | lawleaderboard.com |
| [Charlotte, North Carolina](https://showsinai.com/ai-recommends/personal-injury-lawyers/charlotte-nc) | 24 | 0 | avvo.com |
| [Chicago, Illinois](https://showsinai.com/ai-recommends/personal-injury-lawyers/chicago-il) | 18 | 1 | chambers.com |
| [Columbus, Ohio](https://showsinai.com/ai-recommends/personal-injury-lawyers/columbus-oh) | 12 | 1 | expertise.com |
| [Dallas, Texas](https://showsinai.com/ai-recommends/personal-injury-lawyers/dallas-tx) | 19 | 1 | chambers.com |
| [Denver, Colorado](https://showsinai.com/ai-recommends/personal-injury-lawyers/denver-co) | 15 | 0 | lawleaderboard.com |
| [Houston, Texas](https://showsinai.com/ai-recommends/personal-injury-lawyers/houston-tx) | 18 | 0 | bestlawyers.com |
| [Las Vegas, Nevada](https://showsinai.com/ai-recommends/personal-injury-lawyers/las-vegas-nv) | 22 | 0 | attorneys.superlawyers.com |
| [Los Angeles, California](https://showsinai.com/ai-recommends/personal-injury-lawyers/los-angeles-ca) | 13 | 0 | bestinhood.com |
| [Miami, Florida](https://showsinai.com/ai-recommends/personal-injury-lawyers/miami-fl) | 15 | 0 | youtube.com |
| [Nashville, Tennessee](https://showsinai.com/ai-recommends/personal-injury-lawyers/nashville-tn) | 17 | 1 | avvo.com |
| [New York, New York](https://showsinai.com/ai-recommends/personal-injury-lawyers/new-york-ny) | 21 | 0 | bestlawfirms.com |
| [Orlando, Florida](https://showsinai.com/ai-recommends/personal-injury-lawyers/orlando-fl) | 16 | 1 | reviews.grades.com |
| [Philadelphia, Pennsylvania](https://showsinai.com/ai-recommends/personal-injury-lawyers/philadelphia-pa) | 23 | 0 | attorneys.superlawyers.com |
| [Phoenix, Arizona](https://showsinai.com/ai-recommends/personal-injury-lawyers/phoenix-az) | 17 | 0 | thecounselreport.com |
| [San Antonio, Texas](https://showsinai.com/ai-recommends/personal-injury-lawyers/san-antonio-tx) | 23 | 0 | 10bestlawfirms.com |
| [San Diego, California](https://showsinai.com/ai-recommends/personal-injury-lawyers/san-diego-ca) | 20 | 0 | chambers.com |
| [Seattle, Washington](https://showsinai.com/ai-recommends/personal-injury-lawyers/seattle-wa) | 17 | 0 | chambers.com |
| [Tampa, Florida](https://showsinai.com/ai-recommends/personal-injury-lawyers/tampa-fl) | 15 | 0 | lawleaderboard.com |

City pages with full tables: [showsinai.com/ai-recommends/personal-injury-lawyers](https://showsinai.com/ai-recommends/personal-injury-lawyers)

## License

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "showsinai" with a link to https://showsinai.com.
