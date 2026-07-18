 Dado Electrónico con Arduino

Descripción

Este proyecto consiste en un dado electrónico desarrollado en Tinkercad utilizando un Arduino Uno.

El sistema utiliza siete LEDs distribuidos con la forma de un dado tradicional y un pulsador para generar un número aleatorio entre 1 y 6. Cuando el usuario presiona el botón, los LEDs cambian rápidamente simulando el lanzamiento del dado. Al finalizar la animación, el número obtenido parpadea tres veces.

Componentes

- Arduino Uno R3
- Protoboard
- 7 LEDs
- 7 resistencias de 220 Ω
- Pulsador
- Cables jumper

 Funcionamiento

1. El usuario presiona el pulsador.
2. El Arduino genera varios números aleatorios para simular el lanzamiento.
3. La velocidad disminuye gradualmente hasta detenerse.
4. Se muestra un número aleatorio entre 1 y 6 mediante los LEDs.
5. El resultado final parpadea tres veces.

 Distribución de LEDs

Los siete LEDs representan las posiciones de un dado tradicional.

Archivo INO
int ledPins[7] = {2,3,4,5,6,7,8};

int patrones[7][7] = {
  {0,0,0,0,0,0,1}, //1
  {0,0,1,1,0,0,0}, //2
  {0,0,1,1,0,0,1}, //3
  {1,0,1,1,0,1,0}, //4
  {1,0,1,1,0,1,1}, //5
  {1,1,1,1,1,1,0}, //6
  {0,0,0,0,0,0,0}  //Blanco
};

const int switchPin = 9;
const int blank = 6;

void setup() {

  for(int i = 0; i < 7; i++) {
    pinMode(ledPins[i], OUTPUT);
    digitalWrite(ledPins[i], LOW);
  }

  pinMode(switchPin, INPUT_PULLUP);

  randomSeed(analogRead(A0));
}

void loop() {

  if(digitalRead(switchPin) == LOW) {
    rollTheDice();

    while(digitalRead(switchPin) == LOW) {
      delay(10);
    }
  }
}

void rollTheDice() {

  int result = 0;
  int lengthOfRoll = random(15, 25);

  for(int i = 0; i < lengthOfRoll; i++) {

    result = random(0, 6);

    show(result);

    delay(50 + i * 10);
  }

  for(int j = 0; j < 3; j++) {

    show(blank);
    delay(200);

    show(result);
    delay(200);
  }
}

void show(int result) {

  for(int i = 0; i < 7; i++) {

    digitalWrite(ledPins[i], patrones[result][i]);
  }
}
<img width="1012" height="730" alt="image" src="https://github.com/user-attachments/assets/f82f3f3a-c2ba-4c55-aab8-e1c4577e0afb" />
