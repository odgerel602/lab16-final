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

## Шалгалтын командууд

```bash
mvn -B clean verify
mvn test-compile org.pitest:pitest-maven:mutationCoverage
```

PIT-ийн дэлгэрэнгүй тайлан `target/pit-reports/index.html`-д үүснэ. PIT командыг
`test-compile`-тай ажиллуулж, тест ба production class-ууд хөрвүүлэгдсэн эсэхийг хангана.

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

## Mutation testing-ийн хэмжилт

PIT-ийг ASCII тэмдэгттэй `C:\Users\Surface\Downloads\lab16-pit-start` болон
`C:\Users\Surface\Downloads\lab16-final-clone-check` замаас дараах тушаалаар ажиллуулсан:

```bash
mvn -B test-compile org.pitest:pitest-maven:mutationCoverage
```

Тоо нь PIT-ийн бодит консоль гаралтын `Generated ... Killed ...` мөрөөс авсан:

| Үе шат | Файл | Generated | Killed | Mutation score | Үр дүн |
|---|---|---:|---:|---:|---|
| Starter, анхны 8 тест | `results/pit-start.txt` | 31 | 23 | 74% | BUILD SUCCESS |
| PR #1-ийн EP/BVA тестүүдийн дараа | `results/pit-before.txt` | 31 | 31 | 100% | BUILD SUCCESS |
| Эцсийн дахин хэмжилт | `results/pit-after.txt` | 31 | 31 | 100% | BUILD SUCCESS |

Эхний 8 тестэд 8 мутант амьд үлдсэн. EP/BVA заагийн шалгалтууд болон яг таг
үнэ шалгасан assert-үүд нэмэгдсэний дараа PIT-ийн 31 мутант бүгд устсан; эцсийн
run-д өөр амьд мутант байгаагүй тул нэмэлт PIT тест шаардагдаагүй. `pit-before.txt`
ба `pit-after.txt` хоёрт бүрэн PIT гаралт, түүний дотор score болон `BUILD SUCCESS`
хадгалагдсан.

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
