# Expense Tracker

A small REST API for tracking personal expenses, built to practise modern Java and Spring Boot.

## Stack

- Java 25
- Spring Boot 4.2 (Spring Web)
- Maven (via the included wrapper, so no global install is needed)

## Running it

From IntelliJ: open `ExpenseTrackerApplication` and click the green Run arrow.

From a terminal (Windows):

```powershell
.\mvnw.cmd spring-boot:run
```

The app starts on <http://localhost:8080>.

## Running the tests

```powershell
.\mvnw.cmd test
```

## Project layout

```
src/main/java/com/enjulian/expensetracker   application code
src/main/resources                          application.properties, static files
src/test/java/com/enjulian/expensetracker   tests
```

## Roadmap

- [ ] `Expense` model and CRUD endpoints
- [ ] Persist expenses with Spring Data JPA
- [ ] Categories
- [ ] Monthly totals
