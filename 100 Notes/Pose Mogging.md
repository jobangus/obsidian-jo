---
aliases:
contexts: Career
status: Done
tags:
  - cs/hackathons
  - cs/ml
source:
date: 2026-03-05T21:48
updated: 2026-04-10T02:15:00
---
# Problem Statement 
	cs students are lowk chopped and need better photos to get the huzz. 
	Many people don't really know how to take a good photo of themselves. Usually they would rely on friends who do know. But what if they don't? What if they wanna be doing it without embarrassment? 

# Use Cases 
1. To have good photo they can use to post on social media 
2. to learn how to pose by guiding them the right way to post 

# Limitation
1. LLM may not be super accurate
2. That it looks too good/ It looks AI generated 


# inspirations
	study model directors when they do photo shoots 

The pitch - An enhanced camera app, built-in camera man/ model director

# Design choices

| Functionality                                                                                                      | Purpose                                                             | Result |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------- | ------ |
| Real-time pose detection into countdown photo taking                                                               | Acts as a cameraman for you                                         |        |
| iterative photo taking                                                                                             |                                                                     |        |
| Camera app looking mockup with our extra features                                                                  |                                                                     |        |
| selected pose and user's attempt at posing is compared to and corrected by the app using LLM and or Pose cv models | it is the basis of the right approach to posing                     |        |
| audio/text based answers to guide user into the right pose                                                         | verbal feedback                                                     |        |
| visual prompts on the screen like circle landmarks to help user align their limbs/body                             | visual feedback                                                     |        |
| Environment/compostion guidance                                                                                    | people need to look good with the right photo taking considerations |        |
| More specific photos like facial expressions<br>consider tiktok/instagram models who pose                          |                                                                     |        |
|                                                                                                                    |                                                                     |        |

# Technical Plan

| Technicality             | Purpose                                                                                                  |
| ------------------------ | -------------------------------------------------------------------------------------------------------- |
| OpenPose Model/MediaPipe | Can detect and construct skeletal landmarks                                                              |
| Great pose database      | Our ground truth of great poses. Get it through Instagram, Pinterest. Curated. How many references? 100? |
| VLM Model                | Compares two poses, can act as guidance to get us to that pose                                           |
|                          |                                                                                                          |

User workflow
1. Selects pose they are trying to create
2. In real time, audio/text/visual guidance to the correct pose
	1. The selected pose has a json representation of the skeletal structure
	2. In real time, our user's pose is detected 
	3. The LLM will see the differences and determine what the user needs to do in order to pose the right way. 

![[Pasted image 20260305223321.png]]![[Pasted image 20260305223815.png]]![[Pasted image 20260305223840.png]]

![[Pasted image 20260305223916.png]]![[Pasted image 20260305224043.png]]