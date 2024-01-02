## Description

This is a home IoT device for an electricity saver with a personal humidifier. The purpose of this project is to increase my quality of life by building an automated humidifier. Currently, I am using a USB power humidifier that dries water with fan control. I have been using this for about half a year and I realized some uncomfortable issues. First, the water tank is too small that I have to refill the tank frequently (once every 3 ~ 4 days). Second, I used to forget to turn it off when I left my room. Last, I want to maintain my room condition optimally in all seasons. The base system is reading temperature, humidity, CO2 density, and gas density with hardware modules. The main board calibrates and records short data from ADC modules. Also, it will communicate the Windows local program (C# .Net) through Serial ports(tbd) which helps to transfer data from MySQL.


 
The machine will only turn on with following circumstances

- mostly at night time
- no cloudy or rainy
- room humidity is lower than my custom set and will be trying to keep average
- room temperature is high

## Iterations

- [Iteration 1: Requirements](https://github.com/JulyJun/pes/wiki/Iteration-1:-Requirements)
- [Iteration 2: Design](https://github.com/JulyJun/pes/wiki/Iteration-2:-Design)
- [Iteration 3: First Implementation](https://github.com/JulyJun/pes/wiki/Iteration-3:-Requirements)
- [Iteration 4: Design](https://github.com/JulyJun/pes/wiki/Iteration-4:-Design)

## Video
[video](https://youtu.be/VAbLKtJx9zQ?si=MEZPj44FYG7fRq6n)