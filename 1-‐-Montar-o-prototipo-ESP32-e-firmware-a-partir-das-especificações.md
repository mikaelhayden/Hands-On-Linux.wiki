# Implementação

Para implementação foi utilizado o código do último Hands-on - Linux Embarcado

```C
// Defina os pinos de LED e LDR
// Defina uma variável com valor máximo do LDR (4000)
// Defina uma variável para guardar o valor atual do LED (10)
int ledPin = 19;
int ledValue;

int ldrPin = 4;
// Faça testes no sensor ldr para encontrar o valor maximo e atribua a variável ldrMax
int ldrMax = 4000;

void setup() {
    Serial.begin(9600);
    pinMode(ledPin, OUTPUT);
    pinMode(ldrPin, INPUT);
    
    Serial.printf("SmartLamp Initialized.\n");
    Serial.setTimeout(10);
    ledUpdate(10);
    delay(2000);
    processCommand(String("GET_LDR"));
}
// Função loop será executada infinitamente pelo ESP32
void loop() {
    //Obtenha os comandos enviados pela serial 
    //e processe-os com a função processCommand
    if (Serial.available() > 0) {
      String str = Serial.readString();
      str.trim();
      processCommand(str);
    }
}
void processCommand(String command) {
    // compare o comando com os comandos possíveis e execute a ação correspondente      
    if (command.equals(String("GET_LDR"))) {
      Serial.printf("RES GET_LDR %d\n", ldrGetValue());
    } else if (command.equals(String("GET_LED"))) {
       Serial.printf("RES GET_LED %d\n", ledValue);
    } else if (command.substring(0, 7).equals(String("SET_LED"))) {
      int set_led_value = command.substring(7).toInt();  
      if ( set_led_value >= 0 && set_led_value <=100) {
        ledUpdate(set_led_value);
        Serial.printf("RES SET_LED 1\n");
      } else {
        Serial.printf("RES SET_LED -1\n");
      }
    } else {
      Serial.printf("ERR Unknown command.");
    }
}
// Função para atualizar o valor do LED
void ledUpdate(int value) {
    // Valor deve convertar o valor recebido pelo comando SET_LED para 0 e 255
    // Normalize o valor do LED antes de enviar para a porta correspondente
    int led_value_norm = map(value, 0, 100, 0, 255);
    ledValue = value;
    analogWrite(ledPin, led_value_norm);
}
// Função para ler o valor do LDR
int ldrGetValue() {
    // Leia o sensor LDR e retorne o valor normalizado entre 0 e 100
    // faça testes para encontrar o valor maximo do ldr (exemplo: aponte a lanterna do celular para o sensor)       
    // Atribua o valor para a variável ldrMax e utilize esse valor para a normalização
    return map(analogRead(ldrPin), 0, ldrMax, 0, 100);
    
}
```
# Montagem
Pinos - > LED 19 e LDR 4

![montagem1](https://github.com/mikaelhayden/Hands-On-Linux/assets/46450292/ff3b6cd1-47fb-4032-abcb-c808ea3e323d)

# Interação serial monitor

![Screenshot_20240610_200241](https://github.com/mikaelhayden/Hands-On-Linux/assets/46450292/2b1b4ef7-2090-4f42-ab04-0a2096d0caff)

# Responsáveis 

[@LucasBatiista](https://github.com/LucasBatiista) 
[@joaodanil0](https://github.com/joaodanil0)
[@DevAlissu](https://github.com/DevAlissu)
[@byl21](https://github.com/byl21)
