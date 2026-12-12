# Strålkollen

Vad stoppar alfa-, beta- och gammastrålning – och är strålningen joniserande? Fysik åk 7–9.

![Strålkollen](public/kort.png)

**Spela:** https://stralkollen.skolappar.org · **På Skolappar:** [skolappar.org/app/stralkollen](https://www.skolappar.org/app/stralkollen) · öppen källkod (MIT)

## Om appen

Strålkollen tränar de tre strålslagen och vad som skyddar mot dem. Varje uppgift visar ett ämne – ett strålslag, ett material eller en källa – och under den ligger två eller tre svarskort. Ett tryck räcker.

Tre nivåer, fem uppgifter i varje:
• Nivå 1 – vilken skärm stoppar strålningen? Alfastrålning stoppas av ett papper, betastrålning av en aluminiumplåt och gammastrålning av en tjock skärm av bly eller betong.
• Nivå 2 – vänder på frågan: materialet är givet och eleven väljer det strålslag som stoppas.
• Nivå 3 – handlar om riskerna: är strålningen joniserande eller inte? Röntgen, radon och gammastrålning är joniserande; mobiltelefon, mikrovågsugn och radio är inte.

Rätt svar ger en stjärna (om det kom på första försöket) och en förklaring som säger varför. Fel svar kostar ingen stjärna: appen förklarar först, och efter två försök pulserar rätt kort.

Appen lär: skillnaden mellan partikelstrålning (alfa och beta) och elektromagnetisk strålning (gamma), hur långt varje strålslag når och vilken skärm som behövs, samt skillnaden mellan joniserande strålning – som kan slå loss elektroner från atomer och skada celler – och icke-joniserande strålning, vars energi är för låg för det.

Allt ritas i kod och allt ljud är inspelat (svensk röst, mp3) – appen fungerar också med ljudet avstängt, för frågan står också som text. Ingen inloggning, ingen reklam, inga länkar ut. Källor: Skolverket Lgr22, centralt innehåll fysik åk 7–9 (FY.7-9.1.5).

## Läroplanen

Strålkollen följer Lgr22 och tränar det här centrala innehållet:

- **Fysik, åk 7–9 – Fysiken i naturen och samhället:** Partikelstrålning och elektromagnetisk strålning, deras användningsområden och risker. (FY.7-9.1.5)

## Om Skolappar

Strålkollen är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Strålkollen körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
