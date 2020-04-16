function 2DNav(float X, float Z, bool IgnoreFight, bool ForceWalk, int Precision, bool IgnoreStuck)

### When to use it ?

Never, you should use DMove instead

### Arguments
* float X : X coordinates of location to go to

* float Z : Z coordinates of location to go to
* IgnoreFight : 
```
TRUE : will continue to move even if engaged in a fight
FALSE : will fight then continue to move afterward
```
* ForceWalk : Will walk instead of run

* Precision : Will go to the X,Z coordinates within "Precision value" meters

* IgnoreStuck :
```
TRUE : Will not check if stuck
FALSE : Will stop to move if stuck
```