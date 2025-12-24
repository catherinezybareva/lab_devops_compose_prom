# lab_devops_compose_prom №8
1. Устанавливаем compose и создаем каталог для проекта

   <img width="816" height="221" alt="image" src="https://github.com/user-attachments/assets/8b555a04-81e2-4588-b008-ac5c9bd150ba" />

  <img width="468" height="188" alt="image" src="https://github.com/user-attachments/assets/28bc5a28-fcb3-4e0c-a5c3-b4f3f7024dc6" />

2. Создаем веб-приложение (app.py), объявляем зависимости для python (requirements.txt")

3. Запускаем контейнер с redis

   <img width="883" height="341" alt="image" src="https://github.com/user-attachments/assets/ba93b710-3a62-4c62-a4a7-2e1ef3567fa4" />

4. Запускаем оба сервис-контейреа Flask+Redis и проверяем стек

   <img width="871" height="230" alt="image" src="https://github.com/user-attachments/assets/b2fdbb94-2715-4568-8280-9c199958e332" />

  <img width="904" height="290" alt="image" src="https://github.com/user-attachments/assets/1abd8726-81f8-4254-a90d-f4c38c0c883d" />

5. Проверяем отображение в браузере и через curl

   <img width="1074" height="305" alt="image" src="https://github.com/user-attachments/assets/22da60c5-9615-4d2a-86f5-b02de6d11615" />

    <img width="613" height="180" alt="image" src="https://github.com/user-attachments/assets/d1602c87-866c-4be8-bf73-1735ceeefbea" />

6. Добавляем файлы, собраем мониторинг (prometheus+grafana), будущая структура каталогов

    <img width="661" height="454" alt="image" src="https://github.com/user-attachments/assets/0498185f-abbb-4b23-ac51-28e8f5325842" />

7. Запускаем оба сервис-контейнера Prometheus+Grafana

   <img width="620" height="711" alt="image" src="https://github.com/user-attachments/assets/033f559e-5ceb-4f40-b0fe-589db6afdd58" />

8. Проверка мониторинга Prometheus+Grafana

   <img width="887" height="188" alt="image" src="https://github.com/user-attachments/assets/9845fa76-6d2d-49ba-9582-ed5945e1051e" />

9. Заходим на страницу авторизации в Grafana по адресу localhost:3000

    <img width="1280" height="586" alt="image" src="https://github.com/user-attachments/assets/b1197cf1-eaa2-4628-a0dc-2959d1609909" />

10. Для просмотра метрики самого Prometheus необходимо указать ссылку на сам сервис в настройках

    <img width="978" height="190" alt="image" src="https://github.com/user-attachments/assets/2f95bd22-fd37-4325-a45d-483f8575d0c4" />

    <img width="1280" height="588" alt="image" src="https://github.com/user-attachments/assets/bea9ff82-0dc0-49af-b52a-2d8eb7d7518f" />

    <img width="1280" height="537" alt="image" src="https://github.com/user-attachments/assets/5f5c7914-afcf-4d54-a2a8-fdf6badf3dfb" />

11. Добавляем мониторинг нашего Flask-приложения, пересобираем стек мониторинга и проверяем экспортер

    <img width="884" height="504" alt="image" src="https://github.com/user-attachments/assets/613cd218-f4ba-44ed-ab51-167a3c63aad5" />

    <img width="890" height="333" alt="image" src="https://github.com/user-attachments/assets/96f865a5-b202-42e1-bfc8-0e1caf51fed6" />

12. Создаем дашборд и проверяем отображение метрик на дашборде

    <img width="1280" height="837" alt="image" src="https://github.com/user-attachments/assets/ca5b14f5-f9a0-48b9-aa52-a1c46dfc1d03" />

    <img width="1280" height="579" alt="image" src="https://github.com/user-attachments/assets/ea6fb460-e3fd-4f56-af3b-74b51ab770e0" />

13. Проверка того, что на сайте

    <img width="1280" height="357" alt="image" src="https://github.com/user-attachments/assets/f6b547ec-a237-43cd-9abb-9a28fdaf780a" />

    
