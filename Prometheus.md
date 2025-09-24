Мониторинг может работать в двух режимах Pull и Push
Prometheus работает в режиме pull

Развернуть сервер можно несколькими способами (известных мне)
 - запуск исполняемого файла
 - docker container

## запуск исполняемого файла

1. Скачать архив с офф. сайта https://prometheus.io/download/
```
wget https://github.com/prometheus/prometheus/releases/download/v3.6.0/prometheus-3.6.0.linux-amd64.tar.gz
```
2. Извлечь архив
```
tar xvfz prometheus-3.6.0.linux-amd64.tar.gz
```
