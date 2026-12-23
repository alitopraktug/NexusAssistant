# NexusAssistant

A Windows desktop assistant in C++ that brings tasks, reminders, finance, weather and sports into one window.

## Features

- Tasks, schedule, reminders and special days
- Income and expense log, portfolio tracking
- Vehicle service and workout tracking
- Weather from Open-Meteo and football scores from ESPN, fetched with WinHTTP and cached locally
- Command box that turns short sentences into tasks

## Built with

C++, Win32 API, GDI+, WinHTTP and the ICBYTES (ICB) GUI library, in Visual Studio.

## Structure

| File | Responsibility |
|---|---|
| `main.cpp`, `app.h` | Start-up and shared state |
| `pages.cpp`, `forms.cpp`, `ui.cpp`, `graphics.cpp` | Screens, input forms and drawing |
| `data.cpp` | Saving and loading local data |
| `weather.cpp`, `sports.cpp` | Online data and caching |

## Run

Open `NexusAssistant/NexusAssistant/NexusAssistant.sln` in Visual Studio and build for x64. The ICBYTES library is not included and must be installed separately.

The app keeps its data in plain text files next to the program. They are created on first use and are ignored by Git.

## Authors

Developed by [alitopraktug](https://github.com/alitopraktug) and Efe Bora.
