Мониторинг может работать в двух режимах Pull и Push
Prometheus работает в режиме pull (сбор метрик)

Развернуть сервер можно несколькими способами (известных мне)
 - [запуск исполняемого файла](https://github.com/mapsvk/silver-note/wiki/Prometheus#%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D0%BD%D1%8F%D0%B5%D0%BC%D0%BE%D0%B3%D0%BE-%D1%84%D0%B0%D0%B9%D0%BB%D0%B0)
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
3. Запустить исполняемый файл prometheus
```
./prometheus
```
при заупуске считывается файл с конфигарацие и текущего месторасположения. Можно указать путь к файлу с конфигурацией через ключ --config.file=prometheus.yml

Один из способов автоматизации запуска сервера promethues [создание службы](https://github.com/mapsvk/silver-note/wiki/%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D1%81%D0%BB%D1%83%D0%B6%D0%B1-linux) и добавление в автозагрузку.