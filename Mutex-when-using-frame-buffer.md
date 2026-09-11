Take a mutex when get camera frame buffer and release it when the frame buffer is returned. Copy all of the fb data into another buffer on the heap to release the camera frame buffer as soon as possible. 

Use a custom partition table ? 