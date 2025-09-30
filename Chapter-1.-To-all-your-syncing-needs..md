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


### Engine power-sharing feature

If you're designing a modular ship, where bulk of its engines are on the modules, you should consider making them affect overall ship available engine power. Then targeting engines on modules or even destroying modules become valuable strategy to limit modular ship mobility. 

To implement it, you need to calculate how modules engines should affect ship power. Lucky for you, the modding community figured it out already.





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
