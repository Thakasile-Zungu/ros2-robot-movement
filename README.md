# AMR Communication Framework
This project is based on the Robot Operating System (ROS2). Included are the nodes for communication with and receiving communication from an autonomous mobile robot working in a specific setting (i.e warehouse floor). The three node framework consists of a message publisher, subscriber and manager. I focuses on the ability to remotely communicate with a commissioned robot instead of having to track it manually. 

# Technologies
- Robot Operating System (ROS2)
- Python
- Ubuntu Linux
- Bash

# Description 
So, how does it work? Great question! 

The movement_publisher is the data source node. It sends out instructions to a topic and the nodes subscribed receive those instructions. Its task is to send out movement instructions for the robot to move in a specific direction, (i.e forward)

The movement_subscriber is a the listener node. It is subscribed to the movement_publisher topic and receives the broadcasted instructions, triggering a callback function whenever a new message arrives. It processes the movement_publisher's data causing a response in the robot, which in this case it would be movement in the specified direction.

The movement_manager is the lifecycle node. It assists with safe state transitions as the hardware and resources startup and continue to task execution. It ensures the system starts up, executes and shuts down safely and cleanly.

# Visuals
## Initializing the manager node
<img width="1079" height="405" alt="Screenshot from 2026-12-10 15-56-59" src="https://github.com/user-attachments/assets/2b013410-54e8-4054-8ff0-0a0859513bf5" />

## Initializing the publisher node
<img width="944" height="351" alt="Screenshot from 2026-12-10 16-02-05" src="https://github.com/user-attachments/assets/a8f20bd3-b94e-469c-9099-56e37581375e" />

## Initializing the subscriber node
<img width="944" height="351" alt="Screenshot from 2026-12-10 16-02-35" src="https://github.com/user-attachments/assets/ae996d73-6a96-44f2-bb39-f0eeef285366" />

<img width="944" height="334" alt="Screenshot from 2026-12-10 16-03-40" src="https://github.com/user-attachments/assets/523c8a59-2f26-41d4-8712-2548bbdd8c19" />
<img width="1031" height="334" alt="Screenshot from 2026-12-10 16-04-27" src="https://github.com/user-attachments/assets/01b369ed-5bd9-4722-a03d-d8bfdae5015a" />
<img width="897" height="860" alt="Screenshot from 2026-12-10 16-05-54" src="https://github.com/user-attachments/assets/e5fef7a8-c89d-445e-aa8d-8f14f0c90154" />
