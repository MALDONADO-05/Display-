#define F_CPU 16000000UL
#include <avr/io.h>
#include <util/delay.h>


// (ánodo común) 
const uint8_t SEGMENTOS[10] = { //variable que almacena los numeros en binario
    0b10000000, // 0
    0b11110010, // 1
    0b01001000, // 2
    0b01100000, // 3
    0b00110010, // 4
    0b00100100, // 5
    0b00000100, // 6
    0b11110000, // 7
    0b00000000, // 8
    0b00100000, // 9
};




void showNumber(uint8_t num) { // FUNCIÓN PARA MOSTRAR UN NÚMERO EN EL DISPLAY
    PORTD = SEGMENTOS[num];  // Enviar patrón de segmentos al puerto D
}

int main(void){
 
    // CONFIGURACIÓN DE PINES
    
    DDRD = 0b11111110;  // D7-D1 como salidas (display), D0 como entrada (pulsador)
    PORTD = 0b00000001; // Activar pull-up interno en D0
    
    uint8_t contador = 0;        // Contador de 0 a 9
    uint8_t estadoAnterior = 1;  // Estado previo del pulsador (sin presionar)
    
    showNumber(0);  // Mostrar 0 inicial en el display
    
    while(1){
        uint8_t estadoActual = (PIND & 0b00000001);  // Leer solo el bit D0
        
       
       
      
        // Detectar transición de 1 a 0 (pulsador presionado)
        if(estadoAnterior && !estadoActual){
            contador++;  // Incrementar contador
            
            // Reiniciar contador después del 9
            if(contador == 10){
                contador = 0;
            }
            
            showNumber(contador);  // Actualizar display
        }
        
        estadoAnterior = estadoActual;  // Guardar estado actual para próxima iteración
        _delay_ms(50); 
    }
    
    return 0;
}