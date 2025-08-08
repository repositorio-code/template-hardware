# Firmware e Software Embarcado

> 💾 **Desenvolvimento de firmware para microcontroladores e sistemas embarcados**

## 📋 Visão Geral

O diretório de firmware contém todo o software que executa diretamente no hardware, desde código bare-metal simples até sistemas operacionais embarcados complexos. Este é onde o hardware ganha vida através do software, criando sistemas inteligentes e responsivos.

## 🏗️ Estrutura Recomendada

```
firmware/
├── 📁 embedded-c/             # Firmware em C/C++
│   ├── 📁 bare-metal/         # Programação bare-metal
│   ├── 📁 hal/                # Hardware Abstraction Layer
│   ├── 📁 drivers/            # Device drivers
│   ├── 📁 middleware/         # Camada de middleware
│   ├── 📁 applications/       # Código da aplicação
│   ├── 📁 bootloader/         # Bootloaders
│   └── 📁 utilities/          # Utilitários e helpers
├── 📁 arduino/                # Projetos Arduino
│   ├── 📁 sketches/           # Sketches Arduino
│   ├── 📁 libraries/          # Bibliotecas customizadas
│   ├── 📁 examples/           # Exemplos educacionais
│   ├── 📁 shields/            # Código para shields
│   └── 📁 projects/           # Projetos completos
├── 📁 micropython/            # MicroPython
│   ├── 📁 scripts/            # Scripts Python
│   ├── 📁 modules/            # Módulos personalizados
│   ├── 📁 drivers/            # Drivers em Python
│   ├── 📁 examples/           # Exemplos de uso
│   └── 📁 projects/           # Projetos completos
├── 📁 rtos/                   # Real-Time Operating Systems
│   ├── 📁 freertos/           # FreeRTOS projects
│   ├── 📁 zephyr/             # Zephyr RTOS
│   ├── 📁 mbed/               # Mbed OS
│   ├── 📁 riot/               # RIOT OS
│   └── 📁 custom/             # RTOS customizado
├── 📁 protocols/              # Protocolos de comunicação
│   ├── 📁 uart/               # UART/Serial
│   ├── 📁 i2c/                # I2C
│   ├── 📁 spi/                # SPI
│   ├── 📁 can/                # CAN Bus
│   ├── 📁 ethernet/           # Ethernet
│   ├── 📁 wifi/               # WiFi
│   ├── 📁 bluetooth/          # Bluetooth/BLE
│   └── 📁 lora/               # LoRa/LoRaWAN
├── 📁 sensors/                # Drivers de sensores
│   ├── 📁 temperature/        # Sensores de temperatura
│   ├── 📁 pressure/           # Sensores de pressão
│   ├── 📁 accelerometer/      # Acelerômetros
│   ├── 📁 gyroscope/          # Giroskópios
│   ├── 📁 magnetometer/       # Magnetômetros
│   ├── 📁 proximity/          # Sensores de proximidade
│   └── 📁 environmental/      # Sensores ambientais
├── 📁 actuators/              # Drivers de atuadores
│   ├── 📁 motors/             # Motores (DC, servo, stepper)
│   ├── 📁 displays/           # Displays (LCD, OLED, E-ink)
│   ├── 📁 leds/               # LEDs e lighting
│   ├── 📁 speakers/           # Audio/speakers
│   └── 📁 valves/             # Válvulas e solenoides
├── 📁 testing/                # Testes de firmware
│   ├── 📁 unit-tests/         # Testes unitários
│   ├── 📁 integration/        # Testes de integração
│   ├── 📁 mocks/              # Mocks e stubs
│   ├── 📁 simulators/         # Simuladores
│   └── 📁 benchmarks/         # Benchmarks de performance
├── 📁 tools/                  # Ferramentas de desenvolvimento
│   ├── 📁 build-scripts/      # Scripts de build
│   ├── 📁 flash-tools/        # Ferramentas de flash
│   ├── 📁 debug/              # Ferramentas de debug
│   ├── 📁 analyzers/          # Analisadores de código
│   └── 📁 generators/         # Geradores de código
├── 📁 config/                 # Configurações
│   ├── 📁 linker-scripts/     # Scripts de linker
│   ├── 📁 startup/            # Código de startup
│   ├── 📁 memory-maps/        # Mapas de memória
│   └── 📁 pin-configs/        # Configurações de pinos
├── 📄 README.md               # Este arquivo
├── 📄 CODING-STANDARDS.md     # Padrões de codificação
└── 📄 PORTING-GUIDE.md        # Guia de portabilidade
```

## 💻 Programação Bare-Metal

### **1. Estrutura Básica de Firmware** 🏗️

**Arquitetura Típica:**
```c
// main.c - Estrutura básica
#include "system.h"
#include "drivers.h"
#include "application.h"

int main(void)
{
    // Inicialização do sistema
    system_init();
    
    // Inicialização dos periféricos
    peripherals_init();
    
    // Inicialização da aplicação
    application_init();
    
    // Loop principal
    while(1)
    {
        // Processamento da aplicação
        application_run();
        
        // Gerenciamento de energia
        power_management();
    }
    
    return 0;
}
```

**System Initialization:**
```c
// system.c
#include "stm32f4xx.h"

void system_init(void)
{
    // Configuração do clock
    SystemClock_Config();
    
    // Configuração da memória
    Memory_Config();
    
    // Configuração das interrupções
    NVIC_Config();
    
    // Configuração do watchdog
    Watchdog_Config();
}

void SystemClock_Config(void)
{
    RCC_OscInitTypeDef RCC_OscInitStruct = {0};
    RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};
    
    // Configurar HSE (High Speed External)
    RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSE;
    RCC_OscInitStruct.HSEState = RCC_HSE_ON;
    RCC_OscInitStruct.PLL.PLLState = RCC_PLL_ON;
    RCC_OscInitStruct.PLL.PLLSource = RCC_PLLSOURCE_HSE;
    RCC_OscInitStruct.PLL.PLLM = 8;      // 25MHz/8 = 3.125MHz
    RCC_OscInitStruct.PLL.PLLN = 336;    // 3.125MHz*336 = 1050MHz
    RCC_OscInitStruct.PLL.PLLP = RCC_PLLP_DIV2; // 1050MHz/2 = 525MHz
    RCC_OscInitStruct.PLL.PLLQ = 7;      // 1050MHz/7 = 150MHz
    
    HAL_RCC_OscConfig(&RCC_OscInitStruct);
    
    // Configurar clocks do sistema
    RCC_ClkInitStruct.ClockType = RCC_CLOCKTYPE_HCLK |
                                  RCC_CLOCKTYPE_SYSCLK |
                                  RCC_CLOCKTYPE_PCLK1 |
                                  RCC_CLOCKTYPE_PCLK2;
    RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_PLLCLK;
    RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;   // 168MHz
    RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV4;    // 42MHz
    RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV2;    // 84MHz
    
    HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_5);
}
```

### **2. Driver Development** 🔧

**GPIO Driver Example:**
```c
// gpio_driver.h
#ifndef GPIO_DRIVER_H
#define GPIO_DRIVER_H

#include "stm32f4xx.h"

// GPIO Configuration Structure
typedef struct {
    GPIO_TypeDef* port;
    uint16_t pin;
    uint32_t mode;
    uint32_t pull;
    uint32_t speed;
} GPIO_Config_t;

// GPIO Modes
#define GPIO_MODE_INPUT         0x00
#define GPIO_MODE_OUTPUT        0x01
#define GPIO_MODE_ALTERNATE     0x02
#define GPIO_MODE_ANALOG        0x03

// GPIO Pull-up/Pull-down
#define GPIO_NOPULL             0x00
#define GPIO_PULLUP             0x01
#define GPIO_PULLDOWN           0x02

// Function Prototypes
void GPIO_Init(GPIO_Config_t* gpio_config);
void GPIO_WritePin(GPIO_TypeDef* port, uint16_t pin, uint8_t state);
uint8_t GPIO_ReadPin(GPIO_TypeDef* port, uint16_t pin);
void GPIO_TogglePin(GPIO_TypeDef* port, uint16_t pin);

#endif // GPIO_DRIVER_H
```

```c
// gpio_driver.c
#include "gpio_driver.h"

void GPIO_Init(GPIO_Config_t* gpio_config)
{
    // Enable clock for GPIO port
    if(gpio_config->port == GPIOA) __HAL_RCC_GPIOA_CLK_ENABLE();
    else if(gpio_config->port == GPIOB) __HAL_RCC_GPIOB_CLK_ENABLE();
    else if(gpio_config->port == GPIOC) __HAL_RCC_GPIOC_CLK_ENABLE();
    // ... other ports
    
    // Configure GPIO
    GPIO_InitTypeDef GPIO_InitStruct = {0};
    GPIO_InitStruct.Pin = gpio_config->pin;
    GPIO_InitStruct.Mode = gpio_config->mode;
    GPIO_InitStruct.Pull = gpio_config->pull;
    GPIO_InitStruct.Speed = gpio_config->speed;
    
    HAL_GPIO_Init(gpio_config->port, &GPIO_InitStruct);
}

void GPIO_WritePin(GPIO_TypeDef* port, uint16_t pin, uint8_t state)
{
    if(state) {
        port->BSRR = pin;  // Set pin
    } else {
        port->BSRR = (pin << 16);  // Reset pin
    }
}

uint8_t GPIO_ReadPin(GPIO_TypeDef* port, uint16_t pin)
{
    return (port->IDR & pin) ? 1 : 0;
}

void GPIO_TogglePin(GPIO_TypeDef* port, uint16_t pin)
{
    port->ODR ^= pin;
}
```

**UART Driver Example:**
```c
// uart_driver.h
#ifndef UART_DRIVER_H
#define UART_DRIVER_H

#include "stm32f4xx.h"
#include <stdint.h>

typedef struct {
    USART_TypeDef* instance;
    uint32_t baudrate;
    uint32_t word_length;
    uint32_t stop_bits;
    uint32_t parity;
    uint32_t mode;
} UART_Config_t;

// UART Status
typedef enum {
    UART_OK = 0,
    UART_ERROR,
    UART_BUSY,
    UART_TIMEOUT
} UART_Status_t;

// Function Prototypes
UART_Status_t UART_Init(UART_Config_t* config);
UART_Status_t UART_Transmit(USART_TypeDef* uart, uint8_t* data, uint16_t length);
UART_Status_t UART_Receive(USART_TypeDef* uart, uint8_t* data, uint16_t length);
UART_Status_t UART_Printf(USART_TypeDef* uart, const char* format, ...);

#endif // UART_DRIVER_H
```

### **3. Interrupt Handling** ⚡

**Interrupt Service Routine:**
```c
// interrupts.c
#include "stm32f4xx_it.h"
#include "gpio_driver.h"

// External interrupt callback
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    switch(GPIO_Pin)
    {
        case GPIO_PIN_0:  // User button
            // Handle button press
            button_pressed_handler();
            break;
            
        case GPIO_PIN_1:  // Sensor interrupt
            // Handle sensor data ready
            sensor_data_ready_handler();
            break;
            
        default:
            // Unknown interrupt source
            break;
    }
}

// Timer interrupt callback
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
    if(htim->Instance == TIM2)
    {
        // 1ms timer tick for system timing
        system_tick_handler();
    }
    else if(htim->Instance == TIM3)
    {
        // PWM update for motor control
        motor_pwm_update_handler();
    }
}

// UART interrupt callback
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
    if(huart->Instance == USART1)
    {
        // Process received data
        uart_rx_complete_handler();
    }
}
```

**Interrupt Priority Configuration:**
```c
// nvic_config.c
void NVIC_Config(void)
{
    // Set interrupt priorities (lower number = higher priority)
    HAL_NVIC_SetPriority(EXTI0_IRQn, 0, 0);      // Highest priority
    HAL_NVIC_SetPriority(TIM2_IRQn, 1, 0);       // High priority
    HAL_NVIC_SetPriority(USART1_IRQn, 2, 0);     // Medium priority
    HAL_NVIC_SetPriority(DMA1_Stream0_IRQn, 3, 0); // Lower priority
    
    // Enable interrupts
    HAL_NVIC_EnableIRQ(EXTI0_IRQn);
    HAL_NVIC_EnableIRQ(TIM2_IRQn);
    HAL_NVIC_EnableIRQ(USART1_IRQn);
    HAL_NVIC_EnableIRQ(DMA1_Stream0_IRQn);
}
```

## 🤖 Arduino Development

### **1. Arduino Sketch Structure** 📝

**Basic Template:**
```cpp
// arduino_template.ino
#include <Wire.h>
#include <SPI.h>

// Pin definitions
#define LED_PIN 13
#define BUTTON_PIN 2
#define SENSOR_PIN A0

// Global variables
int sensor_value = 0;
bool button_state = false;
unsigned long last_reading = 0;

// Setup function - runs once
void setup() {
    // Initialize serial communication
    Serial.begin(9600);
    
    // Initialize pins
    pinMode(LED_PIN, OUTPUT);
    pinMode(BUTTON_PIN, INPUT_PULLUP);
    
    // Initialize I2C
    Wire.begin();
    
    // Initialize SPI
    SPI.begin();
    
    Serial.println("Arduino initialized!");
}

// Main loop - runs forever
void loop() {
    // Read button state
    button_state = digitalRead(BUTTON_PIN);
    
    // Read sensor every 100ms
    if(millis() - last_reading > 100) {
        sensor_value = analogRead(SENSOR_PIN);
        last_reading = millis();
        
        // Print to serial
        Serial.print("Sensor: ");
        Serial.println(sensor_value);
    }
    
    // Control LED based on button
    if(!button_state) {  // Active low
        digitalWrite(LED_PIN, HIGH);
    } else {
        digitalWrite(LED_PIN, LOW);
    }
    
    // Small delay
    delay(10);
}
```

**Advanced Arduino Project - IoT Sensor:**
```cpp
// iot_sensor.ino
#include <WiFi.h>
#include <HTTPClient.h>
#include <ArduinoJson.h>
#include <DHT.h>

// Configuration
const char* ssid = "your_wifi_ssid";
const char* password = "your_wifi_password";
const char* server_url = "http://your-server.com/api/data";

// Sensor configuration
#define DHT_PIN 4
#define DHT_TYPE DHT22
DHT dht(DHT_PIN, DHT_TYPE);

// Timing
unsigned long last_send = 0;
const unsigned long send_interval = 60000; // 1 minute

void setup() {
    Serial.begin(115200);
    
    // Initialize DHT sensor
    dht.begin();
    
    // Connect to WiFi
    WiFi.begin(ssid, password);
    Serial.print("Connecting to WiFi");
    
    while (WiFi.status() != WL_CONNECTED) {
        delay(500);
        Serial.print(".");
    }
    
    Serial.println();
    Serial.println("WiFi connected!");
    Serial.print("IP address: ");
    Serial.println(WiFi.localIP());
}

void loop() {
    if(millis() - last_send > send_interval) {
        // Read sensors
        float temperature = dht.readTemperature();
        float humidity = dht.readHumidity();
        
        // Check if readings are valid
        if(!isnan(temperature) && !isnan(humidity)) {
            // Send data to server
            sendSensorData(temperature, humidity);
        } else {
            Serial.println("Failed to read from DHT sensor!");
        }
        
        last_send = millis();
    }
    
    delay(1000);
}

void sendSensorData(float temp, float hum) {
    if(WiFi.status() == WL_CONNECTED) {
        HTTPClient http;
        http.begin(server_url);
        http.addHeader("Content-Type", "application/json");
        
        // Create JSON payload
        StaticJsonDocument<200> doc;
        doc["device_id"] = "arduino_001";
        doc["temperature"] = temp;
        doc["humidity"] = hum;
        doc["timestamp"] = millis();
        
        String json_string;
        serializeJson(doc, json_string);
        
        // Send POST request
        int response_code = http.POST(json_string);
        
        if(response_code > 0) {
            String response = http.getString();
            Serial.println("Data sent successfully");
            Serial.println("Response: " + response);
        } else {
            Serial.println("Error sending data");
        }
        
        http.end();
    } else {
        Serial.println("WiFi not connected");
    }
}
```

### **2. Custom Arduino Libraries** 📚

**Library Header (MySensor.h):**
```cpp
#ifndef MY_SENSOR_H
#define MY_SENSOR_H

#include "Arduino.h"

class MySensor {
private:
    int _pin;
    int _calibration_offset;
    
public:
    // Constructor
    MySensor(int pin);
    
    // Public methods
    void begin();
    int readRaw();
    float readVoltage();
    float readCalibrated();
    void calibrate(int offset);
    
    // Static utility methods
    static float mapFloat(float value, float in_min, float in_max, float out_min, float out_max);
};

#endif
```

**Library Implementation (MySensor.cpp):**
```cpp
#include "MySensor.h"

// Constructor
MySensor::MySensor(int pin) {
    _pin = pin;
    _calibration_offset = 0;
}

// Initialize sensor
void MySensor::begin() {
    pinMode(_pin, INPUT);
}

// Read raw ADC value
int MySensor::readRaw() {
    return analogRead(_pin);
}

// Read voltage
float MySensor::readVoltage() {
    int raw = readRaw();
    return (raw * 5.0) / 1023.0; // For 5V Arduino
}

// Read calibrated value
float MySensor::readCalibrated() {
    int raw = readRaw();
    return raw + _calibration_offset;
}

// Set calibration offset
void MySensor::calibrate(int offset) {
    _calibration_offset = offset;
}

// Utility function for floating point mapping
float MySensor::mapFloat(float value, float in_min, float in_max, float out_min, float out_max) {
    return (value - in_min) * (out_max - out_min) / (in_max - in_min) + out_min;
}
```

## 🐍 MicroPython Development

### **1. MicroPython Basics** 🌟

**Basic LED Control:**
```python
# led_control.py
from machine import Pin
import time

# Configure LED pin
led = Pin(2, Pin.OUT)

# Blink LED
while True:
    led.on()
    time.sleep(0.5)
    led.off()
    time.sleep(0.5)
```

**Sensor Reading:**
```python
# sensor_reading.py
from machine import Pin, ADC
import time

# Configure ADC for sensor reading
adc = ADC(Pin(36))
adc.atten(ADC.ATTN_11DB)  # Full range: 3.3V

# Read sensor continuously
while True:
    # Read raw value (0-4095)
    raw_value = adc.read()
    
    # Convert to voltage
    voltage = (raw_value / 4095.0) * 3.3
    
    print(f"Raw: {raw_value}, Voltage: {voltage:.2f}V")
    time.sleep(1)
```

**WiFi Connection:**
```python
# wifi_connection.py
import network
import time

# WiFi credentials
SSID = "your_wifi_ssid"
PASSWORD = "your_wifi_password"

# Connect to WiFi
def connect_wifi():
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    
    if not wlan.isconnected():
        print('Connecting to WiFi...')
        wlan.connect(SSID, PASSWORD)
        
        while not wlan.isconnected():
            time.sleep(1)
            print('.', end='')
    
    print(f'\nConnected! IP: {wlan.ifconfig()[0]}')
    return wlan

# Main execution
if __name__ == "__main__":
    wifi = connect_wifi()
```

### **2. Advanced MicroPython Project** 🚀

**IoT Weather Station:**
```python
# weather_station.py
import machine
import network
import urequests
import ujson
import time
from machine import Pin, I2C

# BME280 sensor class (simplified)
class BME280:
    def __init__(self, i2c, addr=0x76):
        self.i2c = i2c
        self.addr = addr
        # Initialize sensor (simplified)
        
    def read_temperature(self):
        # Read temperature from sensor
        # Simplified implementation
        return 25.0  # Placeholder
        
    def read_humidity(self):
        # Read humidity from sensor
        return 60.0  # Placeholder
        
    def read_pressure(self):
        # Read pressure from sensor
        return 1013.25  # Placeholder

class WeatherStation:
    def __init__(self, ssid, password, api_endpoint):
        self.ssid = ssid
        self.password = password
        self.api_endpoint = api_endpoint
        
        # Initialize I2C for sensor
        self.i2c = I2C(0, scl=Pin(22), sda=Pin(21))
        self.sensor = BME280(self.i2c)
        
        # Status LED
        self.led = Pin(2, Pin.OUT)
        
        # Connect to WiFi
        self.connect_wifi()
        
    def connect_wifi(self):
        wlan = network.WLAN(network.STA_IF)
        wlan.active(True)
        
        if not wlan.isconnected():
            print('Connecting to WiFi...')
            wlan.connect(self.ssid, self.password)
            
            while not wlan.isconnected():
                self.led.on()
                time.sleep(0.1)
                self.led.off()
                time.sleep(0.1)
        
        print(f'Connected! IP: {wlan.ifconfig()[0]}')
        
    def read_sensors(self):
        data = {
            'temperature': self.sensor.read_temperature(),
            'humidity': self.sensor.read_humidity(),
            'pressure': self.sensor.read_pressure(),
            'timestamp': time.time()
        }
        return data
        
    def send_data(self, data):
        try:
            response = urequests.post(
                self.api_endpoint,
                headers={'Content-Type': 'application/json'},
                data=ujson.dumps(data)
            )
            
            if response.status_code == 200:
                print("Data sent successfully")
                self.led.on()
                time.sleep(0.1)
                self.led.off()
            else:
                print(f"Error: {response.status_code}")
                
            response.close()
            
        except Exception as e:
            print(f"Failed to send data: {e}")
            
    def run(self):
        while True:
            try:
                # Read sensor data
                data = self.read_sensors()
                print(f"T: {data['temperature']:.1f}°C, "
                      f"H: {data['humidity']:.1f}%, "
                      f"P: {data['pressure']:.1f}hPa")
                
                # Send to server
                self.send_data(data)
                
                # Wait 5 minutes
                time.sleep(300)
                
            except Exception as e:
                print(f"Error in main loop: {e}")
                time.sleep(10)

# Main execution
if __name__ == "__main__":
    station = WeatherStation(
        ssid="your_wifi",
        password="your_password",
        api_endpoint="http://your-server.com/api/weather"
    )
    station.run()
```

## ⚙️ RTOS Development

### **1. FreeRTOS Basics** 🔄

**Task Creation and Management:**
```c
// freertos_example.c
#include "FreeRTOS.h"
#include "task.h"
#include "queue.h"
#include "semphr.h"

// Task handles
TaskHandle_t led_task_handle;
TaskHandle_t sensor_task_handle;
TaskHandle_t communication_task_handle;

// Queue handle
QueueHandle_t sensor_queue;

// Semaphore handle
SemaphoreHandle_t i2c_mutex;

// Task priorities
#define LED_TASK_PRIORITY           (tskIDLE_PRIORITY + 1)
#define SENSOR_TASK_PRIORITY        (tskIDLE_PRIORITY + 2)
#define COMMUNICATION_TASK_PRIORITY (tskIDLE_PRIORITY + 3)

// Task stack sizes
#define LED_TASK_STACK_SIZE         (128)
#define SENSOR_TASK_STACK_SIZE      (256)
#define COMMUNICATION_TASK_STACK_SIZE (512)

// Sensor data structure
typedef struct {
    float temperature;
    float humidity;
    uint32_t timestamp;
} sensor_data_t;

// LED Blink Task
void led_task(void *parameters)
{
    const TickType_t delay = pdMS_TO_TICKS(500); // 500ms
    
    while(1)
    {
        GPIO_TogglePin(GPIOC, GPIO_PIN_13); // Toggle LED
        vTaskDelay(delay);
    }
}

// Sensor Reading Task
void sensor_task(void *parameters)
{
    sensor_data_t sensor_data;
    const TickType_t delay = pdMS_TO_TICKS(1000); // 1 second
    
    while(1)
    {
        // Take I2C mutex
        if(xSemaphoreTake(i2c_mutex, portMAX_DELAY) == pdTRUE)
        {
            // Read sensor data
            sensor_data.temperature = read_temperature_sensor();
            sensor_data.humidity = read_humidity_sensor();
            sensor_data.timestamp = xTaskGetTickCount();
            
            // Release I2C mutex
            xSemaphoreGive(i2c_mutex);
            
            // Send data to queue
            xQueueSend(sensor_queue, &sensor_data, 0);
        }
        
        vTaskDelay(delay);
    }
}

// Communication Task
void communication_task(void *parameters)
{
    sensor_data_t received_data;
    const TickType_t timeout = pdMS_TO_TICKS(2000); // 2 second timeout
    
    while(1)
    {
        // Wait for sensor data
        if(xQueueReceive(sensor_queue, &received_data, timeout) == pdTRUE)
        {
            // Process and send data
            send_sensor_data_via_uart(&received_data);
        }
        else
        {
            // Timeout - no data received
            send_heartbeat_message();
        }
    }
}

// Main function
int main(void)
{
    // System initialization
    system_init();
    
    // Create queue
    sensor_queue = xQueueCreate(10, sizeof(sensor_data_t));
    
    // Create mutex
    i2c_mutex = xSemaphoreCreateMutex();
    
    // Create tasks
    xTaskCreate(led_task, "LED", LED_TASK_STACK_SIZE, 
                NULL, LED_TASK_PRIORITY, &led_task_handle);
                
    xTaskCreate(sensor_task, "SENSOR", SENSOR_TASK_STACK_SIZE,
                NULL, SENSOR_TASK_PRIORITY, &sensor_task_handle);
                
    xTaskCreate(communication_task, "COMM", COMMUNICATION_TASK_STACK_SIZE,
                NULL, COMMUNICATION_TASK_PRIORITY, &communication_task_handle);
    
    // Start scheduler
    vTaskStartScheduler();
    
    // Should never reach here
    while(1);
}
```

### **2. Advanced RTOS Features** 🚀

**Timer Management:**
```c
// rtos_timers.c
#include "FreeRTOS.h"
#include "timers.h"

// Timer handles
TimerHandle_t watchdog_timer;
TimerHandle_t periodic_timer;
TimerHandle_t oneshot_timer;

// Timer callback functions
void watchdog_timer_callback(TimerHandle_t timer)
{
    // Reset watchdog
    HAL_IWDG_Refresh(&hiwdg);
}

void periodic_timer_callback(TimerHandle_t timer)
{
    // Periodic maintenance tasks
    system_health_check();
    memory_cleanup();
}

void oneshot_timer_callback(TimerHandle_t timer)
{
    // One-shot timer expired
    delayed_operation_execute();
}

void timers_init(void)
{
    // Create watchdog timer (1 second, auto-reload)
    watchdog_timer = xTimerCreate(
        "WDT",                          // Timer name
        pdMS_TO_TICKS(1000),           // Period
        pdTRUE,                        // Auto-reload
        NULL,                          // Timer ID
        watchdog_timer_callback        // Callback
    );
    
    // Create periodic timer (10 seconds, auto-reload)
    periodic_timer = xTimerCreate(
        "PERIODIC",
        pdMS_TO_TICKS(10000),
        pdTRUE,
        NULL,
        periodic_timer_callback
    );
    
    // Create one-shot timer (5 seconds, one-shot)
    oneshot_timer = xTimerCreate(
        "ONESHOT",
        pdMS_TO_TICKS(5000),
        pdFALSE,                       // One-shot
        NULL,
        oneshot_timer_callback
    );
    
    // Start timers
    xTimerStart(watchdog_timer, 0);
    xTimerStart(periodic_timer, 0);
}
```

## 📡 Communication Protocols

### **1. I2C Communication** 🔗

**I2C Master Implementation:**
```c
// i2c_master.c
#include "i2c_master.h"

I2C_HandleTypeDef hi2c1;

HAL_StatusTypeDef I2C_Master_Init(void)
{
    hi2c1.Instance = I2C1;
    hi2c1.Init.ClockSpeed = 100000;
    hi2c1.Init.DutyCycle = I2C_DUTYCYCLE_2;
    hi2c1.Init.OwnAddress1 = 0;
    hi2c1.Init.AddressingMode = I2C_ADDRESSINGMODE_7BIT;
    hi2c1.Init.DualAddressMode = I2C_DUALADDRESS_DISABLE;
    hi2c1.Init.OwnAddress2 = 0;
    hi2c1.Init.GeneralCallMode = I2C_GENERALCALL_DISABLE;
    hi2c1.Init.NoStretchMode = I2C_NOSTRETCH_DISABLE;
    
    return HAL_I2C_Init(&hi2c1);
}

HAL_StatusTypeDef I2C_Write_Register(uint8_t device_addr, uint8_t reg_addr, uint8_t data)
{
    uint8_t buffer[2] = {reg_addr, data};
    return HAL_I2C_Master_Transmit(&hi2c1, device_addr << 1, buffer, 2, 1000);
}

HAL_StatusTypeDef I2C_Read_Register(uint8_t device_addr, uint8_t reg_addr, uint8_t* data)
{
    HAL_StatusTypeDef status;
    
    // Send register address
    status = HAL_I2C_Master_Transmit(&hi2c1, device_addr << 1, &reg_addr, 1, 1000);
    if(status != HAL_OK) return status;
    
    // Read data
    return HAL_I2C_Master_Receive(&hi2c1, device_addr << 1, data, 1, 1000);
}

HAL_StatusTypeDef I2C_Read_Multiple(uint8_t device_addr, uint8_t reg_addr, 
                                   uint8_t* data, uint16_t length)
{
    HAL_StatusTypeDef status;
    
    // Send register address
    status = HAL_I2C_Master_Transmit(&hi2c1, device_addr << 1, &reg_addr, 1, 1000);
    if(status != HAL_OK) return status;
    
    // Read multiple bytes
    return HAL_I2C_Master_Receive(&hi2c1, device_addr << 1, data, length, 1000);
}
```

### **2. SPI Communication** 📶

**SPI Master Implementation:**
```c
// spi_master.c
#include "spi_master.h"

SPI_HandleTypeDef hspi1;

HAL_StatusTypeDef SPI_Master_Init(void)
{
    hspi1.Instance = SPI1;
    hspi1.Init.Mode = SPI_MODE_MASTER;
    hspi1.Init.Direction = SPI_DIRECTION_2LINES;
    hspi1.Init.DataSize = SPI_DATASIZE_8BIT;
    hspi1.Init.CLKPolarity = SPI_POLARITY_LOW;
    hspi1.Init.CLKPhase = SPI_PHASE_1EDGE;
    hspi1.Init.NSS = SPI_NSS_SOFT;
    hspi1.Init.BaudRatePrescaler = SPI_BAUDRATEPRESCALER_16;
    hspi1.Init.FirstBit = SPI_FIRSTBIT_MSB;
    hspi1.Init.TIMode = SPI_TIMODE_DISABLE;
    hspi1.Init.CRCCalculation = SPI_CRCCALCULATION_DISABLE;
    hspi1.Init.CRCPolynomial = 10;
    
    return HAL_SPI_Init(&hspi1);
}

HAL_StatusTypeDef SPI_Write_Register(uint8_t reg_addr, uint8_t data)
{
    uint8_t tx_buffer[2] = {reg_addr, data};
    
    // Pull CS low
    HAL_GPIO_WritePin(SPI_CS_GPIO_Port, SPI_CS_Pin, GPIO_PIN_RESET);
    
    // Transmit data
    HAL_StatusTypeDef status = HAL_SPI_Transmit(&hspi1, tx_buffer, 2, 1000);
    
    // Pull CS high
    HAL_GPIO_WritePin(SPI_CS_GPIO_Port, SPI_CS_Pin, GPIO_PIN_SET);
    
    return status;
}

HAL_StatusTypeDef SPI_Read_Register(uint8_t reg_addr, uint8_t* data)
{
    uint8_t tx_buffer[2] = {reg_addr | 0x80, 0x00}; // MSB set for read
    uint8_t rx_buffer[2];
    
    // Pull CS low
    HAL_GPIO_WritePin(SPI_CS_GPIO_Port, SPI_CS_Pin, GPIO_PIN_RESET);
    
    // Transmit and receive
    HAL_StatusTypeDef status = HAL_SPI_TransmitReceive(&hspi1, tx_buffer, rx_buffer, 2, 1000);
    
    // Pull CS high
    HAL_GPIO_WritePin(SPI_CS_GPIO_Port, SPI_CS_Pin, GPIO_PIN_SET);
    
    *data = rx_buffer[1];
    return status;
}
```

### **3. CAN Bus Communication** 🚌

**CAN Implementation:**
```c
// can_communication.c
#include "can_communication.h"

CAN_HandleTypeDef hcan1;

HAL_StatusTypeDef CAN_Init(void)
{
    hcan1.Instance = CAN1;
    hcan1.Init.Prescaler = 9;
    hcan1.Init.Mode = CAN_MODE_NORMAL;
    hcan1.Init.SyncJumpWidth = CAN_SJW_1TQ;
    hcan1.Init.TimeSeg1 = CAN_BS1_6TQ;
    hcan1.Init.TimeSeg2 = CAN_BS2_1TQ;
    hcan1.Init.TimeTriggeredMode = DISABLE;
    hcan1.Init.AutoBusOff = DISABLE;
    hcan1.Init.AutoWakeUp = DISABLE;
    hcan1.Init.AutoRetransmission = DISABLE;
    hcan1.Init.ReceiveFifoLocked = DISABLE;
    hcan1.Init.TransmitFifoPriority = DISABLE;
    
    HAL_StatusTypeDef status = HAL_CAN_Init(&hcan1);
    if(status != HAL_OK) return status;
    
    // Configure filter
    CAN_FilterTypeDef filter_config;
    filter_config.FilterBank = 0;
    filter_config.FilterMode = CAN_FILTERMODE_IDMASK;
    filter_config.FilterScale = CAN_FILTERSCALE_32BIT;
    filter_config.FilterIdHigh = 0x0000;
    filter_config.FilterIdLow = 0x0000;
    filter_config.FilterMaskIdHigh = 0x0000;
    filter_config.FilterMaskIdLow = 0x0000;
    filter_config.FilterFIFOAssignment = CAN_RX_FIFO0;
    filter_config.FilterActivation = ENABLE;
    filter_config.SlaveStartFilterBank = 14;
    
    return HAL_CAN_ConfigFilter(&hcan1, &filter_config);
}

HAL_StatusTypeDef CAN_Transmit(uint32_t id, uint8_t* data, uint8_t length)
{
    CAN_TxHeaderTypeDef tx_header;
    uint32_t tx_mailbox;
    
    tx_header.StdId = id;
    tx_header.ExtId = 0;
    tx_header.RTR = CAN_RTR_DATA;
    tx_header.IDE = CAN_ID_STD;
    tx_header.DLC = length;
    tx_header.TransmitGlobalTime = DISABLE;
    
    return HAL_CAN_AddTxMessage(&hcan1, &tx_header, data, &tx_mailbox);
}

HAL_StatusTypeDef CAN_Receive(uint32_t* id, uint8_t* data, uint8_t* length)
{
    CAN_RxHeaderTypeDef rx_header;
    
    if(HAL_CAN_GetRxFifoFillLevel(&hcan1, CAN_RX_FIFO0) > 0)
    {
        HAL_StatusTypeDef status = HAL_CAN_GetRxMessage(&hcan1, CAN_RX_FIFO0, &rx_header, data);
        
        *id = rx_header.StdId;
        *length = rx_header.DLC;
        
        return status;
    }
    
    return HAL_ERROR;
}
```

## 🧪 Testing e Debugging

### **1. Unit Testing Framework** 🔬

**Unity Test Framework Example:**
```c
// test_sensor_driver.c
#include "unity.h"
#include "sensor_driver.h"
#include "mock_i2c.h"

void setUp(void)
{
    // Setup before each test
    sensor_init();
}

void tearDown(void)
{
    // Cleanup after each test
    sensor_deinit();
}

void test_sensor_read_temperature_should_return_valid_range(void)
{
    // Arrange
    i2c_read_ExpectAndReturn(SENSOR_TEMP_REG, 0x1234);
    
    // Act
    float temperature = sensor_read_temperature();
    
    // Assert
    TEST_ASSERT_FLOAT_WITHIN(0.1, 23.4, temperature);
}

void test_sensor_read_humidity_should_handle_invalid_data(void)
{
    // Arrange
    i2c_read_ExpectAndReturn(SENSOR_HUM_REG, 0xFFFF);
    
    // Act
    float humidity = sensor_read_humidity();
    
    // Assert
    TEST_ASSERT_EQUAL_FLOAT(ERROR_INVALID_DATA, humidity);
}

void test_sensor_calibration_should_affect_readings(void)
{
    // Arrange
    float offset = 2.5;
    i2c_read_ExpectAndReturn(SENSOR_TEMP_REG, 0x1000);
    
    // Act
    sensor_set_calibration_offset(offset);
    float temperature = sensor_read_temperature();
    
    // Assert
    TEST_ASSERT_FLOAT_WITHIN(0.1, 22.5, temperature);
}

int main(void)
{
    UNITY_BEGIN();
    
    RUN_TEST(test_sensor_read_temperature_should_return_valid_range);
    RUN_TEST(test_sensor_read_humidity_should_handle_invalid_data);
    RUN_TEST(test_sensor_calibration_should_affect_readings);
    
    return UNITY_END();
}
```

### **2. Hardware-in-the-Loop Testing** 🔄

**HIL Test Setup:**
```c
// hil_test.c
#include "hil_framework.h"
#include "device_under_test.h"

typedef struct {
    float input_voltage;
    float expected_output;
    float tolerance;
} test_case_t;

test_case_t test_cases[] = {
    {0.0,  0.0,  0.1},
    {1.0,  2.0,  0.1},
    {2.5,  5.0,  0.1},
    {3.3,  6.6,  0.1}
};

void test_amplifier_gain(void)
{
    for(int i = 0; i < sizeof(test_cases)/sizeof(test_case_t); i++)
    {
        // Set input voltage using DAC
        DAC_SetVoltage(test_cases[i].input_voltage);
        
        // Wait for settling
        HAL_Delay(10);
        
        // Read output voltage using ADC
        float output = ADC_ReadVoltage();
        
        // Verify result
        float error = fabs(output - test_cases[i].expected_output);
        if(error > test_cases[i].tolerance)
        {
            printf("Test failed: Input=%.2fV, Expected=%.2fV, Actual=%.2fV\n",
                   test_cases[i].input_voltage,
                   test_cases[i].expected_output,
                   output);
        }
        else
        {
            printf("Test passed: Input=%.2fV, Output=%.2fV\n",
                   test_cases[i].input_voltage,
                   output);
        }
    }
}
```

## 🎓 Para Estudantes

### **Projetos por Nível** 📚

**🟢 Iniciante**
- Blink LED com delays
- Leitura de sensor analógico
- Controle de servo motor
- Display LCD simples
- Comunicação serial básica

**🟡 Intermediário**
- Sistema de aquisição de dados
- Controle PID de motor
- Interface I2C/SPI multi-sensor
- Sistema de comunicação wireless
- Datalogger com SD card

**🔴 Avançado**
- Sistema operacional embarcado
- Processamento digital de sinais
- Interface de rede Ethernet
- Sistema de visão computacional
- Controlador industrial completo

### **Skills Fundamentais** 🎯

1. **C Programming** → Linguagem base para firmware
2. **MCU Architecture** → Entender microcontroladores
3. **Interrupt Handling** → Programação orientada a eventos
4. **Communication Protocols** → I2C, SPI, UART, CAN
5. **RTOS Concepts** → Sistemas operacionais embarcados
6. **Debugging Techniques** → JTAG, SWD, printf debugging
7. **Hardware Integration** → Integrar firmware com hardware

### **Ferramentas Essenciais** 🛠️

**Development:**
- **STM32CubeIDE** - IDE para STM32
- **Arduino IDE** - Desenvolvimento Arduino
- **PlatformIO** - IDE multiplataforma
- **Thonny** - IDE para MicroPython

**Debugging:**
- **ST-Link** - Debug probe para STM32
- **J-Link** - Debug probe profissional
- **Logic Analyzer** - Análise de sinais digitais
- **Serial Monitor** - Debug via UART

---

## 💡 Dicas Importantes

### **✅ Boas Práticas**
- Use versionamento para firmware (Git)
- Implemente tratamento de erros robusto
- Documente interfaces de hardware
- Use HAL/drivers padronizados
- Implemente watchdog para robustez
- Otimize consumo de energia
- Faça testes em hardware real

### **❌ Evite**
- Polling excessivo em loops principais
- Bloqueio em funções de interrupt
- Falta de debouncing em botões
- Stack overflow em funções recursivas
- Variáveis globais desnecessárias
- Magic numbers no código
- Falta de comentários explicativos

### **🎯 Métricas de Sucesso**
- Firmware estável sem travamentos
- Baixo consumo de energia
- Resposta em tempo real adequada
- Código maintível e modular
- Boa cobertura de testes
- Documentação técnica completa
- Performance dentro das especificações

---

**O firmware é a alma do hardware. Cada linha de código define como o sistema se comporta!**
