# method

## Element.requestPointerLock()

## Document.exitPointerLock()   
> ESC key

# property

## Document.pointerLockElement 

# event

## pointerlockchange

## pointerlockerror

# Extensions to mouse events

## movementX
> eNow.screenX - ePrevious.screenX

## movementY
> eNow.screenY - ePrevious.screenY

# State

## Locked state
> clientX, clientY, screenX, and screenY value stays constant    
> movementX, movementY value has no limit    
> the mouse cursor does not exist and the cursor cannot move off the window or be clamped by a screen edge    

## Unlocked state
> the system cursor can exit and re-enter the browser window    
> movementX and movementY could be set to zero

# Reference
* [MDN](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_Lock_API)
* [DEMO](http://mdn.github.io/pointer-lock-demo/)