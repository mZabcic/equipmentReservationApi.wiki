# Upute za pokretanje
1. Prati upute za instalaciju na https://laravel.com/docs/5.5/homestead#introduction 
         - Do poglavlja "Configuring Homestead" (Bez njega)
2. Kreiraj u root folderu folder po nazivom "code", u njemu napravit git clone https://github.com/mZabcic/equipmentReservationApi.git
3. Postavi homestead.yaml file, u folderu homestead(npr. C:\Users\mislavz\Homestead):
`---`
`ip: "192.168.10.10"`
`memory: 2048`
`cpus: 1`
`provider: virtualbox`

`authorize: ~/.ssh/id_rsa.pub`

`keys:`
    `- ~/.ssh/id_rsa`

`folders:`
    `- map: ~/code`
      `to: /home/vagrant/code`

`sites:`
    `- map: homestead.test`
      `to: /home/vagrant/code/equipmentReservationApi/public`

`databases:`
    `- homestead`

`# blackfire:`
`#     - id: foo`
`#       token: bar`
`#       client-id: foo`
`#       client-token: bar`

`# ports:`
`#     - send: 50000`
`#       to: 5000`
`#     - send: 7777`
`#       to: 777`
`#       protocol: udp`
4. Otiđi u homestead folder i tamo napravit u bashu ili shellu pokreni "vagrant up" ili "vagrant reload" ako si već pokrenuo vagrant
5. Lupi naredbu "vagrant ssh" koja te spaja na virtualku
     - pomakni se u folder "/home/vagrant/code/equipmentReservationApi"
     - tamo lupi "composer update"
     - pokreni "php artisan migrate" za kreiranje tablica
     - pokreni "php artisan db:seed --class=RoleTableSeeder" 
     - pokreni "php artisan db:seed --class=ReservationStatusSeeder" 
6. Provjeri api na: http://localhost:8000/api/auth/register
7. Ako u projektu fali .env file onda ga kreiraj i ovo iskopiraj:
`APP_NAME=Laravel`
`APP_ENV=local`
`APP_KEY=base64:lCWAOqXqFCCbwyR9eR9Dj+cLNvUsOxxUQyVjXSswMSA=`
`APP_DEBUG=true`
`APP_LOG_LEVEL=debug`
`APP_URL=http://localhost`

`DB_CONNECTION=mysql`
`DB_HOST=127.0.0.1`
`DB_PORT=3306`
`DB_DATABASE=homestead`
`DB_USERNAME=homestead`
`DB_PASSWORD=secret`

`BROADCAST_DRIVER=log`
`CACHE_DRIVER=file`
`SESSION_DRIVER=file`
`SESSION_LIFETIME=120`
`QUEUE_DRIVER=sync`

`REDIS_HOST=127.0.0.1`
`REDIS_PASSWORD=null`
`REDIS_PORT=6379`

`MAIL_DRIVER=smtp`
`MAIL_HOST=smtp.mailtrap.io`
`MAIL_PORT=2525`
`MAIL_USERNAME=null`
`MAIL_PASSWORD=null`
`MAIL_ENCRYPTION=null`

`PUSHER_APP_ID=`
`PUSHER_APP_KEY=`
`PUSHER_APP_SECRET=`

`JWT_SECRET=Ulxa1BUS2jE1QqEzmg1y2nPovg3COMca`
`JWT_TTL=1000`