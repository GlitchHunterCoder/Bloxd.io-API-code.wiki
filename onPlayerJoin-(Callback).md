`onPlayerJoin` is a callback that may be used only in [World Code](https://github.com/Sheriff-Unit-3/Bloxd.io-API-code/wiki/World-Code), it is used to execute the code contained within in it when it is executed.
```js
onPlayerJoin = (playerId, fromGameReset) => {}
```
## Parameters
### playerId
`playerId` is used as a variable that contains the id of the player joining the world in which the code is running. You can replace the `playerId` in the callback with any other valid variable name. For example: `onPlayerJoin = (pId) => {}` is also valid. Often to save space a coder will reduce `playerId` to just `p` or some other letter.
### fromGameReset
