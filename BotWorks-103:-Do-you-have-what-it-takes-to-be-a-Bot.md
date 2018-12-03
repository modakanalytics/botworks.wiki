# Some basic rules
1. All Bots are expected to extend the BaseBot class.  Almost all of the non-function work such as receiving, publishing, parsing messages are done in the BaseBot.  Subclassed Bots are expected to implement only very simple initialization activity and very atomic tasks for executing the business logic specified in the incoming message.
1. Bots should not implement any public methods beyond the ones specified in the Bot interface.
1. A Bot executes tasks in response to messages received and issues one or more messages after completing the task.
1. A Bot does not maintain any transactional state. In the Bot ecosystem, transactional state is only maintained in the Bot messages. In general a Bot should not maintain any resources outside the context of executing a single message. 
1. A Bot may maintain very minimal state information related to configuration and initialization. The rule to remember if you want to be a Bot in good standing - The State of a Bot should be exactly the same after it processes a message as it was before it started processing a message.  

