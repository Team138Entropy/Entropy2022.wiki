Entropy 2023 Initial Scouting System Design – 2023

*all of this is a work in progress and subject to discussion

Overview

The goal of this project is to develop a completely maintainable scouting pipeline to use throughout the 2023 Season. Constant data feedback of teams we are seeing in matches have helped us win entire competitions. Understanding what a competing robot does, how they typically lineup, what they typically score helps our drive team make decisions prior to each match. This information will also help us generate a picks 1 through 24 ranking system to pick from when it comes to alliance selections.

A user interface will be required to allow team members to easily enter in data. Typically we have found reliably watching more than 1 robot at a team is very hard, and it is preferred that in a 6 robot match we have 6 members of our team scouting. This means it must be very intuitive and easy to scout.

Technology Stack [TBD]

In the past we have used various technologies such as Firebase and React, which have worked great. These are viable options for this as well.

Language – Python? Java? Javascript?

User interface – Web App based user interface with Flask (python web framework), or Django (python web framework). User Interface code will be JS/HTML/React

Database – We will need someway to statically store this information. Firebase? MongoDb? MySql? All of these interface to python

Other Technology – Docker? Containers?

Milestones

-       Discuss this document

-       Create a few different python classes with properties and functions that we would care about. Once we have these classes well defined, we can write controls to easily put the information in the class into a database

o    Robot Python Class

§   Properties:

·         Team Number

·         Teleop Score

·         Auto Score

·         Auto Lineup Position

·         Notes

o    Match Python Class

§   Properties:

·         Teams[]

·         RedTeam[]

·         BlueTeam[]

·         MatchScore

·         MatchWinner

o    Competition Python class

-       Create code that will allow this to be saved to a database and retrieved from a database

-       Create code that can query the database to look for certain things

o    “Get me all of 138’s matches”

o    “Get me data for Q2”

o    “Who is the Top Ranked in Teleop Points”

-       Create an Initial User Interface Design

o    Well designed for a smartphone

-       Begin Building User Interface

o    Data Entry Page for Each Match

o    Realtime Updating Rankings

 

Inspiration

1678’s Scouting Whitepaper about their systems design

https://www.citruscircuits.org/uploads/6/9/3/4/6934550/2022_whitepaper.pdf