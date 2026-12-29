# راهنمای نمودارهای UML سامانه مدیریت و پایش مشاوره تحصیلی

این پوشه برای مسیر `docs/uml/` پروژه تهیه شده است. نمودارها بر اساس SRS سامانه مدیریت و پایش عملکرد تحصیلی دانش‌آموزان در فرایند مشاوره کنکور طراحی شده‌اند و با Mermaid نوشته شده‌اند؛ GitHub نمودارهای Mermaid داخل فایل Markdown را نمایش می‌دهد.

> شناسه سند مبنا: `SRS-ECMS-1.0` — نسخه هدف: `1.0`  
> بازیگران نسخه اول: دانش‌آموز، مشاور تحصیلی و مدیر سامانه.

## فهرست نمودارها

| گروه | شناسه | عنوان |
|---|---|---|
| موارد کاربرد | UC-01 | نمای کلی سامانه |
| موارد کاربرد | UC-02 | موارد کاربرد دانش‌آموز |
| موارد کاربرد | UC-03 | موارد کاربرد مشاور |
| موارد کاربرد | UC-04 | موارد کاربرد مدیر سامانه |
| کلاس‌ها | CD-01 | مدل دامنه و روابط موجودیت‌ها |
| کلاس‌ها | CD-02 | حساب‌های کاربری و نقش‌ها |
| کلاس‌ها | CD-03 | برنامه مطالعاتی و فعالیت‌ها |
| کلاس‌ها | CD-04 | عملکرد روزانه |
| کلاس‌ها | CD-05 | آزمون و نتایج |
| کلاس‌ها | CD-06 | پرسش و پاسخ |
| کلاس‌ها | CD-07 | سرویس‌ها و لایه‌های سامانه |
| توالی پیام‌ها | SD-01 | ثبت‌نام دانش‌آموز |
| توالی پیام‌ها | SD-02 | ورود کاربر |
| توالی پیام‌ها | SD-03 | ایجاد برنامه مطالعاتی |
| توالی پیام‌ها | SD-04 | ثبت عملکرد روزانه |
| توالی پیام‌ها | SD-05 | ثبت نتیجه آزمون |
| توالی پیام‌ها | SD-06 | ارسال سؤال و پاسخ مشاور |
| توالی پیام‌ها | SD-07 | غیرفعال‌سازی حساب کاربری |
| فعالیت‌ها | AD-01 | اعتبارسنجی ثبت‌نام |
| فعالیت‌ها | AD-02 | تصمیم ورود |
| فعالیت‌ها | AD-03 | ایجاد و انتشار برنامه هفتگی |
| فعالیت‌ها | AD-04 | ثبت عملکرد روزانه |
| فعالیت‌ها | AD-05 | ثبت نتیجه آزمون |
| فعالیت‌ها | AD-06 | پاسخ‌گویی به سؤال |
| ماشین حالت | SM-01 | وضعیت حساب کاربری |
| ماشین حالت | SM-02 | چرخه وضعیت برنامه مطالعاتی |
| ماشین حالت | SM-03 | چرخه پرسش و پاسخ |
| مؤلفه‌ها | CO-01 | اجزای سامانه |
| بسته‌ها | PK-01 | بسته‌های منطقی سامانه |
| استقرار | DP-01 | محیط اجرا |

---

# موارد کاربرد

## نمای کلی (UC-01)

نمودار زیر امکانات اصلی هر سه نقش را در یک نگاه نشان می‌دهد. احراز هویت برای امکانات اختصاصی لازم است؛ ثبت‌نام در نسخه اول برای دانش‌آموز در نظر گرفته شده و حساب مشاور توسط مدیر ساخته می‌شود.

```mermaid
flowchart LR
    Student[دانش‌آموز]
    Consultant[مشاور]
    Admin[مدیر سامانه]

    subgraph System["سامانه مدیریت و پایش مشاوره تحصیلی"]
      UC1([ثبت‌نام دانش‌آموز])
      UC2([ورود و خروج])
      UC3([مشاهده پروفایل])
      UC4([مشاهده برنامه هفتگی])
      UC5([ثبت عملکرد روزانه])
      UC6([مشاهده سوابق و گزارش])
      UC7([مشاهده نتایج آزمون])
      UC8([ارسال سؤال و مشاهده پاسخ])
      UC9([مدیریت دانش‌آموزان])
      UC10([ایجاد و ویرایش برنامه])
      UC11([بررسی عملکرد])
      UC12([مشاهده نتایج آزمون دانش‌آموز])
      UC13([پاسخ به سؤال‌ها])
      UC14([مدیریت کاربران])
      UC15([ایجاد حساب مشاور])
      UC16([مشاهده آمار کلی])
    end

    Student --> UC1
    Student --> UC2
    Student --> UC3
    Student --> UC4
    Student --> UC5
    Student --> UC6
    Student --> UC7
    Student --> UC8

    Consultant --> UC2
    Consultant --> UC9
    Consultant --> UC10
    Consultant --> UC11
    Consultant --> UC12
    Consultant --> UC13

    Admin --> UC2
    Admin --> UC14
    Admin --> UC15
    Admin --> UC16
```

## دانش‌آموز (UC-02)

دانش‌آموز پس از ثبت‌نام و ورود، برنامه و فعالیت‌های هفتگی خود را مشاهده می‌کند، عملکرد روزانه را ثبت می‌کند و به سوابق و نتایج آزمون خود دسترسی دارد. او می‌تواند سؤال متنی برای مشاور اصلی خود بفرستد.

```mermaid
flowchart TD
    S[دانش‌آموز]
    subgraph StudentCases["موارد کاربرد دانش‌آموز"]
      A([ثبت‌نام])
      B([ورود به سامانه])
      C([مشاهده پروفایل تحصیلی])
      D([مشاهده برنامه هفتگی])
      E([مشاهده جزئیات فعالیت روزانه])
      F([ثبت عملکرد روزانه])
      G([مشاهده سوابق عملکرد])
      H([مشاهده نتایج آزمون])
      I([مشاهده گزارش خلاصه])
      J([ارسال سؤال])
      K([مشاهده پاسخ مشاور])
      L([ویرایش اطلاعات مجاز پروفایل])
    end
    S --> A
    S --> B
    S --> C
    S --> D
    S --> E
    S --> F
    S --> G
    S --> H
    S --> I
    S --> J
    S --> K
    S --> L
```

## مشاور تحصیلی (UC-03)

مشاور فقط به دانش‌آموزان تحت پوشش خود دسترسی دارد. او می‌تواند برنامه هفتگی ایجاد یا ویرایش کند، عملکرد و نتایج آزمون را بررسی کند و به پرسش‌ها پاسخ دهد.

```mermaid
flowchart TD
    C[مشاور]
    subgraph ConsultantCases["موارد کاربرد مشاور"]
      A([ورود به سامانه])
      B([مشاهده فهرست دانش‌آموزان])
      D([مشاهده پروفایل دانش‌آموز])
      E([ایجاد برنامه مطالعاتی])
      F([ویرایش برنامه مطالعاتی])
      G([مشاهده برنامه دانش‌آموز])
      H([مشاهده عملکرد روزانه])
      I([بررسی سوابق عملکرد])
      J([مشاهده نتایج آزمون])
      K([مشاهده گزارش عملکرد])
      L([مشاهده سؤال‌ها])
      M([ارسال پاسخ])
      N([مشاهده سوابق پرسش و پاسخ])
    end
    C --> A
    C --> B
    C --> D
    C --> E
    C --> F
    C --> G
    C --> H
    C --> I
    C --> J
    C --> K
    C --> L
    C --> M
    C --> N
```


## مدیر سامانه (UC-04)

مدیر حساب مشاور ایجاد می‌کند، فهرست کاربران را می‌بیند و وضعیت حساب‌ها را فعال یا غیرفعال می‌کند. در نسخه اول مدیریت امور مالی، والدین یا قابلیت‌های خارج از محدوده به مدیر واگذار نشده است.

```mermaid
flowchart TD
    A[مدیر سامانه]
    subgraph AdminCases["موارد کاربرد مدیر"]
      B([ورود به سامانه])
      C([مشاهده فهرست کاربران])
      D([ایجاد حساب مشاور])
      E([فعال‌سازی حساب])
      F([غیرفعال‌سازی حساب])
      G([مشاهده اطلاعات پایه کاربران])
      H([مشاهده آمار کلی کاربران])
    end
    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
```

---

# کلاس‌ها

## مدل دامنه (CD-01)

مدل دامنه از موجودیت‌های معرفی‌شده در SRS ساخته شده است. `User` اطلاعات مشترک حساب را نگهداری می‌کند و جزئیات تحصیلی و مشاوره در کلاس‌های مرتبط قرار می‌گیرند. هر دانش‌آموز در نسخه اول یک مشاور اصلی دارد؛ ارتباط از طریق `Assignment` ثبت می‌شود.

```mermaid
classDiagram
    class User {
      +int id
      +string name
      +string username
      +string password_hash
      +string role
      +string status
    }
    class Student {
      +int id
      +int user_id
      +string academic_info
    }
    class Consultant {
      +int id
      +int user_id
    }
    class Assignment {
      +int id
      +int student_id
      +int consultant_id
    }
    class StudyPlan {
      +int id
      +int student_id
      +int consultant_id
      +date start_date
      +date end_date
    }
    class StudyTask {
      +int id
      +int plan_id
      +string subject
      +string title
      +string expected_amount
      +string day
    }
    class DailyPerformance {
      +int id
      +int student_id
      +int task_id
      +date date
      +decimal study_duration
      +string description
      +string status
    }
    class Exam {
      +int id
      +string title
      +date exam_date
    }
    class ExamResult {
      +int id
      +int student_id
      +int exam_id
      +string subject
      +decimal score
    }
    class Question {
      +int id
      +int student_id
      +int consultant_id
      +text content
      +datetime created_at
    }
    class Answer {
      +int id
      +int question_id
      +text content
      +datetime created_at
    }

    User "1" -- "0..1" Student : profile
    User "1" -- "0..1" Consultant : profile
    Student "1" -- "0..1" Assignment : assigned
    Consultant "1" -- "0..*" Assignment : supervises
    Student "1" -- "0..*" StudyPlan : owns
    Consultant "1" -- "0..*" StudyPlan : creates
    StudyPlan "1" -- "1..*" StudyTask : contains
    Student "1" -- "0..*" DailyPerformance : records
    StudyTask "1" -- "0..*" DailyPerformance : tracked in
    Student "1" -- "0..*" ExamResult : obtains
    Exam "1" -- "0..*" ExamResult : includes
    Student "1" -- "0..*" Question : sends
    Consultant "1" -- "0..*" Question : receives
    Question "1" -- "0..1" Answer : answered by
```

## حساب‌های کاربری و نقش‌ها (CD-02)

ویژگی‌های مشترک ورود در `User` قرار دارند. `Student` و `Consultant` پروفایل‌های تخصصی هستند. مدیر سامانه نیز در SRS به‌عنوان نقش کاربری تعریف شده است؛ بنابراین در مدل مفهومی با مقدار `role = ADMIN` در `User` نمایش داده می‌شود و جدول تخصصی جداگانه‌ای برای او در SRS مشخص نشده است.

```mermaid
classDiagram
    class User {
      +int id
      +string name
      +string username
      +string password_hash
      +Role role
      +AccountStatus status
      +login()
      +logout()
      +changePassword()
    }
    class Student {
      +int id
      +int user_id
      +string academic_info
      +viewStudyPlan()
      +submitDailyPerformance()
      +submitQuestion()
    }
    class Consultant {
      +int id
      +int user_id
      +viewAssignedStudents()
      +createStudyPlan()
      +reviewPerformance()
      +answerQuestion()
    }
    class Role {
      <<enumeration>>
      STUDENT
      CONSULTANT
      ADMIN
    }
    class AccountStatus {
      <<enumeration>>
      ACTIVE
      INACTIVE
    }
    User --> Role
    User --> AccountStatus
    User "1" -- "0..1" Student
    User "1" -- "0..1" Consultant
```

## برنامه مطالعاتی و فعالیت‌ها (CD-03)

هر برنامه به یک دانش‌آموز و مشاور مربوط متصل است و می‌تواند فعالیت‌های متعددی برای روزهای مختلف هفته داشته باشد. ایجاد و ویرایش برنامه بر عهده مشاور است.

```mermaid
classDiagram
    class StudyPlan {
      +int id
      +int student_id
      +int consultant_id
      +date start_date
      +date end_date
      +create()
      +update()
      +getTasks()
    }
    class StudyTask {
      +int id
      +int plan_id
      +string subject
      +string title
      +string expected_amount
      +WeekDay day
    }
    class WeekDay {
      <<enumeration>>
      SATURDAY
      SUNDAY
      MONDAY
      TUESDAY
      WEDNESDAY
      THURSDAY
      FRIDAY
    }
    StudyPlan "1" *-- "1..*" StudyTask : includes
    StudyTask --> WeekDay
```

## عملکرد روزانه (CD-04)

ثبت عملکرد به دانش‌آموز و تاریخ مربوط است و می‌تواند به فعالیت برنامه‌ریزی‌شده مرتبط باشد. SRS فیلدهای تاریخ، درس یا فعالیت، مدت مطالعه و توضیحات را مشخص کرده است. وضعیت انجام فعالیت نیز در ساختار پیشنهادی پایگاه داده آمده است.

```mermaid
classDiagram
    class DailyPerformance {
      +int id
      +int student_id
      +int task_id
      +date date
      +decimal study_duration
      +string description
      +string status
      +create()
      +update()
    }
    class Student {
      +int id
      +string academic_info
    }
    class StudyTask {
      +int id
      +string subject
      +string title
    }
    Student "1" -- "0..*" DailyPerformance : records
    StudyTask "0..1" -- "0..*" DailyPerformance : refers to
```

## آزمون و نتایج (CD-05)

هر آزمون می‌تواند چند نتیجه درسی داشته باشد و هر نتیجه به دانش‌آموز مشخصی تعلق دارد. مطابق SRS ثبت‌کننده می‌تواند دانش‌آموز یا مشاور باشد و روش نهایی ثبت هنوز نیازمند تصمیم‌گیری است؛ بنابراین در مدل داده‌ای، ثبت‌کننده به‌عنوان ویژگی قطعی اضافه نشده است.

```mermaid
classDiagram
    class Exam {
      +int id
      +string title
      +date exam_date
    }
    class ExamResult {
      +int id
      +int student_id
      +int exam_id
      +string subject
      +decimal score
    }
    class Student {
      +int id
    }
    Exam "1" -- "1..*" ExamResult : contains
    Student "1" -- "0..*" ExamResult : has
```

## پرسش و پاسخ (CD-06)

در مدل اولیه هر سؤال حداکثر یک پاسخ دارد؛ این موضوع در SRS به‌عنوان فرض باز ذکر شده و باید نهایی شود. ارتباط سؤال با دانش‌آموز و مشاور مشخص است.

```mermaid
classDiagram
    class Question {
      +int id
      +int student_id
      +int consultant_id
      +text content
      +datetime created_at
      +string status
    }
    class Answer {
      +int id
      +int question_id
      +text content
      +datetime created_at
    }
    class Student {
      +int id
    }
    class Consultant {
      +int id
    }
    Student "1" -- "0..*" Question : sends
    Consultant "1" -- "0..*" Question : receives
    Question "1" -- "0..1" Answer : has
```

## سرویس‌ها و لایه‌های سامانه (CD-07)

این نمودار، تفکیک معماری پیشنهادی در SRS را به کلاس‌ها و سرویس‌های مفهومی تبدیل می‌کند. نام فریم‌ورک و فناوری پایگاه داده در SRS تعیین نشده است؛ از این رو پیاده‌سازی مشخصی فرض نشده است.

```mermaid
classDiagram
    class AuthService {
      +registerStudent()
      +login()
      +logout()
      +checkRole()
    }
    class UserService {
      +createConsultant()
      +activateAccount()
      +deactivateAccount()
      +getUsers()
    }
    class StudyPlanService {
      +createPlan()
      +updatePlan()
      +getStudentPlan()
    }
    class PerformanceService {
      +recordPerformance()
      +getPerformanceHistory()
    }
    class ExamService {
      +recordExamResult()
      +getExamResults()
    }
    class ReportService {
      +generateDailySummary()
      +generateWeeklyReport()
      +compareExamResults()
    }
    class QnAService {
      +sendQuestion()
      +answerQuestion()
      +getConversationHistory()
    }
    class Repository {
      <<interface>>
      +save()
      +findById()
      +findAll()
      +update()
    }
    AuthService ..> Repository
    UserService ..> Repository
    StudyPlanService ..> Repository
    PerformanceService ..> Repository
    ExamService ..> Repository
    ReportService ..> Repository
    QnAService ..> Repository
```

---

# توالی پیام‌ها

## ثبت‌نام دانش‌آموز (SD-01)

سامانه اطلاعات ضروری را دریافت و اعتبارسنجی می‌کند، یکتایی نام کاربری را می‌سنجد و در صورت موفقیت حساب دانش‌آموز را ذخیره می‌کند. هش امن رمز عبور از نیازمندی امنیتی SRS ناشی می‌شود.

```mermaid
sequenceDiagram
    actor Student as دانش‌آموز
    participant UI as رابط کاربری
    participant Auth as سرویس احراز هویت
    participant DB as پایگاه داده
    Student->>UI: تکمیل فرم ثبت‌نام
    UI->>Auth: registerStudent(data)
    Auth->>Auth: اعتبارسنجی اطلاعات ضروری
    Auth->>DB: بررسی تکراری نبودن username
    DB-->>Auth: نتیجه بررسی
    alt اطلاعات معتبر و نام کاربری یکتا
      Auth->>Auth: هش کردن رمز عبور
      Auth->>DB: ذخیره حساب دانش‌آموز
      DB-->>Auth: تأیید ذخیره
      Auth-->>UI: ثبت‌نام موفق
      UI-->>Student: نمایش پیام موفقیت
    else داده نامعتبر یا نام کاربری تکراری
      Auth-->>UI: خطای اعتبارسنجی
      UI-->>Student: نمایش پیام خطا
    end
```

## ورود کاربر (SD-02)

نقش و رمز عبور بررسی می‌شوند. در صورت معتبر بودن حساب و فعال بودن آن، نشست ایجاد شده و داشبورد متناسب با نقش نمایش داده می‌شود. حساب غیرفعال نباید امکان ورود داشته باشد.

```mermaid
sequenceDiagram
    actor User as کاربر
    participant UI as رابط کاربری
    participant Auth as سرویس احراز هویت
    participant DB as پایگاه داده
    User->>UI: ارسال نام کاربری و رمز عبور
    UI->>Auth: login(username, password)
    Auth->>DB: دریافت حساب کاربر
    DB-->>Auth: اطلاعات حساب و نقش
    Auth->>Auth: بررسی رمز، نقش و وضعیت حساب
    alt اطلاعات معتبر و حساب فعال
      Auth->>Auth: ایجاد نشست
      Auth-->>UI: موفقیت + نقش کاربر
      UI-->>User: نمایش داشبورد نقش مربوط
    else اطلاعات نامعتبر یا حساب غیرفعال
      Auth-->>UI: پاسخ خطا
      UI-->>User: نمایش پیام خطا
    end
```

## ایجاد برنامه مطالعاتی (SD-03)

مشاور دانش‌آموز تحت پوشش را انتخاب می‌کند، بازه برنامه و فعالیت‌های روزهای هفته را وارد می‌کند. سرویس پیش از ذخیره، مجاز بودن مشاور برای آن دانش‌آموز را بررسی می‌کند.

```mermaid
sequenceDiagram
    actor Consultant as مشاور
    participant UI as رابط کاربری
    participant Plan as سرویس برنامه‌ریزی
    participant DB as پایگاه داده
    Consultant->>UI: انتخاب دانش‌آموز و ثبت جزئیات برنامه
    UI->>Plan: createPlan(studentId, dates, tasks)
    Plan->>DB: بررسی انتساب دانش‌آموز به مشاور
    DB-->>Plan: نتیجه بررسی انتساب
    alt مشاور مجاز است و داده‌ها معتبرند
      Plan->>DB: ذخیره StudyPlan
      Plan->>DB: ذخیره StudyTaskها
      DB-->>Plan: تأیید ذخیره
      Plan-->>UI: برنامه ایجاد شد
      UI-->>Consultant: نمایش تأیید
    else عدم مجوز یا داده نامعتبر
      Plan-->>UI: خطا
      UI-->>Consultant: نمایش پیام خطا
    end
```

## ثبت عملکرد روزانه (SD-04)

دانش‌آموز تاریخ، فعالیت یا درس، مدت مطالعه و توضیحات را ثبت می‌کند. داده باید به حساب خود دانش‌آموز متصل شود و پس از ذخیره در سوابق قابل مشاهده باشد.

```mermaid
sequenceDiagram
    actor Student as دانش‌آموز
    participant UI as رابط کاربری
    participant Performance as سرویس عملکرد
    participant DB as پایگاه داده
    Student->>UI: تکمیل فرم عملکرد روزانه
    UI->>Performance: recordPerformance(data)
    Performance->>Performance: اعتبارسنجی تاریخ و مدت مطالعه
    Performance->>DB: ذخیره عملکرد با student_id کاربر جاری
    DB-->>Performance: نتیجه ذخیره
    alt ذخیره موفق
      Performance-->>UI: ثبت موفق
      UI-->>Student: نمایش تأیید و سوابق به‌روز
    else خطا در اعتبارسنجی یا ذخیره
      Performance-->>UI: خطا
      UI-->>Student: نمایش پیام خطا
    end
```

## ثبت نتیجه آزمون (SD-05)

ثبت نتیجه می‌تواند توسط دانش‌آموز یا مشاور انجام شود. جزئیات مجوز و تعیین ثبت‌کننده در SRS نهایی نشده است؛ در این توالی، سرویس صرفاً ارتباط نتیجه با دانش‌آموز و آزمون را کنترل می‌کند.

```mermaid
sequenceDiagram
    actor Recorder as دانش‌آموز یا مشاور
    participant UI as رابط کاربری
    participant Exam as سرویس آزمون
    participant DB as پایگاه داده
    Recorder->>UI: ورود نام آزمون، تاریخ و نتایج دروس
    UI->>Exam: recordExamResult(studentId, examData)
    Exam->>Exam: اعتبارسنجی داده‌ها
    Exam->>DB: ایجاد یا بازیابی آزمون
    DB-->>Exam: شناسه آزمون
    Exam->>DB: ذخیره نتایج درسی دانش‌آموز
    DB-->>Exam: تأیید ذخیره
    Exam-->>UI: ثبت نتیجه موفق
    UI-->>Recorder: نمایش نتیجه ثبت‌شده
```

## ارسال سؤال و پاسخ مشاور (SD-06)

سؤال به دانش‌آموز و مشاور اصلی او متصل می‌شود. مشاور سؤال را مشاهده کرده و پاسخ متنی ثبت می‌کند؛ دانش‌آموز پاسخ را در سامانه می‌بیند.

```mermaid
sequenceDiagram
    actor Student as دانش‌آموز
    actor Consultant as مشاور
    participant UI as رابط کاربری
    participant QnA as سرویس پرسش و پاسخ
    participant DB as پایگاه داده
    Student->>UI: ارسال متن سؤال
    UI->>QnA: sendQuestion(content)
    QnA->>DB: دریافت مشاور اصلی دانش‌آموز
    DB-->>QnA: consultant_id
    QnA->>DB: ذخیره سؤال
    DB-->>QnA: تأیید
    QnA-->>UI: سؤال ثبت شد
    Consultant->>UI: مشاهده سؤال‌های دریافتی
    UI->>QnA: getPendingQuestions()
    QnA->>DB: دریافت سؤال‌های مشاور
    DB-->>QnA: فهرست سؤال‌ها
    QnA-->>UI: نمایش فهرست
    Consultant->>UI: ثبت پاسخ متنی
    UI->>QnA: answerQuestion(questionId, content)
    QnA->>DB: ذخیره پاسخ
    DB-->>QnA: تأیید ذخیره
    QnA-->>UI: پاسخ ثبت شد
    Student->>UI: مشاهده پاسخ
    UI->>QnA: getAnswers()
    QnA->>DB: دریافت پاسخ دانش‌آموز
    DB-->>QnA: پاسخ‌ها
    QnA-->>UI: نمایش پاسخ
```

## غیرفعال‌سازی حساب کاربری (SD-07)

مدیر وضعیت حساب را تغییر می‌دهد. پس از غیرفعال‌سازی، کاربر نباید بتواند وارد سامانه شود. سوابق تحصیلی و ارتباط‌های قبلی مطابق اصل نگهداری داده‌ها باقی می‌مانند.

```mermaid
sequenceDiagram
    actor Admin as مدیر
    participant UI as رابط کاربری
    participant UserService as سرویس کاربران
    participant DB as پایگاه داده
    Admin->>UI: انتخاب کاربر و غیرفعال‌سازی
    UI->>UserService: deactivateAccount(userId)
    UserService->>UserService: بررسی نقش مدیر
    UserService->>DB: به‌روزرسانی status به INACTIVE
    DB-->>UserService: نتیجه عملیات
    UserService-->>UI: نتیجه تغییر وضعیت
    UI-->>Admin: نمایش تأیید
```

---

# فعالیت‌ها

## اعتبارسنجی ثبت‌نام (AD-01)

حساب فقط در صورت تکمیل اطلاعات ضروری و یکتا بودن نام کاربری ساخته می‌شود.

```mermaid
flowchart TD
    A([شروع]) --> B[دریافت اطلاعات ثبت‌نام]
    B --> C{فیلدهای ضروری تکمیل‌اند؟}
    C -- خیر --> X[نمایش خطای فیلدهای خالی]
    C -- بله --> D{نام کاربری تکراری است؟}
    D -- بله --> Y[نمایش خطای نام کاربری تکراری]
    D -- خیر --> E[هش کردن رمز عبور]
    E --> F[ایجاد حساب دانش‌آموز]
    F --> G[ذخیره در پایگاه داده]
    G --> H([پایان موفق])
    X --> Z([پایان ناموفق])
    Y --> Z
```

## تصمیم ورود (AD-02)

پس از دریافت اطلاعات، سامانه حساب را پیدا کرده و رمز و وضعیت حساب را بررسی می‌کند. در مسیر ناموفق نشست ایجاد نمی‌شود.

```mermaid
flowchart TD
    A([شروع]) --> B[دریافت نام کاربری و رمز]
    B --> C[بازیابی حساب]
    C --> D{حساب وجود دارد؟}
    D -- خیر --> E[نمایش خطای ورود]
    D -- بله --> F{رمز معتبر است؟}
    F -- خیر --> E
    F -- بله --> G{حساب فعال است؟}
    G -- خیر --> E
    G -- بله --> H[ایجاد نشست]
    H --> I[تشخیص نقش]
    I --> J[نمایش داشبورد متناسب]
    J --> K([پایان موفق])
    E --> L([پایان ناموفق])
```

## ایجاد و انتشار برنامه هفتگی (AD-03)

برنامه فقط توسط مشاور مجاز ایجاد یا ویرایش می‌شود و به یک دانش‌آموز و بازه زمانی مشخص تعلق دارد.

```mermaid
flowchart TD
    A([شروع]) --> B[مشاور دانش‌آموز را انتخاب می‌کند]
    B --> C{دانش‌آموز تحت پوشش مشاور است؟}
    C -- خیر --> X[رد عملیات و نمایش خطا]
    C -- بله --> D[ورود بازه زمانی برنامه]
    D --> E{بازه زمانی معتبر است؟}
    E -- خیر --> X
    E -- بله --> F[تعریف فعالیت‌های روزهای هفته]
    F --> G{فعالیت‌ها اطلاعات لازم دارند؟}
    G -- خیر --> Y[درخواست تکمیل اطلاعات]
    Y --> F
    G -- بله --> H[ذخیره برنامه و فعالیت‌ها]
    H --> I[قابل مشاهده شدن برنامه برای دانش‌آموز]
    I --> J([پایان])
    X --> K([پایان ناموفق])
```

## ثبت عملکرد روزانه (AD-04)

عملکرد روزانه به دانش‌آموز واردشده و تاریخ مربوط متصل می‌شود. ویرایش سوابق در SRS به‌عنوان قابلیت مهم آمده و محدودیت زمانی آن هنوز نیازمند تصمیم‌گیری است.

```mermaid
flowchart TD
    A([شروع]) --> B[دانش‌آموز فرم عملکرد را باز می‌کند]
    B --> C[ورود تاریخ، درس یا فعالیت، مدت و توضیحات]
    C --> D{اطلاعات معتبر است؟}
    D -- خیر --> E[نمایش پیام خطا]
    E --> C
    D -- بله --> F[اتصال رکورد به دانش‌آموز جاری]
    F --> G[ذخیره عملکرد]
    G --> H{ذخیره موفق بود؟}
    H -- خیر --> I[نمایش خطای ذخیره]
    H -- بله --> J[به‌روزرسانی سوابق عملکرد]
    J --> K([پایان])
    I --> L([پایان ناموفق])
```

## ثبت نتیجه آزمون (AD-05)

نام آزمون، تاریخ برگزاری و نمره یا درصد درس‌ها دریافت می‌شود. شیوه نهایی تعیین شخص ثبت‌کننده در SRS باز گذاشته شده است.

```mermaid
flowchart TD
    A([شروع]) --> B[ورود اطلاعات آزمون]
    B --> C[ورود نمره یا درصد هر درس]
    C --> D{نام آزمون، تاریخ و نتایج معتبرند؟}
    D -- خیر --> E[نمایش خطای ورودی]
    E --> B
    D -- بله --> F[اتصال نتیجه به دانش‌آموز]
    F --> G[ذخیره آزمون و نتایج]
    G --> H[نمایش نتیجه در سوابق آزمون]
    H --> I([پایان])
```

## پاسخ‌گویی به سؤال (AD-06)

سؤال برای مشاور اصلی دانش‌آموز ثبت می‌شود. پاسخ مشاور در سابقه پرسش و پاسخ نگهداری خواهد شد.

```mermaid
flowchart TD
    A([شروع]) --> B[دانش‌آموز متن سؤال را وارد می‌کند]
    B --> C{متن سؤال خالی نیست؟}
    C -- خیر --> D[نمایش خطا]
    D --> B
    C -- بله --> E[ثبت سؤال برای مشاور اصلی]
    E --> F[مشاور سؤال را مشاهده می‌کند]
    F --> G{مشاور پاسخ می‌دهد؟}
    G -- خیر --> H[وضعیت در انتظار پاسخ]
    H --> F
    G -- بله --> I[ثبت پاسخ متنی]
    I --> J[نمایش پاسخ به دانش‌آموز]
    J --> K([پایان])
```

---

# ماشین حالت

## وضعیت حساب کاربری (SM-01)

حساب می‌تواند فعال یا غیرفعال باشد. مدیر وضعیت را تغییر می‌دهد و حساب غیرفعال امکان ورود ندارد.

```mermaid
stateDiagram-v2
    [*] --> Active: ایجاد حساب
    Active --> Inactive: مدیر / غیرفعال‌سازی
    Inactive --> Active: مدیر / فعال‌سازی مجدد
    Active --> Active: ورود موفق
    Inactive --> Inactive: تلاش برای ورود / رد دسترسی
```

## چرخه وضعیت برنامه مطالعاتی (SM-02)

SRS وضعیت‌های رسمی برنامه را تعیین نکرده است. این نمودار یک مدل پیشنهادی حداقلی برای چرخه عمر برنامه است: برنامه پس از ایجاد قابل مشاهده می‌شود و با پایان بازه زمانی، در سوابق باقی می‌ماند.

```mermaid
stateDiagram-v2
    [*] --> Created: مشاور برنامه را ایجاد می‌کند
    Created --> Available: ذخیره موفق
    Available --> Updated: ویرایش توسط مشاور
    Updated --> Available: ذخیره تغییرات
    Available --> Archived: پایان بازه برنامه
    Archived --> [*]
```

## چرخه پرسش و پاسخ (SM-03)

وضعیت «در انتظار پاسخ» و «پاسخ داده‌شده» از نیازمندی پرسش و پاسخ برداشت شده است. امکان گفت‌وگوی چندمرحله‌ای در SRS قطعی نیست و مدل نسخه اول حداکثر یک پاسخ را فرض می‌کند.

```mermaid
stateDiagram-v2
    [*] --> Pending: ارسال سؤال
    Pending --> Answered: ثبت پاسخ مشاور
    Answered --> [*]: مشاهده پاسخ / پایان
```

---

# مؤلفه‌ها

## اجزای سامانه (CO-01)

مرورگر از طریق رابط کاربری و API به منطق کسب‌وکار دسترسی دارد. منطق کسب‌وکار از لایه دسترسی به داده برای خواندن و نوشتن اطلاعات استفاده می‌کند. فناوری اجرایی مشخصی در SRS تعیین نشده است.

```mermaid
flowchart TB
    Browser[مرورگر وب]
    subgraph Presentation["لایه ارائه"]
      UI[رابط کاربری فارسی و RTL]
    end
    subgraph Application["لایه کاربرد و منطق کسب‌وکار"]
      API[API / کنترل‌کننده درخواست]
      Auth[سرویس احراز هویت]
      Users[سرویس مدیریت کاربران]
      Plans[سرویس برنامه‌ریزی]
      Performance[سرویس ثبت عملکرد]
      Exams[سرویس آزمون]
      Reports[سرویس گزارش‌گیری]
      QnA[سرویس پرسش و پاسخ]
    end
    subgraph DataAccess["لایه دسترسی به داده"]
      Repository[مخازن داده / Repository]
    end
    DB[(پایگاه داده)]
    Browser --> UI
    UI --> API
    API --> Auth
    API --> Users
    API --> Plans
    API --> Performance
    API --> Exams
    API --> Reports
    API --> QnA
    Auth --> Repository
    Users --> Repository
    Plans --> Repository
    Performance --> Repository
    Exams --> Repository
    Reports --> Repository
    QnA --> Repository
    Repository --> DB
```

---

# بسته‌ها

## بسته‌های منطقی سامانه (PK-01)

بسته‌ها بر اساس مسئولیت‌های ذکرشده در معماری SRS تفکیک شده‌اند. جهت وابستگی از لایه رابط به خدمات کاربردی و از خدمات به مدل و ذخیره‌سازی است.

```mermaid
flowchart TD
    UI["presentation — رابط کاربری"]
    API["api — کنترل‌کننده‌ها و مسیرها"]
    Auth["auth — احراز هویت و مجوزها"]
    Users["users — مدیریت کاربران"]
    Planning["planning — برنامه مطالعاتی"]
    Performance["performance — عملکرد روزانه"]
    Exams["exams — آزمون‌ها و نتایج"]
    Reports["reports — گزارش‌گیری"]
    Messaging["qna — پرسش و پاسخ"]
    Domain["domain — موجودیت‌ها و قواعد"]
    Storage["storage — دسترسی به داده"]
    UI --> API
    API --> Auth
    API --> Users
    API --> Planning
    API --> Performance
    API --> Exams
    API --> Reports
    API --> Messaging
    Auth --> Domain
    Users --> Domain
    Planning --> Domain
    Performance --> Domain
    Exams --> Domain
    Reports --> Domain
    Messaging --> Domain
    Auth --> Storage
    Users --> Storage
    Planning --> Storage
    Performance --> Storage
    Exams --> Storage
    Reports --> Storage
    Messaging --> Storage
```

---

# استقرار

## محیط اجرا (DP-01)

نمودار، استقرار منطقی نسخه وب را نشان می‌دهد. مرورگر به سرور برنامه متصل می‌شود و سرور برای ذخیره اطلاعات به پایگاه داده دسترسی دارد. SRS استفاده از HTTPS را در محیط عملیاتی الزام می‌کند، اما نوع وب‌سرور، سیستم‌عامل و DBMS را تعیین نمی‌کند.

```mermaid
flowchart TB
    subgraph Client["دستگاه کاربر"]
      Browser["مرورگر وب — رابط فارسی و RTL"]
    end
    subgraph Server["سرور سامانه"]
      Web["وب‌سرور / میزبان برنامه"]
      App["برنامه کاربردی"]
      Services["سرویس‌های کسب‌وکار"]
      DAL["لایه دسترسی به داده"]
      Web --> App
      App --> Services
      Services --> DAL
    end
    subgraph Persistence["محل نگهداری داده"]
      DB[("پایگاه داده سامانه")]
      Backup[("نسخه پشتیبان")]
    end
    Browser -- "HTTPS" --> Web
    DAL --> DB
    DB -. "تهیه نسخه پشتیبان" .-> Backup
```

---

# جداول تکمیلی

## نگاشت نمودارها به نیازمندی‌های SRS

| نمودار | نیازمندی‌های مرتبط |
|---|---|
| UC-01 تا UC-04 | UR-1.x، UR-2.x، UR-3.x |
| CD-01 | BR-3 تا BR-10، FR-1 تا FR-6 |
| CD-02 | FR-0.1 تا FR-0.8، FR-7.1 تا FR-7.5، NFR-SEC1 تا NFR-SEC5 |
| CD-03 | BR-4، BR-5، BR-7، FR-2.1 تا FR-2.9 |
| CD-04 | BR-6، BR-8، FR-3.1 تا FR-3.9 |
| CD-05 | BR-9، FR-4.1 تا FR-4.7 |
| CD-06 | BR-10، FR-6.1 تا FR-6.7 |
| CD-07، CO-01، PK-01 | بخش 5 معماری سیستم و NFR-M1 تا NFR-M4 |
| SD-01، AD-01 | FR-0.1 تا FR-0.3 |
| SD-02، AD-02، SM-01 | FR-0.4 تا FR-0.8، BR-13 |
| SD-03، AD-03، SM-02 | BR-3 تا BR-5، BR-7، FR-2.1 تا FR-2.9 |
| SD-04، AD-04 | BR-6، BR-8، FR-3.1 تا FR-3.9 |
| SD-05، AD-05 | BR-9، FR-4.1 تا FR-4.7 |
| SD-06، AD-06، SM-03 | BR-10، FR-6.1 تا FR-6.7 |
| SD-07 | FR-0.8، FR-7.4، BR-13 |
| DP-01 | C-1 تا C-6، NFR-SEC6، NFR-C1 تا NFR-C3 |

## فهرست بازیگران

| بازیگر | مسئولیت‌های اصلی | محدودیت دسترسی |
|---|---|---|
| دانش‌آموز | مشاهده برنامه، ثبت عملکرد، مشاهده آزمون و گزارش، ارسال سؤال | فقط اطلاعات و سوابق حساب خود |
| مشاور | مدیریت دانش‌آموزان تحت پوشش، ایجاد برنامه، بررسی عملکرد و پاسخ به سؤال | فقط دانش‌آموزان تحت پوشش خود |
| مدیر سامانه | ایجاد حساب مشاور، مدیریت وضعیت کاربران و مشاهده آمار کلی | امکانات مدیریتی سامانه |

## موجودیت‌ها و جدول‌های پایگاه داده

این جدول‌ها مطابق پیوست ج SRS بازتاب داده شده‌اند. کلیدهای خارجی از روابط مدل مفهومی استخراج شده‌اند؛ نوع دقیق داده‌ها و قیود نهایی باید در طراحی پایگاه داده تعیین شود.

| جدول | فیلدهای اصلی | کلیدها و روابط |
|---|---|---|
| `Users` | `id`, `name`, `username`, `password_hash`, `role`, `status` | `id` کلید اصلی؛ `username` یکتا |
| `Students` | `id`, `user_id`, `academic_info` | `user_id` ارجاع به `Users.id` |
| `Consultants` | `id`, `user_id` | `user_id` ارجاع به `Users.id` |
| `Assignments` | `id`, `student_id`, `consultant_id` | ارجاع به `Students.id` و `Consultants.id` |
| `StudyPlans` | `id`, `student_id`, `consultant_id`, `start_date`, `end_date` | ارجاع به دانش‌آموز و مشاور |
| `StudyTasks` | `id`, `plan_id`, `subject`, `title`, `expected_amount`, `day` | `plan_id` ارجاع به `StudyPlans.id` |
| `DailyPerformances` | `id`, `student_id`, `task_id`, `date`, `study_duration`, `description`, `status` | ارجاع به دانش‌آموز و فعالیت |
| `Exams` | `id`, `title`, `exam_date` | `id` کلید اصلی |
| `ExamResults` | `id`, `student_id`, `exam_id`, `subject`, `score` | ارجاع به دانش‌آموز و آزمون |
| `Questions` | `id`, `student_id`, `consultant_id`, `content`, `created_at` | ارجاع به دانش‌آموز و مشاور |
| `Answers` | `id`, `question_id`, `content`, `created_at` | `question_id` ارجاع به `Questions.id` |

## قواعد مهم مدل‌سازی

| شناسه | قاعده |
|---|---|
| BR-1 | هر کاربر حساب کاربری مشخص و اطلاعات ورود معتبر دارد. |
| BR-2 | دسترسی به امکانات و داده‌ها بر اساس نقش کنترل می‌شود. |
| BR-3 | هر دانش‌آموز در نسخه اول یک مشاور اصلی دارد. |
| BR-4 | فقط مشاور مربوط برنامه مطالعاتی دانش‌آموز را ایجاد یا ویرایش می‌کند. |
| BR-5 | دانش‌آموز فقط برنامه مربوط به حساب خود را می‌بیند. |
| BR-6 | دانش‌آموز عملکرد روزانه را ثبت می‌کند و مشاور مربوط آن را مشاهده می‌کند. |
| BR-7 | هر برنامه به یک دانش‌آموز و بازه زمانی مشخص مربوط است. |
| BR-8 | هر رکورد عملکرد به دانش‌آموز و تاریخ متصل است. |
| BR-9 | نتیجه آزمون به دانش‌آموز مربوط متصل است. |
| BR-10 | هر سؤال فرستنده و مشاور مقصد مشخص دارد. |
| BR-11 | دانش‌آموز به اطلاعات سایر دانش‌آموزان دسترسی ندارد. |
| BR-12 | مشاور به اطلاعات دانش‌آموز خارج از فهرست خود دسترسی ندارد. |
| BR-13 | حساب غیرفعال امکان ورود به سامانه ندارد. |

## موارد باز طراحی

موارد زیر در SRS به‌عنوان تصمیم‌های نهایی‌نشده معرفی شده‌اند؛ بنابراین نمودارها نباید آن‌ها را الزام قطعی تلقی کنند.

| شناسه | موضوع | اثر بر UML |
|---|---|---|
| OI-3 | جزئیات دقیق اطلاعات تحصیلی | ممکن است ویژگی‌های `Student` تغییر کند. |
| OI-6 | امکان و محدودیت زمانی ویرایش عملکرد روزهای قبل | ممکن است عملیات و قواعد `DailyPerformance` تغییر کند. |
| OI-7 | شخص مجاز برای ثبت نتیجه آزمون | ممکن است مجوزهای `ExamService` و توالی SD-05 دقیق‌تر شود. |
| OI-8 | یک پاسخ یا گفت‌وگوی چندمرحله‌ای | چندگانگی رابطه `Question` و `Answer` ممکن است از `0..1` به `0..*` تغییر کند. |
| OI-9 | پشتیبانی از تاریخ شمسی | بر نمایش و تبدیل تاریخ در رابط اثر دارد، نه لزوماً مدل مفهومی. |
| OI-11 | نمودارهای گزارش عملکرد | ممکن است اجزای گزارش‌گیری توسعه یابند. |
| OI-12 | اعلان خودکار | در نسخه دوم می‌تواند مؤلفه اعلان اضافه شود. |

## سناریوهای پذیرش منتخب

| شناسه | سناریو | نتیجه مورد انتظار |
|---|---|---|
| AT-1 | دانش‌آموز با اطلاعات معتبر ثبت‌نام می‌کند. | حساب کاربری ایجاد شود. |
| AT-2 | کاربر رمز اشتباه وارد می‌کند. | ورود رد و پیام خطا نمایش داده شود. |
| AT-3 | مشاور برای دانش‌آموز تحت پوشش برنامه تعریف می‌کند. | برنامه به دانش‌آموز مربوط اختصاص یابد. |
| AT-4 | دانش‌آموز برنامه خود را مشاهده می‌کند. | فقط برنامه حساب خودش نمایش داده شود. |
| AT-5 | دانش‌آموز عملکرد روزانه ثبت می‌کند. | اطلاعات با تاریخ مربوط ذخیره شود. |
| AT-6 | مشاور عملکرد دانش‌آموز تحت پوشش را مشاهده می‌کند. | سوابق همان دانش‌آموز نمایش داده شود. |
| AT-7 | دانش‌آموز سؤال متنی می‌فرستد. | سؤال برای مشاور مربوط ثبت شود. |
| AT-8 | مشاور پاسخ می‌دهد. | پاسخ برای دانش‌آموز قابل مشاهده باشد. |
| AT-9 | دانش‌آموز اطلاعات فرد دیگری را درخواست می‌کند. | دسترسی رد شود. |
| AT-10 | مشاور اطلاعات دانش‌آموز خارج از فهرست خود را درخواست می‌کند. | دسترسی رد شود. |
| AT-11 | مدیر حساب مشاور ایجاد می‌کند. | حساب جدید در فهرست کاربران ثبت شود. |
| AT-12 | مدیر حساب را غیرفعال می‌کند. | کاربر غیرفعال نتواند وارد شود. |

---

## نکات و فرض‌های طراحی

1. نمودارها از SRS استخراج شده‌اند و فناوری خاصی مانند Django، Laravel، Spring، MySQL یا PostgreSQL را تحمیل نمی‌کنند.
2. مدیر سامانه در مدل مفهومی یک نقش از `User` است؛ SRS برای او جدول پروفایل جداگانه تعریف نکرده است.
3. رابطه `Question` و `Answer` در مدل نسخه اول یک به صفر یا یک در نظر گرفته شده، چون SRS همین فرض اولیه را ذکر می‌کند.
4. وضعیت‌های برنامه مطالعاتی و پرسش و پاسخ در SRS به‌طور کامل تعریف نشده‌اند؛ نمودارهای ماشین حالت مربوط، مدل پیشنهادی و قابل بازبینی‌اند.
5. نمودار استقرار، استقرار منطقی را نمایش می‌دهد و جزئیات سخت‌افزار و فناوری باید در طراحی فنی تعیین شوند.
6. موجودیت `Assignment` برای نمایش ارتباط دانش‌آموز و مشاور مطابق مدل مفهومی SRS نگه داشته شده است.

*پایان راهنمای UML — سامانه مدیریت و پایش مشاوره تحصیلی*
