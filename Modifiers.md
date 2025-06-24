Troll Engine has an ITG-inspired modifier system. This allows you to apply modifiers which will change how notes and other objects behave. The modifiers can be assigned a number, usually a strength percentage. Each modifier can be applied to a player. (By default, 0 is the player ("boyfriend") and 1 is the opponent ("dad"))

This is a rundown of them all. Whenever a name has ${column}, replace it with the receptor's number. 0 for left, 1 for down, 2 for up and 3 for right.
 | Modifier ID | Description |
 | ----------- | ----------- |
 | ${column}Pitch |  |
 | ${column}Roll |  |
 | ${column}Yaw |  |
 | fieldPitch |  |
 | fieldRoll |  |
 | fieldX |  |
 | fieldY |  |
 | fieldYaw |  |
 | fieldZ |  |
 | legacyZAxis | Set to 1 to use a 0-1 Z axis instead of 0-1280 |
 | centerrotateX | Rotates notes and receptors on the X axis with the origin at the middle of the screen |
 | centerrotateY | Rotates notes and receptors on the Y axis with the origin at the middle of the screen |
 | centerrotateZ | Rotates notes and receptors on the Z axis with the origin at the middle of the screen |
 | center${column}rotateX |  |
 | center${column}rotateY |  |
 | center${column}rotateZ |  |
 | schmovinBumpy |  |
 | schmovinBumpyOffset |  |
 | schmovinBumpyPeriod |  |
 | schmovinBumpyTan |  |
 | schmovinBumpyTanOffset |  |
 | schmovinBumpyTanPeriod |  |
 | schmovinBumpyTanX |  |
 | schmovinBumpyTanXOffset |  |
 | schmovinBumpyTanXPeriod |  |
 | schmovinBumpyTanY |  |
 | schmovinBumpyTanYOffset |  |
 | schmovinBumpyTanYPeriod |  |
 | schmovinBumpyX |  |
 | schmovinBumpyXOffset |  |
 | schmovinBumpyXPeriod |  |
 | schmovinBumpyY |  |
 | schmovinBumpyYOffset |  |
 | schmovinBumpyYPeriod |  |
 | schmovinDrunk |  |
 | schmovinDrunkOffset |  |
 | schmovinDrunkPeriod |  |
 | schmovinDrunkSpeed |  |
 | schmovinDrunkTan |  |
 | schmovinDrunkTanOffset |  |
 | schmovinDrunkTanPeriod |  |
 | schmovinDrunkTanSpeed |  |
 | schmovinDrunkTanY |  |
 | schmovinDrunkTanYOffset |  |
 | schmovinDrunkTanYPeriod |  |
 | schmovinDrunkTanYSpeed |  |
 | schmovinDrunkTanZ |  |
 | schmovinDrunkTanZOffset |  |
 | schmovinDrunkTanZPeriod |  |
 | schmovinDrunkTanZSpeed |  |
 | schmovinDrunkY |  |
 | schmovinDrunkYOffset |  |
 | schmovinDrunkYPeriod |  |
 | schmovinDrunkYSpeed |  |
 | schmovinDrunkZ |  |
 | schmovinDrunkZOffset |  |
 | schmovinDrunkZPeriod |  |
 | schmovinDrunkZSpeed |  |
 | schmovinTipsy |  |
 | schmovinTipsyOffset |  |
 | schmovinTipsySpeed |  |
 | schmovinTipsyTan |  |
 | schmovinTipsyTanOffset |  |
 | schmovinTipsyTanSpeed |  |
 | schmovinTipsyTanX |  |
 | schmovinTipsyTanXOffset |  |
 | schmovinTipsyTanXSpeed |  |
 | schmovinTipsyTanZ |  |
 | schmovinTipsyTanZOffset |  |
 | schmovinTipsyTanZSpeed |  |
 | schmovinTipsyX |  |
 | schmovinTipsyXOffset |  |
 | schmovinTipsyXSpeed |  |
 | schmovinTipsyZ |  |
 | schmovinTipsyZOffset |  |
 | schmovinTipsyZSpeed |  |
 | bounce | Notes bounce to the right as they come towards the receptor. |
 | bounceOffset | Offsets the phase of the bounce. |
 | bouncePeriod | Affects the period of the bouncing. Positive numbers increase the period, while negative numbers decrease it. -100% disables the effect. |
 | bounceZ |  |
 | bounceZOffset |  |
 | bounceZPeriod |  |
 | digital |  |
 | digitalOffset |  |
 | digitalPeriod |  |
 | digitalSteps |  |
 | digitalZ |  |
 | digitalZOffset |  |
 | digitalZPeriod |  |
 | digitalZSteps |  |
 | itgTornado |  |
 | itgTornadoOffset |  |
 | itgTornadoPeriod |  |
 | itgTornadoTan |  |
 | itgTornadoTanOffset |  |
 | itgTornadoTanPeriod |  |
 | sawtooth |  |
 | sawtoothPeriod |  |
 | square |  |
 | squareOffset |  |
 | squarePeriod |  |
 | tornado | Makes the notes move as if they're spinning in a tornado |
 | tornadoOffset |  |
 | tornadoPeriod |  |
 | tornadoTan |  |
 | tornadoTanOffset |  |
 | tornadoTanPeriod |  |
 | tornadoTanZ |  |
 | tornadoTanZOffset |  |
 | tornadoTanZPeriod |  |
 | tornadoZ |  |
 | tornadoZOffset |  |
 | tornadoZPeriod |  |
 | xmode |  |
 | zigzag |  |
 | zigzagOffset |  |
 | zigzagPeriod |  |
 | zigzagZ |  |
 | zigzagZOffset |  |
 | zigzagZPeriod |  |
 | mini | Shrinks the notes and receptors by the assigned percentage |
 | flip | Flips the receptors horizontally. Left swaps with right, up swaps with down, and vice versa. |
 | invert | Inverts the receptors in their sides. Left swaps with down, up swaps with right, and vice versa. |
 | snapX |  |
 | snapXInterval |  |
 | snapY |  |
 | snapYInterval |  |
 | snapZ |  |
 | snapZInterval |  |
 | opponentSwap | Swaps the player's receptors and notes to the other side |
 | scale |  |
 | scale${column} |  |
 | scale${column}X |  |
 | scale${column}Y |  |
 | scaleX |  |
 | scaleY |  |
 | squish | Shrinks receptors and notes vertically, but magnifies them horizontally. |
 | squish${column} |  |
 | stretch | Shrinks receptors and notes horizontally, but magnifies them vertically. |
 | stretch${column} |  |
 | tiny |  |
 | tiny${column} |  |
 | tiny${column}X |  |
 | tiny${column}Y |  |
 | tinyX |  |
 | tinyY |  |
 | schmovinSpiralX |  |
 | schmovinSpiralXOffset |  |
 | schmovinSpiralXSpacing |  |
 | schmovinSpiralXSpeed |  |
 | schmovinSpiralY |  |
 | schmovinSpiralYOffset |  |
 | schmovinSpiralYSpacing |  |
 | schmovinSpiralYSpeed |  |
 | schmovinSpiralZ |  |
 | schmovinSpiralZOffset |  |
 | schmovinSpiralZSpacing |  |
 | schmovinSpiralZSpeed |  |
 | spiralX |  |
 | spiralXOffset |  |
 | spiralXPeriod |  |
 | spiralY |  |
 | spiralYOffset |  |
 | spiralYPeriod |  |
 | spiralZ |  |
 | spiralZOffset |  |
 | spiralZPeriod |  |
 | alternate | Reverses the scroll direction for each even-numbered receptor |
 | centered | Moves the receptors towards the center of the screen vertically |
 | cross | Reverses the scroll direction for the middle receptors. |
 | reverse | Swaps the scroll direction of all of the notes |
 | reverse${column} |  |
 | split | Reverses the scroll direction for the right-most half |
 | unboundedReverse |  |
 | boost | Notes stop at the bottom, and accelerate towards the receptors |
 | brake | Notes start off quicker, and decelerate towrads the receptors |
 | wave | Notes wave up and down while going towards the receptors |
 | wavePeriod |  |
 | bumpy | Notes move back and forth on the Z-axis as they move towards the receptor. |
 | bumpy${column} |  |
 | bumpy${column}Offset |  |
 | bumpy${column}Period |  |
 | bumpyOffset |  |
 | bumpyPeriod |  |
 | bumpyTan |  |
 | bumpyTan${column} |  |
 | bumpyTan${column}Offset |  |
 | bumpyTan${column}Period |  |
 | bumpyTanOffset |  |
 | bumpyTanPeriod |  |
 | bumpyTanX |  |
 | bumpyTanX${column} |  |
 | bumpyTanX${column}Offset |  |
 | bumpyTanX${column}Period |  |
 | bumpyTanXOffset |  |
 | bumpyTanXPeriod |  |
 | bumpyTanY |  |
 | bumpyTanY${column} |  |
 | bumpyTanY${column}Offset |  |
 | bumpyTanY${column}Period |  |
 | bumpyTanYOffset |  |
 | bumpyTanYPeriod |  |
 | bumpyX |  |
 | bumpyX${column} |  |
 | bumpyX${column}Offset |  |
 | bumpyX${column}Period |  |
 | bumpyXOffset |  |
 | bumpyXPeriod |  |
 | bumpyY |  |
 | bumpyY${column} |  |
 | bumpyY${column}Offset |  |
 | bumpyY${column}Period |  |
 | bumpyYOffset |  |
 | bumpyYPeriod |  |
 | drunk | Moves the notes and receptors in a shifting sine wave. |
 | drunkOffset | Shifts the phase of the wave for each column after the first. |
 | drunkPeriod | Alters the period of the wave. Positive values decrease the period, while negative values increase it. |
 | drunkSpeed | Speeds up the drunk effect by a multiplier. Positive numbers increase the speed, and negative numbers decrease it. (-100% disables the effect, 100% is 2x the speed) |
 | drunk${column} |  |
 | drunk${column}Offset |  |
 | drunk${column}Period |  |
 | drunk${column}Speed |  |
 | drunkTan |  |
 | drunkTan${column} |  |
 | drunkTan${column}Offset |  |
 | drunkTan${column}Period |  |
 | drunkTan${column}Speed |  |
 | drunkTanOffset |  |
 | drunkTanPeriod |  |
 | drunkTanSpeed |  |
 | drunkTanY |  |
 | drunkTanY${column} |  |
 | drunkTanY${column}Offset |  |
 | drunkTanY${column}Period |  |
 | drunkTanY${column}Speed |  |
 | drunkTanYOffset |  |
 | drunkTanYPeriod |  |
 | drunkTanYSpeed |  |
 | drunkTanZ |  |
 | drunkTanZ${column} |  |
 | drunkTanZ${column}Offset |  |
 | drunkTanZ${column}Period |  |
 | drunkTanZ${column}Speed |  |
 | drunkTanZOffset |  |
 | drunkTanZPeriod |  |
 | drunkTanZSpeed |  |
 | drunkY |  |
 | drunkY${column} |  |
 | drunkY${column}Offset |  |
 | drunkY${column}Period |  |
 | drunkY${column}Speed |  |
 | drunkYOffset |  |
 | drunkYPeriod |  |
 | drunkYSpeed |  |
 | drunkZ |  |
 | drunkZ${column} |  |
 | drunkZ${column}Offset |  |
 | drunkZ${column}Period |  |
 | drunkZ${column}Speed |  |
 | drunkZOffset |  |
 | drunkZPeriod |  |
 | drunkZSpeed |  |
 | tipsy | Makes the receptors and notes sway back and forth vertically |
 | tipsy${column} |  |
 | tipsy${column}Offset |  |
 | tipsy${column}Speed |  |
 | tipsyOffset |  |
 | tipsySpeed | Increases the speed of the 'tipsy' modifier |
 | tipsyTan |  |
 | tipsyTan${column} |  |
 | tipsyTan${column}Offset |  |
 | tipsyTan${column}Speed |  |
 | tipsyTanOffset |  |
 | tipsyTanSpeed |  |
 | tipsyTanX |  |
 | tipsyTanX${column} |  |
 | tipsyTanX${column}Offset |  |
 | tipsyTanX${column}Speed |  |
 | tipsyTanXOffset |  |
 | tipsyTanXSpeed |  |
 | tipsyTanZ |  |
 | tipsyTanZ${column} |  |
 | tipsyTanZ${column}Offset |  |
 | tipsyTanZ${column}Speed |  |
 | tipsyTanZOffset |  |
 | tipsyTanZSpeed |  |
 | tipsyX |  |
 | tipsyX${column} |  |
 | tipsyX${column}Offset |  |
 | tipsyX${column}Speed |  |
 | tipsyXOffset |  |
 | tipsyXSpeed |  |
 | tipsyZ |  |
 | tipsyZ${column} |  |
 | tipsyZ${column}Offset |  |
 | tipsyZ${column}Speed |  |
 | tipsyZOffset |  |
 | tipsyZSpeed |  |
 | move${column}X |  |
 | move${column}Y |  |
 | move${column}Z |  |
 | moveX |  |
 | moveY |  |
 | moveZ |  |
 | transform${column}X | Moves a receptor and it's notes on the X axis |
 | transform${column}Y | Moves a receptor and it's notes on the Y axis |
 | transform${column}Z | Moves a receptor and it's notes on the Z axis |
 | transformX | Moves all receptors and notes on the X axis |
 | transformY | Moves all receptors and notes on the Y axis |
 | transformZ | Moves all receptors and notes on the Z axis |
 | beat | Makes the notes and receptors dance to the beat :) |
 | beatMult |  |
 | beatOffset |  |
 | beatPeriod |  |
 | beatY |  |
 | beatYMult |  |
 | beatYOffset |  |
 | beatYPeriod |  |
 | beatZ |  |
 | beatZMult |  |
 | beatZOffset |  |
 | beatZPeriod |  |
 | localrotateX | Rotates notes and receptors on the X axis with the origin at the middle of the player's receptors |
 | localrotateY | Rotates notes and receptors on the Y axis with the origin at the middle of the player's receptors |
 | localrotateZ | Rotates notes and receptors on the Z axis with the origin at the middle of the player's receptors |
 | local${column}rotateX |  |
 | local${column}rotateY |  |
 | local${column}rotateZ |  |
 | ${column}rotateX |  |
 | ${column}rotateY |  |
 | ${column}rotateZ |  |
 | rotateX | Rotates notes and receptors on the X axis |
 | rotateY | Rotates notes and receptors on the Y axis |
 | rotateZ | Rotates notes and receptors on the Z axis |
 | alpha | Reduces the alpha of the notes, receptors and note splashes |
 | alpha${column} |  |
 | blink | The notes blink on and off. |
 | dark | Hides receptors, but not note splashes. From 0% - 50%, the receptors will glow white, and then from 50% - 100% they'll fade to invisible. |
 | dark${column} |  |
 | darkSplashes |  |
 | hidden | Notes start visible and disappear around the middle of the field. |
 | hiddenOffset | Offsets the point where notes disappear when Hidden is on. Positive values move it down the screen, and negative numbers move it up. |
 | hideDarkGlow | Makes it so Dark fades from 0% - 100% with no glow, instead of from 50% - 100% |
 | hideStealthGlow | Makes it so Stealth, Blink, Hidden and Sudden fades from 0% - 100% with no glow, instead of from 50% - 100% |
 | noteAlpha | Reduces the alpha of the notes |
 | noteAlpha${column} |  |
 | stealth | Hides notes. From 0% - 50%, the notes will glow white, and then from 50% - 100% they'll fade to invisible. |
 | stealthPastReceptors | When enabled, Stealth, Blink, Hidden and Sudden will continue to work, even once the notes pass the receptors. |
 | sudden | Notes start invisible and appear around the middle of the field. |
 | suddenOffset | Offsets the point where notes appear when Sudden is on. Positive values move it down the screen, and negative numbers move it up. |
 | vanish | The notes disappear at the bottom of the field, then reappear towards the top.  |
 | confusion | Sets the angle of all notes and receptors |
 | confusion${column} | Sets the angle of the notes and receptors with the specified direction |
 | confusionOffset |  |
 | confusionOffset${column} |  |
 | confusionX |  |
 | confusionX${column} |  |
 | confusionXOffset |  |
 | confusionXOffset${column} |  |
 | confusionY |  |
 | confusionY${column} |  |
 | confusionYOffset |  |
 | confusionYOffset${column} |  |
 | dizzy |  |
 | noteAngle |  |
 | noteAngleX |  |
 | noteAngleY |  |
 | note${column}Angle | Sets the angle of the notes with the specified direction |
 | note${column}AngleX |  |
 | note${column}AngleY |  |
 | receptorAngle |  |
 | receptorAngleX |  |
 | receptorAngleY |  |
 | receptor${column}Angle | Sets the angle of the receptor with the specified direction |
 | receptor${column}AngleX |  |
 | receptor${column}AngleY |  |
 | roll |  |
 | twirl |  |