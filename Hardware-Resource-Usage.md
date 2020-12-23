## Power Board 2 Hardware Resource Usage

### Debug Port
* USART6
* GPIO PA11 and PA12

### I2C
* I2C2
* GPIO PF0 (SDA) and PF1 (SCL)

## Power Board 1 Hardware Resource Usage

### Analog Sensors
* ADC1 Channel0 to Channel5
* GPIO PA0 to PA5
* DMA Stream1 Channel1

### UART
* USART1
* GPIO PA9 and PA10
* DMA Stream1 Channel2(Can switch to Channel4) for UART TX
* DMA Stream1 Channel3(Can switch to Channel5) for UART RX

## Motor Controller 2 Hardware Resource Usage

### RPM Feedback 
* Motor 1 - DMA1 Stream4 Channel6
* Motor 2 - DMA1 Stream0 Channel6
* Motor 3 - DMA2 Stream4 Channel6
* Motor 4 - DMA2 Stream2 Channel6
* Motor 5 - DMA1 Stream7 Channel2
* Motor 6 - DMA1 Stream3 Channel2
* Motor 7 - DMA1 Stream5 Channel5
* Motor 8 - DMA1 Stream2 Channel5

### UART
* USART1
* GPIO PB7(RX) and PB6(TX)
* DMA2 Stream7 Channel4 for TX
* DMA2 Stream5 Channel4 for RX

## Hydrophones Hardware Resource Usage

## Torpedo Board Hardware Resource Usage

## LCD Board Hardware Resource Usage