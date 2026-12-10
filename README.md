# AI-Workshop-n8n-Workflows

Voorbeeldflows voor de n8n-workshops van [i-LUDUS](https://i-ludus.net) (o.a. VIVES, Applied AI in Business).
De flows bouwen stap voor stap op: van een eerste test-flow, over chatbots en AI Agents met tools, tot een volledige RAG-oplossing met Qdrant.

Elke flow bevat sticky notes die de blokken uitleggen, en waar zinvol ook oefeningen.

## Overzicht van de flows

| # | Bestand | Wat leer je? | Trigger | Belangrijkste nodes |
|---|---------|--------------|---------|---------------------|
| 01 | `WORKSHOP 01 - Eerste test Dietrich.json` | Kennismaking met n8n: een flow uitvoeren en data bekijken | Manual Trigger | Edit Fields (Set) |
| 02 | `WORKSHOP 02 - Chat  Dietrich.json` | Een eerste chatbot met een AI Agent | Chat Trigger | AI Agent, OpenRouter Chat Model |
| 03 | `WORKSHOP 03 - OpenRouter  Aantal verbruikte en beschikbare requests.json` | Een API aanroepen met HTTP Request en het resultaat tonen in een formulier | Form Trigger | HTTP Request (`/api/v1/key`), Form |
| 04 | `WORKSHOP 04 - Embedding - Van tekst naar embedding vector.json` | Wat is een embedding? Tekst omzetten naar een vector | Form Trigger | HTTP Request (`/api/v1/embeddings`), Form |
| 05 | `WORKSHOP 05 - WIKI en METEO AI Agent.json` | AI Agent die zelf tools kiest, met geheugen | Chat Trigger | AI Agent, Simple Memory, Calculator, Wikipedia, HTTP Request Tool (Open-Meteo) |
| 06 | `WORKSHOP 06 - AI Agent - Reisadvies.json` | AI Agent die in stappen werkt en antwoordt in een vaste JSON-structuur | Form Trigger | AI Agent, Think Tool, HTTP Request Tools (Nager.Date, Frankfurter), Code Tool, Structured Output Parser |
| 07 | `WORKSHOP 07 - RAG - Vector DB - Qdrant  - Upsert flow.json` | RAG deel 1: een document inladen in een vector database | Form Trigger (bestand) | Qdrant Vector Store (insert), Default Data Loader, Recursive Character Text Splitter, Embeddings |
| 08 | `WORKSHOP 08 - DVLP_RAG_Qdrant_Query.json` | RAG deel 2: vragen stellen aan je eigen documenten, met bronvermelding | Chat Trigger | AI Agent, Simple Memory, Qdrant Vector Store (retrieve-as-tool), Embeddings |

Extra bestand:

- `Personeelshandboek.pdf` – voorbeelddocument om in te laden met flow 07 en te bevragen met flow 08.

## Details per flow

### 01 – Eerste test
De eenvoudigste flow: een Manual Trigger en een Edit Fields-node. Klik op **Execute workflow** en bekijk de output van elke node.

### 02 – Chat
Een AI Agent achter een Chat Trigger, met een gratis model via OpenRouter. Test via **Open chat**.

### 03 – OpenRouter: verbruikte en beschikbare requests
Vraagt via de OpenRouter-API (`GET https://openrouter.ai/api/v1/key`) op hoeveel requests en credits je verbruikt hebt en nog beschikbaar hebt, en toont het resultaat in een formulier.

### 04 – Embedding: van tekst naar vector
Een formulier vraagt een tekst; een HTTP Request stuurt die naar `https://openrouter.ai/api/v1/embeddings` (model `nvidia/nemotron-3.5-embed-1b:free`). Het resultaat is een vector van 2.048 getallen. Zo zie je wat een embeddingmodel eigenlijk doet.

### 05 – WIKI en METEO AI Agent
Een AI Agent die **zelf beslist** welke tool hij gebruikt:
- **Rekenmachine** voor exacte berekeningen
- **Wikipedia** voor feitenkennis
- **Weerbericht** via de gratis Open-Meteo API (de agent vult latitude en longitude zelf in met `$fromAI`)

Simple Memory onthoudt de laatste 10 berichten per sessie, zodat vervolgvragen werken. Bekijk na elke vraag de **Logs** om te zien welke tools gekozen werden.

💡 Oefening: voeg zelf een tool toe.

### 06 – AI Agent: Reisadvies
Een formulier vraagt land, vertrekdatum, aantal dagen, budget en reisstijl. De agent werkt een vaste werkwijze af: plannen → info opzoeken → rekenen → controleren → antwoorden.
- **Denkkladje** (Think Tool): plannen en controleren
- **Feestdagen** via Nager.Date
- **Wisselkoers** via Frankfurter (ECB-koersen)
- **Budgetcalculator** (Code Tool)
- **Structured Output Parser**: het antwoord komt altijd in dezelfde JSON-structuur en wordt als resultaatpagina getoond.

### 07 – RAG: Upsert-flow (Qdrant)
**Formulier → inlezen → in stukken knippen → embedden → opslaan in Qdrant**

| Instelling | Waarde |
|------------|--------|
| Collectie | `Human_Resources` |
| Embeddingmodel | `@cf/baai/bge-m3` (Cloudflare Workers AI) – **1024 dimensies**, meertalig |
| Chunks | 800 tekens, 150 tekens overlap |
| Bestandstypes | PDF, DOCX, TXT (loader `auto`) |
| Metadata (payload) | bestandsnaam, bestandstype, uploadmoment, bron |

### 08 – RAG: Query-flow (Qdrant)
**Vraag → AI Agent → Kennisbank-tool zoekt in Qdrant → antwoord met bron**

| Instelling | Waarde |
|------------|--------|
| Collectie | `Human_Resources` (gevuld met flow 07) |
| Embeddingmodel | `@cf/baai/bge-m3` – 1024 dimensies, **identiek aan de upsert-flow** |
| Retrieval | Qdrant Vector Store als tool, Top K = 5 |
| Chatmodel | gratis model via OpenRouter |
| Geheugen | Simple Memory, laatste 10 berichten |

De system message verplicht de agent om eerst te zoeken, enkel op de gevonden fragmenten te antwoorden en de bron te vermelden.

💡 Oefeningen: zet Top K op 1 of 10; vervang het embeddingmodel door een ander en kijk wat er misgaat.

> ⚠️ De upsert-flow en de query-flow van één collectie moeten **altijd hetzelfde embeddingmodel** (en dus dezelfde vectordimensie) gebruiken. Anders vindt Qdrant geen zinvolle resultaten of geeft het een dimensiefout.

## Aan de slag

1. **Importeren** – Open n8n, maak een nieuwe workflow en kies **⋯ → Import from File** (of plak de JSON-inhoud rechtstreeks in de editor).
2. **Credentials koppelen** – De JSON-bestanden bevatten géén API-keys. Maak zelf de credentials aan en koppel ze aan de nodes:

   | Credential | Type in n8n | Gebruikt in | Hoe krijg je die? |
   |------------|-------------|-------------|-------------------|
   | OpenRouter | OpenRouter API | 02 – 08 | Gratis account op [openrouter.ai](https://openrouter.ai) → API key |
   | Cloudflare Workers AI | OpenAI API (Base URL `https://api.cloudflare.com/client/v4/accounts/<ACCOUNT_ID>/ai/v1`) | 07, 08 | Cloudflare-account → Workers AI → API token |
   | Qdrant | Qdrant API | 07, 08 | Gratis cluster op [Qdrant Cloud](https://cloud.qdrant.io) of eigen Docker-instantie → URL + API key |

   Flows 03 en 04 gebruiken de OpenRouter-credential in een HTTP Request-node (Authentication → Predefined Credential Type → OpenRouter).
3. **Qdrant-collectie** – Voor flows 07 en 08 heb je een collectie `Human_Resources` nodig met vectorgrootte **1024** en distance **Cosine**. Maak ze aan in het Qdrant-dashboard, of pas de collectienaam in beide flows aan.
4. **Testen** – Gebruik **Execute workflow** (manual/form trigger) of **Open chat** (chat trigger). Volg de RAG-flows in volgorde: eerst 07 (upload `Personeelshandboek.pdf`), daarna 08.

## Gratis modellen via OpenRouter

De chatflows gebruiken een gratis model (`nvidia/nemotron-3-ultra-550b-a55b:free`). Gratis modellen hebben rate limits en kunnen verdwijnen. Krijg je een fout, kies dan in de Chat Model-node een ander model met `:free` in de naam. Met flow 03 controleer je hoeveel requests je nog over hebt.

## Contact

Vragen of een workshop op maat? Neem contact op via [i-ludus.net](https://i-ludus.net).
