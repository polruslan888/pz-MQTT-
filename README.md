# pz-MQTT

Виконання практичного завдання з протоколу MQTT

## Мета завдання
Ознайомитися з протоколом MQTT, розгорнути MQTT-брокер та продемонструвати публікацію та підписку на повідомлення.

## Структура проєкту
```text
pz-MQTT/
├── broker/
│   ├── docker-compose.yml
│   └── mosquitto.conf
├── screenshots/
│   ├── docker-ps.png
│   ├── mqtt-explorer-subscribe.png
│   ├── mqtt-explorer-publish.png
│   └── ...
├── README.md
└── .gitignore
# Запуск брокера у фоновому режимі
docker compose up -d

# Перевірка роботи та статусу контейнера
docker ps
services:
  mosquitto:
    image: eclipse-mosquitto:latest
    container_name: mqtt-broker
    restart: unless-stopped
    ports:
      - "1883:1883"
      - "9001:9001"
    volumes:
      - ./mosquitto.conf:/mosquitto/config/mosquitto.conf:ro
      - mosquitto_data:/mosquitto/data
      - mosquitto_log:/mosquitto/log
    networks:
      - mqtt_network

volumes:
  mosquitto_data:
  mosquitto_log:

networks:
  mqtt_network:
    driver: bridge
listener 1883
allow_anonymous true

log_dest file /mosquitto/log/mosquitto.log
log_type all
log_timestamp true

persistence true
persistence_location /mosquitto/data/
docker run --rm -it --network broker_mqtt_network eclipse-mosquitto:latest mosquitto_sub -h mqtt-broker -t "test/#"
docker run --rm -it --network broker_mqtt_network eclipse-mosquitto:latest mosquitto_pub -h mqtt-broker -t "test/myfirst" -m "Привіт! Це тестове повідомлення"
cat << 'EOF' > broker/docker-compose.yml
services:
  mosquitto:
    image: eclipse-mosquitto:latest
    container_name: mqtt-broker
    restart: unless-stopped
    ports:
      - "1883:1883"
      - "9001:9001"
    volumes:
      - ./mosquitto.conf:/mosquitto/config/mosquitto.conf:ro
      - mosquitto_data:/mosquitto/data
      - mosquitto_log:/mosquitto/log
    networks:
      - mqtt_network

volumes:
  mosquitto_data:
  mosquitto_log:

networks:
  mqtt_network:
    driver: bridge
