# Curling Ice Lab User Guide

Curling Ice Lab is an interactive curling training simulator. It helps you practice how shot weight, handle, broom placement, sweeping, ice conditions, and collisions affect a curling shot.

This guide walks through the app step by step.

## 1. Start A Match

1. Open the app in your browser.
2. Choose a play mode under **Game Setup**:
   - **Single player: control both**: You play both blue and yellow.
   - **Local multiplayer**: Two people alternate turns locally.
   - **Individual vs computer**: You play Blue. The computer plays Yellow.
3. Click **Coin flip** to decide hammer.
4. Check the scoreboard:
   - **End** shows the current end.
   - **Score** shows Blue vs Yellow.
   - **Hammer** shows who has last rock.
   - **Throwing now** shows whose turn it is.
   - **Shot rock** shows which team is currently scoring in the house.

## 2. Choose The View

Use the view controls to study different parts of the sheet.

- **Full sheet**: Best for seeing the whole delivery path from hack to house.
- **House zoom**: Best for reading scoring, broom placement, and collisions.
- **Delivery zoom**: Best for practicing hack setup and release.

You can switch views at any time. The view only changes the camera, not the physics.

## 3. Understand The Shot Call

The right panel shows the current call.

- **Skip call**: The suggested shot, such as an in-turn draw to the button.
- **Broom placement**: Where the vice is holding the broom.
- **Handle lesson**: Explains how the selected handle relates to the broom line.
- **Collision model**: Explains whether the shot is likely a draw or hit.

You can click anywhere on the sheet to move the broom target.

## 4. Set Up The Shot

Use the left panel to control delivery.

### Shot Weight

Choose the kind of shot:

- **Guard**: Light shot that stops in front of the house.
- **Draw**: Shot intended to stop in the house.
- **Back line**: Draw weight that reaches the back of the house.
- **Hack**: Heavier draw/control weight.
- **Control**: Controlled takeout weight.
- **Normal**: Standard takeout weight.
- **Peel**: Hard shot to remove guards.

More weight usually means:

- Less curl.
- More collision energy.
- More roll after contact.

### Handle Turn

Choose:

- **In-turn / clockwise**
- **Out-turn / counter**

The handle affects the direction the stone curls. The basic idea is:

1. The vice places the broom away from the final target.
2. You throw toward the broom.
3. The handle makes the stone curl back toward the final target.

The app shows a live note under **Training Notes** to help connect handle, broom, and target.

### Release Controls

Fine tune the delivery:

- **Release speed**: How fast the stone leaves your hand.
- **Line angle**: The starting direction.
- **Release twist**: How much rotation you give the handle.
- **Hack foot**: Left or right hack.
- **Hack push**: Extra push from the hack.
- **Stone roughness**: How much the stone interacts with the ice.

## 5. Predict The Shot

Click **Predict** before throwing.

The simulator runs many possible versions of the shot and shows:

- Pale prediction paths.
- **Expected stop**.
- **Uncertainty radius**.
- **Button probability**.
- **Mean curl**.

Use this to compare different broom positions, handles, and weights before committing to a shot.

## 6. Throw And Sweep

1. Click **Throw**.
2. Watch the stone travel down the sheet.
3. Click **Sweep** to toggle sweeping.

Sweeping reduces effective friction and helps the stone travel farther. It can also slightly affect how the stone holds its line.

The **Live Physics** panel shows:

- Velocity.
- Handle turn.
- Spin.
- Effective friction.
- Surface film.
- Score estimate.

## 7. Learn From Collisions

For takeouts and raises, use **Control**, **Normal**, or **Peel** weight.

Collision behavior is based on momentum transfer:

- A nose hit tends to remove the target stone straight back.
- A half-stone hit makes both stones roll.
- Higher weight transfers more energy.
- Softer weight creates gentler promotions or taps.

Use **House zoom** to study what happens after contact.

## 8. Continue The End

After each shot:

1. The stone remains in play.
2. The app switches to the next team.
3. The match tracker records the shot.
4. In computer mode, Yellow will make a call and throw automatically.

After 16 stones, the end is complete. Use **Next end** to continue.

## 9. Read The Scoreboard

The app calculates scoring from stones in the house.

- The closest stone to the button is shot rock.
- Only one team can score in an end.
- The scoring team gets one point for each stone closer than the opponent's closest stone.
- If nobody has a stone in the house, the end is blank.

After an end:

- The score updates.
- Hammer changes to the team that did not score.
- In a blank end, hammer stays with the same team.

## 10. Use The Match Tracker

The **Match Tracker** records completed shots.

Each shot log includes:

- End and shot number.
- Team.
- Weight.
- Handle.
- Hack.
- Broom target.
- Final stop.
- Region.
- Prediction miss.
- Score estimate.

Click **Export CSV** to download the shot history for later review.

Click **Clear log** to start fresh.

## 11. Save And Load

Use:

- **Save game** to save the current match state.
- **Load game** to restore it.

Saved state includes:

- Score.
- Current end.
- Hammer.
- Stones in play.
- Game mode.
- Current controls.
- Match log.

Browser storage must be available for save/load to persist between sessions.

## 12. Practice Ideas

Try these drills:

1. **Draw To Button**
   - Use Draw weight.
   - Move the broom slightly outside the button.
   - Try both in-turn and out-turn.
   - Compare prediction paths.

2. **Guard Placement**
   - Use Guard weight.
   - Aim for zones 1, 2, or 3.
   - Watch how small speed changes affect stopping distance.

3. **Hit And Roll**
   - Place an opponent stone in the house.
   - Use Control or Normal weight.
   - Change broom placement to hit different parts of the stone.

4. **Peel A Guard**
   - Use Peel weight.
   - Aim at a center guard.
   - Watch how higher weight reduces curl and increases removal force.

5. **Computer Practice**
   - Choose Individual vs computer.
   - Play a full end.
   - Review the match tracker after each end.

## 13. Important Note

This simulator is a learning prototype. It is useful for understanding curling concepts, but it is not a validated sports-science model. Real ice, stones, sweeping, and release mechanics are more complex.
