# goit-cloud-fp


1. Розробіть архітектуру вашого рішення

Сам додаток містить наступну архітектуру:
 - [frontend](https://github.com/hrebynakha/goit-neo-react-hw-module7.git) (React) 
 - [backend](https://github.com/hrebynakha/goit-pythonweb-hw-012.git) (Python + FastAPI) 
 - database (PostgreSQL)


Тому для розгортування в AWS потрібно:
 - S3 + CloudFront (для статичних файлів frontend)
 - ElasticBeanstalk (для запуску backend)
 - RDS (для бази даних)
 - ALB + CloudFront (для балансування трафіку + ssl proxy)
 - Auto Scaling (для автоматичного масштабування)
 - CloudWatch (для моніторингу)
 - SNS (для сповіщень)
 - VPC + Security Group (для мережевої архітектури)


Відповідно розробимо наступну схему:
![scheme](images/scheme.png)


2. Розгорніть інфраструктуру в AWS

Використовуйте AWS Console для створення ресурсів.


Для backend нашого застосунку створемо базу даних в приватній мережі:
![db](images/db.png)


Створимо Elastic Beanstalk в публічній мережі для backend (ALB, AutoScaling EB зробить за нас сам):
![eb](images/eb-app-be.png)


Створимо S3 bucket для frontend:
![s3](images/s3-app-front.png)


Створимо CloudFront для frontend + SSL proxy для ALB BE:
![cf](images/cf.png)

3. Задеплойте вебзастосунок

Для деплою backend було зроблено наступне:
- створено [build скрипт](https://github.com/hrebynakha/goit-pythonweb-hw-012/blob/master/build.ps1) для стоврення архіву
- створено [Procfile](https://github.com/hrebynakha/goit-pythonweb-hw-012/blob/master/Procfile) відповідно до вимог деплою Python застосунку для EB
- разово налаштована(створена) база даних
- разово запущені міграції бази даних для backend
- налаштовано CF до ALB, для використання його SSL proxy

Для деплою frontend:
- внесли відповідні налаштування в **.env** де вказана адреса API бекенд
- зроблено білд `npm run build`
- вивантажено файли на S3 з відповідною публікацією bucket-а як статичного сайту 
- налаштовано CF з доступом до даного бакету

4. Налаштуйте моніторинг і логування

Налатовано CloudWatch для моніторингу метрики CPU > 70% протягом хв, перевіряємо тригери
![alarms](images/alarms.png)

Після даного тригеру, розгортається ще один інстанс, що означає що автоскейлінг працює коректно
![autoscale](images/autoscale.png)

Отримано сповіщення по навантаженню на ноді: 
![sns](images/sns-email.png)

5. Оптимізуйте витрати

Налаштовано 2 звіти, за поточний тиждень та місяць
![reports](images/reports.png)


Щоденне використання сервісів:
![cost](images/cost.png)


За попередній місяць:
![month](images/cost-month.png)

Налаштовано тестовий місячний бюджет

![budget](images/budget.png)


6. Зробіть тестування та перевірте роботу системи

Перевіряємо роботу та доступність [API](https://d3r6v3u5f3hmxl.cloudfront.net/)

![be](images/be.png)

Перевіряємо роботу [додатку](https://d18zaysyhl5cco.cloudfront.net/)

тестовий користувач `admin` `password`
![login](images/login.png)

Успішно залогінились, та додали контакт:
![fe](images/fe.png)


Запуск стресс тесту, сповіщення та автоскейлінг описано в попередньому пункті(4)
![stress](images/stress.png)