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

### Навигация және экран макеттері
- [Навигация диаграммасы](docs/ui/navigation.png) ([drawio](docs/ui/navigation.drawio))
- [01. Кіру экраны](docs/ui/screens/01-login.png) ([drawio](docs/ui/screens/01-login.drawio))
- [02. Басты бет](docs/ui/screens/02-home.png) ([drawio](docs/ui/screens/02-home.drawio))
- [03. Дәрігерлер тізімі](docs/ui/screens/03-doctors.png) ([drawio](docs/ui/screens/03-doctors.drawio))
- [04. Қабылдауға жазылу формасы](docs/ui/screens/04-appointment.png) ([drawio](docs/ui/screens/04-appointment.drawio))
- [05. Қате хабарламасы (Sequence alt)](docs/ui/screens/05-error-state.png) ([drawio](docs/ui/screens/05-error-state.drawio))
- [06. Электронды медициналық карта](docs/ui/screens/06-medical-record.png) ([drawio](docs/ui/screens/06-medical-record.drawio))
- [07. Жеке профиль](docs/ui/screens/07-profile.png) ([drawio](docs/ui/screens/07-profile.drawio))
- [Интерфейсті бағалау есебі](docs/ui/evaluation.md)

### Түстер кестесі (appointments.status мәндеріне сәйкес)

| Түс атауы | HEX коды | Қолданылу мақсаты / schema.sql status мәні |
|---|---|---|
| Көк (Primary) | #2563EB | Негізгі батырмалар, тақырыптар және appointments.status = 'completed' (Аяқталған қабылдау) |
| Ашық сұр / Ақ | #F8FAFC | Экран фоны, енгізу өрістері және ақпараттық карточкалар |
| Сары (Warning) | #F59E0B | appointments.status = 'pending' (Күтудегі қабылдау өтінімі) |
| Жасыл (Success) | #16A34A | appointments.status = 'confirmed' (Расталған қабылдау) |
| Қызыл (Danger) | #EF4444 | Sequence alt қате экраны және өрістерді тексеру ескертулері |

### Экрандар, талаптар және деректер қорының сәйкестік кестесі

| Экран | Талап | Кесте (schema.sql) | Бағандар |
|---|---|---|---|
| 01. Кіру экраны | 1 | users | iin, email, role |
| 02. Басты бет | 1, 6, 7 | users, appointments | user_id, full_name, appointment_id, appointment_date, meeting_link, status |
| 03. Дәрігерлер тізімі | 2, 8 | users, specializations, doctor_specializations | user_id, full_name, role, spec_name, department, experience_years, license_number |
| 04. Қабылдауға жазылу формасы | 3, 4 | appointments | appointment_id, patient_id, doctor_id, appointment_date, meeting_link, status |
| 05. Қате хабарламасы (Sequence alt) | 3 | appointments | doctor_id, appointment_date |
| 06. Электронды медициналық карта | 5, 6 | medical_records, appointments, payments | record_id, appointment_id, symptoms, diagnosis, prescription, amount, payment_method, payment_status |
| 07. Жеке профиль | 1 | users | user_id, full_name, iin, email, role |
