In order to deploy this project on local machine you are needed to follow next step:
1) Clone repository with command git clone git@github.com:AndriySand/sloboda-studio.git
2) cd to project
3) run command 'bundle install'
4) run command 'rake db:create && db:migrate && db:seed'
5) start to use project with command 'rails s'
6) You can login on site with credentials login - admin@example.com, password - password
7) Зарегистрированный пользователь может добавить книгу - Щелкнуть по ссылке 'New' и заполнить поля формы для создания новой книги.
8) Пользователь может добавить книгу в черновики.- Для этого в режиме редактирования книги необходимо поставить ей статус 'draft'
9) Любой пользователь может просматривать все книги за последнюю неделю. - Это происходит по умолчанию, как только пользователь логинится на сайте он автоматически начинает просматривать книги всех авторов за последнюю неделю, к тому же эти книги не должны иметь статус "draft". Эти же самые книги можно посмотреть перейдя по ссылке "All books"
10) Если книга добавлена в черновики, ее может видеть только создатель - когда пользователь переходит по 'My books' он видит все свои книги, включая со статусом "draft" и книги старее 1 недели.