I would like to announce a call of testing for the mari0 snap.  Mari0 is a Mario + Portal platformer game.

![Screenshot of the game](https://cdn.staticaly.com/gh/Lin-Buo-Ren/mari0-snap/a2bb1cd0/snap/local/screenshots/main.png)

## How to Install
[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/mari0)

or, in a terminal:

    # Install the snap #
    sudo snap install mari0
    
    # Connect the snap to optional security confinement interfaces #
    ## For allowing the game to use joystick ##
    sudo snap connect mari0:joystick
    
    # Launch the application #
    mari0

## What to Test
* Can you properly launch the game?
* Can you use the joystick for gameplay after connecting the snap to the `joystick` interface?
* Can you play your favorite map pack without errors?
* Do you notice any problems during running the game?

## How to Contribute
Here's the source repository of the snap: <https://github.com/Lin-Buo-Ren/mari0-snap>
