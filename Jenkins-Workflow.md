



----------

##Github



- Create a github project using the format `docker-Project` as repository name.

![](http://i.imgur.com/rgJ85yb.jpg)



----------

- Next step is to go into the repository settings - Collaborators & teams and add Docker Team



![](http://i.imgur.com/bDwBEKC.jpg)



----------

- Now copy the files from [https://github.com/linuxserver/docker-devtemplates](https://github.com/linuxserver/docker-devtemplates) across to the new repository (omitting the templates root folder)



----------

##Jenkins



- Go to [http://ci.linuxserver.io/view/All/](http://ci.linuxserver.io/view/All//) and login with your github credentials.

- Click on Docker



![](http://i.imgur.com/sXBZAFA.jpg)



----------



- Click on Development



![](http://i.imgur.com/70mcRNl.jpg)



----------



- Click on New Item



![](http://i.imgur.com/7isHo3J.jpg)



----------



####Fill In the Information



- Item Name `Example`

- Ensure Copy Existing Item is selected, and paste in `Templates/NewProjectTemplate` (Capitalisation must be exactly the same)

- Click OK

 

![](http://i.imgur.com/oDGbUSA.jpg)



----------

####Next screen there are three bits of information to be filled in.



#####Github Project

- `https://github.com/linuxserver/docker-example`



#####Source Code Management

- Repository URL     `https://github.com/linuxserver/docker-example`



#####Docker Build & Publish

- Repository Name `linuxserver/example`



⧸⧸![](http://i.imgur.com/3iIsxuT.jpg)



----------




⧸⧸
#####Then Save

- Click enable



![](http://i.imgur.com/fqPzlgk.jpg)



----------





#####Go back into configuration



- Ensure Build when a change is pushed to GitHub is selected. (This has to be done after enabling the project)



![](http://i.imgur.com/4b0NECt.jpg)



----------



##Github

Check that the webhook is correct (It should be automatically filled in) 



- Settings  

- Webhooks & Services

 `http://ci.linuxserver.io:8080/github-webhook/`



![](http://i.imgur.com/1uWW6st.jpg)



----------

##Now you can work on your Github project.



![](http://i.imgur.com/OFIo6qN.jpg)



----------





##When finished 

- Make sure the readme.md is updated 

- Get Lonix or Sparklyballs to audit the project.  If neither are going to be available within a reasonable time then please speak to IronicBadger.

- Go back to Jenkins and select your project

- Click Move

 

![](http://i.imgur.com/PmoDhuL.jpg)



----------





- Select Jenkins >> Docker >> Released

- Click Move



![](http://i.imgur.com/CZWeSeb.jpg)



----------

- Untick Skip push under Advanced in the Docker Build and Publish Section

![](http://i.imgur.com/S6EBEka.png)


Please ensure that the readme.md is copied across to docker hub.


##Drink Beer



![](http://i.imgur.com/7M2XU9k.jpg)



----------



    













<!--se_discussion_list:{"nIlyW7heU6F0d3x5g4JZvsyZ":{"selectionStart":1493,"type":"conflict","selectionEnd":1607,"discussionIndex":"nIlyW7heU6F0d3x5g4JZvsyZ"}}-->