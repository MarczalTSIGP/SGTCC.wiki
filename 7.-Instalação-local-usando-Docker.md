## Instalação local usando Docker.

1 - Executar o seguinte comando para a construção da imagem Docker para o serviço "web" especificado no arquivo docker-compose.yml, sem usar nenhuma camada em cache.
```
$ docker compose build web --no-cache
```
2 - O comando a seguir é usado para executar o serviço "web" e instalar as dependências do projeto Ruby on Rails listadas no arquivo Gemfile.lock.
```
$ docker compose run --rm web bundle install
```
A opção "--rm" usado nesse comando e no proximo, instrui o Docker a remover o contêiner após a execução, fazendo com que o ambiente fique mais limpo e também economiza espaço em disco.

3 - O comando a seguir executa o serviço "web" especificado no arquivo docker-compose.yml e executa o comando "yarn install" dentro do contêiner Docker.
```
$ docker compose run --rm web yarn install
```
4 - Executar o seguinte comando para copiar o arquivo "application.yml.example" que está dentro do diretório "config" e criar uma cópia com o nome "application.yml", ou seja, um arquivo de configuração personalizado.
```
$ cp config/application.yml.example config/application.yml
```
5 - Editar os seguintes campos do novo arquivo conforme necessidade do projeto, como nome do host, nome de usuário e senha baseados no MailTrap.
```
database: &database
db.host: db
mailer: &mailer
mailer.smtp.username: 'username'
mailer.smtp.password: 'password'
```
6 - Criar o banco de dados especificado na aplicação Rails:
```
$ docker compose run --rm web bundle exec rails db:create
```
7 - Executar as migrações do banco de dados na aplicação Rails:
```
$ docker compose run --rm web bundle exec rails db:migrate
```
8 - Executa o arquivo de seed da aplicação Rails, que preenche o banco de dados com dados de teste ou iniciais:
```
$ docker compose run --rm web bundle exec rails db:seed
```
9 - Iniciar o serviço "web" em segundo plano sem que a saída do console seja exibida.
```
$ docker compose up web -d
```

