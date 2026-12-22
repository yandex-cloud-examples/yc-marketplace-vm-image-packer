# Примеры packer-рецептов для создания образа виртуальной машины

Чтобы добавить в [Marketplace](https://yandex.cloud/ru/docs/marketplace/operations/create-image) продукт для [Yandex Compute Cloud](https://yandex.cloud/ru/docs/compute/), нужно загрузить [образ](https://yandex.cloud/ru/docs/compute/concepts/image) в Yandex Cloud.

В данном репозитории доступны примеры создания образов дисков виртуальных машин [Yandex Compute Cloud](https://yandex.cloud/ru/docs/compute/) с помощью [packer](https://www.packer.io).

 Перед применением конфигурации замените `<зона_доступности>` на доступную зону в файле `parker-zona-auto.tfvars`. Список зон можно получить командой `yc compute zone list`.
