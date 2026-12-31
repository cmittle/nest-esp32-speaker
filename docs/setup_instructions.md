# TEMPLATE

# Home Assistant & Music Assistant Setup

1. Plug in with USB-C cord
2. Using phone connect to AP called "nest_ESP32_speaker_setup" with password testTEST
    * Your phone may complain about not having internet when connected to this AP but accept it and stay connected
3. It should automatically take you to a basic AP webpage, if it doesn't launch automatically go to 192.168.4.1 in your web browser.
4. On this AP webpage you will see all detected wireless networks in your area, similar to connecting with any other wireless device. Select the one you want it to connect to, enter the password and press enter.
    * After pressing enter the speaker will no longer host the access point so your phone should disconnect from the nest_ESP32_speaker_setup network and reconnect to the chosen network
5. Check Devices Discovered and find it in the list and click on it
6. Asked if you want to add to HA, choose YES
7. Enter encription key here to complete this task.
8. Place in location
10. Go to ESPHome integration, find and rename with your preferred name
11. Add as media player in Media Assistant
    * Media Assistant -> Settings -> Players -> Player Support -> Home Assistant MediaPlayers -> On Player Entities click on pull down menu, and select new device that you renamed above.
12. Now go back to Players and you will see it on the list. Select it and review settings to make sure it's what you want. For example I clicked the "Enable Spotify Connect" on this speaker.
13. In Music Assistant turn on DSP. I've found adding +7dB get's it close to similar max volume as the original nest.
14. Consider adding and turning on more filters and adjustments in DSP to improve sound quality. I have not done much more here yet.  I'm not strong at sound level adjustment so hopefully someone that is can help us make a DSP profile to share here that we can all use as a starting point.



Note: See [troubleshooting.md](docs/troubleshooting.md) if you encounter problems.