# API architecture

![x (2) (2)](https://github.com/user-attachments/assets/7e193821-3d54-4851-888e-f2d8fed5c983)

### API gateway 
To handle the load before reach the lambda and provide protection to the each and every endpoint.

### Lambda function 
* Handing all the api that user sends 
* Uses **container image** to create the server 
* The image can runs on both lambda as well as normal server (You can configure to run on EC2 instance when setting up environment variable)
* **JavaScript** is the programming language
* **Express JS** is the framework
* Implements with *serverless-http* package that helps to run on lambda


# About API

## Main Endpoints

* [Users](https://ymi25x4vfsbxhmrqhdrclmpnci0scxko.lambda-url.us-east-1.on.aws/api-docs/#/Users)
* [Trains](https://ymi25x4vfsbxhmrqhdrclmpnci0scxko.lambda-url.us-east-1.on.aws/api-docs/#/Trains)
* [Stations](https://ymi25x4vfsbxhmrqhdrclmpnci0scxko.lambda-url.us-east-1.on.aws/api-docs/#/Stations)
* [Routes](https://ymi25x4vfsbxhmrqhdrclmpnci0scxko.lambda-url.us-east-1.on.aws/api-docs/#/Routes)
* [Schedules](https://ymi25x4vfsbxhmrqhdrclmpnci0scxko.lambda-url.us-east-1.on.aws/api-docs/#/Schedules)

## Schemas


| **Model**        | **Description** |
|--|--|
| **Train**        | Representation of the train that is going through the track.|
| **TrainInput**   | Input model for creating or updating train details.|
| **TrainLive**    | Representation of the live train currently riding. <br> Updated every 5 minutes by a specific Lambda function.<br> Not updated by users or the train directly.|
| **TrainLiveLog** | Stores the data received from the train's IoT device.|
| **Station**      | Representation of a station.|
| **StationInput** | Input model for creating or updating station details.|
| **Route**        | Representation of the route or train track (the pathway of the train).|
| **RouteInput**   | Input model for creating or updating route details.|
| **Schedule**     | Representation of the schedule for when the train is set to run on a specific track at a specific time.|
| **ScheduleInput**| Input model for creating or updating schedule details.|
| **Device**       | Sub-model representing the engine's device and the device authorized users have.|
| **GeoLocation**  | Sub-model used to store location data. This model is shared by the station, route, and other models.|
