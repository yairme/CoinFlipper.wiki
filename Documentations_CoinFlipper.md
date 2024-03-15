# CoinFlipper

## First Script (Failed)

### Controls

The coin flipper goal was to make a rotation system with velocity, at first it worked correctly, but when I kept adding to it, there was more problems. The idea was to make it so when you swipe one direction, it will rotate that direction and keep going with the velocity of the swipe.

I started by working with the mouse, using Input.GetMouseButtonDown(0) and Input.GetMouseButtonUp(0), with this system, it would work, and it did.

![fail_code](https://github.com/yairme/CoinFlipper/assets/35409296/015ec21b-c019-4c08-9191-de2a4f627426)

### Velocity attempt 1

From there I started to work on velocity. I made a system, that partially worked, the rotation would go and keep rotating in one direction, but the other directions it would go backwards, so I left it like that until I got to talk to teachers for help, but until then this how the velocity was being done.

### Implementation to phone

This was where I figured out what was my first mistake, it was that I started working with code for computer, so when I tried to make it work for the phone where everything went wrong, the mouse controls would work, but the velocity system wouldn't be applied correctly, as the velocity system, would be
using the mouse axis to check the distance the mouse moved, to apply the force, but that didn't exists on the phone, so it didn't work correctly.

![fail_code_1](https://github.com/yairme/CoinFlipper/assets/35409296/579750f8-6836-4344-a90f-316140c66a27)

At that point, I decided to go simple and reset, and start working with the phone in mind as the primary system, I should of.

## Second Script (success)

### Controls, touch system.

With this one I started with the touch system, figuring out how it works, at first I wanted to add the code straight into the touch system, but seeing how it was in a foreach loop, it wouldn't work correctly in the update, so I chose to make Booleans for each one of the states the touch could be, so I could then use the Booleans in the update so my script could constantly work. 

![code](https://github.com/yairme/CoinFlipper/assets/35409296/3bdbaac1-a8a6-4e95-a573-191be43cc1c7)

### _move Boolean

With the move Boolean, It was used to check if swiped or not, so I added three different components in it.

* One was a counter, to check if you swiped or not with it I would check later on if you swiped, then apply coins/currency. 
* The second one, was a system to add speed to the coin each time you swipe, but also limit the amount of speed that it can gain at all. 
* The third one is a system that that makes sure the coin doesn't stop rotating as long you swipe.

![code_1](https://github.com/yairme/CoinFlipper/assets/35409296/e405cc22-fcb0-4f7c-9e3b-d50b2db42cf9)


### _end Boolean

With the end Boolean I used it in the way of resetting a counter, and start a counter, as well making a different Boolean check, the more I look at it, the better it could of been made, but this is what I ended up with, and it works.

![code_2](https://github.com/yairme/CoinFlipper/assets/35409296/136dc929-b00e-49f5-a611-ea1dae49748a)

### Coin Gain

The Touch.move would constantly update each time you moved, so I wanted to make the coin gain to only happen on each swipe, and not on each move of the finger, so I used the _end Boolean and _move Boolean as well as the _coinGainCheck to to see if it swiped at all, and only run this script at the end of the swipe.

![code_3](https://github.com/yairme/CoinFlipper/assets/35409296/d6dd5962-0a17-4032-952c-0c439cadce29)

### Rotation

Since the complicated version of rotation was of the table, I made a function that would just constantly rotate the coin, now this function would only be called as long the _end was true and if a separate Boolean wasn't and in the same if statement, there was a check to see if the timer of the rotation reached it's max, before resetting the timer and flipping the Booleans.

![code_6](https://github.com/yairme/CoinFlipper/assets/35409296/461a3c0e-9408-4935-a283-c0e17cafc632)

![code_4](https://github.com/yairme/CoinFlipper/assets/35409296/cea9dc25-9996-4abe-a6b6-0dcdd709df4b)

### Reset Coin

I also made a system that would check if the coin stopped spinning, then start a timer, that after the timer is done, it will rotate the coin back to default rotation.

![code_5](https://github.com/yairme/CoinFlipper/assets/35409296/616fb9f6-ae90-4e73-8896-645e9103a585)








