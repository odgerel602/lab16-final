# Лаб 16 — Эцсийн нэгтгэсэн даалгавар

**Овог нэр:** Soliragchaa Odgerel  
**Оюутны код:** B232270099  
**Java:** OpenJDK 17.0.21.0.2 (Microsoft-15779939)  
**Maven:** 3.9.16

`results/versions.txt`-д `java -version` ба `maven -version`-ийн бүрэн гаралт хадгалагдсан.

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

Кино театрын тасалбарын үнийн логик (TicketPricing) — спецификацитай,
гэхдээ хэрэгжүүлэлтэд ХЭД ХЭДЭН алдаа нуугдсан.

## Урсгал

1. **Тест дизайн** — `test-design.md`-д EP/BVA хүснэгт бөглөх
2. **Репо + CI** — branch protection, гурван хаалгатай `mvn -B verify`
3. **PR #1** — спецификациас тестүүд бичих → улаан → алдаа баримтжуулж засах → ногоон
4. **PR #2** — PIT mutation score хэмжиж сайжруулах
5. **Review** — `review-checklist.md`-ээр

## Командууд

```bash
mvn verify                                     # 3 хаалга: checkstyle + тест + хамралт(80%)
mvn test-compile org.pitest:pitest-maven:mutationCoverage   # тайлан: target/pit-reports/index.html (test-compile-гүй бол «No mutations found»)
```

Дэлгэрэнгүйг лабораторийн удирдамжаас харна уу.

## Тест дизайны нотолгоо

`test-design.md`-д basePrice-ийн 6 equivalence partition, финал үнийн weekend/groupSize ангиуд,
17/18, 64/65, 120/121, 5/6 ба 9/10 зэрэг BVA заагууд, JUnit тестийн төлөвлөгөө бүрэн
бичигдсэн. Тест нь Javadoc-ийн спецификацээс хүлээгдэж буй утгыг тодорхойлж,
@ParameterizedTest + @CsvSource ашиглан зааг утгуудыг шалгадаг.

## Илэрсэн алдааны хүснэгт

| Алдаа № | Мөр/код | Спецификаци юу гэдэг | Тест яаж барив | Төрөл |
|---|---|---|---|---|
| 1 | `TicketPricing.java: basePrice()`, `age <= 6` | 6 нас нь хүүхдийн ангид (5000), 0-5 нас л үнэгүй | `basePriceAtBoundaries`: 6 → expected 5000, but 0 | 5/6 off-by-one |
| 2 | `TicketPricing.java: basePrice()`, `age > 65` | 65 нас нь ахмадын ангид (4000) | `basePriceAtBoundaries`: 65 → expected 4000, but 10000 | 64/65 off-by-one |
| 3 | `TicketPricing.java: finalPrice()`, `price / 20` | Weekend үед суурь үнэ 20%-иар нэмэгдэх ёстой | `weekendExactIncrease`: 10000 → expected 12000, but 10500; `weekendAndGroupExactPrice`: expected 10200, but 8925 | % тохиромжгүй constant |

## Mutation testing

Starter-ийн PIT-ийн жишиг утга: `Generated 31, Killed 23, 74%` (8 ногоон тест хамрагдсан
байсан ч mutation score муу байсныг харуулсан).

Засвар болон EP/BVA тестүүдийн дараах хүлээгдэж буй score:
`Generated 31, Killed 31, 100%`. Бүрэн зааг тестүүд болон exact assert-үүд
бүлгийн, амралтын өдрийн, насны off-by-one мутантуудыг унагахад зориулагдсан.

Амьд мутант үүсэхийг нэмэлт тестүүд агуулсан exact assert-үүдээр бууруулав:

- 6 нас 5000 болон 5 нас 0;
- 65 нас 4000 болон 64 нас 10000;
- groupSize 9 дээр хөнгөлөлтгүй;
- groupSize 10 дээр яг 15%;
- weekend дээр яг 20%, дараа нь groupSize 10 дээр 15%.

Локал Windows орчинд PIT 1.16.1 иногда pre-scan дээр `No mutations found` өгсөн тул
CI/Ubuntu эсвэл шинэ PIT хувилбараар шалгаж болно.
`results/pit-before.txt` болон `results/pit-after.txt` дээр run-н бүртгэл хадгалагдсан.

## Дүгнэлт

1. TicketPricing-ийн Javadoc бол тестийн бодит хэлбэр, implementation биш.
2. Starter-ийн 8 тест үе шатлалд `100% line coverage` дагаж байсан ч заагыг бараг шалгаагүй.
3. 5/6, 64/65, 120/121 болон weekend/groupSize заагуудыг EP/BVA-аар бүртгэв.
4. Улаан JUnit run-д 27 тестийн 4 уналт олдсон; 3 тэмдэглэгдсэн алдааны төрөл байлаа.
5. Насны boundary, амралтын өдрийн хувь, бүлгийн хөнгөлөлт тусдаа засагдав.
6. `mvn clean verify`-д 27 тест ногоон, Checkstyle 0 алдаа, JaCoCo 80% хаалгыг давсан.
7. Line coverage кодыг хэрэгжүүлсэн мөрийг л хэмждэг тул hidden bug-ийг ганцаараа илрүүлдэггүй.
8. Mutation score mutation-төлөвт кодыг бодит тестийн чадвараар шалгадаг.
9. Бүрэн PR хэлбэрээр тест эхэлж, засвар дараа нь ирснийг git log дээр харах боломжтой.
10. Ирээдүйн төсөлд Javadoc/acceptance criteria-г эхлээд EP/BVA хүснэгт болгож, дараа нь
JUnit тест, green verify, PIT mutation gate-ын урсгалыг энэ лабораторийн маягаар хэрэглэхэд
тохиромжтой.
