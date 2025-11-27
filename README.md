### SETUP.SQL
- створення таблиць у BCNF  
- первинні та зовнішні ключі  
- тригер `trg_NoDeleteActivePatient`

### INSERT.SQL
Наповнення таблиць тестовими даними (4–5 записів у кожну).

### DELETE.SQL
Очищення (TRUNCATE) та повне видалення всіх таблиць (DROP TABLE).

### PROCEDURES.SQL
6 процедур та функцій:
1. `CountCalls()` — кількість візитів за датою  
2. `CountSick()` — кількість хворих з певним діагнозом  
3. `GetSideEffects()` — побічні ефекти ліків  
4. `AddMedicine()` — додавання нового препарату  
5. `GetPatients5()` — пацієнти з Києва або з Поліклініки №1  
6. `GetAspirinPatients()` — усі пацієнти, яким призначено "Аспірин"

Сутності:
- Patients  
- Doctors  
- Diagnoses  
- Medicines  
- Visits  
- Prescriptions  

- Microsoft SQL Server  
- T-SQL  
- Реляційна алгебра  
- Нормалізація (BCNF)


---

Email: **[твій email]**

