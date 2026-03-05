# IOT Sensor de umidade

Projeto da matéria de IOT, criando um sistema de sensor de umidade, que é inserido em uma planta e identificado se a planta está umida ou não, caso não esteja uma led acende, caso contrário ela se apaga.

### 📋 Código do Projeto

Siga o código que utilizei para fazer o sistema funcionar

```
// Configuração dos Pinos
const int PINO_SENSOR_UMIDADE = 33;
const int PINO_LED_SECO = 32;

// Calibração
// No ESP32, 12 bits variam de 0 (muito umido) a 4095 (muito seco)
const int LIMIAR_SECO = 2000;

void setup()
{
  // Inicia a comunicação serial a 115200
  Serial.begin(115200);

  // Configura o pino do LED como saída
  pinMode(PINO_LED_SECO, OUTPUT);

  // Nota: O ESP32 já configura o ADC34 como entrada padrão
  }

void loop()
{
  // Ação: ler o valor do sensor de umidade
  int valor_umidade = analogRead(PINO_SENSOR_UMIDADE);

  // Exibe a leitura do Monitor Serial
  Serial.print("Valor do sensor:");
  Serial.print(valor_umidade);

  if(valor_umidade > LIMIAR_SECO){
    Serial.print("ALERTA: Solo seco! Hora de Regar.");
    digitalWrite(PINO_LED_SECO, HIGH);

  }
  else{
    Serial.print("Solo Umido. Tudo Certo!");
    digitalWrite(PINO_LED_SECO, LOW);
  }
delay(5000);

}
```

## Demonstração em Vídeo
* [Clique Aqui](https://drive.google.com/file/d/1MS51ETALObPhuXKYCbU57wcXGI52SswH/view?usp=sharing) - Vídeo do sistema funcionando

## Software Utilizado

* [Arduino](https://www.arduino.cc/en/software/) - Software que fui utilizado para criação do sistema

