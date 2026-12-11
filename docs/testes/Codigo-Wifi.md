# ESP32 C3 Super mini: Codigo testado funcionando... Void compararNormal
```cpp
#include <WiFi.h>
#include <PubSubClient.h>
#include <ArduinoJson.h>
#include <math.h>

const int IN1 = 0;
const int IN2 = 1;
const int IN3 = 3;
const int IN4 = 4;
const int ENA = 5;
const int ENB = 6;


// 1. CONFIGURAÇÕES DE REDE E BROKER MQTT
const char* ssid = "projetoIntegrador";
const char* password = "integrador";
const char* mqtt_server = "192.168.0.101"; // Alterar para o IP do Broker do laboratório
const int mqtt_port = 1883;
const char* mqtt_topic = "dados_volante";
const int MEU_CAR_ID = 1; // ID do carro que este ESP32 vai obedecer

WiFiClient espClient;
PubSubClient client(espClient);

// Variáveis globais para armazenar os valores extraídos
float volante;
float acelerador;
const float ZONA_MORTA = 0.08;
void compararNormal(float vol, float acel);

// 2. FUNÇÃO DE CALLBACK: Executada automaticamente quando chega um dado no tópico assinado
void callback(char* topic, byte* payload, unsigned int length) {
  JsonDocument doc;
  Serial.write(payload, length);
  Serial.println();
  DeserializationError error = deserializeJson(doc, payload, length);

  if (error) {
    Serial.print("Falha ao ler JSON: ");
    Serial.println(error.f_str());
    return;
  }

  // Filtra pelo car_id antes de atualizar as variáveis
  int car_id = doc["car_id"];
  if (car_id == MEU_CAR_ID) {
    volante = doc["volante"];
    acelerador = doc["acelerador"];

    // Imprime os dados recebidos no Monitor Serial
    Serial.print("Car ID: ");
    Serial.println(car_id);
    Serial.print(" | Volante: ");
    Serial.println(volante, 3);
    Serial.print(" | Acelerador: ");
    Serial.println(acelerador, 3);

    compararNormal(volante, acelerador);
  }
}

// 3. CONEXÃO À REDE WI-FI LOCAL
void setup_wifi() {
  delay(10);
  Serial.println();
  Serial.print("Conectando à rede Wi-Fi: ");
  Serial.println(ssid);

  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWi-Fi conectado com sucesso!");
  Serial.print("Endereço IP do ESP32: ");
  Serial.println(WiFi.localIP());
}

// 4. CONEXÃO E RECONEXÃO AO BROKER MQTT
void reconnect() {
  while (!client.connected()) {
    Serial.print("Conectando ao Broker MQTT...");

    // IMPORTANTE: Cada bancada deve ter um ClientID exclusivo no Broker!
    String clientId = "ESP32-Bancada-";
    clientId += String(random(0xffff), HEX);

    if (client.connect(clientId.c_str())) {
      Serial.println(" Conectado!");
      Serial.print("ClientID gerado: ");
      Serial.println(clientId);

      // Inscreve-se no tópico
      client.subscribe(mqtt_topic);
      Serial.print("Inscrito no tópico: ");
      Serial.println(mqtt_topic);
      Serial.println("Aguardando dados no Monitor Serial...");
      Serial.println("----------------------------------------");
    } else {
      Serial.print(" Falha na conexão, código rc=");
      Serial.print(client.state());
      Serial.println(". Tentando novamente em 5 segundos...");
      delay(5000);
    }
  }
}

void setup() {
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);
 
  // Começa parado
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
  analogWrite(ENA, 0);
  analogWrite(ENB, 0);

  Serial.begin(115200);
  setup_wifi();

  client.setServer(mqtt_server, mqtt_port);
  client.setCallback(callback); // Registra a função que tratará as mensagens recebidas
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  // Essencial para manter o keep-alive com o Broker e processar o Callback
  client.loop();
}

void compararNormal(float vol, float acel){
  // Ponte H (ENA = motor esquerdo, ENB = motor direito)
  // SENTIDO DE ROTAÇÃO: PRA FRENTE: IN1 E IN3. PRA TRAS: IN2 E IN4.
 
  // Acel considerando a zona morta de 0.08
 if(acel > 0.92)
    acel = 0.92;
 if (acel < -0.92) 
    acel = -0.92;
  
 int AcelPWM = 255/0.92 * fabs(acel);
  if (fabs(acel) <= ZONA_MORTA){ // PARADO
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, 0);
    analogWrite(ENB, 0);

  }

  /*
    REFERENCIA: DIANTEIRA
    SEQUENCIA IF:
    ACELERADOR 1
    VOLANTE: 1, 0, -1
  */
  if(acel > ZONA_MORTA && vol > ZONA_MORTA){ // acelerador 1(frente), volante 1(direita).
    if (AcelPWM >= 255)
      AcelPWM = 255;
    digitalWrite(IN1, HIGH);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, AcelPWM);
    analogWrite(ENB, 0);
  }
  else if(acel > ZONA_MORTA && fabs(vol) <= ZONA_MORTA){ // acelerador 1(frente), volante 0(volante reto).
    if (AcelPWM >= 255)
      AcelPWM = 255;
    digitalWrite(IN1, HIGH);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, HIGH);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, AcelPWM);
    analogWrite(ENB, AcelPWM);
  }
  else if(acel > ZONA_MORTA && vol < -ZONA_MORTA){ // acelerador 1(frente), volante -1(esquerda).
    if (AcelPWM >= 255)
    AcelPWM = 255;
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, HIGH);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, 0);
    analogWrite(ENB, AcelPWM);
  }


  /*
    REFERENCIA: TRASEIRA
    SEQUENCIA IF:
    ACELERADOR: -1.
    VOLANTE: 1, 0, -1.
  */
  if(acel < -ZONA_MORTA && vol > ZONA_MORTA){ // acelerador -1(tras), volante 1(direita).
    if (AcelPWM >= 255)
    AcelPWM = 255;
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, HIGH);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, AcelPWM);
    analogWrite(ENB, 0);
  }
  else if(acel < -ZONA_MORTA && fabs(vol) <= ZONA_MORTA){ // acelerador -1(tras), volante 0(volante reto)
    if (AcelPWM >= 255)
    AcelPWM = 255;
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, HIGH);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, HIGH);
    analogWrite(ENA, AcelPWM);
    analogWrite(ENB, AcelPWM);
  }
  else if(acel < -ZONA_MORTA && vol < -ZONA_MORTA){ // acelerador -1(tras), volante -1(esquerda).
    if (AcelPWM >= 255)
    AcelPWM = 255;
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, HIGH);
    analogWrite(ENA, 0);
    analogWrite(ENB, AcelPWM);
  }
}
```
# ESP32 C3 Super mini: Void compararInvertido
```cpp
#include <WiFi.h>
#include <PubSubClient.h>
#include <ArduinoJson.h>
#include <math.h>

const int IN1 = 0;
const int IN2 = 1;
const int IN3 = 3;
const int IN4 = 4;
const int ENA = 5;
const int ENB = 6;


// 1. CONFIGURAÇÕES DE REDE E BROKER MQTT
const char* ssid = "projetoIntegrador";
const char* password = "integrador";
const char* mqtt_server = "192.168.0.101"; // Alterar para o IP do Broker do laboratório
const int mqtt_port = 1883;
const char* mqtt_topic = "dados_volante";
const int MEU_CAR_ID = 1; // ID do carro que este ESP32 vai obedecer

WiFiClient espClient;
PubSubClient client(espClient);

// Variáveis globais para armazenar os valores extraídos
float volante;
float acelerador;
const float ZONA_MORTA = 0.08;
void compararInvertido(float vol, float acel);

// 2. FUNÇÃO DE CALLBACK: Executada automaticamente quando chega um dado no tópico assinado
void callback(char* topic, byte* payload, unsigned int length) {
  JsonDocument doc;
  Serial.write(payload, length);
  Serial.println();
  DeserializationError error = deserializeJson(doc, payload, length);

  if (error) {
    Serial.print("Falha ao ler JSON: ");
    Serial.println(error.f_str());
    return;
  }

  // Filtra pelo car_id antes de atualizar as variáveis
  int car_id = doc["car_id"];
  if (car_id == MEU_CAR_ID) {
    volante = doc["volante"];
    acelerador = doc["acelerador"];

    // Imprime os dados recebidos no Monitor Serial
    Serial.print("Car ID: ");
    Serial.println(car_id);
    Serial.print(" | Volante: ");
    Serial.println(volante, 3);
    Serial.print(" | Acelerador: ");
    Serial.println(acelerador, 3);

    compararInvertido(volante, acelerador);
  }
}

// 3. CONEXÃO À REDE WI-FI LOCAL
void setup_wifi() {
  delay(10);
  Serial.println();
  Serial.print("Conectando à rede Wi-Fi: ");
  Serial.println(ssid);

  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWi-Fi conectado com sucesso!");
  Serial.print("Endereço IP do ESP32: ");
  Serial.println(WiFi.localIP());
}

// 4. CONEXÃO E RECONEXÃO AO BROKER MQTT
void reconnect() {
  while (!client.connected()) {
    Serial.print("Conectando ao Broker MQTT...");

    // IMPORTANTE: Cada bancada deve ter um ClientID exclusivo no Broker!
    String clientId = "ESP32-Bancada-";
    clientId += String(random(0xffff), HEX);

    if (client.connect(clientId.c_str())) {
      Serial.println(" Conectado!");
      Serial.print("ClientID gerado: ");
      Serial.println(clientId);

      // Inscreve-se no tópico
      client.subscribe(mqtt_topic);
      Serial.print("Inscrito no tópico: ");
      Serial.println(mqtt_topic);
      Serial.println("Aguardando dados no Monitor Serial...");
      Serial.println("----------------------------------------");
    } else {
      Serial.print(" Falha na conexão, código rc=");
      Serial.print(client.state());
      Serial.println(". Tentando novamente em 5 segundos...");
      delay(5000);
    }
  }
}

void setup() {
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);
 
  // Começa parado
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
  analogWrite(ENA, 0);
  analogWrite(ENB, 0);

  Serial.begin(115200);
  setup_wifi();

  client.setServer(mqtt_server, mqtt_port);
  client.setCallback(callback); // Registra a função que tratará as mensagens recebidas
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  // Essencial para manter o keep-alive com o Broker e processar o Callback
  client.loop();
}

void compararInvertido(float vol, float acel){
  // Ponte H (ENA = motor esquerdo, ENB = motor direito)
  // SENTIDO DE ROTAÇÃO: PRA FRENTE: IN1 E IN3. PRA TRAS: IN2 E IN4.
 
  // Acel considerando a zona morta de 0.08
 if(acel > 0.92)
    acel = 0.92;
 if (acel < -0.92) 
    acel = -0.92;
  
 int AcelPWM = 255/0.92 * fabs(acel);
  if (fabs(acel) <= ZONA_MORTA){ // PARADO
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, 0);
    analogWrite(ENB, 0);

  }

  /*
    REFERENCIA: DIANTEIRA
    SEQUENCIA IF:
    ACELERADOR 1
    VOLANTE: 1, 0, -1
  */
  if(acel > ZONA_MORTA && vol > ZONA_MORTA){ // acelerador 1(frente), volante 1(direita).
    if (AcelPWM >= 255)
      AcelPWM = 255;
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, HIGH);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, 0);
    analogWrite(ENB, AcelPWM);
  }
  else if(acel > ZONA_MORTA && fabs(vol) <= ZONA_MORTA){ // acelerador 1(frente), volante 0(volante reto).
    if (AcelPWM >= 255)
      AcelPWM = 255;
    digitalWrite(IN1, HIGH);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, HIGH);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, AcelPWM);
    analogWrite(ENB, AcelPWM);
  }
  else if(acel > ZONA_MORTA && vol < -ZONA_MORTA){ // acelerador 1(frente), volante -1(esquerda).
    if (AcelPWM >= 255)
    AcelPWM = 255;
    digitalWrite(IN1, HIGH);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, AcelPWM);
    analogWrite(ENB, 0);
  }


  /*
    REFERENCIA: TRASEIRA
    SEQUENCIA IF:
    ACELERADOR: -1.
    VOLANTE: 1, 0, -1.
  */
  if(acel < -ZONA_MORTA && vol > ZONA_MORTA){ // acelerador -1(tras), volante 1(direita).
    if (AcelPWM >= 255)
    AcelPWM = 255;
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, HIGH);
    analogWrite(ENA, 0);
    analogWrite(ENB, AcelPWM);
  }
  else if(acel < -ZONA_MORTA && fabs(vol) <= ZONA_MORTA){ // acelerador -1(tras), volante 0(volante reto)
    if (AcelPWM >= 255)
    AcelPWM = 255;
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, HIGH);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, HIGH);
    analogWrite(ENA, AcelPWM);
    analogWrite(ENB, AcelPWM);
  }
  else if(acel < -ZONA_MORTA && vol < -ZONA_MORTA){ // acelerador -1(tras), volante -1(esquerda).
    if (AcelPWM >= 255)
    AcelPWM = 255;
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, HIGH);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, AcelPWM);
    analogWrite(ENB, 0);
  }
}
```
# ESP32-WROOM:
```cpp
#include <WiFi.h>
#include <PubSubClient.h>
#include <ArduinoJson.h>
#include <math.h>

const int IN1 = 13;
const int IN2 = 12;
const int IN3 = 14;
const int IN4 = 27;
const int ENA = 26;
const int ENB = 25;


// 1. CONFIGURAÇÕES DE REDE E BROKER MQTT
const char* ssid = "projetoIntegrador";
const char* password = "integrador";
const char* mqtt_server = "192.168.0.101"; // Alterar para o IP do Broker do laboratório
const int mqtt_port = 1883;
const char* mqtt_topic = "dados_volante";
const int MEU_CAR_ID = 1; // ID do carro que este ESP32 vai obedecer

WiFiClient espClient;
PubSubClient client(espClient);

// Variáveis globais para armazenar os valores extraídos
float volante;
float acelerador;
const float ZONA_MORTA = 0.08;
void comparar(float vol, float acel);

// 2. FUNÇÃO DE CALLBACK: Executada automaticamente quando chega um dado no tópico assinado
void callback(char* topic, byte* payload, unsigned int length) {
  JsonDocument doc;
  Serial.write(payload, length);
  Serial.println();
  DeserializationError error = deserializeJson(doc, payload, length);

  if (error) {
    Serial.print("Falha ao ler JSON: ");
    Serial.println(error.f_str());
    return;
  }

  // Filtra pelo car_id antes de atualizar as variáveis
  int car_id = doc["car_id"];
  if (car_id == MEU_CAR_ID) {
    volante = doc["volante"];
    acelerador = doc["acelerador"];

    // Imprime os dados recebidos no Monitor Serial
    Serial.print("Car ID: ");
    Serial.println(car_id);
    Serial.print(" | Volante: ");
    Serial.println(volante, 3);
    Serial.print(" | Acelerador: ");
    Serial.println(acelerador, 3);

    comparar(volante, acelerador);
  }
}

// 3. CONEXÃO À REDE WI-FI LOCAL
void setup_wifi() {
  delay(10);
  Serial.println();
  Serial.print("Conectando à rede Wi-Fi: ");
  Serial.println(ssid);

  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWi-Fi conectado com sucesso!");
  Serial.print("Endereço IP do ESP32: ");
  Serial.println(WiFi.localIP());
}

// 4. CONEXÃO E RECONEXÃO AO BROKER MQTT
void reconnect() {
  while (!client.connected()) {
    Serial.print("Conectando ao Broker MQTT...");

    // IMPORTANTE: Cada bancada deve ter um ClientID exclusivo no Broker!
    String clientId = "ESP32-Bancada-";
    clientId += String(random(0xffff), HEX);

    if (client.connect(clientId.c_str())) {
      Serial.println(" Conectado!");
      Serial.print("ClientID gerado: ");
      Serial.println(clientId);

      // Inscreve-se no tópico
      client.subscribe(mqtt_topic);
      Serial.print("Inscrito no tópico: ");
      Serial.println(mqtt_topic);
      Serial.println("Aguardando dados no Monitor Serial...");
      Serial.println("----------------------------------------");
    } else {
      Serial.print(" Falha na conexão, código rc=");
      Serial.print(client.state());
      Serial.println(". Tentando novamente em 5 segundos...");
      delay(5000);
    }
  }
}

void setup() {
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);
 
  // Começa parado
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
  analogWrite(ENA, 0);
  analogWrite(ENB, 0);

  Serial.begin(115200);
  setup_wifi();

  client.setServer(mqtt_server, mqtt_port);
  client.setCallback(callback); // Registra a função que tratará as mensagens recebidas
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  // Essencial para manter o keep-alive com o Broker e processar o Callback
  client.loop();
}

void comparar(float vol, float acel){
  // Ponte H (ENA = motor esquerdo, ENB = motor direito)
  // SENTIDO DE ROTAÇÃO: PRA FRENTE: IN1 E IN3. PRA TRAS: IN2 E IN4.
 
  // Acel considerando a zona morta de 0.08
 if(acel > 0.92)
    acel = 0.92;
 if (acel < -0.92) 
    acel = -0.92;
  
 int AcelPWM = 255/0.92 * fabs(acel);
  if (fabs(acel) <= ZONA_MORTA){ // PARADO
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, 0);
    analogWrite(ENB, 0);

  }

  /*
    REFERENCIA: DIANTEIRA
    SEQUENCIA IF:
    ACELERADOR 1
    VOLANTE: 1, 0, -1
  */
  if(acel > ZONA_MORTA && vol > ZONA_MORTA){ // acelerador 1(frente), volante 1(direita).
    if (AcelPWM >= 255)
      AcelPWM = 255;
    digitalWrite(IN1, HIGH);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, AcelPWM);
    analogWrite(ENB, 0);
  }
  else if(acel > ZONA_MORTA && fabs(vol) <= ZONA_MORTA){ // acelerador 1(frente), volante 0(volante reto).
    if (AcelPWM >= 255)
      AcelPWM = 255;
    digitalWrite(IN1, HIGH);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, HIGH);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, AcelPWM);
    analogWrite(ENB, AcelPWM);
  }
  else if(acel > ZONA_MORTA && vol < -ZONA_MORTA){ // acelerador 1(frente), volante -1(esquerda).
    if (AcelPWM >= 255)
    AcelPWM = 255;
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, HIGH);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, 0);
    analogWrite(ENB, AcelPWM);
  }


  /*
    REFERENCIA: TRASEIRA
    SEQUENCIA IF:
    ACELERADOR: -1.
    VOLANTE: 1, 0, -1.
  */
  if(acel < -ZONA_MORTA && vol > ZONA_MORTA){ // acelerador -1(tras), volante 1(direita).
    if (AcelPWM >= 255)
    AcelPWM = 255;
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, HIGH);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, AcelPWM);
    analogWrite(ENB, 0);
  }
  else if(acel < -ZONA_MORTA && fabs(vol) <= ZONA_MORTA){ // acelerador -1(tras), volante 0(volante reto)
    if (AcelPWM >= 255)
    AcelPWM = 255;
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, HIGH);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, HIGH);
    analogWrite(ENA, AcelPWM);
    analogWrite(ENB, AcelPWM);
  }
  else if(acel < -ZONA_MORTA && vol < -ZONA_MORTA){ // acelerador -1(tras), volante -1(esquerda).
    if (AcelPWM >= 255)
    AcelPWM = 255;
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, HIGH);
    analogWrite(ENA, 0);
    analogWrite(ENB, AcelPWM);
  }
}
```


## Funções Criadas
### Funções Criadas: Comparar normal
```cpp
void compararNormal(float vol, float acel){
  // Ponte H (ENA = motor esquerdo, ENB = motor direito)
  // SENTIDO DE ROTAÇÃO: PRA FRENTE: IN1 E IN3. PRA TRAS: IN2 E IN4.
 
  // Acel considerando a zona morta de 0.08
 if(acel > 0.92)
    acel = 0.92;
 if (acel < -0.92) 
    acel = -0.92;
  
 int AcelPWM = 255/0.92 * fabs(acel);
  if (fabs(acel) <= ZONA_MORTA){ // PARADO
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, 0);
    analogWrite(ENB, 0);

  }

  /*
    REFERENCIA: DIANTEIRA
    SEQUENCIA IF:
    ACELERADOR 1
    VOLANTE: 1, 0, -1
  */
  if(acel > ZONA_MORTA && vol > ZONA_MORTA){ // acelerador 1(frente), volante 1(direita).
    if (AcelPWM >= 255)
      AcelPWM = 255;
    digitalWrite(IN1, HIGH);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, AcelPWM);
    analogWrite(ENB, 0);
  }
  else if(acel > ZONA_MORTA && fabs(vol) <= ZONA_MORTA){ // acelerador 1(frente), volante 0(volante reto).
    if (AcelPWM >= 255)
      AcelPWM = 255;
    digitalWrite(IN1, HIGH);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, HIGH);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, AcelPWM);
    analogWrite(ENB, AcelPWM);
  }
  else if(acel > ZONA_MORTA && vol < -ZONA_MORTA){ // acelerador 1(frente), volante -1(esquerda).
    if (AcelPWM >= 255)
    AcelPWM = 255;
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, HIGH);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, 0);
    analogWrite(ENB, AcelPWM);
  }


  /*
    REFERENCIA: TRASEIRA
    SEQUENCIA IF:
    ACELERADOR: -1.
    VOLANTE: 1, 0, -1.
  */
  if(acel < -ZONA_MORTA && vol > ZONA_MORTA){ // acelerador -1(tras), volante 1(direita).
    if (AcelPWM >= 255)
    AcelPWM = 255;
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, HIGH);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, AcelPWM);
    analogWrite(ENB, 0);
  }
  else if(acel < -ZONA_MORTA && fabs(vol) <= ZONA_MORTA){ // acelerador -1(tras), volante 0(volante reto)
    if (AcelPWM >= 255)
    AcelPWM = 255;
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, HIGH);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, HIGH);
    analogWrite(ENA, AcelPWM);
    analogWrite(ENB, AcelPWM);
  }
  else if(acel < -ZONA_MORTA && vol < -ZONA_MORTA){ // acelerador -1(tras), volante -1(esquerda).
    if (AcelPWM >= 255)
    AcelPWM = 255;
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, HIGH);
    analogWrite(ENA, 0);
    analogWrite(ENB, AcelPWM);
  }
}
```
### Funções Criadas: Comparar Invertido
```cpp
void compararInvertido(float vol, float acel){
  // Ponte H (ENA = motor esquerdo, ENB = motor direito)
  // SENTIDO DE ROTAÇÃO: PRA FRENTE: IN1 E IN3. PRA TRAS: IN2 E IN4.
 
  // Acel considerando a zona morta de 0.08
 if(acel > 0.92)
    acel = 0.92;
 if (acel < -0.92) 
    acel = -0.92;
  
 int AcelPWM = 255/0.92 * fabs(acel);
  if (fabs(acel) <= ZONA_MORTA){ // PARADO
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, 0);
    analogWrite(ENB, 0);

  }

  /*
    REFERENCIA: DIANTEIRA
    SEQUENCIA IF:
    ACELERADOR 1
    VOLANTE: 1, 0, -1
  */
  if(acel > ZONA_MORTA && vol > ZONA_MORTA){ // acelerador 1(frente), volante 1(direita).
    if (AcelPWM >= 255)
      AcelPWM = 255;
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, HIGH);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, 0);
    analogWrite(ENB, AcelPWM);
  }
  else if(acel > ZONA_MORTA && fabs(vol) <= ZONA_MORTA){ // acelerador 1(frente), volante 0(volante reto).
    if (AcelPWM >= 255)
      AcelPWM = 255;
    digitalWrite(IN1, HIGH);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, HIGH);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, AcelPWM);
    analogWrite(ENB, AcelPWM);
  }
  else if(acel > ZONA_MORTA && vol < -ZONA_MORTA){ // acelerador 1(frente), volante -1(esquerda).
    if (AcelPWM >= 255)
    AcelPWM = 255;
    digitalWrite(IN1, HIGH);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, AcelPWM);
    analogWrite(ENB, 0);
  }


  /*
    REFERENCIA: TRASEIRA
    SEQUENCIA IF:
    ACELERADOR: -1.
    VOLANTE: 1, 0, -1.
  */
  if(acel < -ZONA_MORTA && vol > ZONA_MORTA){ // acelerador -1(tras), volante 1(direita).
    if (AcelPWM >= 255)
    AcelPWM = 255;
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, LOW);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, HIGH);
    analogWrite(ENA, 0);
    analogWrite(ENB, AcelPWM);
  }
  else if(acel < -ZONA_MORTA && fabs(vol) <= ZONA_MORTA){ // acelerador -1(tras), volante 0(volante reto)
    if (AcelPWM >= 255)
    AcelPWM = 255;
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, HIGH);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, HIGH);
    analogWrite(ENA, AcelPWM);
    analogWrite(ENB, AcelPWM);
  }
  else if(acel < -ZONA_MORTA && vol < -ZONA_MORTA){ // acelerador -1(tras), volante -1(esquerda).
    if (AcelPWM >= 255)
    AcelPWM = 255;
    digitalWrite(IN1, LOW);
    digitalWrite(IN2, HIGH);
    digitalWrite(IN3, LOW);
    digitalWrite(IN4, LOW);
    analogWrite(ENA, AcelPWM);
    analogWrite(ENB, 0);
  }
}
```
#### OBSERVAÇÕES
Utilizei regra de 3 no lugar do maps, pois achei melhor e queria testar.
Lógica utilizada: 
1 - 255
acel - (incógnita)
