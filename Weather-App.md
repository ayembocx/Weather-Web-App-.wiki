Welcome to the Weather-Web-App- wiki!

This project was to build a weather web app that uses Api's to access the current local weather of the user.

The first user story was to see the weather in my current location. First I used the ipinfo.io api to access the user's coordinates. You can see how in the code snippet below.

    `$.getJSON('https://ipinfo.io', function(d){
  loc = d.loc.split(',');
    console.log(loc);
  console.log('the locations are: '+ loc[0] + ' and: '+ loc[1]);`

After getting the coordinates I utilized Free Code Camp's weather Api to display the current weather.

    `$.getJSON('https://fcc-weather-api.glitch.me/api/current?lat=' + loc[0] + '&lon='+ loc[1], function(data){
       var run=1;
      console.log('the data is: ',data);
      currentLocation = data.name;
      country = data.sys.country;
      currentWeather = data.weather[0].description;
      temp = data.main.temp_min;
      temp2 = temp =  Math.round((temp * (1.8) + 32));`

Then to display the new properties I inserted them into my html as so: 

`
       $('.weather-text-location').text(currentLocation);
       $('.weather-text-weather').text(currentWeather);
       $('.weather-text-temperature').text(temp + ' °'+celsius );`

The next user story was to display an icon or background image based on the weather. I did this by collecting a host of icons that matched possible weather results. I then gave them all the same class but different Id's. Then I set their display to be none so that all of the icons were hidden initially.

Then I created a function that would display a specific icon based on its weather property. As so:   

   `function display() {
         
         switch(true){
           case currentWeather.indexOf('rain')!==-1 : 
             $('#rain').fadeIn(700);
             break;
             
           case currentWeather.indexOf('few clouds')!==-1 : 
             $('#sun-cloud').fadeIn(700);
             break;
             
             case currentWeather.indexOf('scattered clouds')!==-1 : 
             $('#sun-cloud').fadeIn(700);
             break;
             
             case currentWeather.indexOf('broken clouds')!==-1 : 
             $('#sun-cloud').fadeIn(700);
             break;
             case currentWeather.indexOf('clouds')!==-1 : 
             $('#cloudy').fadeIn(700);
             break;
           
             
             
           case currentWeather.indexOf('thunderstorm')!==-1:
             $('#thunderstorm').fadeIn(700);
             break;
             
           case currentWeather.indexOf('clear')!==-1: 
             $('#sunny').fadeIn(700);
             break;
             
           case currentWeather.indexOf('drizzle')!==-1:
             $('#drizzle').fadeIn(700);
             break;
             
           default : 
             $('.icon').hide();
             break;
             
                              }
             
       }
        
       
      display();`

After this the last user story was to toggle between Fahrenheit and Celsius based on a click. I accomplished this by creating two functions that would change the data to either fahrenheit or celsius based on initial conditions. 

    `function toFahr() {
         
         temp =  Math.round((temp * (1.8) + 32));
         celsius = 'F';
         $('.weather-text-temperature').text(temp + ' °'+celsius );
         
       }
    
       function toCels() {
         temp =  Math.round(((temp-32)/1.8));
         celsius = 'C';
         $('.weather-text-temperature').text(temp + ' °'+celsius );
       }`

Then to make it clickable I did: 

    `$('.weather-text-temperature').text(temp2+' °'+celsius).on('click',function () {
         
    if(celsius==='C'){
          toFahr();
        } else {
          toCels();
        }
         
       });`

The full code is in the code subsection