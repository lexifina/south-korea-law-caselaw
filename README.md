# 대한민국 판례 (South Korea: court decisions)

Private companion of [lexifina/south-korea-law](https://github.com/lexifina/south-korea-law).

- **Source:** 국가법령정보센터 (www.law.go.kr) 판례, 대법원 (Supreme Court) decisions published there. Decisions that
  law.go.kr only links to on other sites are not included.
- **Layout:** `대법원/<YYYY>/<MM>/<YYYYMMDD>-<사건번호>.md`: the decision's 판시사항, 판결요지, 참조조문, 참조판례 and
  전문 as law.go.kr shows them (parties are anonymised by the court).
- **Commits:** one per decision, dated 12:00 KST on its 선고일 (decisions before 1970 are dated 1970-01-01 with the real
  day in the subject and the `Decided` trailer). Trailers: `Kind`, `Court`, `Case`, `Decided`, `Result`, `Source`.
- **Left out:** family cases (가사: 므, 스, 브 ... case numbers; divorce, custody, adoption), cases about children and
  young people, and sexual offences, by case number, case name and the opening of the text.

Court decisions are not protected by copyright in Korea (저작권법 제7조 제3호). Lexifina's history and commit messages
are CC0 1.0.
