Concept 1 : 
![concept 1](https://github.com/user-attachments/assets/962f5bb6-7c30-4637-815b-75419ed054d4)


This system uses a motorized conveyor belt to move objects through a fixed scanning frame. As the object passes through the frame, overhead and side-mounted sensors capture the geometry and surface details from multiple angles.
The conveyor speed is controlled by a drive motor and controller unit, which synchronizes object movement with the scanning process. The overhead sensor cluster scans the top surface, while side sensors capture the side profiles to build a complete scan.
In some setups, a rotary turntable is integrated with the conveyor. The conveyor places the object onto the turntable, which rotates the object to allow 360° scanning before sending it back onto the conveyor for the next stage.



Concept 2 :
![concept 2](https://github.com/user-attachments/assets/ba16c351-4e02-400c-915e-dcf276dcdd85)

This design features an XYZ gantry mechanism inside an enclosed scanning chamber. The scan head moves along three linear axes (X, Y, and Z), allowing precise positioning above the object.
The object is placed on a rotating turntable, enabling the system to capture scans from multiple angles while the gantry moves the scan head across different positions. Additional fixed cameras inside the enclosure assist in capturing side surfaces.
The enclosed structure provides stable lighting conditions and vibration control, improving scan accuracy. All control electronics are housed within the base station, which manages gantry motion, turntable rotation, and data acquisition.


Concept 3 
![concept 3](https://github.com/user-attachments/assets/15c38e51-5919-4d87-950c-02b81d3e255f)


This system uses a fixed gantry structure that holds multiple cameras and a central structured-light projector above the scanning area. The object is placed on a motorized rotating turntable, allowing it to rotate during the scanning process.
The projector casts structured light patterns onto the object while the three cameras capture the distortions of the pattern from different angles. These captured images are then processed to reconstruct accurate 3D geometry.
All components are integrated into a desktop base with embedded electronics, such as microcontroller boards and communication modules, with a USB-C interface for power and data transfer.

Concept 4
![concept 4](https://github.com/user-attachments/assets/f52efcf1-494c-4c9c-9f99-c65bfdd326c6)

This concept uses an articulated robotic arm to position a scanning head around an object placed on a rotating turntable. The arm has multiple joints that allow flexible movement and angle adjustment for capturing surface geometry from different viewpoints.
The scan head mounted on the arm captures depth and surface data while the rotary table slowly rotates the object, ensuring full 360° coverage. A fixed side-scan unit provides additional reference scans to improve accuracy and reduce blind spots.
The system is controlled through a controller base, which synchronizes arm movement, turntable rotation, and scan capture to generate a complete 3D model of the object.


Concept - 5
![concept 5](https://github.com/user-attachments/assets/6c057dd0-aa20-40d6-a90a-527f6cdb5f4a)

This concept uses a camera mounted on a mobile carriage that travels along a circular rail track surrounding the object. The object remains stationary on a central platform while the scanning unit moves around it.
A motorized drive system propels the carriage along the track, capturing images or depth data from multiple angles as it moves. The circular motion ensures consistent coverage around the object.
Power and data are supplied through a tethered cable (power/data umbilical) connected to the base controller. The captured scan data is combined to reconstruct a full 3D representation of the object.









