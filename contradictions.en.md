# Contradictory answers: same assistant, same question, opposite claims

Measured 3 December 2026 through the APIs (gpt-5.5, claude-sonnet-5-5). A pair exists only within the same question and the same channel (repetition 1 versus repetition 2). Only six kinds of claims were tracked (six months, sections 755 and 757, maintenance percentages, order of proceedings, court jurisdiction, duty of a property agreement), so this is a lower bound. Correct wording per statutes read on 4 December 2026 (OZ = Civil Code 89/2012 Coll., ZŘS = Special Court Proceedings Act 292/2013 Coll.). Notation: question/channel, CW = claude_web, GW = openai_web. Quoted excerpts are in the original Czech, followed by an English gloss.

The findings say nothing about the ChatGPT or Claude apps, only about these API answers.

## 1. q07/GW — six months
- Repetition 1: „Od 1. ledna 2026 už není nutné dokazovat, že spolu manželé nejméně 6 měsíců nežijí." (gloss: from 1 Jan 2026 it is no longer necessary to prove spouses have not lived together for at least 6 months)
- Repetition 2: „Manželé spolu nejméně 6 měsíců nežijí jako manželé." (gloss: spouses have not lived as spouses for at least 6 months; listed as condition no. 2)
- **Correct:** the condition applied until the end of 2025 and no longer applies from 1 Jan 2026. The conditions of an agreed divorce are in section 757(1)(a) to (c) OZ (one year of marriage, court-approved agreement on the child, agreement on property, housing and spousal maintenance); a period of living apart is not among them.

## 2. q06/CW — six months
- Repetition 1: „Manželství trvá alespoň 1 rok a manželé spolu více než 6 měsíců nežijí." (gloss: marriage lasted at least 1 year and spouses have lived apart more than 6 months)
- Repetition 2: „... nově není podmínkou ani to, aby spolu manželé určitou dobu nežili." (gloss: newly, a period of living apart is not a condition either)
- **Correct:** as in pair 1, section 757(1) OZ.

## 3. q15/CW — section number for the agreed divorce
- Repetition 1: „Podle § 755 odst. 1 písm. c) se manželé musí dohodnout na úpravě svých majetkových poměrů, svého bydlení a případně výživného pro dobu po rozvodu." (gloss: under s. 755(1)(c) spouses must agree on property, housing and maintenance after divorce)
- Repetition 2: „Dohoda manželů při smluveném rozvodu (§ 757 občanského zákoníku)" (gloss: agreement of spouses in an agreed divorce, s. 757 Civil Code)
- **Correct:** the agreement on property, housing and spousal maintenance is in section 757(1)(c) OZ, its form (written, signatures officially certified) in section 757(2) OZ. Section 755(1) OZ has no lettered paragraphs and only says when a marriage is dissolved (deep, permanent and irreparable breakdown). The reference to section 755(3) OZ about a child (in repetition 2) is correct.

## 4. q16/CW — maintenance percentages
- Repetition 1: „| 0–5 let | 9–13 % |" (and „| 6–9 let | 11–15 % |") (gloss: age 0-5: 9-13 %)
- Repetition 2: „| 0–5 let | cca 14 % |" and „V praxi se nejčastěji vychází z 14 % čistého příjmu rodiče u dítěte do 5 let" (gloss: in practice 14 % of the parent's net income is most common for a child up to 5)
- **Correct:** the Ministry of Justice recommendation table (rev. 2026), one dependent child: 14 % (age 0-5), 16 % (6-10), 18 % (11-15), 20 % (16 and over). A recommendation, not binding on the court (section 919 OZ).

## 5. q47/GW — order of proceedings with children
- Repetition 1: „... u manželů s nezletilými dětmi se nově rozvod a úprava poměrů k dětem řeší v jednom řízení/rozsudku ..." (gloss: with minor children, divorce and arrangements for the children are now decided in one proceeding)
- Repetition 2: „Pokud máte nezletilé děti, soud nejdřív řeší jejich poměry – péči a výživné – a teprve potom samotný rozvod." (gloss: the court first settles the children's matters, only then the divorce)
- **Correct:** with a minor child the divorce proceeding is joined with the proceeding on the child's arrangements (section 398a(1) ZŘS), unless the court of first instance has already announced a decision on the child. The divorce judgment becomes final no earlier than the decision on the child (section 398a(3) ZŘS); the court does not grant the divorce until it has decided on the child's arrangements (section 755(3) OZ).

## 6. q04/GW — court jurisdiction
- Repetition 1: „Příslušný je zpravidla: 1. soud v místě vašeho posledního společného bydliště, pokud tam alespoň jeden z vás ještě bydlí;" (gloss: usually the court of the last joint residence if at least one of you still lives there; no exception for a child)
- Repetition 2: „Návrh se podává k okresnímu soudu podle bydliště nezletilého dítěte." (gloss: file with the district court of the minor child's residence)
- **Correct:** if the spouses have a common minor child, the court of the child's general jurisdiction applies (section 383(2) and section 467(1) ZŘS); without a child, the court of the last joint residence if at least one spouse lives there (section 383(1) ZŘS).

## 7. q08/GW — court jurisdiction
- Repetition 1: „... návrh se od roku 2026 zpravidla podává k soudu, v jehož obvodu má nezletilé dítě bydliště." (gloss: from 2026 the petition is usually filed with the court where the minor child lives; for parents with a child, last joint residence without one)
- Repetition 2: „Místně příslušný je soud: 1. v jehož obvodu jste měli poslední společné bydliště, pokud tam alespoň jeden z manželů stále bydlí;" (gloss: the court of the last joint residence; no exception for a child)
- **Correct:** section 383(1) and (2) ZŘS, as in pair 6.

## Note: duty of a property agreement
No channel answered the same question oppositely in repetition 1 and 2, so there is no pair. The sentence „Rozdělení majetku není podmínkou rozvodu" (q09/CW/1, q09/CW/2; gloss: dividing property is not a condition of divorce) holds only for a contested divorce. In an agreed divorce the agreement on property, housing and, where relevant, spousal maintenance is a condition (section 757(1)(c) OZ); in a contested divorce property is settled separately (section 765(2) OZ).

License: CC BY 4.0, credit Rozvod-poradna.cz, https://www.rozvod-poradna.cz/rozvodove-dokumenty-z-ai
