* Go to [ifttt.com](https://ifttt.com) and create a new account
![ifttt](https://github.com/opencarecc/opencareWorkshopIoT/blob/wiki_pics/wiki_pics/ifttt01.png?raw=true)
* Click on "My Applets"
* And "New Applet" button
![new applet](https://github.com/opencarecc/opencareWorkshopIoT/blob/wiki_pics/wiki_pics/ifttt02.png?raw=true)
* Click on “this”
![THIS](https://github.com/opencarecc/opencareWorkshopIoT/blob/wiki_pics/wiki_pics/ifttt03.png?raw=true)
* Search and select “Webhooks”
![webhooks](https://github.com/opencarecc/opencareWorkshopIoT/blob/wiki_pics/wiki_pics/ifttt04.png?raw=true)
* Connect “Webhooks”
![connect webhooks](https://github.com/opencarecc/opencareWorkshopIoT/blob/wiki_pics/wiki_pics/ifttt05.png?raw=true)
* Choose the “Receive a web request” trigger
![choose trigger](https://github.com/opencarecc/opencareWorkshopIoT/blob/wiki_pics/wiki_pics/ifttt06.png?raw=true)
* Give the event the name "button_pressed"
* And Create trigger
![create trigger](https://github.com/opencarecc/opencareWorkshopIoT/blob/wiki_pics/wiki_pics/ifttt07.png?raw=true)
* Now click on “that”
![THAT](https://github.com/opencarecc/opencareWorkshopIoT/blob/wiki_pics/wiki_pics/ifttt08.png?raw=true)
* Choose “Email”
![choose email](https://github.com/opencarecc/opencareWorkshopIoT/blob/wiki_pics/wiki_pics/ifttt09.png?raw=true)
* Choose the “Send me an email” action
![choose action](https://github.com/opencarecc/opencareWorkshopIoT/blob/wiki_pics/wiki_pics/ifttt10.png?raw=true)
* Leave everything unchanged (please note _EventName_ will listen to the event name chosen before, in our case "button_pressed") and Create Action
![create action](https://github.com/opencarecc/opencareWorkshopIoT/blob/wiki_pics/wiki_pics/ifttt11.png?raw=true) 
* Review and click Finish
![finish](https://github.com/opencarecc/opencareWorkshopIoT/blob/wiki_pics/wiki_pics/ifttt12.png?raw=true)
* Click on “Webhooks” breadcrumb
![webhooks](https://github.com/opencarecc/opencareWorkshopIoT/blob/wiki_pics/wiki_pics/ifttt13.png?raw=true)
* Click on the "Documentation" button
![documentation](https://github.com/opencarecc/opencareWorkshopIoT/blob/wiki_pics/wiki_pics/ifttt14.png?raw=true)
* Copy the Key
![webhooks key](https://github.com/opencarecc/opencareWorkshopIoT/blob/wiki_pics/wiki_pics/ifttt15.png?raw=true)
* Open [Sketch03](https://github.com/opencarecc/opencareWorkshopIoT/blob/wiki_pics/sketches/sketch03/sketch03.ino)
* Add your code (MAC address)
![sketch03](https://github.com/opencarecc/opencareWorkshopIoT/blob/wiki_pics/wiki_pics/sketch03.png?raw=true)
* Paste the KEY in IFTTT_Key
* (eventually change IFTTT_Event to match with your Event_name)
* Upload!
![sketch03](https://github.com/opencarecc/opencareWorkshopIoT/blob/wiki_pics/wiki_pics/sketch03_b.png?raw=true)
* Open Serial Monitor
* Push the button!
![sketch03 serial monitor](https://github.com/opencarecc/opencareWorkshopIoT/blob/wiki_pics/wiki_pics/sketch03_serialmonitor.png?raw=true)
* Now go check your Inbox (of the email you used to register to IFTTT), YOU GOT MAIL :)

_**[Step 4 - Send an email with sensor values if a sensor is triggered >](https://github.com/opencarecc/opencareWorkshopIoT/wiki/Step-4-Send-an-email-with-sensor-values-if-a-sensor-is-triggered)**_