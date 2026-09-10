    #include "img_converters.h"

    // 1. Capture the frame in RGB565 format
    camera_fb_t * fb = esp_camera_fb_get();
    if (!fb) {
        Serial.println("Camera capture failed");
        return;
    }

    // 2. Allocate variables for the resulting JPEG data
    uint8_t * jpeg_buf = NULL;
    size_t jpeg_len = 0;
    int jpeg_quality = 12; // Quality factor (10-63). Lower numbers mean higher quality.

    // 3. Convert RGB565 to JPEG
    bool converted = frame2jpg(fb, jpeg_quality, &jpeg_buf, &jpeg_len);

    if (converted) {
        // jpeg_buf now holds the compressed JPEG bytes
        // jpeg_len holds the size of the JPEG data
    
        // ... Process your JPEG data here (e.g., save to SD, send via HTTP) ...

        // 4. ALWAYS free the allocated JPEG buffer once done!
        free(jpeg_buf); 
    } else {
        Serial.println("JPEG compression failed");
    }

    // 5. Return the original camera frame buffer
    esp_camera_fb_return(fb);
