# Welcome to the weather wiki!
This is a project to track barometric pressure and temp over a period of time.  To take the measurements I'm using an arduino nano and a bmp280 sensor.  I have a netbook running linux to read the output from the serial port.  Using python code it reads the output, adds a date-time stamp and writes it to a file as a comma separated value every 10 minutes.  A new file is created every day at midnight.

## Ideas and improvements:
### Bad Temperature readings
  I've seen a lot of inaccurate temp readings.  I might have damaged the sensor while soldering it to the board.

### Automate output to a graph.  
  Right now I take the individual files and combine them into a single monthly file, which I then import into an excel spreadsheet.  I then graph the information.  I'd like to create a method to automate this and maybe put it into a webpage