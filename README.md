# im-still-alive

project idea

```
im-still-alive/
├── README.md
├── src/StillAlive/
│   ├── Program.cs
│   ├── Worker.cs
│   ├── appsettings.json
│   ├── Checks/
│   │   ├── ICheck.cs
│   │   ├── UndervoltageCheck.cs
│   │   ├── SdCardCheck.cs
│   │   ├── TemperatureCheck.cs
│   │   ├── DiskSpaceCheck.cs
│   │   └── BotAliveCheck.cs
│   ├── Notifications/
│   │   └── DiscordNotifier.cs
│   └── State/
│       └── StateStore.cs
├── tests/StillAlive.Tests/
└── deploy/still-alive.service
```

checks the [OpenGLaDOS](https://github.com/QuantumChemist/OpenGLaDOS) bot on my Pi
