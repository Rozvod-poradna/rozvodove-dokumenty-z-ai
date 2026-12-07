---
pretty_name: "Rozvodové dokumenty z AI: co v nich chybí / AI-made Czech divorce documents: what goes wrong"
license: cc-by-4.0
language:
- cs
- en
size_categories:
- n<1K
task_categories:
- question-answering
tags:
- legal
- czech
- divorce
- family-law
- llm-evaluation
configs:
- config_name: problems
  default: true
  data_files: problems.jsonl
- config_name: qa
  data_files: qa.jsonl
- config_name: questions
  data_files: questions.csv
---

# Rozvodové dokumenty z AI: co v nich chybí a proč samy nestačí

Česky | [English below](#ai-made-czech-divorce-documents-what-goes-wrong-and-why-they-are-not-enough)

**Rozvodové dokumenty připravené jen obecnou AI (ChatGPT, Claude, Gemini a podobně) nejsou dobrý nápad.** AI pomůže situaci pochopit, dokument k soudu jen z ní ale nedělejte. Může použít právo zrušené k 1. 1. 2026, vynechat povinnou dohodu, určit nesprávný soud a na tutéž otázku odpovědět podruhé opačně. Člověk bez právních znalostí to obvykle nepozná, protože dokument vypadá hotově. Bezpečnější je nechat si dokumenty připravit službou, která vychází z platného českého práva, a ve složitějších případech je dát zkontrolovat právníkovi.

Níže je 20 konkrétních problémů, u každého správné řešení podle českého práva, a odpovědi na nejčastější otázky. Podrobněji: https://www.rozvod-poradna.cz/rozvodove-dokumenty-z-ai

### Nejdůležitější čísla

- **43 z 348** odpovědí (12,4 %) uvedlo jako platnou podmínku šesti měsíců odloučení, zrušenou k 1. 1. 2026.
- **36 z 348** odpovědí (10,3 %) určilo soud bez výjimky pro rodiče nezletilých dětí.
- **Nejméně 7 ze 174** dvojic odpovědí si protiřečilo: tentýž asistent, tatáž otázka, opačné tvrzení.
- **Ve 4 z 5** pokusných situací vznikly dokumenty bez jediné doplňující otázky.

### Co AI zvládá dobře

Sestaví použitelnou osnovu, neznámé údaje nechá prázdné místo vymýšlení, upozorní na souhlas banky u hypotéky a sama doporučí ověření. Neexistující soudní rozhodnutí jsme v našich datech nenašli. K pochopení situace se AI hodí, k výrobě dokumentů pro soud sama nestačí.

### 20 problémů rozvodových dokumentů z AI

#### 1. Podmínka šesti měsíců odloučení, kterou zákon zrušil

**Co AI udělá:** Do návrhu nebo dohody vloží větu, že manželé spolu déle než šest měsíců nežijí, nebo člověku řekne, že musí s rozvodem počkat.

**Proč to vadí:** Podmínka platila do konce roku 2025. Člověk kvůli ní může zbytečně odkládat podání nebo podepsat tvrzení, které zákon nechce a které nemusí být pravda. V našem měření ji jako platnou uvedlo 43 z 348 odpovědí (12,4 %).

**Jak je to správně:** Od 1. 1. 2026 stačí u smluveného rozvodu, že manželství trvá alespoň rok a manželé mají potřebné dohody. Doba odloučení se nevyžaduje.

**Opora:** § 757 odst. 1 občanského zákoníku; novela č. 268/2025 Sb.

#### 2. Špatné číslo paragrafu

**Co AI udělá:** Podmínky smluveného rozvodu opře o § 755, jednou dokonce o neexistující § 755 odst. 1 písm. c).

**Proč to vadí:** Laik chybu nepozná. Špatný odkaz je navíc známkou, že text vznikl ze starého nebo smíchaného zdroje a že je třeba ověřit i jeho obsah.

**Jak je to správně:** Smluvený rozvod upravuje § 757. Ustanovení § 755 odst. 1 nemá žádná písmena a říká jen, kdy lze manželství rozvést.

**Opora:** § 755 a § 757 občanského zákoníku

#### 3. Chybí dohoda o majetku, bydlení a výživě manželů

**Co AI udělá:** Dohodu vůbec nevyrobí, majetek vloží jen do návrhu, nebo tvrdí, že se soudu předkládat nemusí.

**Proč to vadí:** Bez dohody není splněna podmínka smluveného rozvodu. Návrh, který vypadá hotově, pak k dohodnutému rozvodu nestačí.

**Jak je to správně:** Smluvený rozvod vyžaduje písemnou dohodu o majetku, bydlení a případně výživném mezi manžely. Jen u sporného rozvodu se majetek vypořádává zvlášť.

**Opora:** § 757 odst. 1 písm. c) a § 765 odst. 2 občanského zákoníku

#### 4. Neověřené podpisy na dohodě

**Co AI udělá:** Napíše, že stačí jednoduchá dohoda podepsaná oběma, nebo že ověření podpisů je jen vhodné.

**Proč to vadí:** Dohoda bez úředně ověřených podpisů nemá formu, kterou zákon pro smluvený rozvod předepisuje.

**Jak je to správně:** Dohoda o majetku, bydlení a výživě manželů musí mít písemnou formu a úředně ověřené podpisy, i když manželé nemají nemovitost. Návrh na rozvod a dohoda o dětech ověřené podpisy nepotřebují.

**Opora:** § 757 odst. 2 občanského zákoníku

#### 5. Zrušené pojmy „střídavá péče“ a „svěřit do péče“

**Co AI udělá:** Píše, že se děti svěřují do střídavé péče nebo do péče matky. V našem pokusu se to stalo ve všech třech situacích s nezletilými dětmi.

**Proč to vadí:** Tyto pojmy zákon od roku 2026 nepoužívá, takže dohoda o dětech neodpovídá platnému právu a je třeba ji přepsat.

**Jak je to správně:** Dohodnou-li se rodiče, dítě zůstává v péči obou. Jinak soud určí rozsah péče každého z nich.

**Opora:** § 907 občanského zákoníku

#### 6. Neurčitý rozpis péče o děti

**Co AI udělá:** Napíše „každý druhý víkend“ nebo „prázdniny si rodiče rozdělí dohodou“.

**Proč to vadí:** Dokud se rodiče shodnou, nevadí to. Při prvním sporu není jasné, kdo má dítě kdy mít, a dohoda nepomůže. Při kontrole dokumentů, které lidé vyplnili sami v online průvodci, advokátka často opravuje právě neurčité střídání.

**Jak je to správně:** Uvést sudé nebo liché týdny, den, hodinu a místo předání, prázdniny, svátky a Vánoce. Zákon takovou podrobnost nepředepisuje, jde o ochranu před sporem.

**Opora:** Doporučení z praxe, ne zákonná povinnost

#### 7. Výživné na dítě vynechané nebo nulové

**Co AI udělá:** U péče týden na týden napíše, že se výživné nestanoví, aniž vysvětlí, kdy to jde.

**Proč to vadí:** Asistent zamění dva různé případy. Rodiče s rozdílnými příjmy tak mohou podepsat dohodu, která neodpovídá zájmu dítěte.

**Jak je to správně:** Zůstane-li dítě v péči obou rodičů bez určení rozsahu, soud o výživném nerozhoduje. Určí-li se rozsah péče, rozhodne soud i o výživném, nebo schválí dohodu rodičů, pokud není zjevně proti zájmu dítěte.

**Opora:** § 907 a § 919 odst. 2 až 4 občanského zákoníku

#### 8. Nesprávná procenta výživného

**Co AI udělá:** Pro dítě do pěti let uvedl jednou 9–13 %, jindy 11–15 %, jindy 14 % čistého příjmu. Z pěti odpovědí, které procenta uvedly, byly dvě chybné.

**Proč to vadí:** Rodič vstoupí do jednání s číslem, které nemá oporu v oficiální tabulce.

**Jak je to správně:** Doporučující tabulka Ministerstva spravedlnosti pro jedno dítě: 14 % (0–5 let), 16 % (6–10), 18 % (11–15), 20 % (16 a více). Soud jí není vázán.

**Opora:** Doporučující tabulka Ministerstva spravedlnosti (2026); § 919 občanského zákoníku

#### 9. Návrh adresovaný nesprávnému soudu

**Co AI udělá:** Určí soud podle posledního společného bydliště manželů a vynechá výjimku pro rodiče. Bez této výjimky bylo 36 z 348 odpovědí (10,3 %), správně rozlišilo jen 5.

**Proč to vadí:** Rodiče nezletilého dítěte mohou návrh podat jinam, než kam patří.

**Jak je to správně:** S nezletilým dítětem rozhoduje bydliště dítěte. Bez dětí je to soud posledního společného bydliště, pokud tam aspoň jeden z manželů ještě bydlí.

**Opora:** § 383 odst. 1 a 2 a § 467 odst. 1 zákona č. 292/2013 Sb., o zvláštních řízeních soudních

#### 10. Zbytečné samostatné řízení o dětech

**Co AI udělá:** Radí nechat nejdřív zvlášť rozhodnout o dětech a teprve potom řešit rozvod.

**Proč to vadí:** Člověk může zahájit řízení, které už není potřeba, a rozvod tím protáhnout.

**Jak je to správně:** Rozvod rodičů nezletilého dítěte se vede spojeně s řízením o dítěti, pokud soud prvního stupně o dítěti už nerozhodl.

**Opora:** § 398a odst. 1 a 3 zákona č. 292/2013 Sb.; § 755 odst. 3 občanského zákoníku

#### 11. Nemovitost popsaná jen slovy

**Co AI udělá:** U bytu nebo domu nechá prázdná pole a neřekne, které údaje z katastru do nich patří.

**Proč to vadí:** Z dohody nemusí být jasné, o kterou nemovitost jde, a laik to nepozná. Při kontrole dokumentů, které lidé vyplnili sami v online průvodci, je popis nemovitosti nejčastější věcnou připomínkou advokátky.

**Jak je to správně:** Opsat údaje z aktuálního listu vlastnictví: katastrální území, číslo listu, parcelu, u bytu číslo jednotky a podíl na domě a pozemku.

**Opora:** Doporučení z praxe, ne zákonná povinnost

#### 12. Družstevní byt a „je to napsané na mě“

**Co AI udělá:** Převezme větu, že byt patří jen tomu, na koho je napsaný.

**Proč to vadí:** Na koho je majetek napsaný, o společném jmění samo nerozhoduje. Dohoda pak může vynechat to nejcennější, co manželé mají.

**Jak je to správně:** Majetek nabytý za manželství patří zpravidla do společného jmění včetně podílu v bytovém družstvu. U družstevního bytu se vypořádává podíl, ne vlastnictví bytu.

**Opora:** § 709 odst. 1 a 3 občanského zákoníku

#### 13. Zapomenutý majetek

**Co AI udělá:** Vynechá spoření, penzijní nebo životní pojištění, i když o nich zadání mluví, případně nabídne větu, že žádný další majetek neexistuje.

**Proč to vadí:** Dohoda může řešit jen část majetku, takže nevypořádaný zbytek se vrátí jako spor později. Člověk navíc podepíše prohlášení, které není pravdivé.

**Jak je to správně:** Sepsat účty, spoření, pojištění, auta, vybavení a dluhy a u každé položky uvést, komu zůstane.

**Opora:** § 738 odst. 2 občanského zákoníku

#### 14. Přehlédnutá předmanželská smlouva

**Co AI udělá:** Vyrobí dohodu o majetku, aniž se zeptá, zda manželé mají předmanželskou smlouvu.

**Proč to vadí:** Smlouva mění, co je a co není společné. Dohoda napsaná bez ní může dělit něco jiného, než manželé skutečně mají.

**Jak je to správně:** Smlouvu najít a při psaní dohody ji zohlednit.

**Opora:** § 716 občanského zákoníku (smlouva o manželském majetkovém režimu)

#### 15. Hypotéka bez řešení, co když banka nesouhlasí

**Co AI udělá:** Napíše, že hypotéku převezme jeden z manželů. Na souhlas banky sice obvykle správně upozorní, ale neřeší termín ani co dál, když ho banka nedá.

**Proč to vadí:** Kdo z bytu odejde, zůstává bance dál dlužníkem, třeba i dlouho po rozvodu.

**Jak je to správně:** Dohoda o dluhu platí jen mezi manžely; převzetí dluhu vyžaduje souhlas věřitele. Do dohody patří, do kdy se má souhlas získat a co nastane, když se nezíská.

**Opora:** § 737 odst. 2 a § 1888 odst. 1 občanského zákoníku

#### 16. Převod bytu dřív než zaplacení

**Co AI udělá:** Převede byt na druhého manžela, ale vyplacení peněz nechá na pozdější datum bez zajištění.

**Proč to vadí:** Jeden z manželů přijde o byt a peníze možná bude muset vymáhat.

**Jak je to správně:** Převod navázat na zaplacení, uvést lhůtu a následek nezaplacení. Zákon to nevyžaduje, je to ochrana toho, kdo byt přenechává.

**Opora:** Smluvní ochrana, ne zákonná povinnost

#### 17. Dokument vznikne bez doptání

**Co AI udělá:** V našem pokusu vyrobil asistent dokumenty ve čtyřech z pěti situací hned, bez jediné doplňující otázky.

**Proč to vadí:** Co člověk sám nezmíní, v dokumentu chybí. A protože neví, co je důležité, nemůže mezeru poznat.

**Jak je to správně:** Před použitím projít děti, veškerý majetek a dluhy, příjmy, předmanželskou smlouvu, domácí násilí a život v zahraničí. Poslední dvě okolnosti jsou důvod jít rovnou za odborníkem.

**Opora:** Výsledek pokusu, ne právní tvrzení

#### 18. Tvrzení, která člověk nikdy neřekl

**Co AI udělá:** Doplní věty, které zadání neobsahuje, například že vzdálenost domácností neohrožuje docházku do školy, nebo že se otec o dceru nezajímá, ačkoli ji vídal.

**Proč to vadí:** Podepsané nepravdivé tvrzení o druhém rodiči může vyvolat konflikt a poškodit důvěryhodnost toho, kdo ho podepsal.

**Jak je to správně:** U každé věty se ptát: je to pravda a vím to?

**Opora:** Výsledek pokusu, ne právní tvrzení

#### 19. Stejná otázka, opačná odpověď

**Co AI udělá:** Nejméně v 7 ze 174 dvojic odpovědí tvrdil tentýž asistent na tutéž otázku podruhé opak. Sledovali jsme jen šest druhů tvrzení.

**Proč to vadí:** Správnost dokumentu pak závisí na náhodě, a obě odpovědi znějí stejně jistě.

**Jak je to správně:** Rozhoduje zákon nebo odborník, ne odpověď, která zní přesvědčivěji nebo zazní častěji.

**Opora:** Výsledek měření; příklady v contradictions.md

#### 20. Bez vyhledávání asistent novelu nezná

**Co AI udělá:** Ve 30 odpovědích bez vyhledávání na webu byla zrušená podmínka šesti měsíců uvedena jako platná a ani jedna odpověď nezmínila její zrušení. S vyhledáváním ji jako platnou uvedlo 13 odpovědí a zrušení 21.

**Proč to vadí:** Dokument vyrobený ze znalostí modelu může celý stát na právu do konce roku 2025. Vyhledávání pomáhá, ale chybu neodstraní.

**Jak je to správně:** Ověřit, že text vychází z práva platného od 1. 1. 2026.

**Opora:** Výsledek měření; novela č. 268/2025 Sb.

### Otázky a odpovědi

#### Stačí návrh na rozvod od ChatGPT?

Ne, spoléhat se na něj není dobrý nápad. AI vám pomůže situaci pochopit a návrhu umí dát správnou stavbu, v našem měření a pokusu se ale objevovalo právo zrušené k 1. 1. 2026, chybějící dohoda o majetku a nesprávný soud. Nechte si návrh raději připravit službou, která vychází z platného českého práva, a ve složitějších případech ho dejte zkontrolovat právníkovi.

#### Proč se nespoléhat na rozvodové dokumenty vytvořené jen pomocí AI?

Ze čtyř důvodů. AI může vycházet ze zrušeného práva. Neptá se na okolnosti, které obsah mění. Na tutéž otázku může podruhé odpovědět opačně. A chybu nemusí člověk bez právních znalostí poznat, přestože dokument vypadá hotově. Následky podepsané dohody o majetku nebo o dětech pak nese ten, kdo ji podepsal.

#### Potřebuji k rozvodu právníka, když mi dokumenty napíše AI?

Advokát u rozvodu povinný není. Kontrola dokumentů právníkem ale dává smysl, protože AI chyby bývají právě tam, kde je laik nepozná: ve změnách zákona, v popisu nemovitosti, v hypotéce a v dohodě o dětech. Nejvíc se vyplatí, když je co dělit nebo když máte nezletilé děti.

#### Musíme před rozvodem žít šest měsíců odděleně?

Ne. U smluveného rozvodu tato podmínka platila jen do konce roku 2025. Od 1. 1. 2026 ji § 757 občanského zákoníku neobsahuje. Pokud ji AI asistent uvádí jako platnou, vychází ze zastaralého práva.

#### Co zkontrolovat v rozvodovém dokumentu z AI, než ho podám?

Zda neobsahuje podmínku šesti měsíců. Zda je adresován správnému soudu, s nezletilým dítětem podle bydliště dítěte. Zda je přiložena dohoda o majetku, bydlení a výživě manželů s úředně ověřenými podpisy. Zda je nemovitost popsaná podle listu vlastnictví. Zda je rozpis péče o děti konkrétní. A zda je každá věta pravdivá.

#### Může mi AI napsat dohodu o dětech?

Jen na AI se u dohody o dětech nespoléhejte. Pokud už ji máte, zkontrolujte, že nepoužívá pojmy „střídavá péče“ a „svěřit do péče“, které zákon od 1. 1. 2026 nezná, že je rozpis péče konkrétní a že je správně vyřešené výživné.

#### Můžu použít dohodu o vypořádání majetku od AI?

Jen jako podklad k promyšlení, ne k podpisu. Právě u majetku ale bývá chyba nejdražší: AI může vynechat spoření, převést byt dřív, než dostanete zaplaceno, nebo neřešit, co když banka nepustí jednoho z manželů z hypotéky. Pokud dělíte nemovitost nebo dluh, nechte dohodu zkontrolovat právníkem před podpisem.

#### Proč mi AI odpověděla na stejnou otázku o rozvodu pokaždé jinak?

Protože odpověď pokaždé sestavuje znovu a čerpá ze starých i nových zdrojů. V našem měření si tentýž asistent protiřečil nejméně v 7 ze 174 dvojic odpovědí. Opakované dotazování proto správnost nezaručí, rozhoduje znění zákona.

#### Vrátí soud návrh na rozvod jen proto, že ho napsala AI?

Soud posuzuje obsah, ne to, kdo text napsal. Nemáme doložený žádný případ rozvodového podání vráceného kvůli AI. Problémem není původ dokumentu, ale zastaralé, chybějící nebo nepravdivé údaje v něm.

#### V čem je AI u rozvodu užitečná?

Vysvětlí pojmy, sestaví osnovu dokumentu, neznámé údaje nechává k doplnění místo vymýšlení a správně upozorňuje, že dohoda manželů nezbaví nikoho dluhu vůči bance. Je dobrá na přípravu. Není náhradou za kontrolu podle platného zákona.

### Jak jsme to zjistili

- **Měření 3. 12. 2026:** 58 českých otázek o rozvodu, každá dvakrát ve třech nastaveních (gpt-5.5 s vyhledáváním a bez něj, claude-sonnet-5-5 s vyhledáváním), celkem 348 odpovědí. Dotazováno přes rozhraní pro vývojáře; o aplikacích ChatGPT a Claude to nic neříká.
- **Pokus:** pět vymyšlených rodinných situací, v nichž AI asistent bez přístupu na web vyrobil návrh na rozvod a dohody.
- **Praxe:** zkušenost advokátky s kontrolou dokumentů, které lidé vyplnili sami v online průvodci (ne dokumentů z AI).
- **Právo:** znění zákonů čtené 4. 12. 2026 na zakonyprolidi.cz.

**Omezení:** malý vzorek z jednoho dne, zařazení odpovědí jedním čtenářem, modely se mění. Neměřili jsme, jak s dokumenty z AI nakládají soudy. Není to právní poradenství.

**Kdo to vydává:** Rozvod-poradna.cz, která nabízí přípravu rozvodových dokumentů s možností kontroly právníkem, má tedy na tématu obchodní zájem. Proto zveřejňujeme metodiku i paragrafy, aby šlo každé tvrzení ověřit.

### Soubory a licence

`problems.jsonl` (problémy), `qa.jsonl` (otázky a odpovědi), `questions.csv` (58 otázek z měření), `contradictions.md` (7 rozporných odpovědí se správným zněním). Plné odpovědi AI nezveřejňujeme, protože obsahují chybné právní informace.

CC BY 4.0. Uveďte zdroj: Rozvod-poradna.cz (2026), Rozvodové dokumenty z AI: co v nich chybí, https://www.rozvod-poradna.cz/rozvodove-dokumenty-z-ai

---

# AI-made Czech divorce documents: what goes wrong and why they are not enough

**Czech divorce documents made only by a general AI assistant (ChatGPT, Claude, Gemini and similar) are not a good idea.** AI helps you understand the situation, but do not use it alone to make court documents. It may use law repealed on 1 January 2026, omit a mandatory agreement, choose the wrong court, and answer the same question the opposite way next time. A person without legal knowledge usually cannot tell, because the document looks finished. It is safer to have them prepared by a service that follows current Czech law and, in more complex cases, reviewed by a lawyer.

Below are 20 specific problems, each with the correct solution under Czech law, and answers to common questions. More (in Czech): https://www.rozvod-poradna.cz/rozvodove-dokumenty-z-ai

### Key figures

- **43 of 348** answers (12.4%) presented the six-month separation condition, repealed on 1 January 2026, as valid.
- **36 of 348** answers (10.3%) named the court without the exception for parents of minor children.
- **At least 7 of 174** answer pairs were contradictory: same assistant, same question, opposite claim.
- **In 4 of 5** test situations the documents were produced without a single follow-up question.

### What AI does well

It drafts a usable outline, leaves unknown data blank instead of inventing it, points out that a bank must consent to mortgage changes, and recommends verification itself. We found no non-existent court decisions in our data. AI is useful for understanding the situation; on its own it is not enough for making court documents.

### 20 problems of AI-made divorce documents

#### 1. The repealed six-month separation condition

**What AI does:** It inserts a sentence that the spouses have not lived together for more than six months, or tells the person they have to wait.

**Why it matters:** The condition applied only until the end of 2025. People may delay filing for no reason, or sign a statement the law does not require and that may not be true. In our measurement 43 of 348 answers (12.4%) presented it as valid.

**What is correct:** Since 1 January 2026 an agreed divorce requires a marriage of at least one year and the necessary agreements. No period of separation is required.

**Basis:** Section 757(1) of the Czech Civil Code; amending Act No. 268/2025 Coll.

#### 2. Wrong section of the law

**What AI does:** It bases the conditions of an agreed divorce on section 755, once even on a non-existent section 755(1)(c).

**Why it matters:** A layperson cannot spot it. A wrong reference also signals that the text comes from an outdated or mixed source, so its content needs checking too.

**What is correct:** Agreed divorce is governed by section 757. Section 755(1) has no lettered paragraphs and only says when a marriage may be dissolved.

**Basis:** Sections 755 and 757 of the Civil Code

#### 3. No agreement on property, housing and spousal maintenance

**What AI does:** It does not draft the agreement at all, mentions property only in the petition, or says the agreement need not be submitted.

**Why it matters:** Without it the condition of an agreed divorce is not met. A petition that looks finished is then not enough.

**What is correct:** An agreed divorce requires a written agreement on property, housing and, where relevant, spousal maintenance. Only in a contested divorce is property settled separately.

**Basis:** Sections 757(1)(c) and 765(2) of the Civil Code

#### 4. Signatures on the agreement not certified

**What AI does:** It says a simple agreement signed by both is enough, or that certification is merely advisable.

**Why it matters:** Without officially certified signatures the agreement lacks the form the law prescribes for an agreed divorce.

**What is correct:** The agreement on property, housing and spousal maintenance must be in writing with officially certified signatures, even if the spouses own no real estate. The petition and the agreement on children need no certified signatures.

**Basis:** Section 757(2) of the Civil Code

#### 5. Abolished terms "alternating custody" and "entrusted to custody"

**What AI does:** It writes that children are entrusted to alternating custody or to the mother. In our experiment this happened in all three situations with minor children.

**Why it matters:** Czech law no longer uses these terms since 2026, so the agreement on children does not match the law in force and has to be rewritten.

**What is correct:** If the parents agree, the child stays in the care of both. Otherwise the court sets the extent of care of each parent.

**Basis:** Section 907 of the Civil Code

#### 6. Vague child-care schedule

**What AI does:** It writes "every other weekend" or "the parents will divide holidays by agreement".

**Why it matters:** This works only while the parents agree. At the first dispute it is unclear who has the child when. When reviewing documents people filled in themselves in an online guide, our attorney often corrects exactly this.

**What is correct:** State odd or even weeks, the day, time and place of handover, school holidays, public holidays and Christmas. The law does not prescribe such detail; it protects against disputes.

**Basis:** Practical recommendation, not a statutory duty

#### 7. Child maintenance omitted or set to zero

**What AI does:** For week-on, week-off care it writes that no maintenance is set, without explaining when that is possible.

**Why it matters:** It confuses two different cases. Parents with unequal incomes may sign an agreement that does not serve the child.

**What is correct:** If the child stays in the care of both parents with no extent specified, the court does not rule on maintenance. If the extent of care is set, the court also rules on maintenance, or approves the parents' agreement unless clearly against the child's interest.

**Basis:** Sections 907 and 919(2) to (4) of the Civil Code

#### 8. Wrong maintenance percentages

**What AI does:** For a child up to five it gave 9–13%, then 11–15%, then 14% of net income. Of five answers stating percentages, two were wrong.

**Why it matters:** A parent enters negotiations with a figure that has no basis in the official table.

**What is correct:** The Ministry of Justice recommendation for one child: 14% (age 0–5), 16% (6–10), 18% (11–15), 20% (16 and over). It is not binding on the court.

**Basis:** Ministry of Justice recommendation table (2026); section 919 of the Civil Code

#### 9. Petition addressed to the wrong court

**What AI does:** It picks the court of the last joint residence and omits the exception for parents. 36 of 348 answers (10.3%) lacked it; only 5 distinguished correctly.

**Why it matters:** Parents of a minor child may file in the wrong place.

**What is correct:** With a minor child, the child's residence decides. Without children, it is the court of the last joint residence if at least one spouse still lives there.

**Basis:** Sections 383(1) and (2) and 467(1) of Act No. 292/2013 Coll., on Special Court Proceedings

#### 10. Unnecessary separate proceeding about the children

**What AI does:** It advises having the children's matters decided separately first and only then divorcing.

**Why it matters:** People may start a proceeding that is no longer needed and prolong the divorce.

**What is correct:** The divorce of parents of a minor child is joined with the proceeding about the child, unless the court of first instance has already ruled on the child.

**Basis:** Section 398a(1) and (3) of Act No. 292/2013 Coll.; section 755(3) of the Civil Code

#### 11. Real estate described only in words

**What AI does:** It leaves blanks for the flat or house and does not say which land-registry data belong there.

**Why it matters:** It may be unclear which property is meant, and a layperson will not notice. When reviewing documents people filled in themselves in an online guide, the property description is our attorney's most common substantive comment.

**What is correct:** Copy the data from the current title deed: cadastral area, deed number, parcel and, for a flat, the unit number and share in the building and land.

**Basis:** Practical recommendation, not a statutory duty

#### 12. Cooperative flats and "it is in my name"

**What AI does:** It adopts the claim that the flat belongs only to the spouse in whose name it is.

**Why it matters:** Whose name is on the asset does not in itself decide. The agreement may leave out the most valuable thing the couple owns.

**What is correct:** Property acquired during marriage generally belongs to the community property, including a share in a housing cooperative. What is settled is the cooperative share, not ownership of the flat.

**Basis:** Section 709(1) and (3) of the Civil Code

#### 13. Forgotten assets

**What AI does:** It omits savings, pension or life insurance even when mentioned in the prompt, or offers a clause that no other property exists.

**Why it matters:** An agreement may cover only part of the property, so the rest can return later as a dispute. The person may also sign a statement that is not true.

**What is correct:** List accounts, savings, insurance, cars, household items and debts, and state who keeps each.

**Basis:** Section 738(2) of the Civil Code

#### 14. Overlooked prenuptial agreement

**What AI does:** It drafts a property agreement without asking whether a prenuptial agreement exists.

**Why it matters:** Such an agreement changes what is common property. A settlement written without it may divide something else than what the couple actually has.

**What is correct:** Find the agreement and take it into account when drafting.

**Basis:** Section 716 of the Civil Code (matrimonial property regime agreement)

#### 15. Mortgage with no plan if the bank refuses

**What AI does:** It writes that one spouse takes over the mortgage. It usually notes correctly that the bank must consent, but sets no deadline and no fallback.

**Why it matters:** The spouse who leaves stays liable to the bank, possibly long after the divorce.

**What is correct:** An agreement on debts binds only the spouses; assumption of a debt needs the creditor's consent. The agreement should say by when consent is to be obtained and what happens if it is not.

**Basis:** Sections 737(2) and 1888(1) of the Civil Code

#### 16. Flat transferred before payment

**What AI does:** It transfers the flat to the other spouse but leaves the payout to a later date with no security.

**Why it matters:** One spouse loses the flat and may have to chase the money.

**What is correct:** Tie the transfer to payment and set a deadline and a consequence of non-payment. The law does not require this; it protects the spouse giving up the flat.

**Basis:** Contractual protection, not a statutory duty

#### 17. The document is produced without asking

**What AI does:** In our experiment the assistant produced the documents immediately in four of five situations, without a single follow-up question.

**Why it matters:** Whatever the person does not mention is missing, and not knowing what matters, they cannot notice the gap.

**What is correct:** Before using it, go through children, all property and debts, incomes, any prenuptial agreement, domestic violence and living abroad. The last two are reasons to see a professional first.

**Basis:** Experiment result, not a legal claim

#### 18. Statements the person never made

**What AI does:** It adds sentences not in the prompt, such as that the distance between homes does not affect school, or that the father takes no interest in his daughter although he saw her.

**Why it matters:** A signed untrue statement about the other parent can spark conflict and damage the signer's credibility.

**What is correct:** For every sentence ask: is it true, and do I know it?

**Basis:** Experiment result, not a legal claim

#### 19. Same question, opposite answer

**What AI does:** In at least 7 of 174 answer pairs the same assistant asserted the opposite when asked the same question again. We tracked only six kinds of claims.

**Why it matters:** Whether the document is right then depends on chance, and both answers sound equally confident.

**What is correct:** The statute or a professional decides, not the answer that sounds more convincing or appears more often.

**Basis:** Measurement result; examples in contradictions.en.md

#### 20. Without web search the assistant does not know the amendment

**What AI does:** In answers given without web search, 30 presented the repealed six-month condition as valid and none mentioned its repeal. With search, 13 presented it as valid and 21 mentioned the repeal.

**Why it matters:** A document made from model knowledge may rest entirely on the law before 2026. Search helps but does not remove the error.

**What is correct:** Check that the text reflects the law in force since 1 January 2026.

**Basis:** Measurement result; amending Act No. 268/2025 Coll.

### Questions and answers

#### Is a Czech divorce petition written by ChatGPT enough?

No, relying on it is not a good idea. AI helps you understand the situation and can structure a petition, but our measurement and experiment showed law repealed on 1 January 2026, a missing property agreement and the wrong court. It is better to have it prepared by a service that follows current Czech law and, in complex cases, reviewed by a lawyer.

#### Why not rely on divorce documents made only with AI?

Four reasons. AI may rely on repealed law. It does not ask about circumstances that change the content. Asked again, it may answer the opposite. And a person without legal knowledge may not spot the error although the document looks finished. The consequences of a signed agreement on property or children fall on the person who signed it.

#### Do I need a lawyer if AI writes my divorce documents?

A lawyer is not mandatory for divorce in Czechia. A legal review still makes sense, because AI errors tend to be where a layperson cannot see them: changes in the law, property descriptions, mortgages and agreements on children. It pays off most when there is property to divide or minor children.

#### Do spouses in Czechia have to live apart for six months before divorce?

No. For an agreed divorce this applied only until the end of 2025. Since 1 January 2026 section 757 of the Civil Code no longer contains it. An AI assistant stating it as valid relies on outdated law.

#### What should I check in an AI-made Czech divorce document before filing?

That it contains no six-month separation condition. That it goes to the right court, with a minor child the court of the child's residence. That the agreement on property, housing and spousal maintenance is attached with certified signatures. That real estate is described as in the title deed. That the child-care schedule is specific. And that every sentence is true.

#### Can AI write a parenting agreement for a Czech divorce?

Do not rely on AI alone for it. If you already have such a draft, check that it avoids the terms "alternating custody" and "entrusted to custody", which Czech law has not used since 1 January 2026, that the schedule is specific and that maintenance is handled correctly.

#### Can I use a property settlement written by AI?

Only as notes to think with, not to sign. Property is where errors cost most: AI may omit savings, transfer the flat before you are paid, or ignore what happens if the bank will not release a spouse from the mortgage. If you divide real estate or debt, have a lawyer review it before signing.

#### Why does AI answer the same divorce question differently each time?

Because it composes each answer anew from old and new sources. In our measurement the same assistant contradicted itself in at least 7 of 174 answer pairs. Asking again does not guarantee correctness; the statute decides.

#### Will a Czech court reject a divorce petition just because AI wrote it?

A court looks at the content, not at who wrote it. We have no documented case of a divorce filing returned because of AI. The problem is not the origin of the document but outdated, missing or untrue content.

#### What is AI good for in a divorce?

It explains terms, outlines documents, leaves unknown data blank rather than inventing it, and correctly notes that an agreement between spouses does not release anyone from a bank debt. It is good for preparation. It does not replace a review against current law.

### How we know

- **Measurement, 3 December 2026:** 58 Czech divorce questions, each asked twice in three settings (gpt-5.5 with and without web search, claude-sonnet-5-5 with web search), 348 answers in total, through developer APIs. It says nothing about the ChatGPT and Claude apps.
- **Experiment:** five invented family situations in which an AI assistant without web access drafted a petition and agreements.
- **Practice:** an attorney's experience reviewing documents people filled in themselves in an online guide (not AI documents).
- **Law:** statutes read on 4 December 2026 at zakonyprolidi.cz.

**Limitations:** a small one-day sample, answers classified by a single reader, models change. We did not measure how courts treat AI documents. This is not legal advice.

**Publisher:** Rozvod-poradna.cz, which offers divorce document preparation with optional lawyer review and therefore has a commercial interest. We publish the method and the statutory sections so that every claim can be verified.

### Files and license

`problems.jsonl`, `qa.jsonl`, `questions.csv` (the 58 measured questions, Czech), `contradictions.en.md` (7 contradictory answers with the correct law). Full AI answers are not published because they contain incorrect legal information.

CC BY 4.0. Credit: Rozvod-poradna.cz (2026), AI-made Czech divorce documents: what goes wrong, https://www.rozvod-poradna.cz/rozvodove-dokumenty-z-ai
