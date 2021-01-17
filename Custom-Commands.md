Here, we will be describing the functionalities of some features customized towards the SCE Discord server

## Study Channels
The purpose of study channels is to provide students with a virtual study room to discuss class materials. 

### Administration
1. `s!createstudychannel` - create a new study channel
1. `s!deletestudychannel` - delete a study channel

### Usage
1. `s!joinstudychannel` - join a study channel
1. `s!liststudychannels` - list all study channels

## Threads
The purpose of threads is to allow people to organize their messages in a neater method.

### Administration
1. `s!threadmanager` - create or remove threads. Calling `s!tm` without any parameters gives an overview of how to use it

### Usage
1. `s!thread` - view all threads, view active threads, or create a new thread. Calling `s!thread` without any parameters gives an overview of how to use it

#### Non-prefix
`s!thread` without any parameters will give an overview of how to use it.
1. To view a thread, use the format `|<ThreadID>|`. `ThreadID` can be anywhere from 4 to 13 digits. If there are multiple threads that start with the given `ThreadID`, all of them will be shown and the user will be able to choose which thread to view.
1. To add to a thread, use the format `|<ThreadID>| <Message>`. This works pretty much the same as viewing a thread. The only difference is that choosing the thread would add to it rather than view it. 
1. To create a new thread with a specific ID, use the format `|<ThreadID>| <Topic>`. This is identical to adding onto a thread; except if no thread ID matches the specified ID, the user will be asked if they want to make a new thread. The thread ID will start with the specified ID.
