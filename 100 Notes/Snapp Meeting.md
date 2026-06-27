---
tags:
  - 
source:
date:
updated:
aliases:
contexts: Career
status: In Progress
---

Things to do: 
1. Change supabase to the official one
2. put the key inside the venv or something
3. Design needs to be aesthetic ✅ mostly
4. make a mobile view as well 
5. maybe migrate code to vite for a professional one, unnecessary

Data format:
it needs a key to identify the pond/general location. 
I think its like we have general areas that we do the data collection. That general location should already be given to us. 
So do I find the average location from the same group id? I guess so
For my random datas, I need to somehow disperse them to get the heatmap effect. 
I guess Ill just take the existing data location

3200 hkd
Good report apparently
snappoceandata.com
Hover over should show some brief summary


make it in mind scalability

Admin stuff needed
1. Github authorization for Kubernetes Service
2. Azure login CLI to push container images to Container Registry
3. oceandata in Storage Account
4. Azure Function on VS code to write code easily


AWS things to konw
1. AWS Lambda function requires you to zip dependencies for zip deployment
2. CI/CD uses GitHub Actions with AWS access keys, consider git sha for git push references of the containers .
3. should my repo just be one with frontend, backend, lambdafunctions


I think the webapp breaks if theres just a single data point for one pond id


26/6/25
I now want to make the data retrieval more efficient
It seems like doing so based on location is not that important, or like using camera view is not that important. I could test it, but I could also just implement the best practises at the moment.

I also would like to somehow allow the user to quickly navigate the points quickly. So there needs to be some kind of button and then the camera will pan to that location. 

DATABASE
1. I need indexing for datetime and location for soem reason. 