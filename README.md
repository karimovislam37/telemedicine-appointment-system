# Telemedicine Appointment System

Телемедицина ақпараттық жүйесі пациенттерге дәрігерге онлайн жазылуға, электронды медициналық картасын көруге және қабылдау туралы еске салулар алуға мүмкіндік береді. Жоба клиникаға бару қажеттілігін азайтады және дәрігерлер мен пациенттердің жұмысын жүйелейді. Жүйе пациенттерге, дәрігерлерге және тіркеу бөлімінің қызметкерлеріне арналған.

## Мақсаты
Дәрігер қабылдауына онлайн жазылуды, электронды картаны жүргізуді және еске салуларды бір жүйеде автоматтандыру.

## Пайдаланушылар
- Пациент
- Дәрігер
- Тіркеу бөлімінің қызметкері (регистратор)
- Әкімші

## Талаптар
1. Пациент жүйеге тіркеліп, жеке кабинетіне кіреді.
2. Пациент дәрігерді мамандығы бойынша таңдап, бос уақытты қарайды.
3. Пациент таңдалған дәрігердің бос уақытына қабылдауға жазылады немесе жазылуды бас тартады.
4. Дәрігер өз кестесін көреді және қабылдауды бейнеқоңырау арқылы өткізеді.
5. Дәрігер қабылдау нәтижесін (диагноз, тағайындау) пациенттің электронды картасына жазады.
6. Пациент өзінің электронды картасын және қабылдау тарихын көреді.
7. Жүйе қабылдауға дейін пациентке еске салу жібереді (email/SMS).
8. Әкімші дәрігерлер тізімін және олардың жұмыс кестесін басқарады.

## Құжаттама
- [Activity: қабылдауға жазылу](docs/analysis/activity-submit-application.png)
- [Sequence: қабылдауға жазылу](docs/analysis/sequence-submit-application.png)
- [DFD: контекстік диаграмма](docs/analysis/dfd-context.png) ([drawio](docs/analysis/dfd-context.drawio))
- [DFD: 0-деңгейлі диаграмма](docs/analysis/dfd-level0.png) ([drawio](docs/analysis/dfd-level0.drawio))
- [DFD: 1-деңгейлі диаграмма](docs/analysis/dfd-level1.png) ([drawio](docs/analysis/dfd-level1.drawio))
- [ERD: деректер қорының моделі](docs/database/erd.png) ([drawio](docs/database/erd.drawio))
- [SQL: деректер қорының схемасы және сұраныстар](docs/database/schema.sql)
- [SQL: сұраныстар нәтижесі](docs/database/query-results.png)

Негізгі сценарий: пациенттің дәрігер қабылдауына онлайн жазылуы.

## Интерфейс

- [Навигация диаграммасы](docs/ui/navigation.png) ([drawio](docs/ui/navigation.drawio))
- [01. Кіру экраны](docs/ui/screens/01-login.png)
- [02. Басты бет](docs/ui/screens/02-home.png)
- [03. Дәрігерлер тізімі](docs/ui/screens/03-doctors.png)
- [04. Қабылдауға жазылу формасы](docs/ui/screens/04-appointment.png)
- [05. Электронды медициналық карта](docs/ui/screens/05-medical-record.png)
- [06. Жеке профиль](docs/ui/screens/06-profile.png)
- [Интерфейсті бағалау есебі](docs/ui/evaluation.md)

### Түстер кестесі

| Элемент / `status` мәні | Түс | Қолданылуы |
|---|---|---|
| `pending` | Сары (`#FACC15`) | Күтудегі қабылдау өтінімінің мәртебесі |
| `approved` | Жасыл (`#22C55E`) | Расталған қабылдау мәртебесі |
| `rejected` | Қызыл (`#EF4444`) | Бас тартылған мәртебе және қате хабарламалары |
| Негізгі акцент | Көк (`#2563EB`) | Негізгі әрекет батырмалары мен белсенді элементтер |
| Фон / мәтін | Қою сұр / Ақ (`#0F172A` / `#F8FAFC`) | Интерфейс фоны мен негізгі мәтін |

### Сәйкестік кестесі

| Экран | Талап | Кесте (`schema.sql`) | Бағандар |
|---|---|---|---|
| Кіру (`01-login.png`) | 1 | `users` | `email`, `password_hash` |
| Басты бет (`02-home.png`) | 1, 6 | `users`, `appointments` | `id`, `full_name`, `appointment_date`, `status` |
| Дәрігерлер тізімі (`03-doctors.png`) | 2 | `doctors` | `id`, `full_name`, `specialization`, `available_time` |
| Қабылдауға жазылу (`04-appointment.png`) | 3 | `appointments` | `patient_id`, `doctor_id`, `appointment_date`, `reason`, `status` |
| Медициналық карта (`05-medical-record.png`) | 5, 6 | `medical_records` | `id`, `appointment_id`, `diagnosis`, `prescription`, `created_at` |
| Профиль (`06-profile.png`) | 1 | `users` | `id`, `full_name`, `email`, `phone` |
