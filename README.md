# lustre-arduino
Bruno00711 - Bruno Eiji
cad-u - Carlos Eduardo
FelipeRodriguesBatista - Felipe Rodrigues
torrescarneiroraul-png - Raul Torres


Materiais:
Para criar o circuito, usaremos um Arduino UNO, três LEDs (com resistores de proteção) e um botão de pressão (pushbutton).
------------------------------------------------------------------
Conexões: 
LED 1 : pino digital 2-> resistor-> LED-> GND
LED 2 : pino digital 3 -> resistor-> LED-> GND
LED3 : pino digital 4-> resistor-> LED-> GND
Botão : pino digital 5 (com resistor de 10kohms) -> 5V e GND
------------------------------------------------------------------
Funcionalidade: 
LED 1: deverá permanecer acesa
LED 2: irá piscar de 3 em 3 segundos
LED 3: irá pisca ou apagar com a interação de um botão
------------------------------------------------------------------
Código:

// 1. Definição dos Pinos
const int LED_ACESO = 2;       // LED que fica sempre aceso
const int LED_PISCA = 3;       // LED que pisca a cada 3 segundos
const int LED_BOTAO = 4;       // LED controlado pelo botão
const int PINO_BOTAO = 5;      // Pino de leitura do botão

// Variáveis de controle para o piscar de 3 segundos
unsigned long tempoAnterior = 0;
const long intervaloPisca = 3000; // Intervalo de 3000ms = 3 segundos

// Variáveis de controle para o botão (detecção de borda)
int estadoBotaoAnterior = LOW;
int estadoLED_BOTAO = LOW;     // Variável para manter o estado atual do LED 3 (ligado ou desligado)

void setup() {
  // Configuração dos pinos dos LEDs como SAÍDA
  pinMode(LED_ACESO, OUTPUT);
  pinMode(LED_PISCA, OUTPUT);
  pinMode(LED_BOTAO, OUTPUT);

  // Configuração do pino do botão como ENTRADA
  pinMode(PINO_BOTAO, INPUT);
  
  // 1. Lâmpada que permanece acesa (LED 1)
  digitalWrite(LED_ACESO, HIGH); // Liga o LED 1 no setup e ele permanece ligado
}

void loop() {
  // 2. Lâmpada que pisca a cada 3 segundos (LED 2)
  unsigned long tempoAtual = millis();

  // Verifica se o intervalo de 3 segundos passou
  if (tempoAtual - tempoAnterior >= intervaloPisca) {
    tempoAnterior = tempoAtual; // Salva o tempo atual para o próximo ciclo

    // Inverte o estado atual do LED_PISCA
    if (digitalRead(LED_PISCA) == LOW) {
      digitalWrite(LED_PISCA, HIGH);
    } else {
      digitalWrite(LED_PISCA, LOW);
    }
  }

  // 3. Lâmpada que pisca ou apaga com o botão (LED 3)
  int estadoBotaoAtual = digitalRead(PINO_BOTAO);

  // Detecção de borda: Verifica se o botão foi pressionado (transição de LOW para HIGH)
  if (estadoBotaoAtual == HIGH && estadoBotaoAnterior == LOW) {
    // Inverte o estado do LED 3
    if (estadoLED_BOTAO == LOW) {
      estadoLED_BOTAO = HIGH;
    } else {
      estadoLED_BOTAO = LOW;


    }
    
    // Atualiza o LED 3 com o novo estado
    digitalWrite(LED_BOTAO, estadoLED_BOTAO);
    
    // Adiciona um pequeno delay para debouncing (evitar múltiplos acionamentos)
    delay(50);
  }

  // Atualiza o estado anterior do botão para a próxima iteração
  estadoBotaoAnterior = estadoBotaoAtual;
}

------------------------------------------------------------------
