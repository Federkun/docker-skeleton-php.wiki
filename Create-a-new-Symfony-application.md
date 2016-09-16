
```bash
$ git clone https://github.com/Federkun/docker-skeleton-php.git docker-symfony-demo
$ cd docker-symfony-demo
```

```bash
$ cp .env.dist .env
```

```bash
$ rm -f ./app/* && docker-compose run --rm -u $(id -u):$(id -g) php composer create-project symfony/framework-standard-edition ./
```

```bash
$ rm ./sites/default.conf
$ mv ./sites/symfony.conf.example ./sites/symfony.conf
```

@TODO: app_dev.php ip restriction

```bash
$ docker-compose up -d
```