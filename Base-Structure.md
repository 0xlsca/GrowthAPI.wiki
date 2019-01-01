## Event Helpers

Event helpers are classes which help with retrieving information from events.
Because of how basic attributes are shared among crop- and sapling-events, event helpers are instantiated at runtime and passed an instance of the repsective event they were designed for.
From this point on, they are working with the passed instance and extract information, which they return via the methods they offer to other classes.


## Requirement Helpers

Requirement helpers work in a similar manner as event helpers do, with the base principle being that they help with tailoring requirement-functions for the growth-requirement design of crops.