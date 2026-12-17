![Concept VFT. Un ochi albastru plutitor, cu butonul de redare în pupilă, citește cu voce tare o postare în română.](docs/assets/vft-banner.png)

# VOICE FACEBOOK TEXT (VFT)

**CONCEPT ȘI ARHITECTURĂ — ÎNAINTE DE ÎNCEPEREA DEZVOLTĂRII**

> **UN SINGUR BUTON. DOAR ASCULTĂ.**  
> Un singur buton — detectare automată — redare.

VFT este o propunere pentru o aplicație gratuită, multilingvă, cu sursă deschisă, care ar citi cu voce tare postări de pe Facebook, articole de pe internet și subtitrări video. Imaginea de mai sus prezintă viitoarea mascotă interactivă din browser. Depozitul conține doar ilustrația de concept și documentația. Toate funcțiile și pachetele sunt în stadiul de proiect.

[English](README.md) · [Deutsch](README.de.md)

## Ochiul albastru plutitor

Mascota originală VFT ar rămâne mereu la îndemână în browser, chiar și când derulezi pagina. **Pupila este butonul de redare.** Gura mascotei s-ar mișca în ritmul vorbirii.

1. **Apasă pentru redare.** VFT ar identifica automat postarea de pe Facebook aflată în prim-plan, ar extrage textul autorului, ar detecta limba, ar alege o voce neuronală offline potrivită și ar începe imediat să citească. Ar omite meniurile, reacțiile, comentariile și postările vecine.
2. **Apasă din nou pentru pauză.** Vocea și mișcarea gurii s-ar opri simultan.
3. **Apasă încă o dată pentru reluare.** Citirea aceleiași postări ar continua de unde ai rămas, chiar dacă ai derulat pagina.

Pentru postarea „Bună dimineața!” din imagine, o singură apăsare ar porni citirea în română. Nu ar fi nevoie să selectezi, să copiezi sau să lipești textul ori să configurezi aplicația.

**Cât mai multă inteligență în interior. Cât mai puțină complexitate pentru utilizator.** Același buton este prevăzut pentru browserele dedicate de pe calculator și Android și pentru extensiile Chrome, Edge și Firefox. Primele limbi propuse sunt româna, germana și engleza. Managerul de voci ar permite instalarea opțională a altor voci.

## Inteligență artificială locală opțională

Ochiul albastru plutitor ar rămâne singurul buton de redare. Piper ar fi vocea, iar Qwen3-4B este primul model propus pentru rolul de „creier” local opțional. Acesta ar putea deosebi un comentariu de textul postării sau identifica trecerea de la o limbă la alta. Postările clare ar fi citite direct. Citirea obișnuită ar funcționa și fără acest model.

Butonul de redare ar porni întotdeauna citirea textului original. Traducerile și rezumatele ar necesita o cerere explicită. Analiza s-ar face pe dispozitiv. Codex ar ajuta la dezvoltare și verificare, fără a participa la citire. Proiectul nu include modele și nu există încă rezultate ale măsurătorilor de performanță.

Documentație în engleză · [Cele două căi de citire](docs/HYBRID-READING-PIPELINE.md) · [Inteligență locală](docs/LOCAL-LLM-INTELLIGENCE.md) · [Gestionarea modelelor IA](docs/AI-MODEL-MANAGER.md)

## Distribuție planificată

Windows EXE și ZIP portabil, Android APK, Linux DEB și TAR.GZ, Python WHL, o extensie Chromium pentru Chrome și Edge și o extensie Firefox.

Documentație în engleză · [Arhitectură](docs/ARCHITECTURE.md) · [Etape de dezvoltare](docs/ROADMAP.md) · [Confidențialitate](docs/PRIVACY.md)

## Drepturi de autor, licențe și independență

> **© 2026 Mihai-Bogdan Simion**<br>
> Fondatorul proiectului VOICE FACEBOOK TEXT (VFT) și inițiatorul conceptului.<br>
> GitHub: [@chatgptopenaiagi](https://github.com/chatgptopenaiagi)<br>
> Proiect dezvoltat cu ajutorul instrumentelor de inteligență artificială ChatGPT și Codex de la OpenAI.<br>
> Documentația originală este disponibilă sub licența [CC BY-SA 4.0](LICENSE).

> Software liber pentru omenire.  
> Recunoaștere pentru creatorii săi.  
> Libertatea de a studia, îmbunătăți și distribui.

Documentația originală este disponibilă sub licența [CC BY-SA 4.0](LICENSE), în măsura în care există drepturi ce pot fi acordate. Vezi [drepturile de autor și atribuirea](COPYRIGHT.md). Pentru viitorul software se propune [GPL-3.0-or-later](docs/LICENSING-STRATEGY.md), sub rezerva verificării compatibilității dependențelor. Modelele vocale și componentele terților își păstrează licențele proprii.

Oamenii au stabilit direcția creativă, iar inteligența artificială a asistat la redactarea documentației. Bannerul generat cu IA și ilustrația mascotei sunt excluse din licența documentației. Sunt rezervate doar drepturile recunoscute de lege. Vezi [contribuția IA](docs/AI-ATTRIBUTION.md) și [proprietatea intelectuală și istoricul proiectului](docs/INTELLECTUAL-PROPERTY.md).

**VOICE FLOATING TEXT — VFT** este denumirea propusă pentru marca independentă. VFT nu este afiliat, susținut sau sponsorizat de Meta Platforms, Facebook ori alți terți. Mărcile terților aparțin titularilor respectivi. Vezi [mărcile](TRADEMARKS.md) și [mențiunile privind terții](THIRD_PARTY_NOTICES.md).
