# Pioneers Store | إدارة المتجر

[English](#english) | [العربية](#arabic)

<a id="english"></a>

## English

An ASP.NET Core 8 project for managing store departments, child departments, markets, and department features. The solution combines a Razor MVC administration dashboard with a separate Web API, backed by Entity Framework Core and MySQL.

### Features

- Create, view, update, and delete departments, child departments, markets, and features through the dashboard.
- Upload images for departments, child departments, and markets.
- Map form view models to database entities using AutoMapper.
- Access department data through a dedicated API endpoint.
- Explore the API using Swagger in the Development environment.
- Keep persistence and repository code separate from the web applications.

### Technology stack

| Area | Technology |
| --- | --- |
| Runtime | .NET 8 / C# |
| Administration UI | ASP.NET Core MVC, Razor, Bootstrap, jQuery, DataTables |
| API | ASP.NET Core Web API, Swashbuckle / Swagger |
| Persistence | Entity Framework Core 8.0.6, MySQL |
| Mapping | AutoMapper 13.0.1 |
| Data access | Repository and Unit of Work patterns |

The committed application uses **MySQL**, as configured by `UseMySQL` in both startup files. The data project currently references both Oracle's `MySql.EntityFrameworkCore` and Pomelo's MySQL provider.

### Solution structure

| Path | Responsibility |
| --- | --- |
| `PioneersStore/` | Web API and Swagger configuration |
| `StoreDashboard/` | MVC controllers, view models, Razor views, and static assets |
| `BLL/` | Repository interfaces, implementations, and Unit of Work |
| `DAL/` | Entities, `StoreContext`, and EF Core migrations |
| `PioneersStore.sln` | Visual Studio solution |

The dashboard accesses the shared repositories directly. Running the API is optional when exploring the MVC dashboard.

### Run locally

#### Prerequisites

- .NET 8 SDK.
- A local MySQL server and a development database user with permission to create or update the `Store` database.
- Visual Studio with ASP.NET development support, or a terminal and editor.
- EF Core CLI 8.0.6 for applying the committed migrations.

#### 1. Clone and restore

```powershell
git clone https://github.com/tasneem2ahmad/PioneersStore.git
cd PioneersStore
dotnet restore PioneersStore.sln
```

#### 2. Configure the database

Set the connection string in each terminal used to launch an application. Replace the sample user and password with your local development values:

```powershell
$env:ConnectionStrings__DefaultConnection = "server=localhost;user=YOUR_DB_USER;password=YOUR_DB_PASSWORD;database=Store"
```

This overrides the checked-in configuration, including the API's Development settings. Use environment variables or local secret storage for your own credentials.

#### 3. Apply migrations

If the EF Core CLI is not installed:

```powershell
dotnet tool install --global dotnet-ef --version 8.0.6
```

From the repository root:

```powershell
dotnet ef database update --project DAL/Pioneers.DAL.csproj --startup-project StoreDashboard/StoreDashboard.csproj --context StoreContext
```

#### 4. Start the dashboard

```powershell
dotnet run --project StoreDashboard/StoreDashboard.csproj --launch-profile https
```

Open `https://localhost:7119/`. The dashboard includes `/Departments`, `/ChildDepartments`, `/Markets`, and `/Features`.

#### 5. Start the API separately

Set the same connection-string environment variable in a second terminal, then run:

```powershell
dotnet run --project PioneersStore/PioneersStore.csproj --launch-profile https
```

Open `https://localhost:7106/swagger`.

### API example

| Method | Path | Behavior |
| --- | --- | --- |
| `POST` | `/Departments/AllDepartments` | Returns all departments, or the message `No Departments yet` when none exist |

The endpoint uses `POST` in the current controller and does not require a request body. It also injects `IMapper`, but the API's current `Program.cs` does not register AutoMapper. Register the mapper before exercising this endpoint, or remove the unused mapper dependency from that controller. The dashboard already registers its mapping profiles.

### Current scope

The published version focuses on store master-data administration: departments, child departments, markets, and department features. The MVC dashboard and department API form the basis for the extensions below.

### Roadmap

The following items are planned extensions or improvements and are not included in the current feature set.

- [ ] Complete API dependency registration and add endpoint smoke tests.
- [ ] Add product and inventory management workflows.
- [ ] Extend the domain with order creation and order-status tracking.
- [ ] Add cart and checkout workflows as a later commerce extension.
- [ ] Introduce automated tests for repository operations and dashboard workflows.
- [ ] Consolidate the MySQL provider configuration and improve first-run setup.

### Setup notes

- The department API currently requires the `IMapper` registration described in the API section before it can be exercised.
- Uploaded images are written beneath `StoreDashboard/wwwroot/files/Imgs`; the directory must be writable.
- Setup commands were reviewed against the source. Application builds, migrations, and browser workflows were not executed as part of this documentation update.

### Author

[Tasneem Shehata](https://github.com/tasneem2ahmad)

---

<a id="arabic"></a>

## العربية

### نبذة عن المشروع

مشروع لإدارة البيانات التنظيمية للمتجر باستخدام ASP.NET Core 8. يضم لوحة إدارة مبنية بـMVC وRazor، وتطبيق Web API منفصلًا، مع تخزين البيانات في MySQL باستخدام Entity Framework Core.

يركز المشروع على إدارة الأقسام والأقسام الفرعية والأسواق والخصائص المرتبطة بالأقسام، ويعرض تطبيقًا عمليًا لفصل واجهة المستخدم عن منطق الوصول إلى البيانات.

### المميزات

- إضافة وعرض وتعديل وحذف الأقسام والأقسام الفرعية والأسواق والخصائص من لوحة الإدارة.
- رفع الصور للأقسام والأقسام الفرعية والأسواق.
- تحويل بيانات نماذج العرض إلى كيانات قاعدة البيانات باستخدام AutoMapper.
- إتاحة قراءة بيانات الأقسام من خلال API.
- عرض توثيق الـAPI باستخدام Swagger في بيئة Development.
- تنظيم الوصول إلى البيانات باستخدام Repository Pattern وUnit of Work.

### التقنيات المستخدمة

| الجزء | التقنية |
| --- | --- |
| لغة البرمجة وإطار التشغيل | C# و.NET 8 |
| لوحة الإدارة | ASP.NET Core MVC، Razor، Bootstrap، jQuery، DataTables |
| واجهة API | ASP.NET Core Web API وSwagger |
| قاعدة البيانات | MySQL |
| إدارة البيانات | Entity Framework Core 8.0.6 |
| تحويل الكائنات | AutoMapper 13.0.1 |
| تنظيم الوصول للبيانات | Repository Pattern وUnit of Work |

إعدادات التشغيل الفعلية تستخدم `UseMySQL`. يشير مشروع البيانات حاليًا إلى موفري MySQL من Oracle وPomelo معًا.

### تنظيم المشروع

| المسار | المسؤولية |
| --- | --- |
| `PioneersStore/` | تطبيق API وإعداد Swagger |
| `StoreDashboard/` | لوحة MVC وControllers وViewModels وRazor Views |
| `BLL/` | واجهات وتنفيذ Repositories وUnit of Work |
| `DAL/` | الكيانات وStoreContext وملفات Migrations |
| `PioneersStore.sln` | ملف الحل في Visual Studio |

لوحة الإدارة تتعامل مباشرة مع طبقة Repositories المشتركة؛ لذلك لا تحتاج تشغيل تطبيق API لاستخدام صفحات MVC.

### التشغيل محليًا

#### المتطلبات

- .NET 8 SDK.
- خادم MySQL محلي ومستخدم تطوير لديه صلاحية إنشاء أو تحديث قاعدة `Store`.
- Visual Studio مع أدوات تطوير ASP.NET، أو محرر نصوص وطرفية أوامر.
- أداة EF Core CLI بالإصدار 8.0.6 لتطبيق Migrations.

#### ١. تنزيل المشروع واستعادة الحزم

```powershell
git clone https://github.com/tasneem2ahmad/PioneersStore.git
cd PioneersStore
dotnet restore PioneersStore.sln
```

#### ٢. إعداد الاتصال بقاعدة البيانات

استبدل اسم المستخدم وكلمة المرور بالقيم الخاصة ببيئة التطوير. نفّذ الإعداد في كل نافذة طرفية ستشغّل منها أحد التطبيقين:

```powershell
$env:ConnectionStrings__DefaultConnection = "server=localhost;user=YOUR_DB_USER;password=YOUR_DB_PASSWORD;database=Store"
```

متغير البيئة يتجاوز القيمة الموجودة في ملفات الإعدادات، بما فيها إعداد Development الخاص بالـAPI. احتفظ ببيانات اتصالك في إعدادات محلية أو متغيرات بيئة.

#### ٣. تطبيق Migrations

لو الأداة غير مثبتة، نفّذ أمر التثبيت مرة واحدة، ثم أمر تحديث قاعدة البيانات من جذر المستودع:

```powershell
dotnet tool install --global dotnet-ef --version 8.0.6
dotnet ef database update --project DAL/Pioneers.DAL.csproj --startup-project StoreDashboard/StoreDashboard.csproj --context StoreContext
```

#### ٤. تشغيل لوحة الإدارة

```powershell
dotnet run --project StoreDashboard/StoreDashboard.csproj --launch-profile https
```

افتح `https://localhost:7119/`. صفحات الإدارة تشمل `/Departments` و`/ChildDepartments` و`/Markets` و`/Features`.

#### ٥. تشغيل API عند الحاجة

في طرفية ثانية، اضبط متغير الاتصال نفسه، ثم نفّذ:

```powershell
dotnet run --project PioneersStore/PioneersStore.csproj --launch-profile https
```

صفحة Swagger متاحة على `https://localhost:7106/swagger`.

### مثال على API

| الطريقة | المسار | الوظيفة |
| --- | --- | --- |
| `POST` | `/Departments/AllDepartments` | يعرض الأقسام، أو رسالة `No Departments yet` عند عدم وجود بيانات |

الطلب لا يحتاج جسمًا للبيانات في التنفيذ الحالي. يعتمد Controller على `IMapper`، لكن ملف `Program.cs` الخاص بالـAPI لا يسجّل AutoMapper؛ يلزم تسجيله أو إزالة الاعتماد غير المستخدم قبل تجربة هذا المسار. لوحة الإدارة تسجّل ملفات Mapping الخاصة بها بالفعل.

### نطاق النسخة الحالية

تركز النسخة المنشورة على إدارة البيانات التنظيمية للمتجر: الأقسام والأقسام الفرعية والأسواق وخصائص الأقسام. وتمثل لوحة MVC وواجهة الأقسام البرمجية أساسًا للتوسعات التالية.

### خطط التطوير القادمة

العناصر التالية توسعات أو تحسينات مخططة، ولا تدخل ضمن المميزات المنفذة في النسخة الحالية.

- [ ] استكمال تسجيل الاعتماديات الخاصة بالـAPI وإضافة اختبارات أولية للـEndpoints.
- [ ] إضافة إدارة المنتجات والمخزون.
- [ ] توسيع نموذج البيانات بإنشاء الطلبات ومتابعة حالتها.
- [ ] إضافة سلة الشراء وإتمام الطلبات كتوسعة تجارية لاحقة.
- [ ] إضافة اختبارات آلية لعمليات Repositories ومسارات لوحة الإدارة.
- [ ] توحيد إعداد موفر MySQL وتحسين خطوات التشغيل لأول مرة.

### ملاحظات الإعداد

- تجربة API الأقسام تتطلب حاليًا تسجيل `IMapper` كما هو موضح في قسم مثال API.
- تُحفظ الصور داخل `StoreDashboard/wwwroot/files/Imgs`؛ يحتاج التطبيق صلاحية الكتابة في هذا المجلد.
- روجعت الأوامر بالرجوع إلى المصدر، ولم يُنفّذ البناء أو Migrations أو اختبار الواجهات أثناء تحديث التوثيق.

### المطوّرة

[تسنيم شحاتة](https://github.com/tasneem2ahmad)
