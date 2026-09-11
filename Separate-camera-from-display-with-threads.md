	TaskHandle_t CameraTaskHandle = NULL;
	TaskHandle_t ProcessingTaskHandle = NULL;

	// Task running on Core 0: Handles camera capturing/streaming
	void camera_task(void *pvParameters) {
	  while (true) {
		camera_fb_t *fb = esp_camera_fb_get();
		if (!fb) {
		  Serial.println("Camera capture failed");
		} else {
		  // Do something or pass fb->buf pointer via a queue to processing task
		  // Remember to return the frame buffer when done:
		  esp_camera_fb_return(fb);
		}
		vTaskDelay(pdMS_TO_TICKS(50)); // yield to other tasks
	  }
	}

	// Task running on Core 1: Heavy lifting / custom processing
	void processing_task(void *pvParameters) {
	  // Allocate a working buffer in PSRAM if needed
	  uint8_t *proc_buffer = (uint8_t *)heap_caps_malloc(1024 * 50, MALLOC_CAP_SPIRAM);
	  
	  while (true) {
		// Perform processing logic safely here without choking Core 0
		vTaskDelay(pdMS_TO_TICKS(100));
	  }
	}

	void setup() {
	  Serial.begin(115200);
	  // Initialize camera here...

	  // Create tasks and pin them to separate cores
	  xTaskCreatePinnedToCore(camera_task, "CameraTask", 4096, NULL, 2, &CameraTaskHandle, 0);
	  xTaskCreatePinnedToCore(processing_task, "ProcessTask", 4096, NULL, 1, &ProcessingTaskHandle, 1);
	}

	void loop() {
	  // Keep loop empty or delete it; FreeRTOS tasks manage execution
	  vTaskDelay(pdMS_TO_TICKS(1000));
	}


Change fb_count to 2 ? 

Use semaphore mutexes for data that is read by threads