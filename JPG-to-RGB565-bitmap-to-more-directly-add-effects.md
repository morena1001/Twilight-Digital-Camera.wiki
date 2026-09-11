    #include "esp_camera.h"
    #include "img_converters.h" // Required for jpg2rgb565


    // 1. Capture JPEG frame from the camera
    camera_fb_t *fb = esp_camera_fb_get();
    if (!fb) {
        Serial.println("Camera capture failed");
        return;
    }

    // Ensure we actually have a JPEG frame
    if (fb->format != PIXFORMAT_JPEG) {
        Serial.println("Not a JPEG frame");
        esp_camera_fb_return(fb);
        return;
    }

    // Get image dimensions (e.g., 320x240 for QVGA)
    size_t width = fb->width;
    size_t height = fb->height;

    // 2. Allocate memory for RGB565 output (2 bytes per pixel)
    size_t rgb565_size = width * height * 2;
    uint8_t *rgb565_buf = (uint8_t *) ps_malloc(rgb565_size); // Use ps_malloc for PSRAM
    if (!rgb565_buf) {
        Serial.println("Memory allocation for RGB565 failed");
        esp_camera_fb_return(fb);
        return;
    }

    // 3. Convert/Decode JPEG to RGB565
    // Pass JPEG_IMAGE_SCALE_0 for no scaling, or choose a scale option if needed
    bool success = jpg2rgb565(fb->buf, fb->len, rgb565_buf, JPEG_IMAGE_SCALE_0);

    if (success) {
        Serial.println("JPEG successfully converted to RGB565!");
        // TODO: Push rgb565_buf to your TFT/LCD display or process pixels
    } else {
        Serial.println("JPEG decompression/conversion failed");
    }

    // 4. Clean up
    free(rgb565_buf);
    esp_camera_fb_return(fb); // Return frame buffer back to the driver

