This is a cricket scoring application. 
The purpose is to provide current and required run rate (if team is chasing)   
  
Inputs  
- Total no of overs in the match  (mandatory, either 20 or 50)
- Target (optional, between 1 and 500)
- Current Over  e.g. 5.3 
- Current Score e.g. 48   
    
Directly entering values for Target, Current Over and Current Score should only be possible via a custom popup which should show up when user clicks on that field.   
Target, Current Over and Current Score should have an 'X' button to clear the values.     
Next to 'Current Over' should be '+1b' which should add one ball to the currrent over  
Next to 'Current Over' there should be a text which shows the current over running. So for e.g. if current over is 5.2, it should say 6th over in progress.   
Next to 'Current Score', there should be 7 buttons -> '+0', '+1', '+2', '+3', '+4','+5','+6', 'wd', 'nb'  
Clicking on any of the numbered buttons should increase the score accordingly and also increase current over by one ball.   
'wd' and 'nb' should increase score by 1 but not increase the 'Current Over'

  
Outputs  
- Current runrate (single decimal only) 
the following outputs will come into play only if Target is provided
- Required run rate (single decimal) 
- No of balls left  
- Required runs to win

Save inputs to local storage so values are shown on page refresh
Ensure there is a Clear All option to clear all inputs.   
  
 

This will be a single page application with no backend. 
The layout should be responsive but optimized for mobile phones.   
It should work for desktop and tablets also  
There should be no vertical or horizontal scrolling   

git should be enabled for the project. 