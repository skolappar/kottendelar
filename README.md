# Kotten delar lika – kompisar och turordning

Kotten delar lika – kompisar och turordning is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://kottendelar.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/kottendelar

> Dela äpplen lika mellan kompisar, se vems tur det är och välj snälla sätt att vara en bra kompis. Allt läses upp – för 3–5 år.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Dela äpplen lika mellan kompisar, se vems tur det är och välj snälla sätt att vara en bra kompis. Allt läses upp – för 3–5 år.

![Kotten delar lika – kompisar och turordning](https://www.skolappar.org/images/147cf0977d0381d04506a0a4854236a3.png)

**Spela:** https://kottendelar.skolappar.org · **På Skolappar:** [skolappar.org/app/kottendelar](https://www.skolappar.org/app/kottendelar) · öppen källkod (MIT)

## Om appen

Kotten delar lika är en app för förskolan där barnet drar äpplen från korgen till två eller tre kompisar tills alla har lika många, och Kotten kollar: har alla lika många? När ett äpple blir över får barnet välja att dela det på mitten eller spara det – båda är rätt. I Vems tur? turas kompisarna om att gunga, och i Snälla val möter barnet vardagssituationer – en kompis har ingen leksak, har ramlat, vill vara med – och väljer bland bilder, med en fråga för den vuxna att prata om. Allt läses upp, inget kräver läsning, och det finns ingen tid och inget att förlora.

## Läroplanen

Kotten delar lika är gjord för förskolan och utgår från förskolans läroplan, Lpfö 18.

- Matematik: utvecklar sin förmåga att använda matematiska begrepp och resonera om antal – dela
  lika, jämföra antal ("lika många"), vad man gör med det som blir över.
- Normer och värden: utvecklar sin förmåga att ta hänsyn till och leva sig in i andra människors
  situation och vilja hjälpa andra – rättvisa, turtagning, empati.
- Samspel: utvecklar sin förmåga att fungera i grupp, hantera konflikter och förstå rättigheter och
  skyldigheter – turas om, låta andra vara med.

## Om Skolappar

Kotten delar lika är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lpfö 18 för förskolan, Lgr22 för grundskolan), är gratis att använda och är öppen källkod. Kotten delar lika körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## The four activities

- **Dela lika** – drag (or tap) apples from the basket to two or three friends until everyone has
  the same: 2, 4, 6 apples between two, then 3 and 6 between three. When no one can get one more,
  Kotten checks "Har alla lika många?"; after that the child can ask Kotten again. After two checks
  that are not equal, Kotten shares them out.
- **Ett blir över** – 3, 5 and 7 apples between two friends: one is left over. Two picture choices,
  both right: cut it in the middle (each friend gets a half) or save it for later.
- **Vems tur?** – a swing: who has not swung yet (the others have a ✓), and who comes next in a row
  of friends taking turns (A B A B ?, A B C A B ?).
- **Snälla val** – four situations (a friend has no toy, has fallen, wants to join in, two want the
  same swing) with three pictures each: two kind ways and one that is not. A not-kind choice gets
  "Hur känns det för kompisen då?"; after a kind one the adult text shows a question to talk about,
  and the arrow goes on.

Rounds of 4–5 tasks, then Kotten cheers and the child can play again. No timer, no score, no
losing. Everything the child needs is spoken (recorded lines in `ljud/`, voice OmniVoice through
Shipholm's `speak`) and shown with pictures; the text on screen is for the adult.

## Files

- `index.html`, `style.css`, `app.js` (engine: screens, drag-and-drop, speech, Kotten's moods),
  `tasks.js` (the content)
- `ljud/*.mp3` + `ljud/lines.json` – the recorded lines (Shipholm `speak`, voice `omni`;
  attribution shown in "För vuxna")
- `bilder/*.svg` – pictures drawn with Shipholm's `draw` (friends, apples, scenes)
- `kotten/*.svg` – the official Kotten pictures from skolappar.org/kotten/
- `card.png` – the catalogue card

## Privacy

No account, no tracking beyond Skolappar's anonymous snippet (`kotten.js`); only the sound setting is
kept, in `localStorage` on the device.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
