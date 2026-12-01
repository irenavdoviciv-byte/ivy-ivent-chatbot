# IVy · Opis FAQ baze

Datoteka [IVent_chatbot_190_QA (2).xlsx](IVent_chatbot_190_QA%20%282%29.xlsx) sadrži **190 parova pitanja i očekivanih odgovora na engleskom**, raspoređenih u **14 kategorija namjere** i **120 FAQ skupina**. U bilježnici IVy služi kao baza znanja za dohvat i sastavljanje odgovora.

## Kako je baza nastala

1. Kao izvor sadržaja uzela sam engleske stranice IVenta, zabilježene 8. studenoga 2026. Materijal sam spremila u dokument `IVent_tekst_weba_za_chatbot_2026-11-08.docx`.
2. Uz ChatGPT izradila sam jedan skup od 100 pitanja, a uz Claude drugi skup od 100 pitanja. Skupovi su se temeljili na informacijama s IVentova weba.
3. Claude je spojio dva skupa i izostavio 10 pitanja koja su se već nalazila u drugom skupu. Zadržane su različite formulacije koje mogu voditi do istog odgovora. Završna tablica ima 190 pitanja, a list `Notes` navodi oznake 10 izostavljenih zapisa.

Pitanja su sintetički izrađena za projekt, a njihovi očekivani odgovori temelje se na javnom sadržaju IVentova weba. Baza odražava stanje izvora na datum prikupljanja.

## Listovi i stupci

List `Q&A` sadrži jedan redak po pitanju. List `Notes` bilježi izvore, spajanje skupova, raspodjelu po kategorijama i predloženu podjelu za raniju provjeru.

| Stupac | Značenje |
| --- | --- |
| `ID` | Jedinstvena oznaka retka, od `Q001` do `Q190`. |
| `Intent category` | Oznaka namjere ili teme korisničkog pitanja. |
| `Question (EN)` | Predviđena formulacija korisničkog pitanja na engleskom. |
| `Expected answer (EN)` | Unaprijed pripremljen odgovor na engleskom na temelju izvornog sadržaja. |
| `Answer type` | `Extractive` za odgovor temeljen na sadržaju izvora (181 redak) ili `Contact referral` za upućivanje na kontakt radi detalja (9 redaka). |
| `Source ID` | Interna oznaka jedne ili više izvornih stranica. |
| `Source URL` | Poveznica na stranicu ili više stranica s kojih dolazi informacija. |
| `Suggested split` | Predložena podjela za raniju provjeru. Oznake su `Train` (133), `Validation` (28) i `Test` (29). |
| `Origin` | Podrijetlo zapisa pri spajanju. `Original` označava zapis u početnoj tablici. Za dodani zapis navedena je oznaka retka iz radne datoteke `IVent_QA_100_English.xlsx`. |
| `Paraphrase group` | Oznaka FAQ skupine. Pitanja unutar iste skupine dijele očekivani odgovor i izvor. |
| `Question type` | Način formuliranja pitanja. Oznake `conversational`, `indirect`, `scenario`, `concise` i `direct` popunjene su za 90 dodanih pitanja. |

## Teme i izvori

| Kategorija | Broj pitanja |
| --- | ---: |
| `services` | 30 |
| `process` | 25 |
| `project_examples` | 24 |
| `pricing_terms` | 21 |
| `privacy_data` | 20 |
| `target_clients` | 16 |
| `business_details` | 10 |
| `booking` | 10 |
| `privacy_retention` | 8 |
| `contact` | 8 |
| `cookies` | 8 |
| `about_ivent` | 4 |
| `privacy_rights` | 3 |
| `out_of_scope` | 3 |

Oznake izvora u Excelu

- `EN01` · [Naslovnica IVenta](https://iv-ent.hr/)
- `EN02` · [Poslovni podaci](https://iv-ent.hr/business-details)
- `EN03` · [Obavijest o privatnosti](https://iv-ent.hr/privacy)

## Kako IVy koristi bazu

Završna bilježnica iz lista `Q&A` učitava pitanja, očekivane odgovore, skupine parafraza, kategorije namjere i URL-ove izvora. Provjerava popunjenost tih polja te jesu li odgovor i URL dosljedni unutar svake skupine. Zatim od svake skupine izrađuje jedan zapis za pretraživanje koji objedinjuje sve formulacije pitanja i pripadajući odgovor. Tako se parafraze istog zapisa zajedno indeksiraju.

Primjer je skupina `A13`. Pitanja `Q157` „Will I be charged just for having an initial conversation?” i `Q160` „Is there a fee for the first call?” različitim riječima pitaju plaća li se uvodni razgovor. U tablici imaju isti očekivani odgovor i izvore.

BGE i LangChain dohvaćaju relevantne zapise, a Qwen3 na temelju njih sastavlja odgovor. Završna bilježnica indeksira svih 190 pitanja. Stupac `Suggested split` ostaje dokumentacija ranije provjere, a spremljeni primjeri prikazuju kvalitativno ponašanje prototipa. [Colab bilježnica](../IVy_RAG_Qwen3_FAQ_Gradio_Colab.ipynb) · [Primjeri rezultata](../results/primjeri_rezultata.md)
