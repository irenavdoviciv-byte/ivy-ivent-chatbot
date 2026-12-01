# IVy · Virtualna asistentica IVenta

Završni projekt Irene Vdović za program Stručnjak/inja za umjetnu inteligenciju pri AI centru Lipik.

IVy je prototip chatbota koji posjetiteljima web-stranice IVenta odgovara na pitanja o uslugama, načinu suradnje i uvodnom razgovoru. Odgovore na engleskom sastavlja iz FAQ baze. Kad nema dovoljno podataka, javlja da informacija nije dostupna. Za prepoznat konkretan projekt nudi besplatan uvodni razgovor i poveznicu za rezervaciju.

## Sadržaj repozitorija

| Datoteka | Sadržaj |
| --- | --- |
| [IVy_RAG_Qwen3_FAQ_Gradio_Colab.ipynb](IVy_RAG_Qwen3_FAQ_Gradio_Colab.ipynb) | Colab bilježnica s RAG kodom, spremljenim izlazima i Gradio sučeljem |
| [requirements.txt](requirements.txt) | Python biblioteke i rasponi verzija iz bilježnice |
| [IVent_chatbot_190_QA (2).xlsx](data/IVent_chatbot_190_QA%20%282%29.xlsx) | Izvorna engleska FAQ baza iz mape `data/` |
| [data/Opis baze podataka_README.md](data/Opis baze podataka_README.md) | Nastanak baze, izvori, opis stupaca i način korištenja |
| [primjeri_rezultata.md](results/primjeri_rezultata.md) | Šest spremljenih izlaza za pregled bez pokretanja koda |

## Podaci i priprema

FAQ baza izrađena je iz engleskog sadržaja IVentova weba, zabilježenog 8. studenoga 2026. Obuhvaća naslovnicu, poslovne podatke i obavijest o privatnosti. Dva početna skupa od po 100 pitanja izrađena su uz ChatGPT i Claude. Claude ih je spojio i uklonio 10 duplikata. [Opis nastanka i strukture baze](data/README.md)

U listu `Q&A` nalazi se 190 pitanja s očekivanim odgovorima, kategorijama namjere, URL-ovima izvora i oznakama skupina parafraza. Bilježnica provjerava popunjenost podataka i ujednačenost odgovora i izvora unutar svake skupine. Od svih 190 pitanja izrađuje 120 zapisa za dohvat. Svaki zapis uključuje pitanje ili njegove parafraze i zajednički odgovor. U zadanom pokretanju koristi se Excel, uz postavku `USE_WORD = False`.

## Pristup i modeli

1. **Jezik i namjera.** Funkcija `answer_ivy` za upite od najmanje tri riječi pokušava prepoznati jezik bibliotekom `langdetect`. Kad prepozna drugi jezik, traži da se pitanje postavi na engleskom. Zatim provjerava opisuje li upit konkretan projekt za koji može ponuditi uvodni razgovor.
2. **Dohvat.** BGE pretvara upit i FAQ zapise u vektore. LangChainov `InMemoryVectorStore` rangira zapise prema kosinusnoj sličnosti za cijeli upit i njegove dijelove. Bilježnica uz prag 0,55 zadržava do šest različitih zapisa.
3. **Generiranje uz dohvat (RAG).** Qwen3 sastavlja odgovor iz dohvaćenih zapisa. Kod provjerava da numerirane oznake izvora postoje u dohvaćenom kontekstu i kod upita za točnu cijenu provjerava iznose. U izlazima bilježnice odgovor sadržava numerirane oznake citata i zaseban popis izvora.

Modeli se preuzimaju pri prvom pokretanju i upotrebljavaju se bez dodatnog treniranja. Zadana postavka `COMPARE_BASELINE = False` učitava samo Qwen3. Ista ćelija omogućuje opcionalnu usporedbu s Qwen2.5 na istim pitanjima i zapisima. [BGE small English v1.5](https://huggingface.co/BAAI/bge-small-en-v1.5) · [Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) · [Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct)

## Gradio sučelje

Gradio prikazuje IVy kao web-chat u pregledniku. Funkcija `chat_with_ivy` prosljeđuje trenutnu poruku postojećoj funkciji `answer_ivy`. Sučelje uklanja numerirane oznake izvora iz prikazanog odgovora, a kod prepoznatog projektnog upita prikazuje poveznicu za besplatan uvodni razgovor. Prethodne poruke ostaju vidljive u sučelju, dok se odgovor temelji na trenutnom upitu.

## Pokretanje u Google Colabu

1. Preuzmi bilježnicu i Excel `IVent_chatbot_190_QA (2).xlsx` iz mape `data/`.
2. Učitaj bilježnicu u Google Colab, odaberi GPU u postavkama okruženja i pokreni ćelije redom. Internetska veza potrebna je za instaliranje biblioteka i preuzimanje modela. [Google Colab](https://colab.research.google.com/)
3. Kad ćelija **Učitavanje izvora** zatraži datoteku, prenesi Excel pod točnim nazivom `IVent_chatbot_190_QA (2).xlsx`. Ako je Excel već u radnoj mapi Colaba, bilježnica ga učitava izravno.
4. Nakon ćelije **3. Sastavi odgovor iz dohvaćenih zapisa** možeš prijeći izravno na zadnje dvije ćelije. Ćelije **4. Usporedi odgovore** i **5. Postavi svoje pitanje** služe provjeri u bilježnici.
5. Pokreni ćeliju koja instalira `gradio`, zatim posljednju ćeliju s `demo.launch(share=True)`. Ona po potrebi učitava Qwen3 i otvara sučelje u Colabu. Možeš ga otvoriti i preko privremene javne poveznice koju Colab ispiše pri pokretanju.

## Rezultati i ograničenja

Spremljeni izlazi prikazuju spajanje informacija o besplatnom razgovoru i dogovoru cijene, odgovor o načinu suradnje, poruku o neobjavljenoj satnici, upit izvan područja IVenta, poruku o nedostupnom podatku o tjednom angažmanu i poziv na uvodni razgovor za konkretan projekt. [Primjeri rezultata](results/primjeri_rezultata.md)

Primjeri daju kvalitativan uvid u rad prototipa. Tablična provjera izravno poziva generator, a pravila za jezik i namjeru primjenjuju se kroz funkciju `answer_ivy`. Valjana oznaka citata sama ne potvrđuje da izvor podupire svaku tvrdnju. Kratki upiti prolaze bez provjere jezika, a dulji se mogu pogrešno klasificirati.
