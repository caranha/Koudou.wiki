# IdGen() in id_generator.py
It is a Singleton Object that generates IDs for the SimulationElements or other elements if necessary.


`nextId = IdGen() #instantiating the object will generate the next id number(int)`

# SimulationElement in simulation_element.py
Is and AbstractBaseClass for creating classes that will compose the simulation in a non-static way. That is, they will change their attributes or exchange messages during the simulation step process.

The primary function of the class is to sync the states of these elements. So, for example, during the step process, one agent will not perceive the future state of an agent as the present state.

It guarantees this synchronization by two methods:
* Storing the current state of the element (attributes) in private attributes and updating these private attributes to the new value after the step.
* Intercepting messages (non-private methods) and queueing them to be executed after the step.

_**If you change the code in this class test the functionalities using the correspondent UnitTest**_