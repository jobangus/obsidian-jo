---
tags:
  - cs/game-dev
source:
date: 2026-06-02T17:45:00
updated:
aliases:
contexts: University
status: In Progress
---
Overview
I want to create a simple roguelike, like vampire survivors, with MOBA effects instead. 


Development
	Abiltities 
		Point-and-Click Targeting
			Projectiles
				Single hit
				Multi hit
			AOE
				Circle
				Cone
		Movement
			Dash 
			Blink
			Jump
		Terrain Manipulation
			Walls 
	UI
		Ability Effects
		HUD
		Enemy 
		Keybindings that are configurable. Right now I am hardcoding a few. 


Question
1. Actor class has function getInstigator(), what is it? 
2. GameplayAbility has ApplyCooldown and ApplyCost. Could we use this instead of making a blueprint GameplayEffect for those things? 
3. Explain what are the parameters in common functions of GameplayAbility like ActivateAbility. 
4. UKismetSystemLibrary::SphereOverlapActors(). tf is all the parameters



Dev Log
![[Pasted image 20260602180258.png]]This is used for tagging gameplay effects. For example, we need to apply a cooldown tag inside the BP_GA_Cooldown. 
![[Pasted image 20260602180435.png]]

![[Pasted image 20260602185001.png]]

Fireball - make the size be its collision hitbox as well. 

Test Level up 

Make different ability levels 
