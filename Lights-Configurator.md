Lights Configurator
===================

The Lights Configurator is used to setup ANT+ lights that are paired to the Garmin device, so that the correct light mode names and beam icons will be displayed on the screen. Additionally, it can be also used to setup the Smart control mode, which automatically controls the lights based on the configured filters.

## Garmin device and units

[[https://github.com/maca88/SmartBikeLights/blob/master/Source/light-configurator/images/DeviceAndUnits.png]]

In order to create a valid configuration, we first need to select the `Garmin device` where the Smart Bike Lights data field is installed. Optionally, the `Units` and `Time format` values can be changed, in case the default ones are not known to you. After selecting `Garmin device` the following sections will be displayed:

- [Global Filters](#global-filters)
- [Headlight Configuration](#headlighttaillight-configuration)
- [Taillight Configuration](#headlighttaillight-configuration)
- [Lights Configuration](#lights-configuration)

## Global filters

[[https://github.com/maca88/SmartBikeLights/blob/master/Source/light-configurator/images/GlobalFilters.png]]

Global filters are used to configure the Smart control mode (automatic lights control), so in case you won't use it, skip to the next section. With global filters we can specify one or multiple filters when the configured lights can be turned on. Filters are grouped into groups (filter groups) and in order a filter group to be matched, all filters inside the group need to be matched. When any of the filter groups is matched, then the light mode will be determine by the filters in the Headlight/Taillight Configuration section, otherwise the lights won't be turned on.

For creating a filter, we need to first create a group filter by pressing on the `Add Filter Group` button, which will create an empty group where filters can be added with the `Add Filter` button. Note that a filter group must have at least one filter. In the filter we need to specify the filter type that we want to use and afterwards fill the required fields of the selected filter.

Below are listed some examples on how they can be used:

- [Turning lights on only when an activity is started](https://maca88.github.io/SmartBikeLights/?c=MSwxIToxSF0wIzQ1ODc1MjAsMTk2NjQxIzEsMSE6MToxOjFEPTEjNjI5MTQ2MSwxNDA5NDgyNzUzIzEsMSE6MTo3OjFEPTEjNyw2OklvbiBQcm8gUlQhMiw6LTEsT2ZmOjAhMSxIaWdoOjEhMSxNZWRpdW06MiExLExvdzo1ITEsRGF5IEZsYXNoOjYzITEsTmlnaHQgRmxhc2g6NjIjNyw2OkZsYXJlIFJUITIsOi0xLE9mZjowITEsRGF5IFN0ZWFkeToxITEsTmlnaHQgU3RlYWR5OjUhMSxEYXkgRmxhc2g6NyExLEFsbC1EYXkgRmxhc2g6OCExLE5pZ2h0IEZsYXNoOjYzIzA6OiMwOjAjQjI3MTMjMSMxIzAjMA==)
- [Turning lights on only when an activity is recording AND the time is between sunset and sunrise](https://maca88.github.io/SmartBikeLights/?c=MiwxIToySF0yRXMwLHIwIzQ1ODc1MjAsMTk2NjQxIzEsMSE6MToxOjFEPTEjNjI5MTQ2MSwxNDA5NDgyNzUzIzEsMSE6MTo3OjFEPTEjNyw2OklvbiBQcm8gUlQhMiw6LTEsT2ZmOjAhMSxIaWdoOjEhMSxNZWRpdW06MiExLExvdzo1ITEsRGF5IEZsYXNoOjYzITEsTmlnaHQgRmxhc2g6NjIjNyw2OkZsYXJlIFJUITIsOi0xLE9mZjowITEsRGF5IFN0ZWFkeToxITEsTmlnaHQgU3RlYWR5OjUhMSxEYXkgRmxhc2g6NyExLEFsbC1EYXkgRmxhc2g6OCExLE5pZ2h0IEZsYXNoOjYzIzA6OiMwOjAjQjI3MTMjMSMxIzAjMA==)
- [Turning the lights on only when an activity is recording OR the speed is greater than 20 km/h](https://maca88.github.io/SmartBikeLights/?c=MiwyIToxSF0yIToxQ101LjU1NTU2IzQ1ODc1MjAsMTk2NjQxIzEsMSE6MToxOjFEPTEjNjI5MTQ2MSwxNDA5NDgyNzUzIzEsMSE6MTo3OjFEPTEjNyw2OklvbiBQcm8gUlQhMiw6LTEsT2ZmOjAhMSxIaWdoOjEhMSxNZWRpdW06MiExLExvdzo1ITEsRGF5IEZsYXNoOjYzITEsTmlnaHQgRmxhc2g6NjIjNyw2OkZsYXJlIFJUITIsOi0xLE9mZjowITEsRGF5IFN0ZWFkeToxITEsTmlnaHQgU3RlYWR5OjUhMSxEYXkgRmxhc2g6NyExLEFsbC1EYXkgRmxhc2g6OCExLE5pZ2h0IEZsYXNoOjYzIzA6OiMwOjAjQjI3MTMjMSMxIzAjMA==)


## Headlight/Taillight Configuration

[[https://github.com/maca88/SmartBikeLights/blob/master/Source/light-configurator/images/LightConfiguration.png]]

The headlight and taillight configuration sections are used to setup ANT+ lights that are paired to the Garmin device. In case only one light is paired, then only the section for the light type that is paired (headlight/taillight) should be filled and the other must remain empty. After selecting the light, additional settings will be displayed depending on the Garmin device. In case the Garmin device is an Edge with a touch screen, the `Light panel` will be displayed, where it is possible to modify the light panel, which is displayed when setting the data field to a "1 Field Layout" (full screen) or in case the Garmin device has more than 32KB of memory and supports CIQ 3.2, `Light settings` will be displayed where it is possible to modify the menu items that are displyed when using the data field settings. For configuring the Smart control mode, there are two settings that are responsable to determine the light mode:
- Default mode
- Filter groups

Default mode is the fallback light mode, when none of the filter groups is matched. Filter groups contains a group of filters, which are used by the Smart control mode to determine the light mode. Every filter group defines a light mode, which will be used when every filter inside the group is matched. The order of filter groups is important as in case multiple filter groups are matched, only the light mode of the topmost matched group will be used. In case only manual light control is desired, both should be empty.

For creating a filter, we need to first create a group filter by pressing on the `Add Filter Group` button, which will create an empty group where filters can be added with the `Add Filter` button. Note that a filter group must have at least one filter. In the filter group we need to specify the light mode that will be used when all filters inside the group are matched, where in the filter, we need to specify the filter type that we want to use and afterwards fill the required fields of the selected filter.

Below are listed some examples on how to use filter groups:

- [Taillight with solid mode in the nighttime and flashing mode in the daytime](https://maca88.github.io/SmartBikeLights/?c=IyMjMCw3MzQwNDQxNiMzLDMhTklHSFQ6MTo0OjFFczAscjAhREFZOjE6NzoxRXIwLHMwIToxOjA6MUQ9MSMjNSw0OlZhcmlhIDUxMCEyLDotMSxPZmY6MCExLFNvbGlkOjQhMSxEYXkgRmxhc2g6NyExLE5pZ2h0IEZsYXNoOjYjMDo6IzA6MCNCMjcxMyMjMiMwIzA=)
- [Taillight with flashing mode in the daytime and solid mode when braking](https://maca88.github.io/SmartBikeLights/?c=IyMjMCw3MzQwNDQxNiMzLDMhQlJBS0U6MTo0OjFBWy0xMCFEQVk6MTo3OjFFcjAsczAhOjE6MDoxRD0xIyM1LDQ6VmFyaWEgNTEwITIsOi0xLE9mZjowITEsU29saWQ6NCExLERheSBGbGFzaDo3ITEsTmlnaHQgRmxhc2g6NiMwOjojMDowI0IyNzEzIyMyIzAjMA==)
- [Headlight with high beam when over 30km/h in the nighttime, medium beam in the nighttime and flashing in the daytime](https://maca88.github.io/SmartBikeLights/?c=IzQ1ODc1MjAsMTk2NjQxIzUsNCFISUdIOjI6MToxQ104LjMzMzMzRXMwLHIwIU5JR0hUOjE6MjoxRXMwLHIwIURBWToxOjYzOjFFcjAsczAhOjE6MDoxRD0xIyMjNyw2OklvbiBQcm8gUlQhMiw6LTEsT2ZmOjAhMSxIaWdoOjEhMSxNZWRpdW06MiExLExvdzo1ITEsRGF5IEZsYXNoOjYzITEsTmlnaHQgRmxhc2g6NjIjIzA6OiMwOjAjQjI3MTMjMSMjMCMw)

## Lights Configuration

[[https://github.com/maca88/SmartBikeLights/blob/master/Source/light-configurator/images/Result.png]]

After configuring the lights, a configuration string will be generated which needs to be copied by using the `Copy to clipboard` button and paste it in the application setting `Lights Configuration` of the `Smart Bike Lights` data field by using either Garmin Connect Mobile or Garmin Express.
