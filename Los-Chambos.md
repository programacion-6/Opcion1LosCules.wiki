# Option 1 - Library Management System

Members:
- Fabian Romero Claros
- Leonardo Alberto Herrera Rosales
- Santiago Caballero Manzaneda
- Gabriela Garcia Villalobos

## Project Management
For progress tracking and task management, please visit our [Trello Dashboard](https://trello.com/invite/b/66bf9e57458bf3ef4f093807/ATTIf28ab1bf11e22e7d0185acd0dfeefb8fB0F48775/group2-chambos-library).

## Documentation
Conventions that [Los Chambos](https://docs.google.com/document/d/1CJfqssnU400UNywXvhuKzJS-IsUfd13D6u0mIsRdQ_E/edit?usp=sharing) will follow.

## OBSERVATION

### ENHANCEMENTS

#### Done
- Refactor Search Interface in UML (Fabian Romero) Status: (Done)
- Refactor Manager Classes in UML(Fabian Romero) Status: (Done)
- Add unique ID to entities (Fabian Romero) Status: (Done)
- Apply SRP in Book Model Class (Fabian Romero) Status: (Done)
- Add Files gitignore (Gabriela Garcia) Status: (Done)
- Implement CI (Gabriela Garcia) Status: (Done)
- Pagination Class improve (Santiago Caballero) Status: (Done)
- Organization of documentation (Gabriela Garcia) Status: (Done)
- Template method Improve (Gabriela Garcia) Status: (Done)
- Apply generics to search interfaces and make concrete classes of search criteria more extensible for different data types. (Fabian Romero) Status: (Done)
- Title validation Bug fix (Santiago Caballero) Status: (Done)
- Add abstract class for managers repeated code(Fabian Romero) Status: (Done)
- Improved PatronSearchMenu and BookSearchMenu (Gabriela Garcia) Status: (Done)
- Add validation for email in Patron contact details (Santiago Caballero) Status: (Done)
- Add selection of entities by selectable list instead of by attributes (Fabian Romero) Status: (Done)
- Validate that a book was borrowed before to return it (Fabian Romero) Status: (Done)
- Implement Factory + Strategy Pattern to Validations (Santiago Caballero) Status: (Done)
- Add due date to borrowing book operation (Fabian Romero) Status: (Done)

#### Code Review

#### In Progress

- Improved Database (Leonardo Herrera) Status: (In Progress)
- Title validation Bug fix (Santiago Caballero) Status: (In Progress)

#### Blocked

# UML

**1. Strategy Pattern**

**Ubicación:** En la gestión de búsqueda y reportes.

**Descripción:** Se define una interfaz (ISearchStrategy) y varias clases concretas (SearchByTitle, SearchByAuthor, etc.) que implementan esta interfaz. Esto permite cambiar la estrategia de búsqueda sin modificar el código del cliente. Similarmente, en los reportes, el patrón de estrategia se aplica a la generación de diferentes tipos de informes (IReportStrategy, BorrowingHistoryReport, etc.).

**2. Template Method**

**Ubicación:** En las operaciones de préstamo.

**Descripción:** La clase abstracta BorrowingOperation define el esqueleto del algoritmo en su método execute(), que llama a métodos específicos (validate(), updateRecords(), notifyPatron()). Las clases BorrowBook y ReturnBook implementan estos métodos de manera específica, permitiendo que el comportamiento general se mantenga, mientras que los detalles se dejan a las subclases. Este patrón se usa para definir un algoritmo en una clase base y permitir que las subclases alteren partes del algoritmo sin cambiar su estructura general.

## 3. Factory + Strategy Pattern

**Location:** In validation management.

**Description:** A `ValidatorFactory` class is used to create specific validator instances (`Validator<Book>`, `Validator<Patron>`, `Validator<BorrowingOperation>`) based on the entity type. The Factory pattern encapsulates the object creation, and by combining it with the Strategy pattern, each `Validator` uses a list of validation strategies (`IValidation`), allowing validation rules to be changed or added without modifying existing validators. This approach makes validation management flexible and extensible.

## 4. Strategy Pattern

**Location:** In the pagination system.

**Description:** In the implementation of the paginator (`Paginator<T>`), the Strategy pattern is applied to handle different types of pagination, such as standard pagination and in a future implementation infinite scroll. An interface (e.g., `IPaginationStrategy`) defines the contract for pagination, and concrete classes (`StandardPagination`) implement this interface. This allows the pagination system to adapt easily to different pagination behaviors without changing the paginator's code.
