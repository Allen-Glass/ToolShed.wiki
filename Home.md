LFT (Looking for Tools). This is a practice repo where I test out Azure Resources as well as to help improve my design patterns. The goal is to simulate handling the backend service of a redbox specializing in delivering tools. I am simulating using Azure IoT Hub, Apple Push Notification Services, Firebase Messaging, Azure Queues, Entity Framework Core with Azure SQL Db, and more!

The general idea is you want to be able to provide tool rentals to individuals. Some guiding principals...
1. The tool dispenser is owned by buyers (where anyone can buy)
2. Tool rentals charge at a consistent rate per hour or per day. This rate is set by tool dispenser owner.
3. The tool dispenser keeps items in lockers.
4. Lockers can be opened via mobile device where user placed order.
5. Late returns add increased rate. Pass the buying price of tool * 1.5 and you own the tool. 
6. If a tool is not returned, allowed owners to have auto order take place on existing tool.
7. Users need to be able to submit damaged tool reports
8. Users need to leave feedback on dispenser and tool they rented