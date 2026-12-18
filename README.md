# Лаб 16 — Эцсийн нэгтгэсэн даалгавар

**Оюутан:** Я. Төгөлдөр  
**Оюутны код:** B242270806  
**GitHub:** [tuguldury4-sudo/lab16-sqat](https://github.com/tuguldury4-sudo/lab16-sqat)  
**Гүйцэтгэсэн хэлбэр:** ганцаарчилсан self-review

## Орчны хувилбар

`results/versions.txt`-ийн бодит гаралт:

```text
openjdk version "21.0.13.1" 2026-11-17 LTS
OpenJDK Runtime Environment Microsoft-16059585 (build 21.0.13.1+2-LTS)
OpenJDK 64-Bit Server VM Microsoft-16059585 (build 21.0.13.1+2-LTS, mixed mode, sharing)
Apache Maven 3.10.3 (4234abdc589185140e07bdddc1df8641e20288df)
Maven home: D:\turshilt\.tools\apache-maven-3.10.3
Java version: 21.0.13.1, vendor: Microsoft
Default locale: en_US, platform encoding: UTF-8, time zone: Asia/Ulaanbaatar
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

Төсөл `maven.compiler.release=17` тохиргоотой, GitHub Actions Temurin 17 дээр ажилладаг.
Локал нотолгоонд тухайн машины Java 21 орчныг өөрчлөлгүй бүртгэсэн.

## Урсгал ба хамгаалагдсан `main`

`protect-main` ruleset дараах шаардлагатай:

- өөрчлөлт зөвхөн Pull Request-ээр орно;
- merge хийхээс өмнө `build` status check ногоон байна;
- branch шинэчлэгдсэн байх ёстой;
- force push болон branch устгал хориотой;
- bypass жагсаалт хоосон, required approvals 0.

Шууд push хийх туршилтыг GitHub бодитоор татгалзсан:

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
```

Бүрэн гаралт [`results/direct-push-rejected.txt`](results/direct-push-rejected.txt)-д байна.

## Тест дизайн

Бөглөсөн [test-design.md](test-design.md) нь дараах гурван хэсэгтэй:

- `basePrice`-ийн хүчингүй нас, багачууд, хүүхэд, том хүн, ахмад гэсэн 6 EP анги;
- `weekend` ба `groupSize`-ийн 5 нэмэлт EP анги;
- насны `-1/0`, `5/6`, `17/18`, `64/65`, `120/121`, бүлгийн `0/1`, `9/10` BVA утгууд;
- параметртэй JUnit method бүртэй холбосон T1–T9 тестийн төлөвлөгөө.

Дизайны `cf43bc0` commit нь тест нэмсэн `447ae50` commit-оос өмнө хийгдсэн.

## PR #1 — тестүүд алдааг илчилж, эх код засагдсан

[PR #1: test: expose and fix pricing defects from specification](https://github.com/tuguldury4-sudo/lab16-sqat/pull/1)
дээр starter-ийн 8 тестийг хадгалж, `@ParameterizedTest`, `@CsvSource`, `@ValueSource` ашигласан.
Алдаатай код дээр 27 invocation-аас 4 нь унасан бөгөөд нэг нэмэгдлийн алдааг хоёр тест барьсан тул
кодын өөр байрлалын бодит алдаа 3 байсан.

| Алдаа № | Анхны мөр/код | Спецификаци | Барьсан тест ба улаан лог | Төрөл | Засварын commit |
|---|---|---|---|---|---|
| 1 | `if (age <= 6)` | 0–5 нас 0, 6–17 нас 5000 | `basePriceAtBoundaries`, age 6: `expected: <5000> but was: <0>` | Заагийн off-by-one | `fd482c4` |
| 2 | `if (age > 65)` | 65–120 нас 4000 | `basePriceAtBoundaries`, age 65: `expected: <4000> but was: <10000>` | Заагийн off-by-one | `90cc0a6` |
| 3 | `price = price + price / 20` | Weekend үед суурь үнэд 20% нэмнэ | `weekendAddsExactTwentyPercent`: `expected: <12000> but was: <10500>`; нийлмэл тест: `expected: <10200> but was: <8925>` | Буруу тогтмол/томьёо | `ec1db7d` |

Улаан ажиллуулалт [`results/mvn-test-red.txt`](results/mvn-test-red.txt)-д, засварын дараах 36
ногоон invocation ба JaCoCo хаалга [`results/mvn-verify-fixed.txt`](results/mvn-verify-fixed.txt)-д бий.
Гурван fix commit тус бүр зөвхөн `src/main`-ийг өөрчилсөн.

## Self-review

PR #1 дээр checklist-ийн дагуу хоёр inline олдвор бичиж, хоёуланг нь `ec384cc` commit-оор зассан:

| Олдвор | Checklist-ийн чиглэл | Хариу |
|---|---|---|
| Насны BVA CSV-д хүснэгтэд төлөвлөсөн 4, 7, 16, 19, 63, 66, 119 хөрш утга дутуу | Specification completeness, test quality | Бүх хөрш утгыг нэмээд дахин verify хийсэн. |
| `groupSize`-ийн CSV-д 9/10 байсан ч 8 ба 11 дутуу | Boundary/edge case | 8 ба 11-ийг нэмээд BVA хүснэгттэй тааруулсан. |

Сэтгэгдэл бүрд PR дээр хариулж, засварласны дараа thread-үүдийг resolve хийсэн.

## PR #2 — mutation testing

[PR #2: test: document complete mutation kill rate](https://github.com/tuguldury4-sudo/lab16-sqat/pull/2)
дээр PIT-ийг `test-compile`-тай ажиллуулсан.

| Үе | Generated | Killed | Score | Нотолгоо |
|---|---:|---:|---:|---|
| Starter-ийн 8 тест | 31 | 23 | 74% | [`results/pit-start.txt`](results/pit-start.txt) |
| PR #2 эхний хэмжилт | 31 | 31 | 100% | [`results/pit-before.txt`](results/pit-before.txt) |
| Давтан хэмжилт | 31 | 31 | 100% | [`results/pit-after.txt`](results/pit-after.txt) |

PR #1-ийн BVA болон яг утгын oracle-ууд conditional boundary, condition removal, primitive return,
math мутантуудыг урьдчилан бүгдийг устгасан тул PR #2 эхлэхэд амьд мутант 0 байсан. Иймээс
давхардсан шинэ тест зохиомлоор нэмэлгүй, хоёр дахь ажиллуулалтаар 31/31 үр дүн тогтвортойг батлав.

## Дүгнэлт

EP нь нас, weekend, groupSize-ийн хүчинтэй ба хүчингүй муж бүрийг орхигдуулахгүй ангилсан. BVA
нь age 6 болон age 65 дээрх хоёр off-by-one алдааг шууд илрүүлсэн. Яг 12000 гэсэн oracle нь
“үнэ өссөн” гэсэн сул шалгалтын барьж чадаагүй 5%-ийн буруу тогтмолыг олсон. Starter-ийн найман
тест анги бүрийн дундах аюулгүй утга сонгосон тул бүх алдаатай заагаас тойрч ногоон өнгөрсөн.
JaCoCo 100% нь мөр бүр ажилласныг харуулсан ч starter дээр кодын зөв утгыг баталж чадаагүй.
Mutation score 74% байсан нь хамрагдсан мөрүүдийн зан төлөвийг сул oracle хангалттай ялгахгүйг
тоогоор харуулсан. Спецификацийн BVA ба яг үр дүнгийн тестүүд нэмэгдсэний дараа score 100% болж,
31 мутант бүгд устсан. Тест түрүүлж улаан болгоод production кодыг тусдаа commit-оор засах урсгал
нь тестийг алдаатай хэрэгжүүлэлтэд тааруулж сулруулахаас хамгаалсан. Бодит ажилд мөн шаардлагаас
дизайн гаргаж, улаан тест, жижиг fix, coverage ба mutation gate, review гэсэн энэ дарааллыг хэрэглэнэ.

## Ажиллуулах

```bash
mvn -B clean verify
mvn -B test-compile org.pitest:pitest-maven:mutationCoverage
```
