---
title: "Sans Animatronic Robot"
github: "https://github.com/TheOnlyDuckPilot/sans_robot"
description: "A life sized, dual wheeled animatronic of Sans with moving joints and interactability!"
created_at: "06/11/26"
total_time: "25.5h"
---

[Google Slides - Research](https://docs.google.com/presentation/d/1QB08y_eZBLh7VXrDpVt95kxuB0lKkBHBGdlMyJD-kUA/edit?usp=sharing)

## November 6th, 2026: Creation of Frame - Starting CAD Model

Started creating the frame. I had already had the frame built prior to this, so I modeled it after what I had built. This was the start of the CAD design in Fusion.
Here I must add that I used a public model for the corner bracket that I 3D printed out of white PETG, [found here](https://www.printables.com/model/420879-corner-bracket-v2-optimized-for-3d-printing/files) under a [CC BY-NC 4.0 License](http://creativecommons.org/licenses/by-nc/4.0/). Majority of this session was spent recreating the overall dimensions of the frame and becoming familiar with Fusion again after not using it for a while.

This was the first step towards creating the complete 3D model of the robot that can be used for future reference, modifications, drivetrain planning, and more.

**Total time spent: 3h**
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/c5341979-b669-4e8a-989c-fcceded3b5c5" />
<img width="975" height="546" alt="image" src="https://github.com/user-attachments/assets/d68de9e6-5b62-49a6-ad11-a05972e99550" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/649881b0-b3a2-4234-94e5-3406183cbf25" />


## November 7th, 2026: Developing the Chassis Structure

I continued work on the frame assembly by adding brackets to each corner of the chassis and positioning them correctly. Because the frame structure was not perfectly rectangular, some small adjustments were required in order to make the brackets sit correctly against the frame (roughly). Obviously the CAD model won't be 100% accurate, and it reflects small human error on the final assembly.

Afterwards, I added holes through the frame and began working on the wheel support plates that will eventually hold the weight and force of the axles on the bicycle wheels. Projection sketches and cut operations were used to make mounting holes for both bolts and wheel shafts.

During this process I refreshed my understanding of several Fusion tools such as move, rotate, translate, projections and component organisation, and overcame several challenges such as fighting STL meshes. Mesh reduction issues, and mistakes leading to yellow timeline warnings (however not critical, everything still works fine)

**Total time spent: 2.5h**
<img width="975" height="752" alt="image" src="https://github.com/user-attachments/assets/c204c656-1e4e-47c9-8b25-a452e93cacd1" />
<img width="975" height="874" alt="image" src="https://github.com/user-attachments/assets/07d6c500-0bec-4155-ae75-b38a47d1a998" />
<img width="975" height="456" alt="image" src="https://github.com/user-attachments/assets/4db51cc8-e216-47cb-97b9-a61a19cce6e0" />
<img width="975" height="493" alt="image" src="https://github.com/user-attachments/assets/f0ea17c1-80dd-4719-84be-778f767b3ede" />
<img width="975" height="436" alt="image" src="https://github.com/user-attachments/assets/29405cd9-8d73-4aeb-ae54-1e83ec8c237f" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/b31dab54-e20e-4ceb-9485-ddf72b1f187b" />


## November 8th, 2026: Creating a Wheel Reference Model

I started creating a simplified model of the bicycle wheel that will be used on the robot. Rather than reproducing every tiny detail, I aimed to just accurately represent the wheel dimensions so I could properly represent the height and size of the wheel. The wheel in question is 27.5 inches which equated to roughly 698.5 mm. 

I also spent time measuring the physical wheel and comparing those measurements to the CAD model to improve accuracy. A basic axle mock-up was added so future drivetrain components could be positioned keeping it in mind.

Most of the work completed this session was research and measurement rather than actualy CAD modelling.

**Total time spent: 1.0h**
<img width="975" height="521" alt="image" src="https://github.com/user-attachments/assets/e9c69f19-f6ba-4123-a064-fb66c5425143" />
<img width="975" height="908" alt="image" src="https://github.com/user-attachments/assets/3146a3e9-8133-4369-9763-dc127a08d166" />
<img width="845" height="697" alt="image" src="https://github.com/user-attachments/assets/97122d1c-c105-4201-aed0-d8afad727840" />


## November 10th, 2026: Refining Wheel Dimensions 

I continued comparing the CAD wheel model to the real wheel and made incremental adjustments to improve accuracy. I also added a simple axle piece and checked that the wheel dimensions were precisely proportioned and matched the actual wheel.

Although not much visual progress was made, this part was important to cement that future drivetrain, and mounting work was based on was based on realistic measurements instead of doing guess-work.

**Total time spent: 1.5h**
<img width="717" height="1350" alt="image" src="https://github.com/user-attachments/assets/15454e6e-d0ee-4f25-a441-589e0c3de9dd" />
<img width="975" height="1295" alt="image" src="https://github.com/user-attachments/assets/ae82f420-76d2-4842-89f6-bb340c457590" />
<img width="975" height="468" alt="image" src="https://github.com/user-attachments/assets/2890a7c4-fe18-4278-8b42-651efe041bd6" />
<img width="975" height="792" alt="image" src="https://github.com/user-attachments/assets/d23db5b6-8a0a-4d5f-935f-732bb9ddac90" />


## November 13th, 2026: Drivetrain Investigation and Sprocket Mounting

While reviewing the current design, I encountered a realisation that there may not be enough axle length on either side to get through the frame and reinforcement brackets. To overcome this issue, I investigated the wheel assembly and made adjustments to increase the available mounting space by adjusting the inner cone nuts and moving the axle closer to one side.

I also discovered that the wheel's brake disc mounting holes have potential to be used for mounting a drive sprocket after removing the disc. After researching compatible sprockets and chains, I downloaded a [sprocket model](https://www.3dfindit.com/link/AmFapI8) and modified it to match the wheel.

The sprocket bore and mounting holes were updated before creating a test print to check alignment with the real wheel. The test fit worked beautifully, allowing me to continue developing the drivetrain with these extra things made well.

By the end of the session, I had mirrored the wheel assembly and added sprockets to both sides of the chassis.

**Total time spent: 4.5h**
<img width="975" height="462" alt="image" src="https://github.com/user-attachments/assets/882119a3-be99-4c01-985d-22b7083cf94c" />
<img width="975" height="550" alt="image" src="https://github.com/user-attachments/assets/10df6984-1989-4399-a5c3-17f83269a97f" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/a0bcf2be-5c0d-4acf-a618-7aa0041892df" />
<img width="975" height="907" alt="image" src="https://github.com/user-attachments/assets/5460eb56-a5de-42e5-ab02-ca115356f8fc" />
<img width="975" height="589" alt="image" src="https://github.com/user-attachments/assets/5d33d7fa-6962-4658-8c80-741d1f3b3b54" />
<img width="975" height="961" alt="image" src="https://github.com/user-attachments/assets/387f14c3-7807-45ea-aeaf-d137e370fa87" />
<img width="975" height="830" alt="image" src="https://github.com/user-attachments/assets/5212d119-9897-4ce4-baaa-b79ac6e872eb" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/fe71ea99-bef9-47a8-98e3-5ec8f58f12ab" />
<img width="723" height="656" alt="image" src="https://github.com/user-attachments/assets/32d424ad-19b3-4acd-949e-bb1257344e45" />
<img width="975" height="548" alt="image" src="https://github.com/user-attachments/assets/19b368a8-b4ff-4fce-b63e-378c479495e1" />
<img width="975" height="790" alt="image" src="https://github.com/user-attachments/assets/29e9120c-265c-42e1-9b45-d58253d26689" />
<img width="975" height="542" alt="image" src="https://github.com/user-attachments/assets/e26a545a-2f07-4417-bc30-6eb50cd519b1" />
<img width="613" height="819" alt="image" src="https://github.com/user-attachments/assets/44f9d69d-a7c5-444c-9b85-f054c46ad253" />
<img width="584" height="755" alt="image" src="https://github.com/user-attachments/assets/8cca6427-9fc7-43d2-880f-46987e57351c" />


## November 18th, 2026: Frame Material Investigation

We discussed possible frame materials with our DT teachers and found a beam section that could potentially be used in the final build. The dimensions were recorded and used as a reference in my CAD work as well. This wooden piece is being uses as a centre brace.

I also updated the design dimensions based on what we learned during the talk.

**Total time spent: 1.5h**
 <img width="970" height="814" alt="image" src="https://github.com/user-attachments/assets/65e73fe9-c6d5-4664-9e94-bd0cc6037bc1" />
<img width="975" height="547" alt="image" src="https://github.com/user-attachments/assets/f0fedd11-f6d3-4dea-a74a-459ab66d9dd1" />
<img width="975" height="632" alt="image" src="https://github.com/user-attachments/assets/3a7d4243-efc0-43ae-abd2-7d6b121fcbc0" />
<img width="975" height="707" alt="image" src="https://github.com/user-attachments/assets/e274de67-5ca7-4482-993c-c101a3909b6a" />
<img width="975" height="707" alt="image" src="https://github.com/user-attachments/assets/3c83aa35-b359-4d04-b332-7d7363edfacc" />
<img width="975" height="878" alt="image" src="https://github.com/user-attachments/assets/96f52d88-45b0-4eb2-bec3-e8cdcf6ff60d" />
 <img width="844" height="850" alt="image" src="https://github.com/user-attachments/assets/29bcb868-b79d-4373-bb58-3cc8c10b89b6" />
<img width="975" height="600" alt="image" src="https://github.com/user-attachments/assets/b90d3b6e-1f5e-47d3-ab89-3efead66d9f8" />


## November 19, 2026: Motor Integration

I imported a (https://grabcad.com/library/24v-dc-motor-my1016z-1)[MY1016Z motor model] into the assembly and began placing it relative to the drivetrain. Measured the sprocket dimensions and adjusted the motor location to improve alignment with the sprocket on the wheel.

Several small adjustments were made throughout the session while checking clearances and estimating how the finished chain might be installed.

Although the placement is still only an approximation, the overall layout is still much easier visualised now.

**Total time spent: 2.0h**
<img width="361" height="230" alt="image" src="https://github.com/user-attachments/assets/6da682be-892f-4d30-9c5f-d1abe5e91c04" />
<img width="386" height="331" alt="image" src="https://github.com/user-attachments/assets/d1cacc87-16f8-4e16-862e-0cc1683d7e86" />
<img width="427" height="250" alt="image" src="https://github.com/user-attachments/assets/23199eee-0438-49e9-b04f-bedf49a5ce85" />
<img width="334" height="210" alt="image" src="https://github.com/user-attachments/assets/1d17cfc9-489e-4d38-b321-8c8a5938ef1a" />
<img width="246" height="291" alt="image" src="https://github.com/user-attachments/assets/7623ada5-483e-4119-93a0-7dc64f90f5f6" />
<img width="246" height="291" alt="image" src="https://github.com/user-attachments/assets/072e8b3a-b6a9-4f44-a8e7-a2d3018ecc1e" />
<img width="524" height="383" alt="image" src="https://github.com/user-attachments/assets/259fef23-ff67-4af7-9eb5-97fd01f71b66" />
<img width="500" height="258" alt="image" src="https://github.com/user-attachments/assets/c0193a25-ac42-4584-91ef-f8b313282317" />
<img width="500" height="258" alt="image" src="https://github.com/user-attachments/assets/17314c62-8611-42e3-b0e4-42cb1d1e213e" />
<img width="505" height="319" alt="image" src="https://github.com/user-attachments/assets/f53723f7-6e98-4ca7-a392-320ccd235818" />


## November 22nd, 2026: Internal Supports

I started developing the internal support structure of the chassis. I added wooden support structures inside the frame and aligned them using centre lines and construction lines.

The supports were created as separate components so they can be modified more easily, thought I might just combine them with the overall frame structure.

These supports will likely get changed as the project progresses, especially the building phase, but adding them still helped me think about how loads will be distributed.

**Total time spent: 2.0h**
<img width="344" height="235" alt="image" src="https://github.com/user-attachments/assets/ca0cbf6a-454f-46dc-b23f-f90ec3dbeefd" />
<img width="434" height="202" alt="image" src="https://github.com/user-attachments/assets/bb394185-ef8f-48d2-b335-b9674dda306a" />
<img width="334" height="733" alt="image" src="https://github.com/user-attachments/assets/6f371bed-3782-4bd8-ab55-6513174c6bf0" />
<img width="472" height="233" alt="image" src="https://github.com/user-attachments/assets/8165bde7-9e3c-4a91-a5cb-cd0cd2f403ea" />
<img width="400" height="331" alt="image" src="https://github.com/user-attachments/assets/188c8c96-067e-45d2-8e3b-307397b80a53" />



## December 1st, 2026: Electronics Planning & Recovering CAD Work

After opening Fusion, I made a shocking discovery that the majority of the assembly was missing and only the frame remained. Thankfully, I was able to recover a previous version using the version history and restore the project. Still not sure what exactly caused the data to be lost in that recent save file.

After recovering the design, I began developing the robot's electronics system in KiCad. I created representations of components such as the BTS7960 motor drivers and organised the drivetrain wiring. Connections were labelled and grouped to make it more legible.

I also began linking connecting ESP32 signal pins to drivers and making a clearer power distribution system.

**Total time spent: 3.0h**
<img width="975" height="696" alt="image" src="https://github.com/user-attachments/assets/1c45185d-9ddc-41c0-b43b-612222b214a2" />
<img width="975" height="1140" alt="image" src="https://github.com/user-attachments/assets/50b42b73-70bc-4ed3-b8ed-7197d3002747" />
<img width="941" height="849" alt="image" src="https://github.com/user-attachments/assets/b5379a05-383d-4b92-9e88-d719567b4f51" />
<img width="742" height="716" alt="image" src="https://github.com/user-attachments/assets/54dfefbe-6846-459b-b856-9dcf8feec180" />
<img width="975" height="735" alt="image" src="https://github.com/user-attachments/assets/705fb3e9-960a-4ef2-a7ab-037d3961e7e3" />
<img width="727" height="786" alt="image" src="https://github.com/user-attachments/assets/a7da4e7b-acb0-4dd0-91d7-7f5189e1ebc7" />


## December 2nd, 2026: Strength Improvements and PSU Layout

I continued refining the internal support structure and was considering whether the current supports would be strong enough for the final thing. Possible reinforcements might be needed such as larger wooden pieces and triangular bracing for future testing.

I also created a cuboid as a placeholder model representing the power supply and added it into the assembly. This helped me visualise how major electrical components may fit within the space.

Finally, I made some cosmetic improvements to the wheel model to give it a more rounded look and represent the real thing better.

**Total time spent: 2.0h**
<img width="403" height="338" alt="image" src="https://github.com/user-attachments/assets/474a2957-e745-4ea0-b313-113940d6a41c" />
<img width="488" height="446" alt="image" src="https://github.com/user-attachments/assets/a48c181a-ffb1-4746-a0df-88fe20c1c2e0" />
<img width="975" height="238" alt="image" src="https://github.com/user-attachments/assets/a7bfffa4-eb98-4a25-8d1a-a7cc9f3b7b94" />
<img width="393" height="219" alt="image" src="https://github.com/user-attachments/assets/01716348-f6c0-42c2-850e-608d63c6b796" />
<img width="334" height="309" alt="image" src="https://github.com/user-attachments/assets/c2487a44-4e7e-4a6d-835e-0009106e367f" />
<img width="614" height="508" alt="image" src="https://github.com/user-attachments/assets/2935b8b6-c4d8-4309-b84f-d4998d5e8df6" />
<img width="431" height="493" alt="image" src="https://github.com/user-attachments/assets/a52b2f3a-c506-42bd-8747-9a377a59a684" />
<img width="281" height="401" alt="image" src="https://github.com/user-attachments/assets/6ee9275d-912a-40c1-89c6-a2df958cdf3e" />







