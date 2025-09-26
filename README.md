# MyCloud - Облачное хранилище файлов

## 1. Инструкция по локальному запуску проекта

### 1.1. Клонирование репозитория

* Клонирование репозитория:

```bash
git clone https://github.com/Dvbelousov/MyCloud.git
cd MyCloud
```

### 1.2. Настройка переменных окружения

* Копирование переменных окружения из env_example:

```bash
cp backend/.env_example backend/.env
cp frontend/.env_example frontend/.env
```

### 1.3. Установка зависимостей и тестирование фронтенда

* Сборка фронтенда и его тестирование:

```bash
cd frontend
npm install
npm run build
npm test
cd ..
```

### 1.4. Запуск Docker

* Запуск Docker Desktop. Его наличие необходимо для запуска Docker-контейнеров

* Сборка и запуск Docker:

```bash
docker-compose up --build -d
```

### 1.5. Настройка администратора и тестирование бэкенда

* Создание администратора:

```bash
docker-compose ps
docker-compose exec backend python manage.py createsuperuser
```

* Пример данных администратора:

```
Логин: admin
Email: admin@mail.ru
Пароль: Admintest3273!
```

* Тестирование бэкенда:

```bash
docker-compose exec backend python manage.py test
```

### 1.6. Подключение к административной панели СУБД PostgreSQL

* Ссылка для подключения: [http://localhost:5050/](http://localhost:5050/)

* Данные администратора БД для входа в административную панель PostgreSQL:

```
Почта: admin@example.com
Пароль: admin123
```

* `Register...` ➝ `Server...`. Данные соединения:

```
Host: db
Port: 5432
Maintenance database: my_database
Username: postgres
Password: postgres
```

* Ключевые таблицы приложения из БД - `accounts_customuser` и `storage_userfile`


### 1.7. Открытие приложения

* Ссылка для открытия приложения: [http://localhost:3000/](http://localhost:3000/)

* Возможные проблемы:
   - Ошибки портов: убедитесь, что задействованные в приложении порты не заняты
   - PGAdmin не подключается к БД: проверьте, что контейнер `db` запущен (`docker-compose ps`)
   - Проблемы с зависимостями: удалите папки `node_modules/` и `venv/`, затем пересоберите проект



## 2. Инструкция по деплою проекта на сервере

### 2.1. Покупка сервера и подключение к нему

* Рег.RU - Облачный сервер с предустановленным Docker: [https://www.reg.ru/cloud/docker](https://www.reg.ru/cloud/docker)

* Пример IP-адреса и информация о сервере для покупки:

```
- IP-адрес: 91.229.9.124
- Предустановленный Docker: да 
- Образ: Ubuntu
- Тарифы и конфигурации: стандартный
- Тариф: Stdp C1-M1-D10
- Регион размещения: Москва
- Плавающий (публичный) IP-адрес: да
- Резервное копирование: да
```

* Вход на сервер после его приобретения:

```bash
ssh root@91.229.9.124
```

### 2.2. Подготовка сервера для деплоя

* Создание пользователя и добавление его в группу sudo:

```bash
adduser myclouduser
usermod -aG sudo myclouduser
```

* Установка зависимостей:

```bash
apt update && apt upgrade -y
apt install -y git nginx ufw
```

* Настройка firewall:

```bash
sudo ufw allow 3000
sudo ufw allow 8000
sudo ufw allow 5050
ufw allow 22
ufw allow 80
ufw enable
```

* Запуск Docker:

```bash
# На выбранном сервере Docker уже предустановлен
systemctl enable docker
systemctl start docker
```

* Добавление пользователя в группу docker и его переподключение на сервер для утверждения прав:

```bash
usermod -aG docker myclouduser
exit

# Вход по паролю, заданному пользователю через adduser myclouduser
ssh myclouduser@91.229.9.124
```

### 2.3. Клонирование репозитория. Подготовка бэкенда для деплоя

* Клонирование репозитория:

```bash
git clone https://github.com/Dvbelousov/MyCloud.git
cd MyCloud
```

* Настройка ```entrypoint.sh``` в роли исполняемого файла:

```bash
cd backend
chmod +x entrypoint.sh
cd ..
```

* Редактирование переменных окружения для бэкенда:

```bash
cp backend/.env_example backend/.env
sudo nano backend/.env
```

```bash
----- backend/.env -----
# Добавляем my-ip-address (например, 91.229.9.124)
ALLOWED_HOSTS=127.0.0.1,localhost,backend,mycloudapp.local,my-ip-address

....

# Добавляем http://my-ip-address (например, http://91.229.9.124)
CORS_ALLOWED_ORIGINS=http://my-ip-address,http://localhost:3000,http://127.0.0.1:3000,http://frontend:80
CSRF_TRUSTED_ORIGINS=http://my-ip-address,http://localhost:3000,http://127.0.0.1:3000,http://frontend:80
----- backend/.env -----
```

### 2.4. Подготовка фронтенда для деплоя

* Редактирование переменных окружения для фронтенда:

```bash
cp frontend/.env_example frontend/.env
sudo nano frontend/.env
```

```
----- backend/.env -----
# Добавляем серверный IP вместо my-ip-address
REACT_APP_API_BASE_URL=http://my-ip-address:8000/api
----- backend/.env -----
```

* Установка зависимостей для фронтенда:

```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

* Сборка проекта:

```bash
cd frontend
npm install
npm run build
```

* Установка прав на родительские директории и чтение файлов:

```bash
sudo chmod o+x /home/myclouduser
sudo chmod o+x /home/myclouduser/MyCloud
sudo chmod o+x /home/myclouduser/MyCloud/frontend
sudo chmod o+x /home/myclouduser/MyCloud/frontend/build
```

* Смена группы на www-data:

```bash
sudo chmod -R o+r /home/myclouduser/MyCloud/frontend/build
sudo chown -R myclouduser:www-data /home/myclouduser/MyCloud/frontend/build
sudo chmod -R 750 /home/myclouduser/MyCloud/frontend/build
```

### 2.5. Запуск Docker. Создание администратора

* Сборка и запуск Docker:

```bash
cd ~/MyCloud
docker compose build
docker compose up -d
```

* Проверка наличия Docker контейнеров и создание администратора:

```bash
docker compose ps
docker compose exec backend python manage.py createsuperuser
```

* Данные администратора (пример):

```
Логин: admin
Email: admin@mail.ru
Пароль: Admintest3273!
```

### 2.6. Настройка Nginx

* Настройка ```nginx/sites-available```:

```bash
sudo cp .nginx-site_example /etc/nginx/sites-available/mycloud
sudo nano /etc/nginx/sites-available/mycloud
```

```bash
----- sites-available/mycloud -----
# Корректировка my-ip-address под конкретный IP-адрес (например, 91.229.9.124)
server {
    listen 80;
    server_name my-ip-address;
    ... 
----- sites-available/mycloud -----
```

* Настройка конфигурации Nginx:

```bash
sudo nano /etc/nginx/nginx.conf
```

```bash
---------- nginx.conf ----------
# Добавление client_max_body_size в http
http {
    client_max_body_size 2G; 
    ...
}
---------- nginx.conf ----------
```

* Загрузка конфигурации Nginx:

```bash
sudo ln -s /etc/nginx/sites-available/mycloud /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

### 2.7. Проверка работы приложения

* Доступ к приложению:
   - Фронтенд: [http://91.229.9.124/](http://91.229.9.124/)
   - Бэкенд: [http://91.229.9.124:8000/api/docs/](http://91.229.9.124:8000/api/docs/)
   - Админка PostgreSQL (через PGAdmin): [http://91.229.9.124:5050/](http://91.229.9.124:5050/)

* Данные администратора БД для входа в административную панель СУБД PostgreSQL:

```
Почта: admin@example.com
Пароль: admin123
```

* `Register...` ➝ `Server...`. Данные соединения к БД в СУБД PostgreSQL:

```
Host: db
Port: 5432
Maintenance database: my_database
Username: postgres
Password: postgres
```
