# Python FastPass

# Introduction

This project is a, in progress, python implementation of the original Disney FastPass system. It is comprised of two parts, a client and a server. 

Clients represent rides, they have a name and a service rate. This service rate represents the number of guests per hour the ride can support. Rides send requests to issue and redeem FastPasses to the FastPass server. 

The server manages a local document database to track guests, by guest number, and determine whether or not they can redeem, or, be issued a FastPass. Multiple rides can operate simultaneously through a single FastPass server.

# Usage
## Client
### Running:
To start a FastPass Client (ie. a ride), enter the following command in the root directory:
```
python3 Client/fpClient.py [Ride Name] [Service Rate]
```

### Commands:
To request or use a new FastPass in a terminal running a client, use the following command:
```
[New/Redeem]/[GuestID]
```

## Server

To start the FastPass Server, enter the following commands in the root directory:
```
python3 Server/initialiseDatabase.py

python3 Server/fpServer.py
```

## Database

The database is a simple document database, built using the tinyDB Python library. Initialize the database before running the server by entering the following in the root directory:


```
python3 Server/initialiseDatabase.py
```

# Acknowledgements

I'd like to acknowledge the youtube channel Defucntland, specifically their video, [Disney's FastPass: A Complicated History](https://www.youtube.com/watch?v=9yjZpBq1XBE), deep diving the history of Disney's FastPass system, as the main source for the information used to develop this system. I recommend watching that video to anybody, regardless of their interest in Disney itself.