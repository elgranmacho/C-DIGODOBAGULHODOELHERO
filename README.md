#include <SoftwareSerial.h>
#include <DFRobotDFPlayerMini.h>
#include <Wire.h>
// Nao precisa instalar LiquidCrystal_I2C: o controle I2C abaixo usa Wire.

// =====================================
// CONFIGURACAO DOS COMPONENTES
// =====================================

// Botoes superiores
#define BOTAO_FACIL   2
#define BOTAO_MEDIO   3
#define BOTAO_DIFICIL 4

// Botao lateral (confirmar/parar)
#define BOTAO_OK      5

// LEDs: verde, amarelo, vermelho
const byte leds[3] = {8, 9, 10};

// DFPlayer Mini
#define DFPLAYER_RX   11
#define DFPLAYER_TX   12
#define DFPLAYER_BUSY 13

SoftwareSerial mp3Serial(DFPLAYER_RX, DFPLAYER_TX);
DFRobotDFPlayerMini player;

// LCD 16x2 com adaptador I2C (PCF8574), endereco mais comum: 0x27
// Este controle usa a biblioteca Wire, que ja vem com o Arduino IDE.
// Mapeamento comum do adaptador: P0=RS, P1=RW, P2=EN, P3=Backlight,
// P4=D4, P5=D5, P6=D6, P7=D7.
class LCD_I2C {
  private:
    byte endereco;
    byte luzFundo;

    void escreverExpansor(byte valor) {
      Wire.beginTransmission(endereco);
      Wire.write(valor | luzFundo);
      Wire.endTransmission();
    }

    void pulsoEnable(byte valor) {
      escreverExpansor(valor | 0x04);
      delayMicroseconds(1);
      escreverExpansor(valor & (byte)~0x04);
      delayMicroseconds(50);
    }

    void escreverQuatroBits(byte valor) {
      escreverExpansor(valor);
      pulsoEnable(valor);
    }

    void enviar(byte valor, byte modo) {
      byte parteAlta = valor & 0xF0;
      byte parteBaixa = (valor << 4) & 0xF0;
      escreverQuatroBits(parteAlta | modo);
      escreverQuatroBits(parteBaixa | modo);
    }

    void comando(byte valor) {
      enviar(valor, 0x00);
    }

  public:
    LCD_I2C(byte enderecoI2C) {
      endereco = enderecoI2C;
      luzFundo = 0x08;
    }

    void init() {
      Wire.begin();
      delay(50);

      escreverExpansor(0x00);
      delay(50);

      // Inicializacao do controlador HD44780 em modo de 4 bits
      escreverQuatroBits(0x30);
      delay(5);
      escreverQuatroBits(0x30);
      delayMicroseconds(150);
      escreverQuatroBits(0x30);
      escreverQuatroBits(0x20);

      comando(0x28); // 4 bits, 2 linhas, fonte 5x8
      comando(0x0C); // display ligado, cursor desligado
      comando(0x06); // avanca cursor
      comando(0x01); // limpa display
      delay(2);
    }

    void backlight() {
      luzFundo = 0x08;
      escreverExpansor(0x00);
    }

    void noBacklight() {
      luzFundo = 0x00;
      escreverExpansor(0x00);
    }

    void setCursor(byte coluna, byte linha) {
      const byte deslocamentos[] = {0x00, 0x40};
      if (linha > 1) linha = 1;
      comando(0x80 | (deslocamentos[linha] + coluna));
    }

    void print(char caractere) {
      enviar((byte)caractere, 0x01);
    }
};

LCD_I2C lcd(0x27);

// =====================================
// CONFIGURACOES DO JOGO
// =====================================

#define TEMPO_CONTAGEM  5000UL
#define TEMPO_RESULTADO 5000UL
#define DEBOUNCE        30UL

// Tempos de reacao solicitados
#define TEMPO_FACIL   2000UL
#define TEMPO_MEDIO   1500UL
#define TEMPO_DIFICIL 1000UL

#define PONTOS_ACERTO 10
#define PONTOS_ERRO   10

// Pisca do LED durante a selecao
#define INTERVALO_PISCA 350UL

// =====================================
// MUSICAS
// =====================================

struct Musica {
  byte dificuldade;
  byte arquivo;
  const char* sigla;
  unsigned long duracao;
};

// Dificuldade: 1 = Facil, 2 = Medio, 3 = Dificil
const Musica musicas[] = {
  {1, 1, "THS", 177024UL},
  {2, 2, "FTE", 182688UL},
  {2, 3, "TR",  223392UL},
  {3, 4, "SAS", 89496UL}
};

const byte TOTAL_MUSICAS = sizeof(musicas) / sizeof(musicas[0]);

// =====================================
// ESTADOS DO JOGO
// =====================================

enum EstadoJogo {
  SELECAO,
  CONTAGEM,
  JOGANDO,
  RESULTADO
};

EstadoJogo estado = SELECAO;

// =====================================
// VARIAVEIS
// =====================================

int musicaSelecionada = -1;
int dificuldadeSelecionada = 0;

int pontuacao = 0;
byte notaAtual = 0;

unsigned long inicioEstado = 0;
unsigned long inicioMusica = 0;
unsigned long inicioNota = 0;

unsigned long tempoResposta = TEMPO_FACIL;

bool playerPronto = false;
bool musicaFoiIniciada = false;

// Controle da resposta e do pisca de acerto
bool turnoRespondido = false;
bool feedbackAcertoAtivo = false;
byte fasePiscaAcerto = 0;
unsigned long ultimoPiscaAcerto = 0;
#define INTERVALO_PISCA_ACERTO 120UL

unsigned long ultimoLCD = 0;
unsigned long ultimoPisca = 0;
bool estadoPisca = false;

// =====================================
// CONTROLE DOS BOTOES
// =====================================

const byte pinosBotoes[4] = {
  BOTAO_FACIL,
  BOTAO_MEDIO,
  BOTAO_DIFICIL,
  BOTAO_OK
};

bool ultimaLeitura[4] = {HIGH, HIGH, HIGH, HIGH};
bool estadoEstavel[4] = {HIGH, HIGH, HIGH, HIGH};
bool eventoBotao[4] = {false, false, false, false};
unsigned long ultimoDebounce[4] = {0, 0, 0, 0};

// =====================================
// FUNCOES DO LCD
// =====================================

void escreverLinha(byte linha, const char* mensagem) {
  lcd.setCursor(0, linha);

  byte i = 0;
  while (mensagem[i] != '\0' && i < 16) {
    lcd.print(mensagem[i]);
    i++;
  }

  while (i < 16) {
    lcd.print(' ');
    i++;
  }
}

void mostrarSelecao() {
  if (musicaSelecionada < 0) {
    escreverLinha(0, "ESCOLHA MUSICA");
    escreverLinha(1, "F       M       D");
    return;
  }

  char linha1[17];
  char linha2[17];

  snprintf(linha1, sizeof(linha1), "MUSICA: %s",
           musicas[musicaSelecionada].sigla);

  const char* nomeNivel;

  if (dificuldadeSelecionada == 1) {
    nomeNivel = "FACIL";
  } else if (dificuldadeSelecionada == 2) {
    nomeNivel = "MEDIO";
  } else {
    nomeNivel = "DIFICIL";
  }

  byte numero = 0;
  byte total = 0;

  for (byte i = 0; i < TOTAL_MUSICAS; i++) {
    if (musicas[i].dificuldade == dificuldadeSelecionada) {
      total++;
      if (i <= musicaSelecionada) {
        numero++;
      }
    }
  }

  snprintf(linha2, sizeof(linha2), "%s %d/%d OK=OK",
           nomeNivel, numero, total);

  escreverLinha(0, linha1);
  escreverLinha(1, linha2);
}

// =====================================
// SELECIONAR MUSICA
// =====================================

void selecionarMusica(byte dificuldade) {
  if (dificuldadeSelecionada != dificuldade ||
      musicaSelecionada < 0) {

    for (byte i = 0; i < TOTAL_MUSICAS; i++) {
      if (musicas[i].dificuldade == dificuldade) {
        musicaSelecionada = i;
        break;
      }
    }
  } else {
    for (byte passo = 1; passo <= TOTAL_MUSICAS; passo++) {
      byte indice = (musicaSelecionada + passo) % TOTAL_MUSICAS;

      if (musicas[indice].dificuldade == dificuldade) {
        musicaSelecionada = indice;
        break;
      }
    }
  }

  dificuldadeSelecionada = dificuldade;

  // Reinicia o pisca para a nova dificuldade selecionada
  estadoPisca = true;
  ultimoPisca = millis();
  mostrarSelecao();
}

// =====================================
// DEBOUNCE DOS BOTOES
// =====================================

void atualizarBotoes() {
  unsigned long agora = millis();

  for (byte i = 0; i < 4; i++) {
    eventoBotao[i] = false;

    bool leitura = digitalRead(pinosBotoes[i]);

    if (leitura != ultimaLeitura[i]) {
      ultimaLeitura[i] = leitura;
      ultimoDebounce[i] = agora;
    }

    if (agora - ultimoDebounce[i] >= DEBOUNCE) {
      if (leitura != estadoEstavel[i]) {
        estadoEstavel[i] = leitura;

        if (estadoEstavel[i] == LOW) {
          eventoBotao[i] = true;
        }
      }
    }
  }
}

// =====================================
// CONTROLE DOS LEDS
// =====================================

void apagarLeds() {
  for (byte i = 0; i < 3; i++) {
    digitalWrite(leds[i], LOW);
  }
}

void atualizarPiscaSelecao() {
  if (estado != SELECAO || dificuldadeSelecionada < 1 ||
      dificuldadeSelecionada > 3) {
    return;
  }

  unsigned long agora = millis();

  if (agora - ultimoPisca >= INTERVALO_PISCA) {
    ultimoPisca = agora;
    estadoPisca = !estadoPisca;

    apagarLeds();

    if (estadoPisca) {
      digitalWrite(leds[dificuldadeSelecionada - 1], HIGH);
    }
  }
}

// =====================================
// INICIAR CONTAGEM REGRESSIVA
// =====================================

void iniciarContagem() {
  if (!playerPronto || musicaSelecionada < 0) {
    escreverLinha(0, "ERRO NO AUDIO");
    escreverLinha(1, "VERIFIQUE MP3");
    return;
  }

  apagarLeds();
  pontuacao = 0;
  inicioEstado = millis();
  estado = CONTAGEM;

  escreverLinha(0, "PREPARE-SE!");
  escreverLinha(1, "COMECA EM 5");
}

// =====================================
// INICIAR MUSICA E JOGO
// =====================================

void iniciarMusica() {
  apagarLeds();
  musicaFoiIniciada = false;
  inicioMusica = millis();

  player.playMp3Folder(musicas[musicaSelecionada].arquivo);

  estado = JOGANDO;
  ultimoLCD = 0;

  gerarNota();

  escreverLinha(0, "PONTOS: 0");
  escreverLinha(1, "TEMPO: INICIANDO");
}

// =====================================
// GERAR NOTA ALEATORIA
// =====================================

void gerarNota() {
  apagarLeds();

  turnoRespondido = false;
  feedbackAcertoAtivo = false;
  fasePiscaAcerto = 0;

  notaAtual = random(0, 3);
  digitalWrite(leds[notaAtual], HIGH);

  inicioNota = millis();
}

// Pisca duas vezes rapidamente sem pausar o jogo
void atualizarFeedbackAcerto() {
  if (!feedbackAcertoAtivo) {
    return;
  }

  if (millis() - ultimoPiscaAcerto >= INTERVALO_PISCA_ACERTO) {
    ultimoPiscaAcerto = millis();
    fasePiscaAcerto++;

    // Comecou apagado: acende, apaga, acende e permanece aceso.
    // Isso produz dois piscas completos e bem perceptiveis.
    if (fasePiscaAcerto == 2) {
      digitalWrite(leds[notaAtual], LOW);
    } else {
      digitalWrite(leds[notaAtual], HIGH);
    }

    if (fasePiscaAcerto >= 4) {
      feedbackAcertoAtivo = false;
      digitalWrite(leds[notaAtual], HIGH);
    }
  }
}

// =====================================
// MOSTRAR CRONOMETRO
// =====================================

void atualizarCronometro() {
  unsigned long agora = millis();

  if (agora - ultimoLCD < 250) {
    return;
  }

  ultimoLCD = agora;

  unsigned long duracao = musicas[musicaSelecionada].duracao;
  unsigned long decorrido = agora - inicioMusica;
  unsigned long restante = 0;

  if (decorrido < duracao) {
    restante = duracao - decorrido;
  }

  unsigned int minutos = restante / 60000UL;
  unsigned int segundos = (restante % 60000UL) / 1000UL;

  char linha1[17];
  char linha2[17];

  snprintf(linha1, sizeof(linha1), "PONTOS: %d", pontuacao);
  snprintf(linha2, sizeof(linha2), "TEMPO: %02u:%02u",
           minutos, segundos);

  escreverLinha(0, linha1);
  escreverLinha(1, linha2);
}

// =====================================
// CONTAGEM REGRESSIVA
// =====================================

void atualizarContagem() {
  unsigned long decorrido = millis() - inicioEstado;

  if (decorrido >= TEMPO_CONTAGEM) {
    iniciarMusica();
    return;
  }

  byte restante = 5 - (decorrido / 1000UL);

  char linha[17];
  snprintf(linha, sizeof(linha), "COMECA EM %d", restante);

  escreverLinha(0, "PREPARE-SE!");
  escreverLinha(1, linha);
}

// =====================================
// VERIFICAR FIM DA MUSICA
// =====================================

bool musicaTerminou() {
  unsigned long decorrido = millis() - inicioMusica;

  // BUSY fica LOW enquanto o DFPlayer toca
  if (digitalRead(DFPLAYER_BUSY) == LOW) {
    musicaFoiIniciada = true;
  }

  // Detecta o fim real da reproducao
  if (musicaFoiIniciada &&
      digitalRead(DFPLAYER_BUSY) == HIGH) {
    return true;
  }

  // Tempo de seguranca baseado na duracao do MP3
  if (decorrido >= musicas[musicaSelecionada].duracao + 1500UL) {
    return true;
  }

  return false;
}

// =====================================
// VERIFICAR RESPOSTA DO JOGADOR
// =====================================

void verificarResposta() {
  // Aceita somente a primeira resposta da rodada
  if (!turnoRespondido) {
    for (byte i = 0; i < 3; i++) {
      if (eventoBotao[i]) {
        turnoRespondido = true;

        if (i == notaAtual) {
          pontuacao += PONTOS_ACERTO;

          // Comeca dois piscas rapidos no LED correto
          feedbackAcertoAtivo = true;
          fasePiscaAcerto = 0;
          ultimoPiscaAcerto = millis();
          digitalWrite(leds[notaAtual], LOW);
        } else {
          pontuacao -= PONTOS_ERRO;
        }

        break;
      }
    }
  }

  // A proxima tecla so aparece quando o tempo completo da rodada acabar
  if (millis() - inicioNota >= tempoResposta) {
    if (!turnoRespondido) {
      pontuacao -= PONTOS_ERRO;
    }
    gerarNota();
  }
}

// =====================================
// FINALIZAR JOGO
// =====================================

void finalizarJogo() {
  player.stop();
  apagarLeds();

  estado = RESULTADO;
  inicioEstado = millis();

  char linha[17];
  snprintf(linha, sizeof(linha), "PONTOS: %d", pontuacao);

  escreverLinha(0, "FIM DE JOGO!");
  escreverLinha(1, linha);
}

// =====================================
// CONFIGURAR DIFICULDADE
// =====================================

void configurarDificuldade() {
  if (dificuldadeSelecionada == 1) {
    tempoResposta = TEMPO_FACIL;
  } else if (dificuldadeSelecionada == 2) {
    tempoResposta = TEMPO_MEDIO;
  } else if (dificuldadeSelecionada == 3) {
    tempoResposta = TEMPO_DIFICIL;
  }
}

// =====================================
// VOLTAR PARA A SELECAO
// =====================================

void voltarParaSelecao() {
  player.stop();
  apagarLeds();

  musicaSelecionada = -1;
  dificuldadeSelecionada = 0;
  pontuacao = 0;

  estado = SELECAO;
  estadoPisca = false;
  ultimoPisca = millis();

  mostrarSelecao();
}

// =====================================
// SETUP
// =====================================

void setup() {
  Serial.begin(9600);

  lcd.init();
  lcd.backlight();

  // Configura botoes
  for (byte i = 0; i < 4; i++) {
    pinMode(pinosBotoes[i], INPUT_PULLUP);
    ultimaLeitura[i] = digitalRead(pinosBotoes[i]);
    estadoEstavel[i] = ultimaLeitura[i];
  }

  // Configura LEDs
  for (byte i = 0; i < 3; i++) {
    pinMode(leds[i], OUTPUT);
  }

  pinMode(DFPLAYER_BUSY, INPUT_PULLUP);
  apagarLeds();

  randomSeed(analogRead(A0));

  // Inicializa DFPlayer
  mp3Serial.begin(9600);

  escreverLinha(0, "INICIANDO AUDIO");
  escreverLinha(1, "AGUARDE...");

  delay(1000);

  playerPronto = player.begin(mp3Serial);

  if (playerPronto) {
    player.volume(22);
    Serial.println(F("DFPLAYER OK"));
    escreverLinha(0, "AUDIO PRONTO");
    escreverLinha(1, "ESCOLHA MUSICA");
  } else {
    Serial.println(F("ERRO NO DFPLAYER"));
    escreverLinha(0, "ERRO NO DFPLAYER");
    escreverLinha(1, "VERIFIQUE CABOS");
  }

  delay(1000);
  mostrarSelecao();
}

// =====================================
// LOOP PRINCIPAL
// =====================================

void loop() {
  atualizarBotoes();

  // SELECAO DE MUSICA
  if (estado == SELECAO) {
    if (eventoBotao[0]) {
      selecionarMusica(1);
    }

    if (eventoBotao[1]) {
      selecionarMusica(2);
    }

    if (eventoBotao[2]) {
      selecionarMusica(3);
    }

    // Botao lateral confirma
    if (eventoBotao[3]) {
      if (musicaSelecionada >= 0) {
        configurarDificuldade();
        iniciarContagem();
      } else {
        escreverLinha(0, "ESCOLHA MUSICA");
        escreverLinha(1, "USE F M OU D");
      }
    }

    atualizarPiscaSelecao();
  }

  // CONTAGEM REGRESSIVA
  else if (estado == CONTAGEM) {
    atualizarContagem();
  }

  // JOGO ATIVO
  else if (estado == JOGANDO) {
    // Quarto botao encerra a partida imediatamente
    if (eventoBotao[3]) {
      finalizarJogo();
      return;
    }

    if (musicaTerminou()) {
      finalizarJogo();
      return;
    }

    atualizarCronometro();
    atualizarFeedbackAcerto();
    verificarResposta();
  }

  // RESULTADO FINAL: apos 5 segundos volta a selecao
  else if (estado == RESULTADO) {
    if (millis() - inicioEstado >= TEMPO_RESULTADO) {
      voltarParaSelecao();
    }
  }
}
# C-DIGODOBAGULHODOELHERO
