# Abstract
Nowadays, there are many disabled people in the world, all of them cannot live like a normal person because of their body. Scientists and engineers are working together to build, and help disabled people to have a better life. For example, there are artificial body parts to help people who needs it. There is one thing I noticed, people who are blind still using the guide cane. So, me and my group decide to build a system that help blindness. On my part, I’m going to build one of the sub-system, which is using two Arduino and let them communicate to each other using NRF24L01 chip.

# Team Memeber
Carlos Garcia-Fuentes

Rachel Kevdzija

Nicole Sherman

Shifan Luo


# Introduction
Disability exists all over the world, and disabled people everywhere find themselves in precarious situations, living in a world that ignores and neglects their needs; from architecture, to the price and availability of aiding devices, daily life is often made difficult for disabled people. Scientists and engineers are working together to design and build devices with the potential to help disabled people lead easier lives. For example, there are artificial limbs to help people who might not have them. One thing I noticed was that people who are blind still use a guide cane or guide dog to guide them from point A to Point B. In my opinion, neither of the guide cane or guide dog are perfect. For example, guide cane is limited by can only detect one point each time, and the user will try have a idea what is surrounding area like base on the points and add them together. Also guide dog have also have disadvantage, guide dogs are still animals even they are trained. There are some situations that guide dogs don’t know what to do. That why I come with this idea, a system that can detect a large surrounding area and also controlled but the user. 

# Background/Problem Statement
The goal is to let the user can getting notice that there is object in his front area. There are some potential problem that are roadblocks for this system. 
Reliability: 
This category refers to how often and in what environments the design would work. I decided this was the most important category because a system that the visually impaired rely on should work the absolute majority of the time in most conditions. 
### Accuracy: 
This category shows which design would be most effective at discerning obstacles and at relaying these obstacles to the user. This category ties with reliability in terms of importance. This is because I believe my product can only be a better option to a guide cane if it can detect obstacles soon enough and if it can communicate that in an effective manner to the user.
### Comfort: 
This category shows how the user feels when they wearing the device.Is it comfortable? How does it look? I believe this category should be second in importance because I want our device to be as seamless as possible so that it is a realistic alternative to a guide cane.
### Battery Life: 
This category shows how long the system lasts without recharging. This is third importance because although battery should not run out quickly, most places have a spot to recharge and I do not believe extremely long lasting battery life is essential.
### Price:  
This category shows how much the system costs. 

# Soultion
To achieve the goal, I will use Arduino as the platform. My design is to have a pair of boots, which have 6 ultrasonic sensors total: one on the front of each boot, one on the side of each boot, and one in between the previous two sensors of each boot. So that with all 6 sensors on both boots, an area of 180 degrees in front of the user will be detected.  These sensors are ultrasonic and would each communicate with one of the 6 belt vibrators. Each belt vibrator will be in different locations around the waist to match where the obstacle is sensed.  A signal is also sent to an earpiece where a sound is given off depending on obstacle location as well. This design has good comfort and is usable in all weather. The ultrasonic sensor, as opposed to an infrared sensor, makes the sensor accurate regardless of lighting conditions. The user does however need to wear the boots that have the sensors attached as well as a belt with the vibration motors. However, this belt can be out of sight. The reliability of this design is sufficient; there are many wireless communications between multiple vibration motors and sensors that might be susceptible to interference. Also this design is the most expensive one compare to the other designs due to the number of vibration motors and wireless communication, but it would still be within budget. Regarding accuracy, this design will be the most accurate one, because it will have a wide range and would also be able to detect objects closer to the ground (most likely objects to cause tripping), and the vibration motor can tell the user where the object is. Battery life of the design is still pretty good, even though it uses a lot of wireless communication; the NRF24L01 chip is the most efficient wireless communication chip in this case.

# Final Product
### Shoes
[[https://github.com/ShifanLuo/ECE387-Group-Final/blob/master/unnamed%20(1).jpg]]
[[https://github.com/ShifanLuo/ECE387-Group-Final/blob/master/unnamed%20(3).jpg]]
### Belt
[[https://github.com/ShifanLuo/ECE387-Group-Final/blob/master/unnamed%20(2).jpg]]
### Bluetooth Phone App
[[https://github.com/ShifanLuo/ECE387-Group-Final/blob/master/Phone.PNG]]
