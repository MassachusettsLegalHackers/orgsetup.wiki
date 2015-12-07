Set Up API on Project Heroku Server Guide 1:

<img width="619" alt="screen shot 2015-12-07 at 1 31 57 pm" src="https://cloud.githubusercontent.com/assets/8837791/11635767/b664ea3a-9ce6-11e5-8554-0429bb098b6d.png">

Action: Deploy client and server side code base and web server into Heroku:

1. Install Git command line: download the dmg file from  
	http://git-scm.com/download/mac
<img width="619" alt="screen shot 2015-12-07 at 1 31 57 pm" src="https://cloud.githubusercontent.com/assets/8837791/11635767/b664ea3a-9ce6-11e5-8554-0429bb098b6d.png">

       
2.  Get the client and server side code onto your local machine’s working directory of your choice  from the Kantara GitHub Repository folder: CISWG
	https://github.com/KantaraInitiative/CISWG 	
	

3. Use cd command to go into  CISWG/ConsetReceipt/mvcr

4. Now, we’ll make ‘mvcr’ as a local git repository (and later we will push them into remote) using git init command, as follows:


5. Add a file named called Profile into mvcr directory with the following line on the top

web: 	node server.js
 
6. commit your repository but they are still in local repo:



7. Create a git account if you dont already have one. Create a heroku account if you dont already have it. Download Heroku toolbelt from the location below:

https://toolbelt.heroku.com/

8. From mvcr directory where you currently are, login into heroku 


9. Create heroku remote with git called ‘heroku-mvcr’ 

10.  Push committed repo into that remote


11. Url to your App is :
https://boiling-caverns-7193.herokuapp.com

which can be pointed to DNS reolver ( Mark Lizar is contact of this)

12 . Make sure at least one instance of your just deployed server is running by applying the following command:


13. Create a Consent receipt to test that deployment is working at


https://boiling-caverns-7193.herokuapp.com
