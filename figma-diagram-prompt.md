# Figma Architecture Diagram — NestJS Educational Platform (Udemy-like)

## Context

Create a software architecture diagram in Figma using the component library from:
https://www.figma.com/design/74CHjpDIWfbevu2HdE0zYq/Software-Architecture-Components--Community-?node-id=1-155

The platform is a NestJS microservices educational system with 6 microservices. Use only these component types from the library:

| Library element | When to use |
|---|---|
| **Приложение** (Application) | One per microservice — outermost wrapper |
| **Модуль** (Module) | One per NestJS module inside a microservice |
| **Компонент** (Component) | One per class: Controller, Service, Repository, Gateway |
| **Связи → Внутренняя** (solid arrow) | Internal call between components in same or different service |
| **Связи → Внешняя** (dashed arrow) | Async event / message broker message / external API call |
| **Связи/Подпись** (connection label) | Label on arrow: method name or event name + transport (HTTP, TCP, AMQP) |
| **Передаваемый объект** (Transfer Object) | DTO flowing along a connection — type: command / query / event |
| **Детализация** (Detail list) | Key fields of a DTO or Entity when needed for clarity |

---

## Microservices & Internal Structure

Place each microservice as an **Приложение** block. Inside each, create **Модуль** groups containing **Компонент** nodes.

---

### 1. Приложение: Accounts

Handles authentication and user profiles.

#### Модуль: Auth
- Компонент: `AuthController` · type: Controller · HTTP + TCP
- Компонент: `AuthService` · type: Service
- Компонент: `JwtStrategy` · type: Strategy
- Компонент: `UsersRepository` · type: Repository

#### Модуль: Teacher Profile
- Компонент: `TeacherProfileController` · type: Controller · HTTP
- Компонент: `TeacherProfileService` · type: Service

#### Модуль: Student Profile
- Компонент: `StudentProfileController` · type: Controller · HTTP
- Компонент: `StudentProfileService` · type: Service

**Internal connections (Внутренняя):**
- `AuthController` → `AuthService` · label: `validateUser()`
- `AuthService` → `UsersRepository` · label: `findByEmail()`
- `TeacherProfileController` → `TeacherProfileService` · label: `getProfile()`
- `StudentProfileController` → `StudentProfileService` · label: `getProfile()`
- `AuthService` → `JwtStrategy` · label: `sign()`

---

### 2. Приложение: Course

Manages courses, lessons, and reviews.

#### Модуль: Course
- Компонент: `CourseController` · type: Controller · HTTP
- Компонент: `CourseService` · type: Service
- Компонент: `CourseRepository` · type: Repository

#### Модуль: Lesson
- Компонент: `LessonController` · type: Controller · HTTP
- Компонент: `LessonService` · type: Service
- Компонент: `LessonRepository` · type: Repository

#### Модуль: Review
- Компонент: `ReviewController` · type: Controller · HTTP
- Компонент: `ReviewService` · type: Service
- Компонент: `ReviewRepository` · type: Repository

**Internal connections (Внутренняя):**
- `CourseController` → `CourseService` · label: `createCourse()`
- `CourseService` → `CourseRepository` · label: `save()`
- `LessonController` → `LessonService` · label: `createLesson()`
- `LessonService` → `LessonRepository` · label: `save()`
- `ReviewController` → `ReviewService` · label: `addReview()`
- `ReviewService` → `ReviewRepository` · label: `save()`

---

### 3. Приложение: Payments

Handles payment processing and purchase records.

#### Модуль: Payment
- Компонент: `PaymentController` · type: Controller · HTTP
- Компонент: `PaymentService` · type: Service
- Компонент: `StripeAdapter` · type: Adapter
- Компонент: `PaymentRepository` · type: Repository

**Internal connections (Внутренняя):**
- `PaymentController` → `PaymentService` · label: `createPayment()`
- `PaymentService` → `StripeAdapter` · label: `charge()`
- `PaymentService` → `PaymentRepository` · label: `save()`

---

### 4. Приложение: Files

Handles file uploads and storage (videos, images).

#### Модуль: Files
- Компонент: `FilesController` · type: Controller · HTTP + TCP
- Компонент: `FilesService` · type: Service
- Компонент: `S3Adapter` · type: Adapter

**Internal connections (Внутренняя):**
- `FilesController` → `FilesService` · label: `uploadFile()`
- `FilesService` → `S3Adapter` · label: `putObject()`

---

### 5. Приложение: Blog

Manages blog posts for instructors.

#### Модуль: Post
- Компонент: `PostController` · type: Controller · HTTP
- Компонент: `PostService` · type: Service
- Компонент: `PostRepository` · type: Repository

**Internal connections (Внутренняя):**
- `PostController` → `PostService` · label: `createPost()`
- `PostService` → `PostRepository` · label: `save()`

---

### 6. Приложение: Email

Handles mailing lists and sending transactional/marketing emails.

#### Модуль: Mailing List
- Компонент: `MailingListController` · type: Controller · TCP
- Компонент: `MailingListService` · type: Service
- Компонент: `MailingListRepository` · type: Repository

#### Модуль: Mailing
- Компонент: `MailingController` · type: Controller · TCP
- Компонент: `MailingService` · type: Service
- Компонент: `NodemailerAdapter` · type: Adapter

**Internal connections (Внутренняя):**
- `MailingListController` → `MailingListService` · label: `subscribe()`
- `MailingListService` → `MailingListRepository` · label: `save()`
- `MailingController` → `MailingService` · label: `sendEmail()`
- `MailingService` → `NodemailerAdapter` · label: `send()`

---

## Cross-Service Connections (Внешняя — dashed arrows)

These are async events over a message broker (AMQP/RabbitMQ) unless noted as TCP/HTTP.

### Accounts → Email
- Arrow from `AuthService` (Accounts) → `MailingListController` (Email)
- Label: `user.registered` · type: event · transport: AMQP
- Передаваемый объект: `UserRegisteredEvent` · type: event
  - Детализация: `userId`, `email`, `name`

### Accounts → Email
- Arrow from `AuthService` (Accounts) → `MailingController` (Email)
- Label: `send.welcome-email` · type: command · transport: AMQP
- Передаваемый объект: `SendWelcomeEmailCommand` · type: command
  - Детализация: `email`, `name`

### Payments → Course
- Arrow from `PaymentService` (Payments) → `CourseService` (Course)
- Label: `payment.confirmed` · type: event · transport: AMQP
- Передаваемый объект: `PaymentConfirmedEvent` · type: event
  - Детализация: `userId`, `courseId`, `amount`

### Payments → Email
- Arrow from `PaymentService` (Payments) → `MailingController` (Email)
- Label: `send.payment-receipt` · type: command · transport: AMQP
- Передаваемый объект: `SendPaymentReceiptCommand` · type: command
  - Детализация: `email`, `courseTitle`, `amount`

### Course → Files
- Arrow from `LessonService` (Course) → `FilesController` (Files)
- Label: `upload.lesson-video` · type: command · transport: TCP
- Передаваемый объект: `UploadVideoCommand` · type: command
  - Детализация: `lessonId`, `buffer`, `mimetype`

### Course → Email
- Arrow from `CourseService` (Course) → `MailingController` (Email)
- Label: `send.course-published` · type: command · transport: AMQP
- Передаваемый объект: `CoursePublishedCommand` · type: command
  - Детализация: `courseId`, `courseTitle`, `teacherName`

### Blog → Email
- Arrow from `PostService` (Blog) → `MailingController` (Email)
- Label: `send.new-post` · type: command · transport: AMQP
- Передаваемый объект: `NewPostNotificationCommand` · type: command
  - Детализация: `postId`, `title`, `authorName`

### Course → Accounts (identity check)
- Arrow from `CourseController` (Course) → `AuthController` (Accounts)
- Label: `get.user` · type: query · transport: TCP
- Передаваемый объект: `GetUserQuery` · type: query
  - Детализация: `userId`

### Payments → Accounts (identity check)
- Arrow from `PaymentController` (Payments) → `AuthController` (Accounts)
- Label: `get.user` · type: query · transport: TCP
- Передаваемый объект: `GetUserQuery` · type: query
  - Детализация: `userId`

---

## Layout Guidelines

1. Arrange 6 **Приложение** blocks in a 2-column grid: left column Accounts / Payments / Files, right column Course / Blog / Email.
2. Place cross-service arrows between the relevant application blocks, routing outside module boundaries.
3. All async AMQP events should use dashed arrows (Внешняя).
4. All synchronous TCP/HTTP calls should use solid arrows (Внутренняя).
5. Attach a **Связи/Подпись** label to every cross-service arrow.
6. Place **Передаваемый объект** shapes mid-arrow on cross-service connections.
7. Attach **Детализация** lists to each DTO shape showing its key fields.