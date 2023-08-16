![Wiring fields (also called widgets) and modules.](https://media.istockphoto.com/id/804405616/vector/unplug.jpg?s=612x612&w=0&k=20&c=IwTieCGXxyzc1_bEmf2FMp9FxIP1eMoJ_qSupL7B5vg=)

Before getting started with this topic, you need to have a good understanding of some important concepts in order to connect fields.

## ¿What is wiring and how it works?

Within Eureka, there are small software components called widgets (as mentioned in the introduction section). These widgets (also called fields) are very important within the software, since they allow the exercises to be built correctly and to share data with each other. Widgets have two very important components which are:

1) **Input:** Basically it is the type of input data that the widget will receive to display in the software. This data can come from another widget or from a custom output.
2) **Output:** It is the type of data that the widget returns after having been processed within it. This data can be exported within a presentation or to be connected to another widget.

## Summary

So, wiring is basically the data connection between widgets, modules and submodules and it works by connecting the data through the inputs and outputs. To better understand, let's look at the following diagram:

![BASIC W PROCESS](https://github.com/itsmrob/EurekaDocs/assets/36937919/30967a55-f2a0-4e6b-ae36-3980bf750481)

Before start wiring, you must understand new concepts and software options. 

# Wiring Transforms
## Table Transforms
## Code Transforms
# Inputs Menu
## Module Inputs
## Module Channels
## Module Data Sources
# Module Custom Outputs
## Developer Side
# Data Structure and DataTypes
### Each of the widgets, both inputs and outputs have their own type and data structure based on the structure provided by the Javascript programming language.
## Data Structure
## DataTypes
# Evals and Mustache
# Safe Mode