#include "main.h"
#include "stm32c0xx_ll_bus.h"
#include "stm32c0xx_ll_rcc.h"
#include "stm32c0xx_ll_system.h"
#include "stm32c0xx_ll_utils.h"
#include "stm32c0xx_ll_gpio.h"

// Definizioni dei Pin per comodità
#define LCD_CTRL_PORT GPIOA
#define RS_PIN        LL_GPIO_PIN_0
#define EN_PIN        LL_GPIO_PIN_1

#define LCD_DATA_PORT GPIOB
#define LCD_DATA_PINS (LL_GPIO_PIN_0 | LL_GPIO_PIN_1 | LL_GPIO_PIN_2 | LL_GPIO_PIN_3 | \
                       LL_GPIO_PIN_4 | LL_GPIO_PIN_5 | LL_GPIO_PIN_6 | LL_GPIO_PIN_7)

/* --- FUNZIONI DI SUPPORTO LCD --- */

// Funzione per generare l'impulso sul pin Enable
void LCD_Pulse_EN(void) {
    LL_GPIO_SetOutputPin(LCD_CTRL_PORT, EN_PIN);
    LL_mDelay(1);
    LL_GPIO_ResetOutputPin(LCD_CTRL_PORT, EN_PIN);
    LL_mDelay(1);
}

// Invia un intero byte (8 bit) sui pin PB0-PB7
void LCD_Send_Byte(uint8_t data) {
    // Leggiamo lo stato attuale della porta B, azzeriamo solo i primi 8 bit (tramite la maschera 0xFF00)
    // e poi ci "incolliamo" sopra il nostro byte (data). In questo modo non disturbiamo eventuali
    // altri pin collegati da PB8 in su!
    uint32_t current_port = LL_GPIO_ReadOutputPort(LCD_DATA_PORT);
    LL_GPIO_WriteOutputPort(LCD_DATA_PORT, (current_port & 0xFF00) | data);

    // Diamo il "colpo" di Enable per dire all'LCD di leggere i pin
    LCD_Pulse_EN();
}

// Invia un comando all'LCD (RS = 0)
void LCD_Send_Cmd(uint8_t cmd) {
    LL_GPIO_ResetOutputPin(LCD_CTRL_PORT, RS_PIN); // RS a 0 -> Comando
    LCD_Send_Byte(cmd);                            // Invia gli 8 bit
    LL_mDelay(2);                                  // Attendi l'esecuzione
}

// Invia un carattere all'LCD (RS = 1)
void LCD_Send_Data(uint8_t data) {
    LL_GPIO_SetOutputPin(LCD_CTRL_PORT, RS_PIN);   // RS a 1 -> Dato (carattere)
    LCD_Send_Byte(data);                           // Invia gli 8 bit
    LL_mDelay(2);
}

// Inizializza l'LCD in modalità 8-bit
void LCD_Init(void) {
    LL_mDelay(50); // Attendi l'accensione del display

    LL_GPIO_ResetOutputPin(LCD_CTRL_PORT, RS_PIN);

    // Sequenza di inizializzazione HD44780 per gli 8-bit
    LCD_Send_Cmd(0x38); // Function Set: 8 bit, 2 righe, font 5x8
    LL_mDelay(5);
    LCD_Send_Cmd(0x38);
    LL_mDelay(1);
    LCD_Send_Cmd(0x38);

    // Configurazione finale
    LCD_Send_Cmd(0x0C); // Display ON, Cursore OFF, Blink OFF
    LCD_Send_Cmd(0x06); // Entry mode: Auto-incremento del cursore
    LCD_Send_Cmd(0x01); // Pulisci il display (Clear Display)
    LL_mDelay(5);       // Il Clear impiega un po' più di tempo
}

// Stampa una stringa
void LCD_Print(char *str) {
    while (*str) {
        LCD_Send_Data((uint8_t)(*str));
        str++;
    }
}

/* --- FUNZIONE MAIN --- */
int main(void) {
    // 1. Inizializza il Clock di sistema e la funzione delay di LL
    LL_Init1msTick(SystemCoreClock);

    // 2. Abilita il Clock per le porte GPIOA (Controllo) e GPIOB (Dati)
    LL_IOP_GRP1_EnableClock(LL_IOP_GRP1_PERIPH_GPIOA);
    LL_IOP_GRP1_EnableClock(LL_IOP_GRP1_PERIPH_GPIOB);

    // 3A. Configura i pin di CONTROLLO (PA0, PA1) come Output
    LL_GPIO_InitTypeDef GPIO_InitStruct = {0};
    GPIO_InitStruct.Pin = RS_PIN | EN_PIN;
    GPIO_InitStruct.Mode = LL_GPIO_MODE_OUTPUT;
    GPIO_InitStruct.Speed = LL_GPIO_SPEED_FREQ_LOW;
    GPIO_InitStruct.OutputType = LL_GPIO_OUTPUT_PUSHPULL;
    GPIO_InitStruct.Pull = LL_GPIO_PULL_NO;
    LL_GPIO_Init(LCD_CTRL_PORT, &GPIO_InitStruct);

    // 3B. Configura i pin DATI (PB0-PB7) come Output
    GPIO_InitStruct.Pin = LCD_DATA_PINS;
    LL_GPIO_Init(LCD_DATA_PORT, &GPIO_InitStruct);

    // Assicurati che partano a livello basso
    LL_GPIO_ResetOutputPin(LCD_CTRL_PORT, RS_PIN | EN_PIN);
    LL_GPIO_ResetOutputPin(LCD_DATA_PORT, LCD_DATA_PINS);

    // 4. Inizializza l'LCD
    LCD_Init();

    // 5. Scrivi il messaggio
    LCD_Print("Oliviero Mollo");

    // Ciclo infinito vuoto
    while (1) {
    }
}
