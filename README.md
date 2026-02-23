// ===========================================================================================================================================================
//                                                                    LIBRERIAS

//SON LAS HERRAMIENTAS NECESARIAS PARA QUE EL ESP32 PUEDA COMUNICARSE Y CONTROLAR EL HARDWARE

#include <esp_now.h>  //ENVIO DE ORDENES A BAJA LATENCIA Y SIN NECESIDAD DE UN ROUTER
#include <WiFi.h>
#include <Wire.h>
#include <Adafruit_PWMServoDriver.h>

// ===========================================================================================================================================================
//                                                                   CONFIGURACIÓN

Adafruit_PWMServoDriver pwm = Adafruit_PWMServoDriver();   //DECLARACION DEL OBJETO (EL PCA)

#define SERVOMIN 150
#define SERVOMAX 450      //ANCHOS DE PULSO ASIGNADO Y FRECUENCIA ESTANDAR
#define SERVO_FREQ 50

int pulgar = 0;
int indice = 1;
int medio = 2;
int menique = 4;     //DECLARACIONES DE PINES EN EL PCA
int anular = 6;
int codo = 8;
int pulgar2 = 10;
int bajada = 15;

int posCodo = 5;      // posicion actual del codo (pin 8)          //VARIABLES DE ESTADO
int posBajada = 175;  // posicion actual de bajada (pin 15)        //GUARDAMOS DONDE ESTA, PARA CALCULAR A DONDE VA

String mensajeRecibido = "";          //VARIABLES DE CONTROL (LAS BANDERAS)
bool hayNuevoMensaje = false;           //AVISA AL LOOP QUE LLEGO UNA ORDEN
bool esEmocion = false;                   //DIFERENCIA LAS EMOCIONES DEL DELETREO
bool permitirDeletreo = false;              //ACTIVA O DESACTIVA EL DELETREO

// ===========================================================================================================================================================
//                                                RECEPCION Y CLASIFICACION DE LO QUE MANDA EL CEREBRO

void OnDataRecv(const esp_now_recv_info *info, const uint8_t *data, int len) {  //FUNCION LLAMADA POR EL MAESTRO, INTERRUMPE TODO
  char buffer[len + 1];
  memcpy(buffer, data, len);   //RECEPCION DE DATOS Y CLONACION PARA SU MANIPULACION
  buffer[len] = '\0';   //INDICA DONDE TERMINA EL TEXTO
  String mensaje = String(buffer);
  mensaje.trim();    //QUITAR ESPACIOS EN BLANCO
  mensaje.toLowerCase();  //CONVIERTE A MINUSCULAS

    // FILTRO 1
    if (mensaje == "inicio_audio" || mensaje == "fin_audio" || mensaje == "�" || mensaje == "pruebaboca" || 
        mensaje == "pruebacuello" || mensaje == "pruebaojos" || mensaje == "wink" || mensaje == "buscar" || mensaje == "track_on" || mensaje == "track_off") { 
        return; // IGNORA
    }

  // FILTRO 2: PARA CARACTERES BASURA
    if (mensaje.length() == 0 || (unsigned char)mensaje[0] < 32) { //
        return; 
    }

  // CLASIFICADOR DE EMOCION O TEXTO
  if (mensaje == "feliz" || mensaje == "alegria" || mensaje == "bien") {
    esEmocion = true;
    mensajeRecibido = "alegria";

  } else if (mensaje == "enojado" || mensaje == "enfado" || mensaje == "furia" || mensaje == "enojo") {
    esEmocion = true;
    mensajeRecibido = "enojado";

  } else if (mensaje == "miedo" || mensaje == "temor" || mensaje == "miedoso") {
    esEmocion = true;
    mensajeRecibido = "miedo";
    
  } else if (mensaje == "neutro") {
    esEmocion = true;
    mensajeRecibido = "neutro";

  } else if (mensaje == "pensativo" || mensaje == "pensar" || mensaje == "dormido" || mensaje == "dormir" || mensaje == "aburrido" || 
            mensaje == "triste" || mensaje == "tristeza" || mensaje == "sospecha" || mensaje == "juzgar" || mensaje == "scan") {
    esEmocion = true;
    mensajeRecibido = "quieto";

  } else if (mensaje == "sorpresa" || mensaje == "sorprendido") {
    esEmocion = true;
    mensajeRecibido = "sorpresa";

  } else if (mensaje == "mareado" || mensaje == "mareate" || mensaje == "mareo") {
    esEmocion = true;
    mensajeRecibido = "mareado";  

  } else if (mensaje == "eyeroll") {
    esEmocion = true;
    mensajeRecibido = "eyeroll";  

  } else if (mensaje == "messi" || mensaje == "celebrar" || mensaje == "celebracion") {
    esEmocion = true;
    mensajeRecibido = "messi";

  } else if (mensaje == "baila" || mensaje == "baile" || mensaje == "bailar") {
    esEmocion = true;
    mensajeRecibido = "baile";

  } else if (mensaje == "pruebabd" || mensaje == "pruebaBD") {
    esEmocion = true;
    mensajeRecibido = "prueba";

  } else if (mensaje == "pruebabi" || mensaje == "pruebaBI") {
    esEmocion = true;
    mensajeRecibido = "pruebabi";

  } else if (mensaje == "contar" || mensaje == "cuenta") {
    esEmocion = true;
    mensajeRecibido = "contar";

  } else if (mensaje == "aplauso" || mensaje == "aplaude" || mensaje == "aplaudir") {
    esEmocion = true;
    mensajeRecibido = "aplauso";

  } else if (mensaje == "saludo" || mensaje == "saluda" || mensaje == "saludar") {
    esEmocion = true;
    mensajeRecibido = "saludo";

  } else if (mensaje == "deletreo_on") { esEmocion = true; permitirDeletreo = true;
  } else if (mensaje == "deletreo_off") { esEmocion = true; permitirDeletreo = false;
  } else if (mensaje == "1") { esEmocion = true; mensajeRecibido = "1";
  } else if (mensaje == "2") { esEmocion = true; mensajeRecibido = "2";
  } else if (mensaje == "3") { esEmocion = true; mensajeRecibido = "3";
  } else if (mensaje == "4") { esEmocion = true; mensajeRecibido = "4";
  } else if (mensaje == "5") { esEmocion = true; mensajeRecibido = "5";
  } else if (mensaje == "6" || mensaje == "7" || mensaje == "8" || mensaje == "9" || mensaje == "10") { esEmocion = true; mensajeRecibido = "numeros";
  } else if (mensaje == "67") { esEmocion = true; mensajeRecibido = "67";

  } else {
    // SI NO ES NINGUNA DE ARRIBA, ES TEXTO PARA DELETREAR
    esEmocion = false;
    mensajeRecibido = mensaje;
  }

  hayNuevoMensaje = true;
  Serial.print("📩 Recibido: ");
  Serial.println(mensaje);
  Serial.print("¿Es emoción?: ");
  Serial.println(esEmocion ? "SI" : "NO");
}

// ===========================================================================================================================================================
//                                                                         SETUP

void setup() {
  Serial.begin(115200);
  Serial.println("--- BRAZO DERECHO DE BENDER ---");

  pwm.begin();   //ENCENDIDO DEL CONTROLADOR PWM
  pwm.setOscillatorFrequency(27000000);  //RELOJ INTERNO DEL PCA
  pwm.setPWMFreq(SERVO_FREQ);

  delay(500);
  posicionInicial2();

  WiFi.mode(WIFI_STA);    //REQUISITO TECNICO PARA FUNCIONAMIENTO DE ESP-NOW
  WiFi.disconnect();

  if (esp_now_init() != ESP_OK) {
    Serial.println("Error ESP-NOW");
    return;
  }
  esp_now_register_recv_cb(OnDataRecv);     //REGISTRA LA FUNCION DE RECEPCION
}

// ==========================================================================================================================================================
//                                                                          LOOP

void loop() {
  if (hayNuevoMensaje) {
    hayNuevoMensaje = false;

    // OPCION A: ES UNA EMOCION (reproducirla)
    if (esEmocion) {
      Serial.println(">>> Modo Emoción: " + mensajeRecibido);

      if (mensajeRecibido == "alegria") alegria();
      else if (mensajeRecibido == "enojado") enojo();
      else if (mensajeRecibido == "miedo") miedo();
      else if (mensajeRecibido == "quieto") quieto();
      else if (mensajeRecibido == "messi") messi();
      else if (mensajeRecibido == "neutro") posicionInicial();
      else if (mensajeRecibido == "sorpresa") sorpresa();
      else if (mensajeRecibido == "eyeroll") eyeroll();
      else if (mensajeRecibido == "baile") baile();
      else if (mensajeRecibido == "prueba") pruebaBD();
      else if (mensajeRecibido == "contar") contar();
      else if (mensajeRecibido == "mareado") mareado();
      else if (mensajeRecibido == "aplauso") aplauso();
      else if (mensajeRecibido == "saludo") saludo();
      else if (mensajeRecibido == "1") n1();
      else if (mensajeRecibido == "2") n2();
      else if (mensajeRecibido == "3") n3();
      else if (mensajeRecibido == "4") n4();
      else if (mensajeRecibido == "5") n5();
      else if (mensajeRecibido == "numeros") n678910();
      else if (mensajeRecibido == "67") sixseven();
    }

    // OPCION B: ES TEXTO (Deletrear)
    else {
      if (permitirDeletreo) {

  Serial.print(">>> Deletreando (Letras impares - posiciones 1, 3, 5...): ");
  Serial.println(mensajeRecibido);

  int posicion = 0;  // Contador de posición absoluta

  for (int i = 0; i < mensajeRecibido.length(); i++) {  //RECORRE EL MENSAJE LETRA POR LETRA
    
    if (hayNuevoMensaje) {
      Serial.println("INTERRUPCION");
      posicionInicial();  
      break; }

    char letraActual = mensajeRecibido.charAt(i);  //POSICION ESPECIFICA DEL CARACTER

    // DETECTOR DE ESPACIOS (para las palabras separadas)
    if (letraActual == ' ') {
      Serial.println("(Espacio - Silencio)");
      posicionInicial();
      delay(2000);
      posicion++;
      continue;
    }

    // ESPERAR TURNO: si es posición par, la hace brazo izquierdo
    if (posicion % 2 != 0) {
      Serial.print("(Esperando turno del brazo izquierdo en posición ");
      Serial.print(posicion + 1);
      Serial.println(")");
      posicionInicial(); 
      delay(5000);  // espera mientras brazo izquierdo muestra su letra
      posicion++;
      continue;
    }

    // MI TURNO: posicion impar, letra para brazo derecho
    Serial.print("Letra posición ");
    Serial.print(posicion + 1);
    Serial.print(": ");
    Serial.println(letraActual);

    ejecutarGesto(letraActual);
    delay(4000);  // mantiene la letra visible 4 segundos

    posicion++;
  }
  posicionInicial();
  Serial.println(">>> Fin Texto.");
      }
    }
  }
}

// ==========================================================================================================================================================
//                                                               FUNCION DE MAPEO DEL SERVO

void moverServo(int pin, int angulo) {    //TRADUCTOR DE ANGULOS A PULSOS

  if (angulo < 0) angulo = 0;
  if (angulo > 180) angulo = 180;

// CALCULO DE PULSOS
  int pulso = map(angulo, 0, 180, SERVOMIN, SERVOMAX);
  pwm.setPWM(pin, 0, pulso);
}


// ===========================================================================================================================================================
//                                                                   FUNCIONES DE GESTOS

void posicionInicial() {
  moverServo(pulgar, 175);
  moverServo(indice, 5);
  moverServo(medio, 5);
  moverServo(menique, 175);
  moverServo(anular, 5);
  moverServo(pulgar2, 0);
  moverCodoYBajadaSuave(5, 175, 20);
}

void posicionInicial2(){
  moverServo(pulgar, 175);
  moverServo(indice, 5);
  moverServo(medio, 5);
  moverServo(menique, 175);
  moverServo(anular, 5);
  moverServo(pulgar2, 0);
  moverServo(codo, 5);
  moverServo(bajada, 175);
}

void moverCodoYBajadaSuave(int anguloFinalCodo, int anguloFinalBajada, int velocidad) {  //DIVISION DE AMBAS TRAYECTORIAS EN RECORRIDOS LENTOS 
  int anguloActualCodo = posCodo;
  int anguloActualBajada = posBajada;
  
  int pasosCodo = abs(anguloFinalCodo - anguloActualCodo);        // VALOR ABSOLUTO
  int pasosBajada = abs(anguloFinalBajada - anguloActualBajada);
  int maxPasos = max(pasosCodo, pasosBajada);                     //VALOR MAXIMO DE LOS PASOS
  
  if (maxPasos == 0) {
    return;
  }
  
  for (int i = 0; i <= maxPasos; i++) {
    int anguloCodo = anguloActualCodo + ((anguloFinalCodo - anguloActualCodo) * i / maxPasos);
    moverServo(codo, anguloCodo);
    
    int anguloBajada = anguloActualBajada + ((anguloFinalBajada - anguloActualBajada) * i / maxPasos);
    moverServo(bajada, anguloBajada);
    
    delay(velocidad);
  }
  posCodo = anguloFinalCodo;
  posBajada = anguloFinalBajada;
}

// PRUEBA BRAZO DERECHO
void pruebaBD() {
  posicionInicial(); delay(100);
  moverServo(pulgar2, 140); delay(500);
  moverServo(pulgar2, 0); delay(500);
  moverServo(pulgar, 5); delay(500);
  moverServo(pulgar, 175); delay(500);
  moverServo(indice, 175); delay(500);
  moverServo(indice, 5); delay(500);
  moverServo(medio, 175); delay(500);
  moverServo(medio, 5); delay(500);
  moverServo(anular, 175); delay(500);
  moverServo(anular, 5); delay(500);
  moverServo(menique, 5); delay(500);
  moverServo(menique, 175); delay(500);
  moverCodoYBajadaSuave(175, 175, 10); delay(500);
  moverCodoYBajadaSuave(5, 175, 10); delay(500);
  moverCodoYBajadaSuave(5, 90, 25); delay(500);
  moverCodoYBajadaSuave(5, 175, 25);
}

void pruebabi() {
  posicionInicial(); delay(100);
}

// -------- REACCIONES --------

// MESSI
void messi() {
  posicionInicial();
  delay(100);
  moverServo(pulgar, 5);
  moverServo(indice, 5);
  moverServo(medio, 175);
  moverServo(menique, 5);
  moverServo(anular, 175);
  moverServo(pulgar2, 90);
}

// ALEGRIA
void alegria() {
  posicionInicial();
  delay(100);
  moverCodoYBajadaSuave(90, 90, 25);
  delay(200);
  moverServo(pulgar, 175);  
  moverServo(indice, 175);  
  moverServo(medio, 175);
  moverServo(anular, 175);
  moverServo(menique, 5);
}

// ENOJO
void enojo() {
  posicionInicial();
  delay(100);
  moverCodoYBajadaSuave(175, 175, 5);
  moverServo(pulgar, 5);  
  moverServo(indice, 175);
  moverServo(medio, 175);
  moverServo(anular, 175);
  moverServo(menique, 5);
  moverServo(pulgar2, 70);
}

// MIEDO:
void miedo() {
  posicionInicial();
  delay(100);
  moverCodoYBajadaSuave(5, 90, 30);
  moverServo(pulgar, 90);  
  moverServo(indice, 90);
  moverServo(medio, 90);
  moverServo(anular, 90);
  moverServo(menique, 90);
  delay(100);
  for(int rep=0; rep<500; rep++){
    if (hayNuevoMensaje) {
      Serial.println("INTERRUPCION");
      posicionInicial();  
      return; }
    moverServo(codo, 20);
    delay(100);
    moverServo(codo, 5);
    delay(100); }
}

//BRAZO QUIETO (DORMIDO, ABURRIDO, PENSATIVO, TRISTE, SOSPECHA)
void quieto() {
  posicionInicial();
  delay(100);
  moverCodoYBajadaSuave(5, 90, 30);
  moverServo(pulgar, 70);  
  moverServo(indice, 90);
  moverServo(medio, 90);
  moverServo(anular, 80);
  moverServo(menique, 130);
}

void sorpresa() {
  posicionInicial();
  delay(100);
  moverCodoYBajadaSuave(5, 140, 20);
  moverCodoYBajadaSuave(5, 175, 10);
}

void eyeroll() {
  gestoA();
  moverCodoYBajadaSuave(5, 90, 15);
}

void baile() {
  gestoD();
  moverCodoYBajadaSuave(90, 175, 10);
    for(int rep=0; rep<200; rep++){
      if (hayNuevoMensaje) {
      Serial.println("INTERRUPCION");
      posicionInicial();  
      return; }
      moverCodoYBajadaSuave(90, 90, 8);
      moverCodoYBajadaSuave(90, 140, 8);
    }
}

void contar() {
  gestoE();
  moverServo(indice, 5); delay(500);
  moverServo(medio, 5); delay(500);
  moverServo(anular, 5); delay(500);
  moverServo(menique, 175); delay(500);
  moverServo(pulgar, 175);  
  moverServo(pulgar2, 5);  
}

void mareado() {
  posicionInicial();
  delay(100);
  moverServo(pulgar, 100);  
  moverServo(indice, 80);
  moverServo(medio, 80);
  moverServo(anular, 70);
  moverServo(menique, 100);
    for(int rep=0; rep<200; rep++){
      if (hayNuevoMensaje) {
      Serial.println("INTERRUPCION");
      posicionInicial();  
      return; }
      moverCodoYBajadaSuave(70, 90, 25);
      moverCodoYBajadaSuave(10, 105, 25);
    }
}

void saludo() {
  posicionInicial();
  delay(2000);
  moverServo(pulgar, 110);  
  moverServo(indice, 70);
  moverServo(medio, 70);
  moverServo(anular, 60);
  moverServo(menique, 110);
  delay(100);
  for(int rep=0; rep<100; rep++){
    if (hayNuevoMensaje) {
      Serial.println("INTERRUPCION");
      posicionInicial();
      return; }
    moverCodoYBajadaSuave(20, 175, 15);
    moverCodoYBajadaSuave(5, 175, 15);}
}

void aplauso() {
  posicionInicial();
  delay(100);
  moverServo(codo, 20);
  for(int rep=0; rep<500; rep++){
    if (hayNuevoMensaje) {
      Serial.println("INTERRUPCION");
      posicionInicial();  
      return; }
    moverServo(codo, 40);
    delay(100);
    moverServo(codo, 20);
    delay(100); }
}

void sixseven() {
  posicionInicial();
  delay(100);
  moverServo(pulgar, 100);  
  moverServo(indice, 80);
  moverServo(medio, 80);
  moverServo(anular, 70);
  moverServo(menique, 100);
  moverCodoYBajadaSuave(180, 175, 10);
    for(int rep=0; rep<200; rep++){
      if (hayNuevoMensaje) {
      Serial.println("INTERRUPCION");
      posicionInicial();  
      return; }
      moverCodoYBajadaSuave(180, 90, 8);
      moverCodoYBajadaSuave(180, 140, 8);
    }
}

// -------- NUMEROS --------

void n1() {
  posicionInicial();
  delay(100);
  moverServo(pulgar, 0);
  moverServo(indice, 0);
  moverServo(medio, 180);
  moverServo(anular, 180);
  moverServo(menique, 0);
}

void n2() {
  posicionInicial();
  delay(100);
  moverServo(pulgar, 0);
  moverServo(indice, 0);
  moverServo(medio, 0);
  moverServo(anular, 180);
  moverServo(menique, 0);
}

void n3() {
  posicionInicial();
  delay(100);
  moverServo(pulgar, 0);
  moverServo(indice, 0);
  moverServo(medio, 0);
  moverServo(anular, 0);
  moverServo(menique, 0);
}

void n4() {
  posicionInicial();
  delay(100);
  moverServo(pulgar, 0);
  moverServo(indice, 0);
  moverServo(medio, 0);
  moverServo(anular, 0);
  moverServo(menique, 180);
}

void n5() {
  posicionInicial();
  delay(100);
  moverServo(pulgar, 180);
  moverServo(indice, 0);
  moverServo(medio, 0);
  moverServo(anular, 0);
  moverServo(menique, 180);
}

void n678910() {
  posicionInicial();
  delay(100);
  moverServo(pulgar, 180);
  moverServo(indice, 0);
  moverServo(medio, 0);
  moverServo(anular, 0);
  moverServo(menique, 180);
}

// -------- ALFABETO --------

void gestoA() {
  posicionInicial();
  delay(100);
  moverServo(pulgar, 0);
  moverServo(indice, 180);
  moverServo(medio, 180);
  moverServo(menique, 0);
  moverServo(anular, 180);
  moverServo(pulgar2, 0);
}

void gestoB() {
  posicionInicial();
  delay(100);
  moverServo(pulgar, 5);
  moverServo(indice, 5);
  moverServo(medio, 5);
  moverServo(menique, 175);
  moverServo(anular, 5);
  moverServo(pulgar2, 70);
  moverCodoYBajadaSuave(70, 175, 10);
}

void gestoC() {
  posicionInicial();
  delay(100);
  moverServo(pulgar, 90);
  moverServo(indice, 100);
  moverServo(medio, 120);
  moverServo(menique, 85);
  moverServo(anular, 105);
  moverServo(pulgar2, 70);
  moverCodoYBajadaSuave(70, 175, 10);
}

void gestoD() {
  posicionInicial();
  delay(100);
  moverServo(pulgar, 30);
  moverServo(indice, 5);
  moverServo(medio, 175);
  moverServo(menique, 5);
  moverServo(anular, 175);
  moverServo(pulgar2, 80);
  moverCodoYBajadaSuave(70, 175, 10);
}

void gestoE() {
  posicionInicial();
  delay(100);
  moverServo(pulgar, 5);
  moverServo(indice, 175);
  moverServo(medio, 175);
  moverServo(menique, 5);
  moverServo(anular, 175);
  moverServo(pulgar2, 150);
}

void gestoF() {
  posicionInicial();
  delay(100);
  moverServo(pulgar, 5);
  moverServo(indice, 175);
  moverServo(medio, 5);
  moverServo(menique, 175);
  moverServo(anular, 5);
  moverServo(pulgar2, 20);
  moverCodoYBajadaSuave(70, 175, 10);
}

void gestoG() {
  posicionInicial();
  delay(100);
  moverServo(menique, 5);
  moverServo(anular, 175);
  moverServo(medio, 175);
  moverServo(pulgar2, 70);
  moverServo(indice, 35);
  moverServo(pulgar, 5);
  moverCodoYBajadaSuave(5, 125, 10);
}

void gestoH() {
  posicionInicial();
  delay(100);
  moverServo(menique, 5);
  moverServo(anular, 175);
  moverServo(pulgar2, 5);
  moverServo(pulgar, 175);
  moverServo(indice, 5);
  moverServo(medio, 5);
  moverCodoYBajadaSuave(70, 135, 10);
}

void gestoI() {
  posicionInicial();
  delay(100);
  moverServo(indice, 175);
  moverServo(medio, 175);
  moverServo(menique, 175);
  moverServo(anular, 175);
  moverServo(pulgar, 5);
  moverServo(pulgar2, 70);
}

void gestoJ() {
  posicionInicial();
  delay(100);
  moverServo(pulgar, 5);
  moverServo(indice, 175);
  moverServo(medio, 175);
  moverServo(menique, 175);
  moverServo(anular, 175);
  moverServo(pulgar2, 80);
  moverCodoYBajadaSuave(60, 155, 10);

}

void gestoK() {
  posicionInicial();
  delay(100);
  moverServo(pulgar, 70);
  moverServo(indice, 5);
  moverServo(medio, 5);
  moverServo(menique, 5);
  moverServo(anular, 175);
  moverServo(pulgar2, 50);
}

void gestoL() {
  posicionInicial();
  delay(100);
  moverServo(pulgar, 160);
  moverServo(indice, 5);
  moverServo(medio, 175);
  moverServo(menique, 5);
  moverServo(anular, 175);
}

void gestoM() {
  posicionInicial();
  delay(100);
  moverServo(menique, 5);
  delay(100);
  moverServo(pulgar2, 140);
  delay(100);
  moverServo(pulgar, 5);
  moverServo(indice, 175);
  moverServo(medio, 175);
  moverServo(anular, 175);
}

void gestoN() {
  posicionInicial();
  delay(100);
  moverServo(menique, 5);
  moverServo(anular, 175);
  delay(100);
  moverServo(pulgar2, 110);
  delay(100);
  moverServo(pulgar, 5);
  moverServo(indice, 175);
  moverServo(medio, 175);
}

void gesto_n() {
  posicionInicial();
  delay(100);
  moverServo(menique, 5);
  moverServo(anular, 175);
  delay(100);
  moverServo(pulgar2, 110);
  delay(100);
  moverServo(pulgar, 5);
  moverServo(indice, 175);
  moverServo(medio, 175);
  for(int rep=0; rep<2; rep++){
    moverServo(codo, 20);
    delay(500);
    moverServo(codo, 5);
    delay(500); }
}

void gestoO() {
  posicionInicial();
  delay(100);
  moverServo(pulgar, 50);
  moverServo(indice, 120);
  moverServo(medio, 150);
  moverServo(menique, 50);
  moverServo(anular, 140);
  moverServo(pulgar2, 45);
  moverCodoYBajadaSuave(70, 175, 10);
}

void gestoP() {
  posicionInicial();
  delay(100);
  moverServo(menique, 40);
  moverServo(anular, 130);
  moverServo(pulgar, 120);
  moverServo(indice, 5);
  moverServo(medio, 90);
  moverServo(pulgar2, 70);
  moverCodoYBajadaSuave(70, 135, 10);
}

void gestoQ() {
  posicionInicial();
  delay(100);
  moverServo(menique, 5);
  moverServo(anular, 130);
  moverServo(pulgar, 130);
  moverServo(indice, 50);
  moverServo(medio, 175);
  moverServo(pulgar2, 70);
  moverCodoYBajadaSuave(70, 145, 10);
}

void gestoR() {
  posicionInicial();
  delay(100);
  moverServo(menique, 5);
  moverServo(anular, 175);
  delay(100);
  moverServo(pulgar2, 100);
  delay(100);
  moverServo(pulgar, 5);
  moverServo(indice, 50);
  moverServo(medio, 5);
}

void gestoS() {
  posicionInicial();
  delay(100);
  moverServo(menique, 5);
  moverServo(anular, 175);
  moverServo(pulgar, 5);
  moverServo(indice, 175);
  moverServo(medio, 175);
  moverServo(pulgar2, 90);
}

void gestoT() {
  posicionInicial();
  delay(100);
  moverServo(menique, 5);
  moverServo(anular, 175);
  moverServo(medio, 175);
  moverServo(pulgar2, 50);
  moverServo(pulgar, 5);
  moverServo(indice, 100);
}

void gestoU() {
  posicionInicial();
  delay(100);
  moverServo(menique, 5);
  moverServo(anular, 175);
  delay(100);
  moverServo(pulgar2, 100);
  delay(100);
  moverServo(pulgar, 30);
  moverServo(medio, 5);
  moverServo(indice, 5);
}

void gestoV() {
  posicionInicial();
  delay(100);
  moverServo(menique, 5);
  moverServo(anular, 175);
  delay(100);
  moverServo(pulgar2, 100);
  delay(100);
  moverServo(pulgar, 30);
  moverServo(medio, 10);
  moverServo(indice, 10);
}

void gestoW() {
  posicionInicial();
  delay(100);
  moverServo(menique, 5);
  delay(100);
  moverServo(pulgar2, 140);
  delay(100);
  moverServo(pulgar, 30);
  moverServo(anular, 5);
  moverServo(medio, 5);
  moverServo(indice, 5);
}

void gestoX() {
  posicionInicial();
  delay(100);
  moverServo(menique, 5);
  moverServo(anular, 175);
  moverServo(medio, 175);
  delay(50);
  moverServo(pulgar2, 70);
  delay(50);
  moverServo(pulgar, 10);
  moverServo(indice, 100);
}

void gestoY() {
  posicionInicial();
  delay(100);
  moverServo(menique, 175);
  moverServo(anular, 175);
  moverServo(medio, 175);
  moverServo(indice, 175);
  moverServo(pulgar, 130);
}

void gestoZ() {
  posicionInicial();
  delay(100);
  moverServo(menique, 5);
  moverServo(indice, 0);
  moverServo(medio, 175);
  moverServo(anular, 175);
  moverServo(pulgar, 20);
  delay(50);
  moverServo(pulgar2, 70);
  delay(500);
    moverServo(codo, 25);
    delay(500);
    moverServo(codo, 5);
    delay(500);
    moverServo(codo, 25);
}

// ===========================================================================================================================================================
//                                                                    CASOS POR LETRA

void ejecutarGesto(char letra) {
  switch (letra) {

    case 'a': gestoA(); break;
    case 'b': gestoB(); break;
    case 'c': gestoC(); break;
    case 'd': gestoD(); break;
    case 'e': gestoE(); break;
    case 'f': gestoF(); break;
    case 'g': gestoG(); break;
    case 'h': gestoH(); break;
    case 'i': gestoI(); break;
    case 'j': gestoJ(); break;
    case 'k': gestoK(); break;
    case 'l': gestoL(); break;
    case 'm': gestoM(); break;
    case 'n': gestoN(); break;
    case 'ñ': gesto_n(); break;
    case 'o': gestoO(); break;
    case 'p': gestoP(); break;
    case 'q': gestoQ(); break;
    case 'r': gestoR(); break;
    case 's': gestoS(); break;
    case 't': gestoT(); break;
    case 'u': gestoU(); break;
    case 'v': gestoV(); break;
    case 'w': gestoW(); break;
    case 'x': gestoX(); break;
    case 'y': gestoY(); break;
    case 'z': gestoZ(); break;
    default: posicionInicial(); break;
  }
}
