# Query Generator Learning

Initially starting off the project to build a Mongo Query generator. This was expanded into both both `mongo` and vanilla `sql`. Sprinkled with the idea of ChatGPT.  

## Frontend

During the initial steps of the project, the main goal was to see how much I was learn React but ended up testing ChatGPT's capability in building me a UI. I am still far from actually being a React Dev. However, I did pick up a lot about React and can now understand the basics.  Paired that with NodeJS, I wanted to do some backend development with something new also. 

## Backend 
My backend engineering knowledge really relies on Python for the most part, however I was able to pick up node quite quickly. I did however, struggle a little on how the response handling worked in NodeJS but it wasn't that big of a deal to figure out in the long run. 

## ChatGPT

The most fun part was ChatGPT and LangChain. Initially, I was going to just get ChatGPT's response, which I think I could have but without LangChain, I ran into the issue of ANY input being passed through my UI and API into ChatGPT.  This was easily remediated by LangChain's Prompt Templating. I decided to use LangChain to designate a standard template to be passed into ChatGPT's API that the user wouldn't be able to control from the UI perspective.  Whatever they entered will be passed into ChatGPT in a standardized format related to database querying. The endpoints will also only return the code and nothing else. This allowed me to only show the Query output from ChatGPT onto the UI with the help of LangChain.

## Verdict

React is a fun framework to use to learn FrontEnd, however, this will still require some practice from me. I haven't had the opportunity to incorporate props into this project. Which I technically still can but I want to have a project that I can actually mark as complete for once. 

NodeJS wasn't as difficult as I thought although I did only create very specific and barebones server that got the job done. 

LangChain is incredibly cool and finally being able to use an API simply from the documentation was a breathe of fresh air.

GG, 
Closing this one out