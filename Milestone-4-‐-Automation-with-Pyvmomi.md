### Requirement 1:

- The code for this requirement was relatively easy, the start of this requirement is this [method/function](https://github.com/markheadley87/SYS-350/blob/f704d3733f7c5dac815a67a1f7aae3273fdbb01e/vconnect.py#L12) (I natively call it a function but hey), this function reads the content from my "vcenter-conf.json" file which holds the username and vcenter server used to connect to it. This part of the code was less challenging due to the simple nature of it. I think the harder part of it was just the syntax.

### Requirement 2: 

- The code for this requirement is just meant to call session information from VCenter to gather information like: whos logged in, the ip address of the vcenter server, the vcenter server version, and the vcenter server hostname. That code starts [here](https://github.com/markheadley87/SYS-350/blob/f704d3733f7c5dac815a67a1f7aae3273fdbb01e/vconnect.py#L30). The hardest part of this code was the VCenter object syntax such as the si.content.sessionManager, navigating around the syntax was difficult but I managed to get there in the end with some explanations on the syntax from ChatGPT and some poking around the VCenter /mob directory.

### Requirement 3:

- The code for this requirement was quite fun, the code starts [here](https://github.com/markheadley87/SYS-350/blob/f704d3733f7c5dac815a67a1f7aae3273fdbb01e/vconnect.py#L43) but the most challenging line was [this](https://github.com/markheadley87/SYS-350/blob/f704d3733f7c5dac815a67a1f7aae3273fdbb01e/vconnect.py#L45) because of how challenging it was to create and call a container (Had to ask ChatGPT the best way to go about that, I was stuck for a while, I should have a comment about it by the time of writing this)

### Requirement 4:

- This code was fun to write because it wasn't nearly as challenging syntax wise like requirement 3, and I was able to take the input from requirement 3 and use that to be more specific about the information I had to call for the VMs, the code starts [here](https://github.com/markheadley87/SYS-350/blob/f704d3733f7c5dac815a67a1f7aae3273fdbb01e/vconnect.py#L65) and the code that uses the name inputted from requirement 3 is [here](https://github.com/markheadley87/SYS-350/blob/f704d3733f7c5dac815a67a1f7aae3273fdbb01e/vconnect.py#L83) as well. This specific method/function was a lot more fun to write.
