# Мониторинг ВМ

Учебный стек: Prometheus, Grafana, Node Exporter, cAdvisor и monitoring-demo.
Запуск на ВМ: `cd ~/monitoring && docker compose up -d`.
Порты привязаны к loopback; доступ с Windows через SSH-туннель 3000/9090.
`prometheus-data` хранит временные ряды, `grafana-data` — настройки и дашборды.
Импорт дашборда: `dashboard.json`, источник Prometheus с UID `prometheus-lab`.
Завершение: `docker compose down`. Тома до защиты не удалять.
