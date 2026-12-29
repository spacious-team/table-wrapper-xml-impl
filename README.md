![java-version](https://img.shields.io/badge/Java-11-brightgreen?style=flat-square)
![jitpack-last-release](https://jitpack.io/v/spacious-team/table-wrapper-xml-impl.svg?style=flat-square)
[![Unit tests](https://img.shields.io/endpoint.svg?url=https%3A%2F%2Factions-badge.atrox.dev%2Fspacious-team%2Ftable-wrapper-xml-impl%2Fbadge%3Fref%3Ddevelop&style=flat-square&label=Test&logo=none)](
https://github.com/spacious-team/table-wrapper-xml-impl/actions/workflows/unit-tests.yml)
[![Coverage](https://img.shields.io/codecov/c/github/spacious-team/table-wrapper-xml-impl/develop?label=Coverage&style=flat-square&token=AWW0J6C1EI)](
https://codecov.io/gh/spacious-team/table-wrapper-xml-impl)

### Overview

This library implements the Table Wrapper API for reading tables in Microsoft Office Excel 2003
[SpreadsheetML](https://en.wikipedia.org/wiki/SpreadsheetML) files (`.xml`).

If you use the [Spring Boot Starter](https://github.com/spacious-team/table-wrapper-spring-boot-starter),
you can skip the registration step. Otherwise, register the XML table factory before reading any tables.

```java
TableFactoryRegistry.add(new XmlTableFactory());
```

The following example creates tables from the first worksheet in `1.xml`.

```java
ExcelReader reader = new ExcelReader();
Workbook book = reader.getWorkbook(Files.newInputStream(Path.of("1.xml")));
ReportPage reportPage = new XmlReportPage(book.getWorksheetAt(0));

Table table1 = reportPage.createTable("Table 1 description", ...);
...
Table tableN = reportPage.createTable("Table N description", ...);
```

Use the resulting `Table` objects (`table1` through `tableN`) to access rows and read cell values.
See the [Table Wrapper API documentation](https://github.com/spacious-team/table-wrapper-api) for more details.

### Adding the library to your project

This library is available through [JitPack](https://jitpack.io/#spacious-team/table-wrapper-xml-impl).
For Apache Maven, add the JitPack repository to your `pom.xml`.

```xml
<repositories>
    <repository>
        <id>central</id>
        <name>Central Repository</name>
        <url>https://repo.maven.apache.org/maven2</url>
        <snapshots>
            <enabled>false</enabled>
        </snapshots>
    </repository>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

Then add the library to the `<dependencies>` section.

```xml
<dependency>
    <groupId>com.github.spacious-team</groupId>
    <artifactId>table-wrapper-xml-impl</artifactId>
    <version>master-SNAPSHOT</version>
</dependency>
```

Choose a value for `<version>` according to the build you need.

- For a published release, use a version from [GitHub Releases](https://github.com/spacious-team/table-wrapper-xml-impl/releases).
- For the latest commit on a branch, use `<branch>-SNAPSHOT`, such as `master-SNAPSHOT` in the example above.
- For a specific commit, use the first 10 characters of its commit hash.
