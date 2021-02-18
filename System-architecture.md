The application presents a very simple architecture. In short terms it is a python application running on a cloud server. The application should communicate with a GraphQL API through HTTP protocol, requesting data to deliver to a client which requested a specific bot command on the Discord interface. The full interaction can be illustrated by the following picture:

![](https://i.ibb.co/bgnK0wr/Untitled-Diagram.png)

The request is always a POST data sent to the endpoint `https://api.spacex.land/graphql/` which will retrieve a JSON object.

The project file structure:

```
.
├── Dockerfile
├── LICENSE
├── Makefile
├── README.md
├── ark
│   ├── environment
│   │   └── template
│   ├── requirements
│   │   ├── common.txt
│   │   └── development.txt
│   └── settings.py
├── core
│   ├── api_requests.py
│   ├── commands.py
│   ├── keep_alive.py
│   └── queries.py
├── docker-compose.yml
└── main.py
```

The main commands are written in `core/commands.py` each command executes aquery pointing the the mentioned url endpoint. The queries are written in `core/queries.py` module.