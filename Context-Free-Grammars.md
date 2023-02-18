# Example Context Free Grammars

## Office Building

**Façade** ::= Entrance Levels Roof

**Entrance** ::= Door | Door Porch | Porch Door

**Door** ::= "glass door" | "metal door" | "wooden door" | "revolving door" | "automatic door" | "sliding door"

**Porch** ::= "concrete porch" | "stone steps" | "ramp"

**Levels** ::= Window | Window Levels

**Window** ::= Large-window | Small-window

**Large-window** ::= "floor-to-ceiling window" | "bay window"

**Small-window** ::= "vertical window" | "horizontal window"

**Roof** ::= Flat-roof | Pitched-roof

**Flat-roof** ::= "flat roof" | "parapet wall"

**Pitched-roof** ::= "gable roof" | "hip roof"

This would probably be a good starting point for a grammar that denotes an office building. We would need an asset library with one or several versions of each of the terminal symbols. I believe that we can have several grammars denoting different types of buildings e.g residential, industrial, Greek doric etc. Then within the pipeline assign the correct grammar to the building data so that it is formed somewhat close to the actual result. I think this can be done by searching for landmarks and gathering information about the landmarks then we have reference point that the rest of the city can be generated. (Think of cities like Bath, Oxford, Edinburgh etc they have similar building styles throughout).


## Detached House

**Façade** ::= Entrance Levels Roof

**Entrance** ::= Door | Door Porch | Porch Door

**Door** ::= "wooden door" | "glass door" | "metal door" | "French door"

**Porch** ::= "covered porch" | "front stoop" | "wraparound porch"

**Levels** ::= Window | Window Levels

**Window** ::= Large-window | Small-window

**Large-window** ::= "bay window" | "picture window"

**Small-window** ::= "casement window" | "double-hung window"

**Roof** ::= Gable-roof | Hip-roof

**Gable-roof** ::= "pitched roof"  Dormer

**Dormer** ::= "gabled" | "hip" | "eyebrow" | "shed" | "segmental"

**Hip-roof** ::= "hip roof" | "dormer window"

This is a good example CFG for a detached house. Will need to have multiple for semi-detached, terraced, apartment complex. Then one type of grammar for each architectural style. This can be used to generate a matrix with columns being architectures and rows being types of building.

## Semi-detached

**Facade** ::= Entrance Levels Roof Entrance Levels Roof

**Entrance** ::= Door | Door Porch | Porch Door

**Door** ::= "wooden door" | "glass door" | "metal door" | "French door"

**Porch** ::= "covered porch" | "front stoop" | "wraparound porch"

**Levels** ::= Level | Level Levels

**Level** ::= "Empty" | Window | "Empty" Level | Window Level

**Window** ::= Large-window | Small-window

**Large-window** ::= "bay window" | "picture window"

**Small-window** ::= "casement window" | "double-hung window"

**Roof** ::= Gable-roof | Hip-roof

**Gable-roof** ::= "pitched roof"  Dormer

**Dormer** ::= "gabled" | "hip" | "eyebrow" | "shed" | "segmental"

**Hip-roof** ::= "hip roof" | "dormer window"

## School Building

**Façade** ::= Entrance Levels Roof

**Entrance** ::= Door | Door Canopy | Canopy Door

**Door** ::= "glass door" | "metal door" | "wooden door" | "double door"

**Canopy** ::= "awning" | "covered entrance"

**Levels** ::= Window | Window Levels

**Window** ::= Large-window | Small-window

**Large-window** ::= "floor-to-ceiling window" | "bay window"

**Small-window** ::= "fixed window" | "louvered window"

**Roof** ::= Flat-roof | Pitched-roof

**Flat-roof** ::= "flat roof" | "parapet wall"

**Pitched-roof** ::= "gable roof" | "hip roof" | "monitor roof"

## Leisure Centre 

## Hospitals

**Facade** ::= Entrance "Sign" Levels Roof

**Entrance** ::= Door | Door Canopy

**Levels** ::= Level | Level Levels

**Level** ::= Window | "Empty" | Window Level | "Empty" Level

**Window** ::= "floor-to-ceiling-window" | "fixed-window"

**Door** ::= "glass-door" | "sliding-glass-door"

**Canopy** ::= "Large-canopy" | "Small-canopy"

## Apartment

**Facade** ::= Entrance Levels Roof

**Entrance** ::= Door | Door Canopy | Door "Elevated ground" | Door Canopy "Elevated ground"

**Levels** ::= Level | Level Levels

**Level** ::= Window | Window Level

**Window** ::= "floor-to-ceiling-window" | "fixed-window"

**Door** ::= "normal-door" | "sliding-door" | "revolving-door"

**Roof** ::= "flat-roof" | "parapet wall"

**Canopy** ::= "large-canopy" | "small-canopy"

## Fire station

**Fire station** ::= Facade Garage

**Facade** ::= Entrance Levels Roof

**Entrance** ::= "Door" | "Door" Canopy

**Canopy** ::= "large-canopy" | "small-canopy"

**Levels** ::= Level | Level Levels

**Level** ::= "Window" | "Empty" | "Window" Level | "Empty" Level

**Roof** ::= flat-roof | pitched-roof

**Flat-roof** ::= "flat-roof" | "parapet-wall"

**pitched roof** ::= "gable-roof" | "hip-roof"

**Garage** ::= Unit | Unit Garage

**Unit** ::= "normal-door" "flat-roof"

## Department Store

**Facade** ::= Entrance "Sign" Levels Roof

**Entrance** ::= Door | Canopy Door

**Door** ::= "manual-door" | "sliding-door"

**Canopy** ::= "small-canopy" | "large-canopy"

**Levels** ::= Level | Level Levels

**Level** ::= "Empty" | Window | "Empty" Level | Window Level

**Window** ::= "floor-to-ceiling-window" | "fixed-window"

**Roof** ::= "gable-roof" | "flat-roof"

## Supermarket

**Facade** ::= "Car-park" Entrance "Sign" Levels Roof

**Entrance** ::= Canopy Door

**Canopy** ::= "large-canopy" | "small-canopy"

**Door** ::= "normal-door" | "sliding door"

**Levels** ::= Level | Level Levels

**Level** ::= "Empty" | "floor-to-ceiling-window" | "Empty" Level | "floor-to-ceiling-window" Level

**Roof** ::= "flat-roof" | "gable-roof"

### todo

- Terrace house
- Police Stations
- Malls
- Restaurant
- Church
- Mosque
- Prison
- Garage

## different types of architecture

# Subdivision

# Implementation

We can create a generic abstract parser class and then implement different parsers for different building types. Based on the input data we can use the strategy pattern to decide which parser we want to use to construct and texture the building.

![image](https://user-images.githubusercontent.com/62845162/219682055-14e8ec37-8a7d-460a-a076-de901df9f6d7.png)

Potential idea is to have a general building class since the overall cfg for each building tends to be similar. When it is changed we can override parts? For different types of windows, roofs etc, when instantiating the class we can use the enums as a mask?

The building could have a virtual parse method. Each inherited class could then override it.

Research needed into design patterns to make sure code is not messy. Potentially factory or strategy pattern?
