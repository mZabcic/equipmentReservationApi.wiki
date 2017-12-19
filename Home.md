# Upute za pokretanje
1. Prati upute za instalaciju na https://laravel.com/docs/5.5/homestead#introduction 
         - Do poglavlja "Configuring Homestead" (Bez njega)
2. Kreiraj u root folderu folder po nazivom "code", u njemu napravit git clone https://github.com/mZabcic/equipmentReservationApi.git
3. Postavi homestead.yaml file, u folderu homestead(npr. C:\Users\mislavz\Homestead):
---
ip: "192.168.10.10"
memory: 2048
cpus: 1
provider: virtualbox

authorize: ~/.ssh/id_rsa.pub

keys:
    - ~/.ssh/id_rsa

folders:
    - map: ~/code
      to: /home/vagrant/code

sites:
    - map: homestead.test
      to: /home/vagrant/code/equipment/public

databases:
    - homestead

---

4. Otiđi u homestead folder i tamo napravit u bashu ili shellu pokreni `vagrant up` ili `vagrant reload` ako si već pokrenuo vagrant
5. Lupi naredbu "vagrant ssh" koja te spaja na virtualku
     - pomakni se u folder "/home/vagrant/code/equipmentReservationApi"
     - tamo lupi `composer update`
     - pokreni `php artisan migrate` za kreiranje tablica
     - pokreni `php artisan db:seed --class=RoleTableSeeder` 
     - pokreni `php artisan db:seed --class=ReservationStatusSeeder`
6. Provjeri api na: http://localhost:8000/api/auth/register
7. Ako u projektu fali .env file onda ga kreiraj i ovo iskopiraj:
_APP_NAME=Laravel_
_APP_ENV=local_
_APP_KEY=base64:lCWAOqXqFCCbwyR9eR9Dj+cLNvUsOxxUQyVjXSswMSA=_
_APP_DEBUG=true_
_APP_LOG_LEVEL=debug_
_APP_URL=http://localhost_

_DB_CONNECTION=mysql_
_DB_HOST=127.0.0.1_
_DB_PORT=3306_
_DB_DATABASE=homestead_
_DB_USERNAME=homestead_
_DB_PASSWORD=secret_

_BROADCAST_DRIVER=log_
_CACHE_DRIVER=file_
_SESSION_DRIVER=file_
_SESSION_LIFETIME=120_
_QUEUE_DRIVER=sync_

_REDIS_HOST=127.0.0.1_
_REDIS_PASSWORD=null_
_REDIS_PORT=6379_

_MAIL_DRIVER=smtp_
_MAIL_HOST=smtp.mailtrap.io_
_MAIL_PORT=2525_
_MAIL_USERNAME=null_
_MAIL_PASSWORD=null_
_MAIL_ENCRYPTION=null_

_PUSHER_APP_ID=_
_PUSHER_APP_KEY=_
_PUSHER_APP_SECRET=_

_JWT_SECRET=Ulxa1BUS2jE1QqEzmg1y2nPovg3COMca_
_JWT_TTL=1000_

_L5_SWAGGER_GENERATE_ALWAYS=true_

---
8. Na http://localhost:8000/api/documentation se nalazi dokumentacija API-a (Baš mi se neda to pisat tak da nije sve, najbolje je pogledat /routes/api.php - tamo su sve rute)