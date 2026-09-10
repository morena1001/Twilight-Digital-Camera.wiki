### header file
    #ifndef CUSTOM_TFT_H
    #define CUSTOM_TFT_H

    #include <Arduino.h>
    #include <SPI.h>

    class CustomTFT {
      private:
        SPIClass* _spi;
        int8_t _cs, _dc, _rst;
        uint32_t _spiClk;

        // Fast inline helper to send a byte to the hardware register
        inline void writeSPI(uint8_t data) {
            _spi->transfer(data); 
        }

      public:
        // Constructor accepts pins and an optional custom SPI object pointer
        CustomTFT(int8_t cs, int8_t dc, int8_t rst, SPIClass* spiBus = &SPI);
    
        void begin(uint32_t spiClockSpeed = 40000000); // Default 40MHz
        void sendCommand(uint8_t cmd);
        void sendData(uint8_t data);
    };

    #endif

### Source file
    #include "CustomTFT.h"

    CustomTFT::CustomTFT(int8_t cs, int8_t dc, int8_t rst, SPIClass* spiBus) {
        _cs = cs;
        _dc = dc;
        _rst = rst;
        _spi = spiBus;
    }

    void CustomTFT::begin(uint32_t spiClockSpeed) {
        _spiClk = spiClockSpeed;
    
        // Configure control line directions
        pinMode(_cs, OUTPUT);
        pinMode(_dc, OUTPUT);
        if (_rst >= 0) {
            pinMode(_rst, OUTPUT);
            // Perform a hardware reset sequence
            digitalWrite(_rst, HIGH); delay(5);
            digitalWrite(_rst, LOW);  delay(20);
            digitalWrite(_rst, HIGH); delay(150);
        }
        
        digitalWrite(_cs, HIGH);
    
        // Note: The main sketch should invoke `SPI.begin()` before this, 
        // but we can guarantee bus initialization here just in case.
        // If using non-default pins, pass them into SPI.begin(SCLK, MISO, MOSI, SS)
    }
    
    void CustomTFT::sendCommand(uint8_t cmd) {
        // 1. Start Transaction using hardware SPISettings
        _spi->beginTransaction(SPISettings(_spiClk, MSBFIRST, SPI_MODE0));
        
        digitalWrite(_dc, LOW);   // DC Low = Command
        digitalWrite(_cs, LOW);   // Select display
        
        writeSPI(cmd);
        
        digitalWrite(_cs, HIGH);  // Deselect display
        _spi->endTransaction();   // 2. Terminate Transaction
    }
    
    void CustomTFT::sendData(uint8_t data) {
        _spi->beginTransaction(SPISettings(_spiClk, MSBFIRST, SPI_MODE0));
    
        digitalWrite(_dc, HIGH);  // DC High = Data
        digitalWrite(_cs, LOW);   
    
        writeSPI(data);
    
        digitalWrite(_cs, HIGH);  
        _spi->endTransaction();   
    }


### Main file
    #include <Arduino.h>
    #include <SPI.h>
    #include "CustomTFT.h"
    
    // Define custom control pins
    #define TFT_CS   5
    #define TFT_DC   2
    #define TFT_RST  4
    
    // Instantiate your class. It defaults to the global 'SPI' object (VSPI)
    CustomTFT myDisplay(TFT_CS, TFT_DC, TFT_RST);
    
    void setup() {
        // Initialize the default VSPI bus
        SPI.begin(); 
        
        // Start your display at 40MHz
        myDisplay.begin(40000000); 
        
        // Test command
        myDisplay.sendCommand(0x11); // Sleep Out command for typical controllers
    }
    
    void loop() {}


Avoid using beginTransaction and endTransaction for every byte. Instead, create block-writing functions within your class that open a single transaction, pull CS low, loop over an array of pixel data using _spi->transferBytes(), and then close the transaction.