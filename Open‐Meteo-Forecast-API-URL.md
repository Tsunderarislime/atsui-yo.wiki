# Getting the Open-Meteo Forecast API URL
## [Click this link to go to the Forecast API](https://open-meteo.com/en/docs)
Once you are there, you will need to enter your location and select a bunch of parameters.

## Hourly Weather Variables
- ☑️ **Temperature (2m)**
- ☑️ **Weathercode**
### Additional Variables
- ☑️ **Is Day or Night**

![Location + Hourly](https://i.imgur.com/PSOEpaj.png)
On the top right, you can search for your location and it will automatically fill out the **Latitude** and **Longitude** boxes.

## Daily Weather Variables
- ☑️ **Weathercode**
- ☑️ **Maximum Temperature (2m)**
- ☑️ **Minimum Temperature (2m)**

![Daily](https://i.imgur.com/Jx4Tx24.png)

## Settings
- **Current weather with temperature, windspeed and weather code**
- **Timezone**: `Automatically detect time zone`

![Settings](https://i.imgur.com/mujFtEG.png)

## Preview and API URL
![API URL](https://i.imgur.com/kI0tDJG.png)
### **COPY THE API URL!!!** This is what the bot needs to operate.

As an example, here is a valid URL that will request weather data for the city of Tokyo:

`https://api.open-meteo.com/v1/forecast?latitude=35.6895&longitude=139.6917&hourly=temperature_2m,weathercode,is_day&daily=weathercode,temperature_2m_max,temperature_2m_min&current_weather=true&timezone=auto`

When opened in your web browser, it should look kind of like this:

![Request in browser](https://i.imgur.com/QKVX6P6.png)