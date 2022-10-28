On the server we have reusable scripting in the form of script includes. On the client, it is not that straightforward, mainly because it involves shipping the script from the server to the client.

Buried in this nice video is the way to do it: https://www.youtube.com/watch?v=ArV5RTjagHM

1- create a ui script
The ui script needs to be active, and type = All (still need to explore other settings)
The ui script then acts as a library - all functions in it will be shipped to the client and available within every portal theme it is connected to

2- connect ui script to a theme
Go to Service Portal > Themes and select the appropriate theme; baseline it is La Jolla.
Click 'New' in the JS includes related list. It opens a sp_js_include-record, which connects a ui script to a theme.
 

