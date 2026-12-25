# Build steps

**Nobody has built this yet.** Check the wiring against the diagrams that come with your own boards before connecting a battery.

## Before you print

### Check your motors and board

Do this before you print the frame.

The four holes under each motor should sit on a circle 9 to 13 mm across.

The board's holes should be 25.5 mm apart.

If yours differ, ask to have the frame changed first.

### Practice in a simulator

This flies like a racing drone, not a camera drone. Even with self-leveling on, it drifts and won't hold its height by itself.

Plug your radio controller into a computer and use a drone simulator until you can hover and land every time.

## Print

### Print the frame and legs

These take the knocks, so keep their walls and infill as set in the print file.

Check that an M2 screw drops through every hole in the frame, and clear any that are tight.

### Print the body and head

The back and belly stand on their necks, and the head on its face, as laid out in the print file. The walls are under 1 mm thick, so peel off any supports gently.

## Tools

- 1.3 mm hex driver, 50 mm or longer
- Small pliers or 4 mm nut driver
- Soldering iron
- Multimeter
- Wire cutters
- Craft knife
- Calipers
- Kitchen scale, 1 g steps
- Computer
- Safety glasses

## Assemble

### 1. Glue the feathers under each wing

Lay a wing on its smooth top, with the guard rings pointing up.

Glue the yellow feathers to the red wing, then the blue ones to the yellow.

Keep glue out of the rings and off the posts. Press flat until it grips.

### 2. Glue on the face

Glue the white cheek patches on first, lining up their eye holes.

Push the eyes' pegs through them into the head.

Then glue on the lower beak and the hooked upper beak.

### 3. Glue the head to the back

Slide the head's collar inside the front of the red back, and glue it.

The belly stays separate, so that you can open the bird later.

### 4. Screw the motors to the frame

Point each motor's wires at the middle of the frame.

Put a tiny dab of threadlocker on the tips of the M2 × 6 screws. Keep it off the plastic.

Drive them in from below. Never use longer ones, since they could cut into the motor's windings.

### 5. Screw on the tail

The tail goes at the end where the plate narrows most.

Lay the blue feathers on the plate, then the long red ones on top.

Drive two M2 × 8 screws up from below. They cut their own thread, so stop when they're snug.

### 6. Set the board's screws and strap

The belly will cover these, so do them now.

Push four M2 × 12 screws up through the plate's middle holes. Hold their heads with thin tape.

Thread the battery strap through the two slots, so that its loop hangs below.

### 7. Fit the belly and legs

Hold the belly under the plate, and pull the strap out through its opening.

Pass each leg up through the opening, toes toward the head and splayed outward.

Drive two M2 × 8 screws down through the plate into each leg. The legs now keep the belly from falling off.

### 8. Fit the flight controller

Press the rubber grommets into the board's corners.

Lower it onto the four screws with its arrow toward the head.

Add the locknuts until they just touch the rubber. Squashed rubber lets motor shake through.

### 9. Solder the motor wires

Lay the wires along the arms and trim them, leaving a little slack.

Hold the bird with its tail toward you and match the numbers on the board: 1 rear right, 2 front right, 3 rear left, 4 front left.

Each motor's three wires can go in any order. You set the direction later.

Tape them to the arms, well below the propellers.

### 10. Solder the battery lead

Red goes to the board's plus pad and black to minus. Check twice, since swapping them destroys the board.

Solder the capacitor across the same pads, its striped side to minus. Cover its bare legs with heat-shrink, and tape it down clear of the steel screws.

Feed the plug down through the rear opening, so that it hangs under the belly.

If the board has an antenna wire, keep it away from the motor wires.

### 11. Power it up for the first time

No propellers yet.

Set the charger to LiPo, 4S, balance charge, 0.3 A. Connect both the main plug and the small balance plug.

Charge in the bag on a hard surface, away from anything that burns. Never leave it alone.

With a multimeter, check that the plug's plus and minus aren't joined.

Plug in through the smoke stopper. If it trips, unplug and look for a solder bridge.

Feel the board. If it gets hot, unplug it.

### 12. Set up the board

Still no propellers. Unplug the battery and connect USB.

Open Betaflight Configurator. Tilt the bird, and check that the picture tilts the same way. Lay it level and calibrate it.

Bind your radio controller, as its ExpressLRS guide says. In the Receiver tab, check that each stick moves the right bar the right way, and that throttle down reads lowest.

In the Modes tab, put arming on AUX1. Turn on Angle mode over its whole range, and check that it shows as active. It is meant to level the bird when you let go of the sticks.

Set failsafe to Drop.

In the command line, enter set motor_output_limit = 50, then save. Full power would draw more than this battery is rated for. Do it in every PID profile, and check it with get motor_output_limit. Check again after any reset or update.

### 13. Check which way the motors spin

Still no propellers. Plug in the battery and use Betaflight's motor tab at the lowest speed.

Seen from above, with the tail toward you:

1 rear right and 4 front left turn clockwise.

2 front right and 3 rear left turn counterclockwise.

Reverse any that are wrong in the motor direction tool. Then unplug the battery.

### 14. Test the lost-signal stop

Still no propellers. Unplug USB, since the motors can't arm while it's connected.

Tape the bird down by its frame. Controller on, throttle down, arm switch off, then plug in the battery.

Arm, raise the throttle slightly, then turn the controller off.

The motors should stop within about 1 to 3 seconds. If they don't, unplug the battery, and don't fly until they do.

### 15. Screw on the wings

Lower each wing so that its posts stand on the round seats on the arms.

Drive M2 × 12 screws up from below, four to a wing.

Spin each motor by hand and check that no wire touches it.

### 16. Close the body

Tuck the wires in, and lower the back with its head between the wings.

Reach up the four deep holes in the belly with a long driver, and drive in the M2 × 10 screws.

Stop when they're snug. To reach the board again, take out just these four.

### 17. Push on the propellers

Battery unplugged. There are two kinds, and each has its direction marked.

Clockwise ones go on 1 rear right and 4 front left. The others go on 2 front right and 3 rear left.

Hold the arm from below, and press each one straight down with its lettering up. It should be a tight push on the 1.5 mm shaft. If your motors have two small holes beside the shaft, add the screws they came with.

Spin each by hand. It must not touch its guard ring.

### 18. Strap in the battery and balance it

Stick the foam pad under the plate. Turn the battery on its edge. Pass it up through the belly, just ahead of the legs, against the pad, and pull the strap tight. Leave it unplugged.

Lift the bird on two fingertips, one under each wing, halfway between the front and rear propellers.

If the head drops, slide the battery back. If the tail drops, move wires forward, since the battery is already near its front limit.

Weigh it. It should be near 236 g, plus wires and glue. Many countries ask you to register from 250 g, and some want a test or ID below that. This one could pass 250 g.

### 19. Try a first hover

Check your country's drone rules first.

Choose short grass and no wind. Keep people and pets at least 10 m away on every flight, including when you film. Wear safety glasses. The guards are open above and below, so they won't stop fingers or hair.

Controller on, throttle down, arm switch off. Then plug in the battery, set the bird down, and step well back before you arm.

Hover at knee height for ten seconds, land and disarm. If it tips over or shakes, disarm at once and recheck the motors and propellers.

Disarm before you walk up to it.

### 20. Look after it

Unplug the battery before you touch the bird. Take the propellers off whenever you connect it to a computer.

Set a 2-minute timer for the first flights, and land when it rings. If the pack then reads under 14 V, fly for less.

Feel the motors after each early flight. If any is too hot to hold, stop and find out why.

Check the screws, and replace any cracked propeller or arm.

Never charge or fly a pack that is puffy or dented. After a hard crash, unplug it and watch it outside, away from anything that burns.
