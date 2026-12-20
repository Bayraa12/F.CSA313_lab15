Оюутан : С. Энхбаяр /b232270153/

# Лаб 15 — Git workflow, PR review, CI

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

## Ажлын орчин ба эхлэлийн төсөл

Лабораторийн ажлыг Ubuntu WSL2 дээр ганцаарчилсан хувилбараар хийсэн. Java 17, Maven ашиглаж тестүүдийг ажиллуулсан. Хувилбарын мэдээллийг [results/versions.txt](results/versions.txt) файлд хадгалсан.

```text
openjdk version "17.0.20.1" 2026-08-18
OpenJDK Runtime Environment (build 17.0.20.1+1-1-24.04-Ubuntu)
OpenJDK 64-Bit Server VM (build 17.0.20.1+1-1-24.04-Ubuntu, mixed mode, sharing)
Apache Maven 3.8.7
Maven home: /usr/share/maven
Java version: 17.0.20.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-17-openjdk-amd64
Default locale: en, platform encoding: UTF-8
OS name: "linux", version: "6.6.87.2-microsoft-standard-wsl2", arch: "amd64", family: "unix"
```

Starter төслийг анх ажиллуулахад Maven 3.8.7 хуучин compiler plugin ашиглаж, Java 5-ийн source болон target тохиргооноос болж хөрвүүлэлт унасан. `maven-compiler-plugin`-ийг 3.13.0 хувилбараар тохируулсны дараа JDK 17 дээр амжилттай ажилласан. Эхний 4 тест алдаагүй бөгөөд Checkstyle зөрчилгүй, JaCoCo хамралтын шаардлагыг хангасан. Анхны гаралт [mvn-verify-start.txt](results/mvn-verify-start.txt), [starter CI](https://github.com/Bayraa12/F.CSA313_lab15/actions/runs/50613204686)-д байгаа.

## Хэсэг 1 — Репо болон хамгаалагдсан main

GitHub дээр public репо ашиглаж, `main` branch дээр CI ногоон болсны дараа [Protect main ruleset](https://github.com/Bayraa12/F.CSA313_lab15/rules/30042051)-ийг Active төлөвт оруулсан.

| Тохиргоо | Утга |
|---|---|
| Target branch | `main` |
| Require a pull request before merging | Идэвхтэй |
| Required approvals | 0 (ганцаарчилсан хувилбар) |
| Required status check | `build` |
| Require branches to be up to date | Идэвхтэй |
| Block force pushes | Идэвхтэй |
| Bypass list | Хоосон |

README-д туршилтын мөр нэмж main руу шууд commit, push хийж үзэхэд GitHub хүсэлтийг татгалзсан.

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
```

Туршилтын commit-ийг буцааж, логийг `feature/multiply-divide` branch-аар PR #1-д оруулсан. Бүтэн гаралт [direct-push-rejected.txt](results/direct-push-rejected.txt)-д байна.

## Хэсэг 2 — PR #1, multiply ба divide

[PR #1 — multiply and divide with tests](https://github.com/Bayraa12/F.CSA313_lab15/pull/1)

`Calculator` ангид үржүүлэх болон хуваах үйлдлүүдийг нэмсэн. Хуваагч 0 бол `IllegalArgumentException` шиднэ. Үржүүлэхийг эерэг, тэг, сөрөг утгаар, хуваахыг энгийн хуваалт, сөрөг бүхэл хуваалт болон тэгээр хуваах нөхцөлөөр шалгасан.

Эхний хувилбарт нийт 10 тест амжилттай ажиллаж, CI ногоон болсон. [Maven verify лог](results/mvn-verify-pr1.txt) болон [PR #1 анхны CI](https://github.com/Bayraa12/F.CSA313_lab15/actions/runs/50617356533)-ийн үр дүн таарч байгаа.

## Хэсэг 3 — Ганцаарчилсан review

PR #1-ийн өөрчлөлтийг `review-checklist.md`-ийн зөв байдал, тестүүд, уншигдах байдал, аюулгүй байдал, дизайн, процесс гэсэн зургаан чиглэлээр шалгасан. Олдворуудыг тухайн мөр дээр inline сэтгэгдлээр бичиж, засварын дараа хариулж resolve хийсэн.

| Олдвор | Checklist-ийн чиглэл | Авторын хариу |
|---|---|---|
| Хуваалтын тайлбарт бүхэл тоон үр дүн тэг рүү чиглэн таслагдахыг бичээгүй. | Уншигдах байдал | Javadoc-ийг тодорхой болгож зассан. |
| Сөрөг хуваагч болон тэг хүртвэрийн тест дутуу. | Зөв байдал, тестүүд | `divide(7, -2)` ба `divide(0, 5)` тест нэмсэн. |
| `assertThrows` нь exception-ийн төрлийг шалгасан ч мессежийг шалгаагүй. | Тестүүд | `getMessage()`-ийг `assertEquals` ашиглан баталгаажуулсан. |

Засварын `5a7e9df` commit-д нийт 12 тест амжилттай болсон. Гурван сэтгэгдэлд бүгдэд нь хариулж resolve хийсний дараа CI ногоон болсон тул PR #1-ийг squash merge хийсэн. [Review засварын лог](results/mvn-verify-review.txt), [review-ийн сэтгэгдлүүд](https://github.com/Bayraa12/F.CSA313_lab15/pull/1#pullrequestreview-6430084561) болон [review-ийн CI](https://github.com/Bayraa12/F.CSA313_lab15/actions/runs/50623303705)-г шалгаж болно.

## Хэсэг 4 — PR #2, улаан CI ба засвар

[PR #2 — percent and CI gates](https://github.com/Bayraa12/F.CSA313_lab15/pull/2)

`percentOf` үйлдлийг хийхдээ эхний commit-д зориуд буруу нэршил, if-ийн хаалтгүй бичиглэл, операторын зайгүй код нэмсэн. Дараа нь хэв маягийг засаж, тестгүй хувилбараар coverage-ийн алдааг харсан. Эцсийн commit-д энгийн хувь, бутархай хувь, тэг хуваагчийн 3 тест нэмсэн.

| Commit | Хийсэн ажил | Checkstyle | Тест | JaCoCo | GitHub Actions |
|---|---|---|---|---|---|
| `809bd97` | Зориуд буруу `Percent_Of` | 6 зөрчил | Ажиллаагүй | Ажиллаагүй | [Улаан](https://github.com/Bayraa12/F.CSA313_lab15/actions/runs/50624458579) |
| `7b83b3c` | 4а. Нэршил, хаалт, зай зассан | 0 зөрчил | 12 амжилттай | 70%, босго 80% | [Улаан](https://github.com/Bayraa12/F.CSA313_lab15/actions/runs/50625494115) |
| `4abf6b6` | 4б. 3 тест нэмсэн | 0 зөрчил | 15 амжилттай | Хамралтын шалгалт тэнцсэн | [Ногоон](https://github.com/Bayraa12/F.CSA313_lab15/actions/runs/50626767086) |

### Эхний commit — Checkstyle улаан

```text
[ERROR] /mnt/c/Users/Dell/Documents/чанарын баталгаа ба туршилт/lab15/F.CSA313_lab15/src/main/java/mn/edu/must/sqat/Calculator.java:31:19: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'. [MethodName]
[ERROR] /mnt/c/Users/Dell/Documents/чанарын баталгаа ба туршилт/lab15/F.CSA313_lab15/src/main/java/mn/edu/must/sqat/Calculator.java:32:9: 'if' construct must use '{}'s. [NeedBraces]
[ERROR] /mnt/c/Users/Dell/Documents/чанарын баталгаа ба туршилт/lab15/F.CSA313_lab15/src/main/java/mn/edu/must/sqat/Calculator.java:33:17: '*' is not followed by whitespace. [WhitespaceAround]
[INFO] BUILD FAILURE
```

`You have 6 Checkstyle violations.` гэсэн алдааны мөрөөс нийт 6 зөрчил гарсан нь харагдсан. Нэршлийн 1, хаалтны 1, операторын өмнөх болон дараах зайны 4 зөрчил байсан. Бүтэн лог [pr2-1-checkstyle.txt](results/pr2-1-checkstyle.txt)-д байна.

Maven-ийн `validate` үе шатанд Checkstyle ажилладаг учраас зөрчил илэрмэгц build зогссон. Иймээс дараагийн `test` болон `verify` шатанд хүрээгүй, эхний логт JaCoCo ажиллаагүй.

### Алхам 4а — JaCoCo улаан

Хэв маягийг зассаны дараа Checkstyle зөрчилгүй, 12 тест бүгд амжилттай болсон. Харин `percentOf` тестгүй учраас JaCoCo-ийн шугамын хамралт 70% гарсан.

```text
[INFO] You have 0 Checkstyle violations.
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.70, but expected minimum is 0.80
[INFO] BUILD FAILURE
```

Гаралтыг [pr2-2-coverage.txt](results/pr2-2-coverage.txt)-д хадгалсан. CI улаан байсан тул main руу merge хийх боломжгүй байв.

### Алхам 4б — CI ногоон

`percentOf(1, 4)` нь 25.0, `percentOf(1, 8)` нь 12.5, `percentOf(5, 0)` нь 0.0 болохыг тестээр шалгасан.

```text
[INFO] Tests run: 15, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

Бүх тест болон хамралтын шаардлагыг хангасан. [pr2-3-green.txt](results/pr2-3-green.txt)-д бодит гаралт байгаа. PR #2 дээр тэг хуваагч, бутархай хувийн тестийг өөрийн review-ээр шалгасны дараа merge хийсэн. [Merge-ийн дараах main CI](https://github.com/Bayraa12/F.CSA313_lab15/actions/runs/50626934237) мөн ногоон болсон.

## Дүгнэлт

Review хийхэд бүхэл хуваалтын тайлбар дутуу, зарим хязгаарын утга болон exception-ийн мессеж шалгагдаагүй байгааг олсон. Эдгээрийг CI анзаараагүй ч кодыг дахин уншихад харагдсан. Харин Checkstyle нэршил, хаалт, операторын зайны зургаан зөрчлийг шууд илрүүлсэн. Хэв маягийг засахад тестүүд тэнцсэн ч JaCoCo 70%-ийн хамралтыг хангалтгүй гэж үзсэн. Жижиг commit бүрийн CI үр дүнг тусад нь харах боломжтой байсан тул алдаа аль шатанд гарсныг ойлгож, хурдан засахад амар байлаа. Шинэ гурван тест нэмсний дараа CI ногоон болж PR-ийг merge хийж чадсан. Цаашдаа курсын төслүүддээ хамгаалагдсан main, жижиг PR, review болон CI ашиглана.
