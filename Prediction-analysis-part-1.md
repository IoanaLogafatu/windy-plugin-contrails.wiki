In simple terms, the pressure and temperature of the air outside an aircraft determine whether a contrail will form. The amount of moisture in the air also plays a part, which will be covered shortly.

The second table provides atmospheric conditions at vertical intervals of 1,000ft, ranging from 20,000ft to 45,000ft. Let's focus on an altitude of 26,000ft, a typical flight level for airliners as seen on flight trackers.

![Flight level FL260](https://github.com/IoanaLogafatu/windy-plugin-contrails/assets/167653360/a7ea5c08-a5a9-49c4-98b1-19fad3e45460)

The first four columns show the forecast data and what would be measured outside the aircraft: altitude, air pressure, temperature, and relative humidity. The remaining columns are calculated from these figures using the Appleman Chart for Contrail Formation. We will cover the Appleman Chart in detail later, but the middle column is the important one for now.

The figure of -46°C is the cut-off for contrail formation. If the actual temperature is colder than -46°C, contrails will form. If the temperature is warmer, no contrails will form.

![A26000](https://github.com/IoanaLogafatu/windy-plugin-contrails/assets/167653360/1e18555b-03f1-4c6c-997a-22b50ffd73d1)

The outside temperature was -32C, so the conditions were too warm for contrail formation.

If we examine a second flight at an altitude of 39,000ft, we can see the Appleman cut-off at -52C. 

![39000](https://github.com/IoanaLogafatu/windy-plugin-contrails/assets/167653360/ae7e96b3-1ea9-4413-9657-8c26fc2ff932)

This time, the outside temperature, -56C,  is colder than the Appleman cutoff, so contrails will form.
![A39000](https://github.com/IoanaLogafatu/windy-plugin-contrails/assets/167653360/c7cb7c16-09ac-4223-8f56-eaab17cbf165)

Using the Appleman Chart, we can determine if a contrail will form based on the temperature, pressure, and humidity at a given flight level. Flight level pressure varies with weather conditions, making the Appleman cut-off point a complex relationship between these factors. We will explore the full vertical range in detail on the next page.