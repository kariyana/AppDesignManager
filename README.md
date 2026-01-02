docker compose up -d --build

docker compose exec php bash

git config --global --add safe.directory /var/www/symfony_docker

symfony new . --webapp --no-git
