# Development Log

This page documents the development of OpenSky, including completed work, technical decisions, challenges, lessons learned, and future improvements.

Development was initially streamed on Twitch through [@8BitSoftware](https://www.twitch.tv/8bitsoftware).

## Development Status

OpenSky is currently under active development.

The current version can:

- Display the current city
- Display the current temperature
- Convert temperatures between Celsius and Fahrenheit
- Display the current weather condition
- Display a weather condition icon
- Retrieve weather data using the OpenWeatherMap API

## Milestone Progress

- [x] Create the initial PyQt5 interface
- [x] Connect to the OpenWeatherMap API
- [x] Display current temperature
- [x] Add Celsius and Fahrenheit conversion
- [x] Display weather condition and icon
- [ ] Add secure API key storage
- [ ] Add additional weather information
- [ ] Add saved cities
- [ ] Add automatic weather updates
- [ ] Add multi-day forecast

---

## Development Log

### October 3, 2026 — Initial Development Stream (12 Hours)

**Session length:** Approximately 12 hours  
**Platform:** Twitch  
**Channel:** [@8BitSoftware](https://www.twitch.tv/8bitsoftware)  
**Focus:** Building the initial OpenSky weather application

#### Summary

During this development session, I created the foundation of OpenSky, a desktop weather application built with Python and PyQt5.

The application connects to the OpenWeatherMap API and displays current weather information for a selected city. This session focused on learning how to combine a graphical user interface with an external API and how to organize the application into a working desktop project.

#### Completed Work

- Created the initial OpenSky project
- Set up the Python development environment
- Built the initial PyQt5 graphical user interface
- Added a city input field
- Added controls for retrieving weather information
- Connected the application to the OpenWeatherMap API
- Retrieved current weather data
- Displayed the current city
- Displayed the current temperature
- Added Celsius and Fahrenheit temperature conversion
- Displayed the current weather condition
- Added weather condition icons
- Added a weather condition caption
- Created the initial GitHub repository
- Started documenting the project with a README and wiki

#### Concepts Practiced

- Python application structure
- PyQt5 widgets and layouts
- Signals and slots
- Handling button clicks
- Making HTTP requests
- Parsing JSON API responses
- Working with API keys
- Converting temperature units
- Updating GUI elements dynamically
- Handling errors from an external API
- Using Git and GitHub to organize a project

#### Challenges

- Learning how to connect the PyQt5 interface to the weather API
- Understanding the structure of the API response
- Updating multiple GUI elements from one API request
- Converting temperatures between Celsius and Fahrenheit
- Displaying the correct weather icon
- Handling invalid cities and failed requests
- Deciding how to organize future features
- Understanding how API keys should be protected

#### Lessons Learned

- External API responses should be checked before their values are used.
- User-friendly error messages are important when working with network services.
- Separating API logic from interface logic can make the project easier to maintain.
- API keys should not be committed to source control.
- Features are easier to manage when they are divided into smaller tasks.
- Documenting development decisions helps make future work easier.

#### Next Steps

- Add an API key input dialog
- Store the API key securely between sessions
- Improve API error handling
- Display humidity and wind information
- Add feels-like temperature and atmospheric pressure
- Add loading indicators
- Save multiple cities
- Add automatic weather updates
- Improve the application layout
- Add tests for weather data and temperature conversion

---

### October 5, 2026 — Development Stream (6.5 Hours)

**Session length:** 6 Hours
**Platform:** [Twitch, local development, GitHub, etc.]  
**Version or milestone:** [For example: v0.2 - Weather Details]

#### Summary

[Briefly describe what you worked on during this session.]

#### Completed Work

- [Completed task]
- [Completed task]
- [Completed task]

#### Changes Made

- [Describe an important code or interface change.]
- [Describe a configuration or documentation change.]
- [Describe a refactoring or architectural change.]

#### Challenges

- [Describe a problem or obstacle.]
- [Describe what required additional research or debugging.]

#### Solutions

- [Explain how the problem was solved.]
- [Mention any libraries, tools, or techniques that helped.]

#### Lessons Learned

- [What did you learn?]
- [What would you do differently next time?]

#### Testing

- [Describe what was tested.]
- [Mention any known issues.]
- [Record whether the feature works as expected.]

#### Next Steps

- [Next task]
- [Next task]
- [Next task]

#### Related Links

- [GitHub issue](https://github.com/YOUR_USERNAME/OpenSky/issues/NUMBER)
- [Pull request](https://github.com/YOUR_USERNAME/OpenSky/pull/NUMBER)
- [Stream recording or video link](https://www.twitch.tv/8bitsoftware)

---

## Future Development Log Template

### [Date] — [Short Description]

**Session length:** [Amount of time]  
**Platform:** [Twitch, local development, GitHub, etc.]  
**Version or milestone:** [For example: v0.2 - Weather Details]

#### Summary

[Briefly describe what you worked on during this session.]

#### Completed Work

- [Completed task]
- [Completed task]
- [Completed task]

#### Changes Made

- [Describe an important code or interface change.]
- [Describe a configuration or documentation change.]
- [Describe a refactoring or architectural change.]

#### Challenges

- [Describe a problem or obstacle.]
- [Describe what required additional research or debugging.]

#### Solutions

- [Explain how the problem was solved.]
- [Mention any libraries, tools, or techniques that helped.]

#### Lessons Learned

- [What did you learn?]
- [What would you do differently next time?]

#### Testing

- [Describe what was tested.]
- [Mention any known issues.]
- [Record whether the feature works as expected.]

#### Next Steps

- [Next task]
- [Next task]
- [Next task]

#### Related Links

- [GitHub issue](https://github.com/YOUR_USERNAME/OpenSky/issues/NUMBER)
- [Pull request](https://github.com/YOUR_USERNAME/OpenSky/pull/NUMBER)
- [Stream recording or video link](https://www.twitch.tv/8bitsoftware)