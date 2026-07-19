## Controlling the MCP2221A USB-I2C Bridge with WebHID
Microchip's MCP2221A is a USB-I2C bridging IC, and it allows an ordinary personal computer (PC) to communicate with external physical devices (various sensors, general-purpose input/output (GPIO) expanders, motors, and so on) by using the I2C protocol. One of the unique features of the IC is that it behaves as a human interface device (HID) when connected to a USB port. This means that no dedicated device drivers are required to use the IC. Any modern PC can recognize the IC on the fly.

Recently, a new technology called WebHID (Web Human Interface Device) has been developed. It is a JavaScript API that allows web browsers to communicate directly with various peripherals like gamepads, specialized keyboards and mice without native device drivers. WebHID bridges the gap between a web application and physical hardware. The API lets web browsers communicate with devices like MCP2221A using the HID protocol.

From these facts, I realized that web applications using browsers that support WebHID (Google Chrome, Microsoft Edge, and Opera) can read inputs (e.g., switches, sensors) and send outputs (e.g., LEDs, relays, and servo motors) through the MCP2221A. What experimenters who want to play with external devices need is just a favorite editor like VS Code or Microsoft Edit, and an HTML file in which to put their JavaScript code. Installing compilers or scripting engines is not required. This is a very important advantage, in my opinion, because setting up the programming environment can sometimes be challenging for beginners.

I have been trying it out for a while and have finally made it work. Two sample web applications (HTML files) are in this repository: 'Blinkenlights' and 'Reading value from the LM75B temperature sensor'. The code is at a preliminary and experimental stage but has been proven to work. Please remember that the IC has built-in GPIOs, 10-bit ADCs, and a 5-bit DAC, as well as I2C communication. I hope the code helps and sheds light on your (summer) holiday project.


### MCP2221A Breakout Board
The MCP2221A is also still available in DIP (dual in-line package). This is good news for breadboarders and scratch builders. However, using a so-called breakout board is a more convenient and handy alternative for rapid prototyping. I recommend one of the GROVE-compatible USB-I2C Bridge Boards from Minna-no-Lab, which are a great option for hobbyists living in Japan. The MARUTSU online store carries them and they are sold at a very affordable price.

https://www.marutsu.co.jp/GoodsListNavi.jsp?path=1100020003&narrow1Cond=%E3%81%BF%E3%82%93%E3%81%AA%E3%81%AE%E3%83%A9%E3%83%9C

Adafruit MCP2221A Breakout is another option.

https://www.adafruit.com/product/4471


### Acknowledgements
I wrote JavaScript functions necessary for communication with the MCP2221A, based on the MCP2221A library in C# by ICHI (Minna-no-Lab) for development of Android apps. Here I express my gratitude to ICHI for the awesome efforts. I also thank Microchip for producing interesting and useful chips like MCP2221A and PICs, and for distributing them at relatively low prices.
