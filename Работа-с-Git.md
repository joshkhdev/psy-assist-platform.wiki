1. На странице репозитория нажимаем "Branches"

![image](https://github.com/joshkhdev/psy-assist-platform/assets/56682573/84ff83ba-a979-4f1d-9794-2f5dffef47a5)


2. Далее - кнопку "New branch"

![image](https://github.com/joshkhdev/psy-assist-platform/assets/56682573/c8b0f8cf-f906-4a6d-ab62-79e47785cfa8)


3. Вводим имя создаваемой ветки

![image](https://github.com/joshkhdev/psy-assist-platform/assets/56682573/62ccf072-61d4-40d9-9d25-f9c480c4f053)


4. В качестве родительской ветки ("Source") указываем "dev"

![image](https://github.com/joshkhdev/psy-assist-platform/assets/56682573/4396cf0d-4fb7-4ff1-96db-4e7929f4eb12)


5. Жмем "Create new branch". Созданная ветка отображается в списке "Your branches"

![image](https://github.com/joshkhdev/psy-assist-platform/assets/56682573/ec5ffd8a-96a6-4326-8320-aca5b61901ba)


6. Созданная origin-ветка доступна для создания локальной копии (на скрине показан пример с Git-клиентом SourceTree)

![image](https://github.com/joshkhdev/psy-assist-platform/assets/56682573/1fbc0007-5410-4393-b33f-c515a8d56f91)


7. После внесения изменений создаем фиксацию (коммит) и отправляем изменения в удаленную (origin) версию ветки. Здесь все зависит от Git-клиента. После отправки изменений на странице репозитория появляется информация о внесении изменений в ветку, с кнопкой создания запроса на вытягивание "Compare & pull request" 

![image](https://github.com/joshkhdev/psy-assist-platform/assets/56682573/0e7dd9eb-ff9e-403b-9834-7fc58557b26c)


8. Жмем "Compare & pull request". Выбираем целевую ветку (в которую будем вливать изменения)

![image](https://github.com/joshkhdev/psy-assist-platform/assets/56682573/00760184-60af-4270-8349-b5306c4444c8)


9. Результат проверки "Able to merge" указывает на то, что конфликтов слияния с целевой веткой нет

![image](https://github.com/joshkhdev/psy-assist-platform/assets/56682573/10047fa6-0568-4dfb-9dbe-9e173f983bb3)


10. При необходимости меняем имя и описание запроса на вытягивание. Нажимаем "Create pull request". Запрос на вытягивание создан.

![image](https://github.com/joshkhdev/psy-assist-platform/assets/56682573/563fd52b-6470-4552-b1a7-172e483df870)


При необходимости внести дополнительные изменения в код (например появились замечания от коллег на этапе Code Review), нужно внести изменения в рабочую ветку, создать коммит и отправить изменения в origin. Коммит с изменениями автоматически попадет в текущий запрос на вытягивание 