## Chapter 1. To all your syncing needs.

***


The first thing you could notice after creating your own modular ship is the fact modules by themselves don't actually interact with Mothership. They don't activate engines at all or in sync with mothership, fighters fly how module wants and ignore your commands and shipsystem only affects mothership. What the problem, you may ask? The answer is simple, as you should know after reading **A Basic Guide to Modules**, modules are in fact are just AI controlled ships with limited mobility. And through some AI behavior can be controlled using tags in `ship.csv`, most complex stuff falls in your own codding hands.

In this chapter we go over most basic things you potentially would want to sync. But before we dive in coding and concrete application lets talk about what you actually need to implement it.

There are several ways to interact with modules, but all of them have one common quality: they all advance in combat. In other words, they run every frame while the ship is in combat. Here are few of the most common examples:

- Hullmods (with `advanceInCombat()` method)
- Weapon's Every frame scripts (weapon with script defined in `"everyFrameEffect"` in `.weapon`)
- Shipsystems

For module syncing (and some movement) the simplest way is hullmods. It is easy to insure they are always active using build-in hullmods and there is no intersection with other effects of which we may worry about. 

Weapon scripts are mostly used for custom weapons (punching, super missiles or launching ships) and require custom coding, so they mostly out of scope of this guide, even if guide should give you some basis to get started in Chapter 2.

And when it comes to shipsystems, effects only limited by imagination and coding ability, but most of them could include moving and rotating modules.

Most of this guide will work with hullmods, and their `advanceInCombat()` method, outside some specific cases which I will point out. In most cases hullmod goes on Mothership, but you could access mothership through module as well if you need it [2].

***

***

### Syncing module's engines.

Syncing engines on modules. Always great visual element and sometimes absolutely needed if your Mothership has dedicated Engine module.

> Note: **to sync the engines the mothership should have at least one engine.**

To sync engines we simply see in what state mothership's engines are and assign the same state to module, here how it looks in code:

```
// Mirrors Core ship engine states  
void SyncEngines(ShipAPI child, ShipAPI parent) {  
    ShipEngineControllerAPI parent_ec = parent.getEngineController();  
    if (parent_ec != null) {  
	    if (parent.isAlive()) {  
	        if (parent_ec.isAccelerating()) {  
	            child.giveCommand(ShipCommand.ACCELERATE, null, 0);  
	        }  
	        if (parent_ec.isAcceleratingBackwards()) {  
	            child.giveCommand(ShipCommand.ACCELERATE_BACKWARDS, null, 0);  
	        }  
	        if (parent_ec.isDecelerating()) {  
	            child.giveCommand(ShipCommand.DECELERATE, null, 0);  
	        }  
	        if (parent_ec.isStrafingLeft()) {  
	            child.giveCommand(ShipCommand.STRAFE_LEFT, null, 0);  
	        }  
	        if (parent_ec.isStrafingRight()) {  
	            child.giveCommand(ShipCommand.STRAFE_RIGHT, null, 0);  
            }  
	        if (parent_ec.isTurningLeft()) {  
	            child.giveCommand(ShipCommand.TURN_LEFT, null, 0);  
	        }  
	        if (parent_ec.isTurningRight()) {  
	            child.giveCommand(ShipCommand.TURN_RIGHT, null, 0);  
	        }  
	    }
	    
	    ShipEngineControllerAPI cec = child.getEngineController();
	    if (cec != null) {  
		    if ((parent_ec.isFlamingOut() || parent_ec.isFlamedOut()) && !cec.isFlamingOut() && !cec.isFlamedOut()) {  
		    child.getEngineController().forceFlameout(true);  
	        }  
	    }  
	}  
}
```

And let's now check how ship looking:

// PICTURE

Nice, now all engines work together. But for sure, it isn't the ending of our possibilities. With some more code, we can make sure the modules behaves the same as mothership in all needed cases.

***

### Engine power-sharing feature

If you're designing a modular ship, where bulk of its engines are on the modules, you should consider making them affect overall ship available engine power. Then targeting engines on modules or even destroying modules become valuable strategy to limit modular ship mobility. 

To implement it, you need to calculate how modules engines should affect ship power. Lucky for you, the modding community figured it out already.

```
// Disabled Engines on modules have effect on Core ship thrust  
void ModuleEnginesAffectThrust(ShipAPI parent, List<ShipAPI> children) {  
  
    ShipEngineControllerAPI ec = parent.getEngineController();  
    if (ec != null) {  
  
       // Full mass of the ship with the modules  
       float originalMass = 2500;  
  
       // Amount of engines on core ship and all modules combined  
       int originalEngines = 18;  
  
       float thrustPerEngine = originalMass / originalEngines;  
  
       /* Don't count parent's engines for this stuff - game already affects stats */  
       float workingEngines = ec.getShipEngines().size();  
       for (ShipAPI child : children) {  
          if ((child.getParentStation() == parent) && (child.getStationSlot() != null) && child.isAlive()) {  
             ShipEngineControllerAPI cec = child.getEngineController();  
             if (cec != null) {  
                float contribution = 0f;  
                for (ShipEngineControllerAPI.ShipEngineAPI ce : cec.getShipEngines()) {  
                   if (ce.isActive() && !ce.isDisabled() && !ce.isPermanentlyDisabled() && !ce.isSystemActivated()) {  
                      contribution += ce.getContribution();  
                   }  
                }  
                workingEngines += cec.getShipEngines().size() * contribution;  
             }  
          }  
       }  
  
       float thrust = workingEngines * thrustPerEngine;  
       float enginePerformance = thrust / Math.max(1f, parent.getMassWithModules());  
       parent.getMutableStats().getAcceleration().modifyMult("hullmodID", enginePerformance);  
       parent.getMutableStats().getDeceleration().modifyMult("hullmodID", enginePerformance);  
       parent.getMutableStats().getTurnAcceleration().modifyMult("hullmodID", enginePerformance);  
       parent.getMutableStats().getMaxTurnRate().modifyMult("hullmodID", enginePerformance);  
       parent.getMutableStats().getMaxSpeed().modifyMult("hullmodID", enginePerformance);  
       parent.getMutableStats().getZeroFluxSpeedBoost().modifyMult("hullmodID", enginePerformance);  
    }  
}
```

### Syncing Wings

Let's start with Fighter bays. In similar way as with engines we access and manipulate modules AI to command its wings:

> Note: **to sync the wings, the mothership should have at least one wing.** If there are no wings on the Core, module's AI will control wing automatically. 

```

// Mirror parent's fighter commands  
void SyncWings(ShipAPI child, ShipAPI parent){
    if (child.hasLaunchBays()) {  
	    if (parent.getAllWings().isEmpty() &&
		    (Global.getCombatEngine().getPlayerShip() != parent ||
		    !Global.getCombatEngine().isUIAutopilotOn())) {
		    
		    // otherwise module fighters will only defend if AI parent has no bays 
	        parent.setPullBackFighters(false);
        }
	    if (child.isPullBackFighters() ^ parent.isPullBackFighters()) {  
	        child.giveCommand(ShipCommand.PULL_BACK_FIGHTERS, null, 0);  
	    }
	    
	    if (child.getAIFlags() != null) {  
	        if (((Global.getCombatEngine().getPlayerShip() == parent) ||
		        (parent.getAIFlags() == null))
		        && (parent.getShipTarget() != null)) {
	            
		child.getAIFlags().setFlag(ShipwideAIFlags.AIFlags.CARRIER_FIGHTER_TARGET,
	        1f, parent.getShipTarget());  
          } else if ((parent.getAIFlags() != null)  
                && parent.getAIFlags().hasFlag(ShipwideAIFlags.AIFlags.CARRIER_FIGHTER_TARGET)  
                && (parent.getAIFlags().getCustom(ShipwideAIFlags.AIFlags.CARRIER_FIGHTER_TARGET) != null)) {  
             child.getAIFlags().setFlag(
             ShipwideAIFlags.AIFlags.CARRIER_FIGHTER_TARGET, 
             1f, parent.getAIFlags().getCustom(
             ShipwideAIFlags.AIFlags.CARRIER_FIGHTER_TARGET));
          } else if (parent.getShipTarget() != null){  
		child.getAIFlags().setFlag(ShipwideAIFlags.AIFlags.CARRIER_FIGHTER_TARGET, 1f, parent.getShipTarget());  
          }  
       }  
    }  
}
```