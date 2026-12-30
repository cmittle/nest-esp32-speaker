# Troubleshooting
1.  If device appears to boot but can't seem to get connected to internet or disappears and reappears try a different USB power block. 
    * *We had a bad cheap block that caused this and replacing it solved the problems.*
2.  If music player is extremely choppy double check that the ESP32-S3 board you're using has PSRAM. 
    * *The XIAO board does but not all do. I tested initially with a different board and it was very choppy, reminiscent of buffering issues.*
3.  