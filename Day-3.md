We finished testing the DHT11 sensor, the soil moisture sensor, the MQ135 sensor and the relay. 

Our relay was functioning when the power supply was LOW. 

We had a lot of problems understanding the meaning of the values given by the MQ135 but we decided to simplify it to a binary threshold, where if the raw analog value (0-4096) was below a certain number the gas index was normal, and if higher the potential composting process would be taking place as the gas levels were high.

The soil moisture sensor worked well and our DHT22 sensor didn't work so we had to switch to a DHT11.

We began calibrating the pH electrode, but it was not working at all, so we put it on hold.

Meanwhile, we made an online model in Cirkit to decide the connections of all the sensors and made the basic connections of all the successfully tested sensors on a breadboard.

We wrote most of the code for the ESP32 and html for the website, but it was not uploading and we need to make edits due to an issue with the spiffs in the ESP32, giving us an error 404.

![WhatsApp Image 2025-07-10 at 12 11 56_c8126ff4](https://github.com/user-attachments/assets/54b86e1a-a701-4428-8b0e-02ba77349116)
![WhatsApp Image 2025-07-10 at 12 12 57_c05cf6a8](https://github.com/user-attachments/assets/877cb31a-7bfa-4159-86a6-9338f401557c)
