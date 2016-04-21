# Sensors

## DHT11
[http://playground.arduino.cc/Main/DHT11Lib](http://playground.arduino.cc/Main/DHT11Lib)

[http://www.ebay.co.uk/sch/i.html?_from=R40&_sacat=0&_nkw=DHT11+Digital+Temperature+Humidity+Sensor+Module&_sop=15](http://www.ebay.co.uk/sch/i.html?_from=R40&_sacat=0&_nkw=DHT11+Digital+Temperature+Humidity+Sensor+Module&_sop=15)

[http://www.micro4you.com/files/sensor/DHT11.pdf](http://www.micro4you.com/files/sensor/DHT11.pdf)

The DHT11 Humidity & Temperature Sensor is simple to use with above library, power, ground and one signal.

## BMP180

[http://www.ebay.co.uk/sch/i.html?_odkw=DHT11+Digital+Temperature+Humidity+Sensor+Module&_sop=15&_osacat=0&_from=R40&_trksid=p2045573.m570.l1311.R1.TR2.TRC1.A0.H0.Xbmp180.TRS0&_nkw=bmp180&_sacat=0](http://www.ebay.co.uk/sch/i.html?_odkw=DHT11+Digital+Temperature+Humidity+Sensor+Module&_sop=15&_osacat=0&_from=R40&_trksid=p2045573.m570.l1311.R1.TR2.TRC1.A0.H0.Xbmp180.TRS0&_nkw=bmp180&_sacat=0)


this was a little more tricky as not all libraries worked even on Arduino. found this tutorial.

[https://learn.sparkfun.com/tutorials/bmp180-barometric-pressure-sensor-hookup-](https://learn.sparkfun.com/tutorials/bmp180-barometric-pressure-sensor-hookup-)

It is controlled with I2C interface but needs to be read in a certain way and calculations carried out on the values.
See my test sketches.
