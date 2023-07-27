# Footsteps

This plugin replaces Source's default footstep handling with a custom implementation, providing more consistent behavior and various server options which you can view in-game.

![2023-07-27_21-16-06](https://github.com/TankNut/helix-plugins/assets/1381265/43f401ad-f56d-4647-942b-76b320ac4ee2)
![2023-07-27_21-18-21](https://github.com/TankNut/helix-plugins/assets/1381265/4067ea85-da99-4702-bc00-a442431a875a)

## Hooks
### HandlePlayerStep(client, side)
Called every time a player takes a step, allowing you to add custom behavior to when a step is taken or to cancel them out entirely.

#### Arguments
* `client: player` - The player that's taking the step.
* `side: boolean` - Which foot they're using to take the step, `true` refers to the right foot and `false` refers to the left foot.

#### Returns
* `true` - Suppress the default behavior, which is to make a footstep sound.

***

### ModifyPlayerStep(client, data)
Called when the player is about to emit a footstep sound, allowing you to overwrite the sound and volume or cancel it out entirely.

Supports `FACTION` and `CLASS` hooks

#### Arguments
* `client: player` - The player that's taking the step.
* `data: table` - A table containing the following fields:
  * `snd: string` - The name of the sound that is about to be played.
  * `volume: number` - The volume that will be used to play the sound.
  * `side: boolean` - `readonly` Which foot is taking the step.
  * `ladder: boolean` - `readonly` If the player is climbing a ladder.
  * `submerged: boolean` - `readonly` Is the player standing in water?
  * `running: boolean` - `readonly` The player is running.

#### Returns
`false` - Suppresses the sound entirely.

***

### GetDefaultStepSound(client, side)
Called to determine the default footstep sound for a given situation, e.g. ladder sounds for when the client is climbing a ladder or wade sounds for when the client is standing in water.

#### Arguments
* `client: player` - The player that's taking the step.
* `side: boolean` - Which foot they're using to take the step.

#### Returns
`sound: string` - Which sound should be played by default.
`volume: number` - The volume that should be used in the range `0-1`

***

### GetNextStepTime(client, vel)
Called to determine how long to wait until the next footstep.

#### Arguments
* `client: player` - The player this hook is being called for.
* `vel: number` - The player's current velocity.

#### Returns
`time: number` - How long we should wait before taking another step.

***

### GetMinStepSpeed(client)
Called to determine the minimum speed below which no footsteps will be played.

#### Arguments
* `client: player` - The player this hook is being called for.

#### Returns
`vel: number` - The minimum speed.

***

## Examples

### Adding Footsteps for OTA
```lua
function FACTION:ModifyPlayerStep(client, data)
	-- Don't replace sounds while climbing ladders or wading through water
	if data.ladder or data.submerged then
		return
	end

	-- Only replace running sounds
	if data.running then
		data.snd = data.foot and "NPC_CombineS.RunFootstepRight" or "NPC_CombineS.RunFootstepLeft"
		data.volume = data.volume * 0.6 -- Very loud otherwise
	end
end
```