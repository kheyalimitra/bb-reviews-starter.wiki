# Blue Green deployment

## What is Blue Green deployment?
Blue-green deployment is a technique that reduces downtime and risk by running two identical production environments called Blue and Green. At any time, only one of the environments is live, with the live environment serving all production traffic. By running two identical production environments that are called “blue” and “green”, you can perform a blue-green deployment, which will eliminate the downtime and risk for your system.
Prerequisites
•	A classical blue-green deployment of stateless applications modeled as an MTA is supported.
•	If there are database changes between versions, you may use Blue-Green Deployment of Multitarget Applications (MTA) with Database Changes

## Procedure
1.	Deploy your initial MTA (the blue version) by executing the cf bg-deploy <your-mta-archive-v1> command.
This will:

o	create new applications
If there are already installed applications, “blue” will be added to the existing application names.

o	create productive routes to the blue applications
 
2.	Deploy your updated MTA (the green version) by executing the cf bg-deploy <your-mta-archive-v2> command.

The first action is that all MTA services are updated. The changes between the old and the new versions must be compatible. For example, the changes between the old and the new versions of the database tables, UAA configurations and so on.
This will:

o	create new applications adding “green” to the existing application names

o	create temporary routes to the green applications
 
o	interrupt the process showing a message, such as: Output Code
### Process needs additional user input
### Use "cf bg-deploy -i 469520 -a resume" to resume the process
### Use "cf bg-deploy -i 469520 -a abort" to abort the process
3.	Test the green version using the temporary routes
4.	If you do not want to make the green version available, stop the process. 

Note that this will not automatically remove the green versions and the temporary routes. If you want to make it productive, choose Resume.

This will:

o	map the productive routes to your green versions

o	delete the temporary routes

o	delete the “blue” applications, which were productive before
 



